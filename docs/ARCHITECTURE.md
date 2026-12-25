# Architecture

Read this before moving a module boundary, adding a dependency between modules or adding a service.
Terms in bold are defined in [CONTEXT.md](../CONTEXT.md), and the reasons are in [adr/](adr/).

## Overview

boma runs self-hosted services on one bare-metal **Host**, with shell scripts and systemd units in place
of containers and configuration management. Each **Service** is a directory holding its scripts, units and
tests. Vaultwarden is the only one, and the pattern for the next.

Upstream publishes no Vaultwarden binary, so a workflow here builds one and publishes it as a release of
this repository. The Host installs from those releases.

```mermaid
flowchart LR
  upstream[Vaultwarden source and web vault] --> build[build-vaultwarden.yml]
  build --> releases[vaultwarden/* releases]
  releases -->|install.sh, update.sh| host[vaultwarden.service]
  host -->|backup.sh| r2[(restic repository in R2)]
  r2 -->|restore.sh, verify-backup.sh| host
```

## Code map

| Where | Purpose | Depends on |
|---|---|---|
| `lib/` | shared shell library: logging, files and secrets, versions, notification, platform checks. `boma.sh` is its entry point | nothing in this repository |
| `services/vaultwarden/lib.sh` | the service's paths, configuration precedence, release download, restic setup and rollback | `lib/boma.sh` |
| `services/vaultwarden/*.sh` | one operation each: `install.sh`, `update.sh`, `backup.sh`, `restore.sh`, `verify-backup.sh` | the service's `lib.sh`; `update.sh` also runs `backup.sh` |
| `services/vaultwarden/systemd/` | the vault's unit, and a service and timer each for backup, update and **Drill**; templates `install.sh` fills in | the installed scripts |
| `services/vaultwarden/test/`, `lib/test/` | end-to-end tests in a systemd container, and unit tests of the library | the scripts under test |
| `.github/workflows/build-vaultwarden.yml` | builds, attests and publishes the binary and web vault | upstream releases |
| `agentic/` | instructions, rules and references for agents working here | |

How each part works inside, and where it lands on the **Host**, is in
[agentic/references/](../agentic/references/layout.md).

## Invariants

- **Invariant:** a service is self-contained. Adding one adds a directory under `services/` and changes
  nothing else. (`CONTEXT.md`)
- **Invariant:** `lib/` is the only code services share, and a service script reaches it through its own
  `lib.sh`, never directly. (`agentic/references/layout.md`)
- **Invariant:** sourcing `lib/` changes no shell option. A script asks for strict mode itself.
  (`agentic/references/shell-library.md`)
- **Invariant:** operator configuration is parsed by `load_config`, never sourced.
  (`agentic/rules/a-config-file-read-as-root-is-parsed-never-sourced.md`, `lib/test/config.bats`)
- **Invariant:** a setting comes from the environment, then the configuration file, then the default, for
  every tunable. (`test_environment_overrides_outrank_the_config_file`)
- **Invariant:** scripts reach the operator only through `notify` and `heartbeat` in `lib/notify.sh`, and
  neither can fail its caller. (`CONTEXT.md`, `agentic/references/shell-library.md`)
- **Invariant:** a rollback restores the binary, the database and the web vault together. `install.sh` and
  `update.sh` share one implementation in the service's `lib.sh`. (ADR 0004,
  `test_failed_update_rolls_back_binary_and_database`, `test_rollback_also_restores_the_web_vault`)
- **Invariant:** the credentials that open the backups are never inside them.
  (`test_backup_does_not_include_the_restic_credentials`)
- **Invariant:** every service script refuses a platform other than the one in
  [PLATFORM.md](../PLATFORM.md). Only the test harness bypasses this.
- **Invariant:** the vault listens in plain HTTP on loopback by default, and nothing here issues a
  certificate or manages DNS. (ADR 0003, `test_service_binds_loopback_only`)
- **Invariant:** the published binary is statically linked, so a Host upgrade cannot break it. (ADR 0001,
  checked in `build-vaultwarden.yml`)
- **Invariant:** no container runtime is needed on the **Host**. Containers are for tests only.
  (`PLATFORM.md`)

## Boundaries

boma meets the outside at GitHub releases (install and update), Cloudflare R2 (through restic), an SMTP
server (Vaultwarden, and one test message from `install.sh`), the **Notify seam**'s backend, and
**wardnet**, whose side is written down in [INGRESS.md](INGRESS.md). Who is trusted at each is in the
[threat model](THREAT_MODEL.md).

## Cross-cutting concerns

- **Failure**: a script stops at the first error through `die`. The unattended scripts set a trap before
  anything that can fail, so a failed run is reported.
- **Silence**: the Host cannot report its own death, so a success sends a **Heartbeat** and wardnet alerts
  on a missing one.
- **Checks that cannot run** are reported as such, never as passed.
- **Logging** goes to standard error through `lib/log.sh`, leaving standard output for data.
- **Testing**: `bats` for `lib/`, `pytest` in a systemd container for services, and hardening by reading
  the units (ADR 0005).
- **Generated files**: some workflows come from `.gt-repo.yaml`; change that and render.
  ([ci.md](../agentic/references/ci.md))

## What this is not

- Not a fork of Vaultwarden: it builds upstream as released, and its tests use a stand-in for the binary.
- Not an ingress: TLS, DNS and the tunnel are wardnet's. (ADR 0003)
- Not a general installer: it targets one platform and refuses others.
