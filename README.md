# 1password-ssh-loader

Load SSH keys from **1Password** into a **local `ssh-agent`** on a machine with no
desktop app, no graphical session, and nobody sitting in front of it.

One loader script, a references file that says which keys you want, three
systemd units, and a Taskfile that reproduces the whole setup on a new box.

| Path | Purpose |
| --- | --- |
| `~/.config/op-ssh/references.toml` | the keys to load, as `op://` references |
| `~/.config/op/sa-token` | service-account token, mode `0600` |
| `~/.local/bin/op-ssh-load` | the loader |
| `~/.config/systemd/user/ssh-agent.service` | the agent; refilled on every (re)start |
| `~/.config/systemd/user/op-ssh-ensure.timer` | self-heal: 45 s after boot, then every 5 minutes |

## Why this exists

1Password ships an SSH agent, and it works well — but it lives inside the
1Password **desktop app**. On a headless Ubuntu VPS there is no desktop app, so
`SSH_AUTH_SOCK` points at nothing and every `git push`, `git commit -S` or
`ssh <host>` either fails or blocks on an authentication prompt that nobody can
answer.

The **CLI** can read the same vault items. So the headless path is: let a
service account read a private key, pipe it into a *local* `ssh-agent`, and let
git and ssh speak ordinary SSH agent protocol to it. That is the whole idea.

Keys live in agent memory only. Nothing is ever written to `~/.ssh`; there is no
private key on disk to steal, and no on-disk key to keep in sync.

## How it works

| Concern | Choice |
| --- | --- |
| **Auth** | A 1Password *service account* token in `OP_SERVICE_ACCOUNT_TOKEN`, read from `~/.config/op/sa-token` when the environment does not carry one |
| **Transport** | `op read` → stdout → `ssh-add -`. The key travels through a pipe into agent memory; it never touches a file |
| **References** | `~/.config/op-ssh/references.toml`, an array of `[[keys]]` tables: `name`, `ref`, optional `fingerprint`, optional `ttl` |
| **Format** | TOML, parsed with the Python stdlib `tomllib`. Every ref must be an `op://` item; the loader appends `?ssh-format=openssh` when the ref does not carry it |
| **Integrity** | Optional per-key `fingerprint`, checked against `ssh-add -l` after the key is added |
| **Idempotence** | The loader skips any key whose fingerprint the agent already lists — no `op` call at all — and the agent dedupes a key added twice |
| **Lifetime** | Agent memory only. Optional `ttl` per key via `ssh-add -t`, so a key can expire from the agent |
| **Triggers** | `ExecStartPost` of `ssh-agent.service`, `op-ssh-ensure.timer` (boot + every 5 min), or any hook you like — on the happy path the loader costs milliseconds |

The loader also:

- waits up to 10 s (in 0.2 s steps) for `SSH_AUTH_SOCK` to become a live socket,
  because `ExecStartPost` can run before `ssh-agent` has bound it;
- reports per-key failures and a one-line summary on **stderr**;
- exits `0` when every key was loaded *or* already present, and `1` only when at
  least one key genuinely failed. A populated agent is success, not an error.

## Requirements

- Linux with a systemd **user** session (`ssh-agent.service`, `op-ssh-ensure.timer`)
- `bash` 4.4+, `python3` **3.11+** (stdlib `tomllib`), `openssh-client`, `coreutils`
- The 1Password CLI (`op`) 2.x, and a service account that can read the vault
  items you reference
- `op` must be reachable from the systemd **user manager's** PATH: the units set
  no `PATH` of their own, because a unit-level `PATH` would *replace* the
  manager's rather than extend it. On most machines it already is — `op`
  installs into `/usr/bin` or `/usr/local/bin`. If yours lives under Homebrew,
  add `~/.config/environment.d/999-path.conf`:

  ```ini
  PATH=/home/linuxbrew/.linuxbrew/bin:/home/linuxbrew/.linuxbrew/sbin:$PATH
  ```

  then `systemctl --user daemon-reexec`. The odd-looking number matters:
  `environment.d` files are ordered by filename across *all* directories, the
  lexicographically latest name winning, so a `10-path.conf` would silently lose
  to Ubuntu's own `99-environment.conf` and `990-snapd.conf`, both of which
  assign `PATH`. This is optional and machine-specific: a VPS install needs
  nothing.
- On a server that boots without a login: `loginctl enable-linger "$USER"`, or the
  user manager — and therefore the timer — will not run until you log in

## Install

