# Design decisions

Status: **accepted**. Scope: how a private key held in 1Password reaches the
`ssh-agent` of a headless machine, so that `git`, `ssh` and commit signing work
unattended.

## 1. The constraint

1Password's SSH agent is a feature of the **desktop app**. It is the right answer
on a workstation: the key never leaves the vault, the agent protocol runs over a
local socket, and the app mediates every use.

On a headless Ubuntu VPS there is no desktop app. There is no GUI to approve a
prompt, no unlocked session, and usually no one logged in at all. What *is*
available is the `op` CLI and a service account. So the design question is not
"how do we run 1Password's agent headless" — it cannot run — but:

> How does a key that lives in a vault become usable by the ordinary SSH agent
> protocol on a machine where nothing interactive exists?

Two candidate answers follow. Everything else in this repository is a
consequence of picking one of them.

## 2. Candidate designs

### A — materialise the key into agent memory

Read the private key with `op read`, hand it to `ssh-add -` over a pipe, and let
the local `ssh-agent` hold it. The key exists as bytes in a process, and as a
key inside the agent's memory. It is never a file.

```
1Password vault ──op read──▶ pipe ──ssh-add -──▶ ssh-agent (memory) ◀── git / ssh
```

### B — keep the key on disk, unlock it non-interactively

Store an **encrypted** private key at `~/.ssh/id_ed25519`, and let `ssh` decrypt
it on demand. Decryption normally prompts for a passphrase; to make it
unattended, point `SSH_ASKPASS` (with `SSH_ASKPASS_REQUIRE=force` and no
terminal) at a helper that fetches the passphrase from 1Password and prints it.
The key stays on disk; the passphrase is fetched per use.

```
1Password vault ──op read──▶ passphrase ──SSH_ASKPASS──▶ ssh ──▶ [id_ed25519 on disk]
```

## 3. Comparison

