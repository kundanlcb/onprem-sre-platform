# Access and Secrets Model

## Human administration

- Operators authenticate as `sre` with signed SSH certificates.
- `sudo su` triggers interactive hardware/mobile PAM OTP.
- Root access is break-glass, individually attributable, and logged.
- No shared Unix accounts, static private keys, or persistent local admin tokens.

## Automation administration

- AWX uses a dedicated OpenBao-authenticated service identity.
- OpenBao issues short-lived SSH certificates and dynamic PostgreSQL credentials where needed.
- Sudoers grants `NOPASSWD` only to reviewed binaries/subcommands. Wildcards, shells, editors, `su`, and unrestricted service managers are forbidden.
- AWX credentials are injected at run time; they are never stored in Git, job templates, or long-lived files.

## Ambari control

Users have read-only Ambari access. Changes are supplied as versioned JSON through Ansible REST requests to `/api/v1/clusters/<cluster>`. Each change records the prior tag, desired tag, commit SHA, and API response.
