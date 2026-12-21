# Achilles Vault

Achilles Vault is a self-hosted team vault for passwords, logins, API keys, recovery codes, and secure notes. Teams run the vault server on-premises or in their own cloud environment; members use a Windows desktop client that connects to that server.

> **Development status:** Interactive Stage 2 review UI. No credential storage or cryptographic implementation exists yet. Do not use this repository to store real secrets.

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

The review UI is implemented using React, TypeScript, Vite, GSAP, Lucide and React Bits AnimatedContent. It uses fictional, in-memory data; changes reset on reload. Server connection, identity, role enforcement, encryption, recovery and Tauri packaging are future stages.

Run locally with Node.js 22 or newer:

```sh
npm ci
npm run dev
```

Build the review UI with `npm run build`; serve the built output using `npm run preview`. The existing Node-detection build workflow can build the scaffold on PRs.

The UI uses one system font family (Segoe UI on Windows), a graphite navigation pane, neutral surfaces and one muted teal accent. Motion uses the React Bits [AnimatedContent](https://github.com/DavidHDev/react-bits/tree/main/src/ts-default/Animations/AnimatedContent) component and GSAP. Its license is retained in [src/components/REACT-BITS-LICENSE.md](src/components/REACT-BITS-LICENSE.md).

Do not enter real credentials in the review UI. The demo reveals and copies a fixed fictional value only.