| | **A — pipe into agent memory** | **B — encrypted key on disk + `SSH_ASKPASS`** |
| --- | --- | --- |
| Private key at rest | Never (agent memory only) | **Yes**, encrypted, at `~/.ssh/id_ed25519` |
| What `op` returns | The private key | The passphrase |
| Stolen disk image | Contains nothing usable | Contains the key; weak or reused passphrases are offline-crackable |
| Secrets in the process table | Key on stdin of `ssh-add`, never argv | Passphrase on the helper's stdout, per ssh invocation |
| Works unattended | Yes | Yes, but only with `SSH_ASKPASS_REQUIRE=force`, otherwise ssh prefers `/dev/tty` and hangs |
| 1Password calls | One per key per agent lifetime | One per ssh/git operation that needs the key |
| Needs `op` on every use | No — only at load | **Yes** — `op` becomes a dependency of every `git push` |
| Failure mode when the vault is unreachable | Keys already loaded keep working; new keys fail loudly | Every ssh/git operation fails |
| Rotation | Replace the item, restart the agent (or wait for the timer) | Replace the file on disk, keep the passphrase item |
| Blast radius of a leaked service token | Same in both designs (see README's security section) | Same |
| Moving parts | loader + agent + one timer | encrypted key file + askpass helper + ssh config + env plumbing |

## 4. Decision: A, and specifically A as a **pipe**

A wins on a headless host, and the reason is structural rather than a matter of
taste:

**B exists to solve a problem A does not have.** An askpass helper is machinery
for making an *encrypted key on disk* usable without a human. Its entire job is
to answer the question "what is the passphrase for this file?" If there is no
key file, there is no question to answer, and the helper has nothing to do.
Choosing B would mean deliberately putting a private key on the server's disk —
the one thing A avoids — in order to then build a second mechanism to unlock it.

That also rules out the weakest variant of A: A **on disk**. Writing the key to
`~/.ssh/` and loading it from there gives up the property that makes A
interesting, and inherits B's at-rest exposure without B's (marginal) benefit of
keeping the key encrypted.

The decision, plainly:

1. The key is fetched at load time and only ever exists in memory.
2. `op` is a **boot-time** dependency, not a dependency of every `git push`.
3. An unreachable vault degrades to "keys not refreshed"; it does not break work
   that is already in flight.
4. There is no file on disk to leak, back up, or forget to delete.

### What A costs

- The key is in the agent's memory for as long as the agent runs. That is
  bounded by the `ttl` field when you set one, by the agent restarting, or by
  the machine going down. Memory-only is not the same as ephemeral.
- Anyone who can talk to the agent socket can use the key while it is loaded.
  That is why the unit sets `UMask=0077` and the socket lives in `%t` — the user
  runtime directory.
- A service-account token has to exist on the machine. This is the real cost of
  the whole design; see the security section of the README. It is a
  vault-scoped, durable credential, and it should be scoped to a vault that
  contains nothing but the key items this machine needs.

## 5. Ranking

Best to worst, for a headless machine that needs *some* key:

1. **A locally generated key** (`ssh-keygen -t ed25519`). Nothing to fetch, no
   vault credential on the box, no network in the boot path, no failure mode.
   Use this whenever the same identity is not needed elsewhere.
2. **A, piped into agent memory** — this repository. The right choice when the
   *same* key must exist on several machines, or when revocation has to happen
   in one place.
3. **B — encrypted key on disk, passphrase via `SSH_ASKPASS`.** Works, but puts
   the key on disk, makes `op` a dependency of every ssh operation, and needs
   environment plumbing that fails quietly (ssh falls back to `/dev/tty` and
   hangs when the askpass setup is wrong).
4. **A, key written to disk first.** The worst of both: on-disk exposure without
   any of B's encrypted-at-rest property.

The ranking is a preference, not a prohibition: 2 is a perfectly good answer,
and is the answer this repository implements.

## 6. Why the references file is TOML

The loader needs *some* declarative list — which keys, from where, with what
fingerprint and lifetime. Bash is the wrong place for it (a shell file of
variables cannot be read by `task doctor` without executing it), and the two
realistic candidates were YAML and TOML.

**TOML wins for a hand-edited file of short records:**

- **No significant indentation.** YAML's structure lives in whitespace. A key
  list is edited on servers, in `vi`, over ssh, sometimes by pasting a line from
  a chat window; a lost or added space silently changes the structure of the
  document, and a mis-indented `fingerprint:` can silently become a sibling of
  the wrong table.
- **Malformed input is a loud parse error, not a silent structural change.**
  `tomllib` raises on the first problem and names the line and column. YAML will
  happily parse something surprising — tabs, duplicate keys, a flow mapping that
  swallowed a block — and hand back a document that is structurally valid and
  semantically wrong. For a file whose job is "which credential do I load", loud
  is worth more than pretty.
- **The stdlib parses it.** `tomllib` is in Python 3.11+; there is no dependency
  to add, and no reason to hand-parse TOML in bash — which would break on the
  first ref containing a space and a `?query=value` suffix, which is *every* ref.

The cost is that TOML has no anchors or aliases, so a repeated block is written
out twice. With two- or three-key files that is not a real cost.

## 7. Verified facts

These were checked on this machine (OpenSSH 9.x, one throwaway `ed25519` key,
one throwaway `ssh-agent`) rather than assumed, because the loader's behaviour
depends on them:

- **The agent dedupes a key added twice.** Adding the same key a second time
  leaves exactly one identity in `ssh-add -l`. The loader is therefore naturally
  idempotent: re-running it, or two triggers racing (the unit's `ExecStartPost`
  and the timer), cannot accumulate duplicate entries.
- **`ssh-add -l` exits 1 and prints `The agent has no identities.` when the
  agent is empty.** Its exit status therefore cannot be used to mean "no keys
  loaded"; the loader reads the listing's *text* and counts entries matching
  `^[0-9]+ SHA`. This is also why "the agent was already full" is success, not
  an error, and why a populated agent can never make the loader exit non-zero.
- **The SSH comment is the trailing field of the key material.** `ssh-add -l`
  reported the comment embedded in the key (`throwaway-test-comment`), not the
  `name` from the references file. Consequences: a 1Password item's *notes*
  never become the agent's comment, because only the key material crosses the
  pipe; and the human-readable identity of a key in the log therefore has to
  come from the `name` field in `references.toml`.

Observed while verifying the loader:

- `ssh-add -l` costs about a millisecond against a loaded agent, so a
  fingerprint check on every run is cheaper than an `op read` by orders of
  magnitude — the happy path measured no `op` invocation at all on a second run.
- With a dead `SSH_AUTH_SOCK`, the bounded wait fails after ~10 s with a clear
  message instead of blocking a boot unit forever.

## 8. Consequences

- **Restarting the agent empties it.** Keys are memory-only, which is the whole
  point, so `ssh-agent.service` refills on start and `op-ssh-ensure.timer`
  retries afterwards. If the vault is unreachable at boot, work that needs a key
  fails until it is reachable — but nothing is silently wrong.
- **`op` must be on the PATH the systemd user manager exports.** The units set
  none of their own on purpose: a unit-level `Environment=PATH=` *replaces* the
  manager's PATH rather than extending it, which is how a working setup becomes
  "op not found" after an agent restart. The manager's PATH comes from
  `environment.d(5)`, whose files are sorted **by filename, lexicographically,
  across all directories** — the lexicographically latest name wins, whichever
  directory it sits in. A user drop-in therefore takes effect only if it sorts
  *after* the distribution's own files: Ubuntu assigns `PATH` in
  `99-environment.conf` and `990-snapd.conf`, so the obvious
  `~/.config/environment.d/10-path.conf` loses to both, silently (under
  `SYSTEMD_LOG_LEVEL=debug` the generator shows the override, and
  `systemctl --user show-environment` shows the winner). Name it last, and
  extend rather than replace:

  ```ini
  # ~/.config/environment.d/999-path.conf
  PATH=/home/linuxbrew/.linuxbrew/bin:/home/linuxbrew/.linuxbrew/sbin:$PATH
  ```

  `$PATH` there expands from the manager's existing PATH, and
  `systemctl --user daemon-reexec` is what re-runs the generator. Where `op`
  already installs into `/usr/bin` or `/usr/local/bin` — the usual headless VPS
  — no such file is needed at all.
- **A fingerprint is optional but recommended.** Without one the loader cannot
  tell "already loaded" from "not loaded", so it re-fetches the key on every
  run; correctness is unaffected, cost is not.
- **This is not a secret store.** The references file contains pointers
  (`op://` URLs), never secrets. The one real secret, the service-account token,
  lives outside the repository at `~/.config/op/sa-token`, mode 0600.
