# Achilles Vault

Achilles Vault is a self-hosted team vault for passwords, logins, API keys, recovery codes, and secure notes. Teams run the vault server on-premises or in their own cloud environment; members use a Windows desktop client that connects to that server.

> **Development status:** Product foundation only. No credential storage or cryptographic implementation exists yet. Do not use this repository to store real secrets.

## Product goals

- Personal vaults for items owned by one user.
- Shared vaults owned by a department or team, with membership and role-based access.
- Password, login, API key, secure note, and recovery-code item types.
- MFA with passkeys/WebAuthn and TOTP, enforceable by server policy.
- OIDC single sign-on, with Microsoft Entra ID as the first integration target.
- Client-side encryption and server-side authorization, audit, backup, and administration.
- Downloadable Windows installer releases for team review; a separately deployed server remains the source of team access and shared data.

## Intended architecture

See [Product scope](docs/product-scope.md), [Architecture decision](docs/architecture/0001-platform.md), and [Threat model](docs/security/threat-model-v1.md).

The initial direction is a React + TypeScript interface packaged as a Windows desktop app with Tauri, backed by an ASP.NET Core service and PostgreSQL. Docker Compose is the expected first server deployment shape. These decisions are documented as proposed and must be verified against implementation and security review.

## Delivery stages

1. Product and security design, including recovery and shared-vault key handling.
2. Local development shell and safe sample data.
3. Authentication, MFA, and OIDC SSO.
4. Encrypted personal vault and item operations.
5. Department vault membership, sharing, and audit.
6. Backup/restore, hardening, team review builds, and security testing.

## Development

The application stack and runnable commands have not been established yet. Do not assume a build, test, or release command until the application scaffold and its CI workflows are added.
