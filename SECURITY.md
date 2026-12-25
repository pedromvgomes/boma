# Security policy

## Supported versions

Security fixes go to the scripts on the `main` branch and to the newest Vaultwarden build published in
this repository's [releases](https://github.com/pedromvgomes/boma/releases).

## Reporting a vulnerability

Please do not open a public issue, discussion or pull request for a vulnerability.

Report it privately through GitHub: open the
[Security tab](https://github.com/pedromvgomes/boma/security/advisories/new) and choose
**Report a vulnerability**. Include:

- the commit of boma and the Vaultwarden build you tested
- the steps to reproduce it, or a proof of concept
- what an attacker gains, and what access they need to begin with

A vulnerability in Vaultwarden itself belongs to
[its own project](https://github.com/dani-garcia/vaultwarden/security).

## What counts

The [threat model](docs/THREAT_MODEL.md) says who and what this project trusts, and which risks it
accepts. Please check a report against it first.
