# Security Policy — `antigravity-migration`

## Supported Versions

Security fixes are applied directly to the default branch of `m4stanuj/antigravity-migration`.

| Version / Branch | Supported |
| --- | --- |
| Default branch (`main`) | Yes |
| Older snapshots | No |

## Scope & Operational Safety

- Migration scripts must never export or commit plaintext API keys, PATs, or OAuth secrets into tracked repositories.
- Verify `.gitignore` rules before pushing migrated configs.

## Reporting a Vulnerability

Please **do not** open a public GitHub Issue for sensitive security vulnerabilities, exposed credentials, or exploit paths.

Instead, report privately to:

- **Email:** `m4stanuj@gmail.com`
- **Subject:** `[SECURITY] m4stanuj/antigravity-migration - <short summary>`

Include steps to reproduce, affected files/commit, and potential impact. You will receive an acknowledgement as soon as possible.
