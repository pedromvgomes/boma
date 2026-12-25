# Threat model

Read this before writing, reviewing or triaging code that touches access, secrets, personal data,
logging, untrusted input or network exposure. To report a vulnerability, see
[SECURITY.md](../SECURITY.md).

Terms such as **Host**, **wardnet** and **Repository password** are defined in
[CONTEXT.md](../CONTEXT.md).

## What this is and where it runs

boma is shell scripts and systemd units that one operator runs as root on one Raspberry Pi, to install,
update, back up and restore a family Vaultwarden. Timers run the backup, the update and the restore
drill unattended. A GitHub workflow in this repository builds the Vaultwarden binary the Host installs,
so what is published here runs there.

One process listens on a network: Vaultwarden, in plain HTTP on `127.0.0.1:8222`. wardnet, on the same
Host, carries outside traffic to it.

## What we protect

1. The integrity of what the Host installs: the scripts run as root, and the web vault does the
   family's encryption in their browsers.
2. The Vault: the database, attachments and the key that signs client sessions.
3. The Repository passwords. Any one opens every Snapshot, and any one can destroy them (ADR 0002).
4. The backups themselves: losing them and the Host loses the Vault.
5. The other credentials on the Host: the R2 keys, the SMTP password, the Vaultwarden admin token and
   an optional GitHub token.

## Who is trusted

- **The operator**, who runs the scripts and sets their flags, environment and configuration files.
- **The maintainers of this repository**, to merge and to publish what the Host installs.
- **wardnet**, to terminate TLS and to overwrite `X-Real-IP` on every request it forwards, never passing
  on a client's value (ADR 0003, [INGRESS.md](INGRESS.md)).
- **The holders of the recovery and family passphrases**, with the content of the backups. They are not
  thereby administrators of the Vault (ADR 0002, [RECOVERY.md](RECOVERY.md)).

Cloudflare stores the backups and is not trusted with their content: no Repository password is kept there
(ADR 0002).

Trust in a party does not extend to the content of a change under review. That is untrusted whoever
wrote it.

## Untrusted input

Pull request content, forks, issue text and anything fetched from the network are untrusted.

| Input | Enters at | Before it is used |
|---|---|---|
| Upstream Vaultwarden and its web vault | `.github/workflows/build-vaultwarden.yml` | the binary is built from the upstream release tag (ADR 0001); the web vault must carry a signature from the key pinned there; an unattended install waits out the Soak period (ADR 0004) |
| A downloaded release | `vw_download_release` in `services/vaultwarden/lib.sh` | goes through that function and nowhere else; a failed check aborts before the running service is touched |
| Requests from the internet or the home network | wardnet, then Vaultwarden | Vaultwarden authenticates them; its login rate limit depends on `X-Real-IP` |
| The Vaultwarden process, if it is compromised | `services/vaultwarden/systemd/vaultwarden.service` | runs as its own user with no capabilities and writes only the data directory, so it cannot replace its own binary (`test_hardening.py`) |
| The version typed into a manual build | `.github/workflows/build-vaultwarden.yml` | reaches a script through `env:`, never as an expression inside `run:` |

## Entry points

| Entry point | Who can reach it | Check in front |
|---|---|---|
| `127.0.0.1:8222` | processes on the Host, and the internet through wardnet | Vaultwarden's own login; sign-up is off and accounts are by invitation (`install.sh`) |
| The five service scripts in `services/vaultwarden/` | root on the Host, and the timers | `preflight_host` in `lib/preflight.sh` |
| `build-vaultwarden.yml` | its daily schedule, and whoever has write access | GitHub's |

The Vaultwarden admin page is behind the same address and its own token.

## Secrets in CI

A stored secret is used only through a GitHub environment that is protected to the main branch. A
repository or organisation secret is not a substitute, and there is no exception for tags. The
`GITHUB_TOKEN` GitHub issues to each job is not a stored secret.

## Logs, notifications and errors

- **May be recorded**: opaque internal IDs, and request or user objects once redacted. IP addresses may
  appear in server logs and audit records.
- **Never recorded**: credentials, session and reset tokens, and contact details.
- **One exception**: an email address may appear in the Host's own logs, where Vaultwarden may name the
  account in a failed login. Such a log entry never reaches CI, a backup, a notification or anything else
  that leaves the Host.
- An API method that takes an ID assumes the ID is opaque, and so safe to log. Passing an email address, a
  name or another contact detail as an ID is the caller's error.

## Mechanisms to reuse

- **Reading configuration**: `load_config` in `lib/boma.sh` parses and never executes. Never `source` a
  configuration file.
- **Writing a secret**: `atomic_write` in `lib/util.sh` with the mode given, so the file is never briefly
  readable. `require_file_mode` checks one and fails closed.
- **Making a secret**: `generate_passphrase` for one a person copies, `generate_token` for a machine.
- **A copy of the database**: `vw_snapshot_sqlite` in `services/vaultwarden/lib.sh`, into a `0700`
  directory.
- **A check of authenticity or integrity** has three outcomes: matched, mismatched (abort) and could not
  run (say so). `vw_attestation_possible` is the pattern.
- **A systemd unit** meets its exposure limit in `services/vaultwarden/test/test_hardening.py`. A limit is
  raised only with a stated reason.

## Accepted risks

| Risk | Why it is accepted | Holds as long as |
|---|---|---|
| A release installs with a warning when its build provenance cannot be checked | the check needs a GitHub credential a fresh Host lacks, and refusing would stop every install and update ([README](../README.md)) | the checksums still pass, a mismatch still aborts, and `VW_REQUIRE_ATTESTATION=1` still makes it fatal |
| Whoever takes over the Host can erase the backup history | restic cannot prevent it, and a bucket lock stops pruning (ADR 0002) | `--no-prune` keeps the locked bucket usable for whoever wants it |
| Leaked R2 credentials allow offline guessing against the Repository passwords | the key files live inside the repository (ADR 0002) | every Repository password is machine-generated at full entropy |
| Security fixes wait out the Soak period | a bad unattended update locks the family out (ADR 0004) | `update.sh --force` applies one at once |
| The sandbox is checked by reading the units, not by observing it | rootless podman ignores it without an error (ADR 0005) | no runtime test claims to prove it |
| The Vaultwarden admin page is reachable from the internet | its token cannot realistically be guessed | `install.sh` generates the token and only its hash is stored |
| CI runs the owner's own tools (`gt` and `lydite`) at moving versions | their owner is this repository's owner | that stays so, and every third-party action or download is pinned |
| Dependabot's minor and patch updates merge without being read | the update has waited and passed the checks | the waiting period and the passing checks stay, and a person merges every major update |
| Once added, a dependency is trusted in every job, its install scripts included, even where a job publishes or signs | adding a dependency means vetting it | it was vetted when it was added |

## Out of scope

- Physical theft of the Host.
- Other local accounts on the Host. A compromised Vaultwarden process is in scope.

## Judging a finding

1. Does the attacker it needs already hold a trusted position above, without going through a change
   under review? Then it is a correctness bug at most, not a vulnerability.
2. Does untrusted input reach something it can harm, without the handling stated above? Then it is a
   vulnerability.
3. Is its whole harm an accepted risk, under the stated condition? Then it is settled.
4. Is it not covered here? Say so, and judge it on its own.
