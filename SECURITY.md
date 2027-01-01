# Security policy

This repository holds the SpliceFS setup script, which runs as root on other people's
systems, and the public keys that packages are checked against.

## Use at your own risk

- Version 0 of any software from BlueRival or its subsidiaries is strictly for non-production use.
  You use it at your own risk.
- You also use our production software, version 1 and newer, at your own risk. None of our software
  has a warranty.

## Reporting a vulnerability

Do not open a public issue for a security problem.

Report it privately through GitHub: open the repository's **Security** tab and choose
**Report a vulnerability**. Include what you ran, on which system, and what happened.

We read every report. There is no service level (SLA) for version 0: we do not promise when a
report is answered or when a problem is fixed. If we publish an advisory, it credits the
reporter, unless they ask not to be named.

## Scope

In scope: anything that lets the setup script make a system accept a
package that is not signed by the SpliceFS key, run code other than the published script, or
leave a system less protected than it was (weakened signature checks, wrong file
permissions).

Problems in the programs themselves are reported in the
[server](https://github.com/SpliceFS/server) and
[client](https://github.com/SpliceFS/client) repositories.

## Checking what you run

The published script's SHA-256 and the fingerprint of the signing key are in
[README.md](README.md#signing-key).
