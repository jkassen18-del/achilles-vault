# ADR 0001: Self-hosted server with Windows client

- **Status:** Proposed for first implementation
- **Date:** 2026-12-21

## Context

Achilles Vault must support individual use and controlled sharing between people and departments. Team data must be reachable from multiple machines, while the team retains control of deployment and storage. Windows installers are needed for early team review.

A desktop-only application cannot provide centralized membership, sharing, synchronization, and administration. A web-only server would not satisfy the request for downloadable EXE builds. Therefore use a client/server product.

## Decision

- **Client:** React + TypeScript, packaged for Windows with Tauri.
- **Server:** ASP.NET Core API and background services.
- **Database:** PostgreSQL for team deployments; SQLite may be used only for local development and disposable tests.
- **Deployment:** Docker Compose first, suitable for on-premises or a customer-controlled cloud VM.
- **Identity:** OIDC SSO (Microsoft Entra ID first) plus local bootstrap/recovery accounts; MFA through WebAuthn/passkeys and TOTP.
- **Release:** GitHub Actions builds and tests PRs, then attaches a numbered Windows installer and SHA-256 checksum to review releases.

These are proposed choices, not evidence of a working or secure implementation. Lock exact versions and dependencies when the scaffold is introduced.

## Cryptographic boundary

Use established, maintained cryptographic libraries; do not invent algorithms. Secret payloads are encrypted client-side before persistence using authenticated encryption. Use envelope encryption: random data-encryption keys protect item or vault content, and access keys are separately protected for authorized members. The server stores ciphertext and authorization metadata.

The exact KDF, cipher, key hierarchy, wrapping format, recovery model, and versioning must be documented in a dedicated cryptography ADR and independently reviewed before real secrets are entered. SSO credentials and MFA factors are not vault decryption keys.

Department membership changes require explicit key rotation/re-encryption behavior. Removing access blocks future server retrieval; it cannot revoke a member's previously copied plaintext or keys.

## Consequences

- Server authorization and tenant isolation are security-critical and require API-level tests.
- A desktop client must protect unlocked keys in memory, lock on inactivity, and avoid writing plaintext to logs, crash reports, clipboard history, or temporary files.
- Server backups preserve encrypted vault data but do not automatically provide recovery if every decryption key is lost. Recovery must be designed and tested.
- The Windows installer is a client only; a server deployment and configuration are required for shared/team use.
- Server configuration and SSO secrets must be managed outside the repository.