```sh
git clone git@github.com:raphaelbahat/1password-ssh-loader.git
cd 1password-ssh-loader

task doctor        # see what is missing before you start
task install       # copies the loader + units, daemon-reloads, and runs task init
task enable        # enable and start the agent and the self-heal timer
$EDITOR ~/.config/op-ssh/references.toml
task doctor        # every check should now pass
task load          # load the keys now, in the foreground
task status        # what the agent holds
```

`task install` writes the files but does not enable anything, so it is safe to
run on a machine whose agent you do not want to restart:

```sh
systemctl --user enable --now ssh-agent.service op-ssh-ensure.timer
```

Put the service-account token in place first (mode 0600), or export
`OP_SERVICE_ACCOUNT_TOKEN` in whatever starts the units:

```sh
install -m 600 /dev/null ~/.config/op/sa-token
op service-account create ... # or copy an existing token
```

`task init` is a no-op once `references.toml` exists, so `task install` never
clobbers your key list.

## Tasks

| Task | What it does |
| --- | --- |
| `task` | List the tasks |
| `task doctor` | Check the tools, the token file and its mode, and the references file. Every ref must be an `op://` URL; a missing `ssh-format` is reported, then appended by the loader. Exits non-zero on any failure |
| `task init` | Create `~/.config/op-ssh/references.toml` from the example (skipped when it exists) |
| `task install` | Install the loader (0755) and the three units, `daemon-reload`, and run `init` |
| `task enable` | Enable and start `ssh-agent.service` and `op-ssh-ensure.timer` |
| `task load` | Run the loader once in the foreground |
| `task status` | `systemctl --user status` for the agent and the timer, plus `ssh-add -l` |
| `task uninstall` | Disable the timer, remove the units and the loader, `daemon-reload`. Keeps `references.toml` and the token |

## references.toml

```toml
[[keys]]
name = "github"
ref = "op://Development/GitHub Key/private key?ssh-format=openssh"
fingerprint = "SHA256:ZDpO1Tjel2QJcmewlLzZfRKVrKJYz7n+JkdIDiyu8QY"
ttl = "12h"   # optional

[[keys]]
name = "vps"
ref = "op://VAULT/ITEM/private key?ssh-format=openssh"
```

- **Every ref must be an `op://` item.** You do not have to write
  `ssh-format=openssh` yourself: the loader appends `?ssh-format=openssh` to a
  ref with no query string and `&ssh-format=openssh` to one that already has a
  query, and leaves an explicit `ssh-format=` value alone. Without it 1Password
  returns the item's own representation, which `ssh-add` cannot parse.
- **`fingerprint` is what makes the loader cheap.** When the agent already lists
  that fingerprint the loader skips the key without calling `op`, which is what
  makes it safe to run on every shell start. Leave it out and the loader trusts
  `ssh-add` instead, and re-fetches the key on every run.
- **`name` is the identity you will see in the log.** The SSH comment on the key
  comes from the key material itself, not from the 1Password item's notes, so
  name the key here if you want a recognisable label.

## Security

- **The service-account token is a durable, vault-scoped credential.** It is not
  an SSH key and it is not short-lived: anything that can read the file can read
  every item the service account can see, from any machine the token is copied
  to, for as long as the token exists. Treat it like a password-manager master
  credential.
- **Scope the service account to a dedicated vault** that contains only the key
  items this machine needs. A loader token that can also read production secrets
  is an unnecessarily large blast radius.
- **Delete the token in 1Password when a machine is decommissioned.** Removing
  the file locally is not enough; the credential must be revoked server-side.
- **Prefer a locally generated key where the same identity is not needed.**
  `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519` has no network dependency, no
  vault-scoped credential, and nothing to fetch at boot. Use 1Password when you
  genuinely need the *same* key on several machines — or when the key must be
  revocable from one place. The ranking is in [docs/design.md](docs/design.md).
- Nothing in this repository is a secret. The only `op://` path committed is the
  GitHub example above, and the fingerprint is public key material.

## Layout

| Path | Purpose |
| --- | --- |
| `Taskfile.yml` | Every operation: `doctor`, `init`, `install`, `enable`, `load`, `status`, `uninstall` |
| `README.md` | This file: what the loader is for, how it works, how to install it |
| `docs/design.md` | The design decisions behind the loader, the agent unit and the timer |
| `scripts/op-ssh-load` | The loader: parse the refs, `op read` each key, pipe it into `ssh-add -` |
| `scripts/op-ssh-references.toml.example` | Documented template for `~/.config/op-ssh/references.toml` |
| `systemd/ssh-agent.service` | The user-level agent, refilled by the loader on every (re)start |
| `systemd/op-ssh-ensure.service` | One-shot "make sure the keys are loaded", run by the timer |
| `systemd/op-ssh-ensure.timer` | Fires the ensure service 45 s after boot, then every 5 minutes |
