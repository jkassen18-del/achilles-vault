# Threat model: Achilles Vault platform foundation

- **Version/date:** initial design, 2026-12-21
- **Status:** preliminary; revisit after code, APIs, and crypto choices exist

## Scope and objectives

This model covers the proposed self-hosted server, Windows client, OIDC/MFA identity, and shared vault access. It does not claim a verified control exists. Protect credential confidentiality, item integrity, organization boundaries, membership changes, availability, and auditability.

**Data classes:** passwords, API credentials, recovery codes, usernames, identity metadata, organization and department membership, encrypted payloads, and audit events.

## Data flow

```mermaid
flowchart LR
  U[User] -->|unlock and use| C[Windows client]
  C -->|TLS: identity and ciphertext| S[Self-hosted API]
  S -->|ciphertext and metadata| DB[(PostgreSQL)]
  S -->|OIDC redirect / tokens| IDP[Identity provider]
  A[Organization admin] -->|policy and membership| S
  S -->|encrypted backups| B[Team-controlled backup]
```

Trust boundaries: user device to network; internet/LAN to API; API to database; organization to organization; client/server to identity provider; server to backup system; CI to release artifacts.

## Threats and planned controls

| ID | Threat | Risk before controls | Planned control and verification |
|---|---|---:|---|
| T1 | A user changes a vault or item identifier to read another user's or department's secrets. | Critical | Server-side tenant and role checks on every operation; IDOR tests for read/write/search/export and admin routes. |
| T2 | A compromised server or database operator reads stored secrets. | Critical | Client-side authenticated encryption; independent crypto review; tests confirm database records and backups contain ciphertext only. |
| T3 | A department member is removed but can still obtain new shared secrets. | High | Revoke membership and rotate/re-wrap affected vault keys; test membership removal and subsequent access. Document that copied old plaintext cannot be recalled. |
| T4 | Password reset or SSO account takeover also grants decryption access. | Critical | Separate identity from vault unlock keys; define recovery and device enrollment flows; test account reset and lost-factor cases. |
| T5 | Weak MFA, invitation, or session handling enables takeover. | High | WebAuthn/TOTP, expiring scoped invites, rate limits, secure cookies/tokens, session revocation, re-auth for sensitive actions; auth integration tests. |
| T6 | Logs, crash dumps, clipboard, or diagnostics expose a secret. | Critical | Secret redaction by design; no payload logging; short clipboard clearing where supported; tests scan representative logs and telemetry. |
| T7 | A malicious or compromised identity provider supplies misleading identity claims. | High | Validate issuer, audience, signature, nonce, state, and organization mapping; pin allowed issuer/client settings; OIDC negative tests. |
| T8 | Ransomware, operator error, or corruption destroys the only vault copy. | High | Encrypted, versioned backups; restore drills; documented key recovery; verify restored ciphertext and access. |
| T9 | A malicious update or installer replaces the client. | High | Least-privilege build workflows, pinned actions, release checksums and provenance; verify download hashes and build provenance. |
| T10 | A server administrator silently alters access or membership. | High | Append-only security audit events, actor attribution, exportable logs, alerts for role and membership changes. Protect logs from secret inclusion. |

## Abuse cases

- Enumerate item IDs across personal and department vaults.
- Invite an account outside the organization or reuse an expired invitation.
- Race membership removal against secret retrieval or key rotation.
- Abuse recovery to bypass vault unlock.
- Submit oversized KDF parameters or repeated MFA attempts to exhaust resources.
- Exploit stale sessions after account suspension or department removal.
- Restore a database backup without matching recovery keys, then lose access.

## Open decisions before storing real secrets

1. Cryptographic library, KDF parameters, cipher, key wrapping, nonce policy, format versioning, and migration strategy.
2. Recovery and escrow model, including what happens if an owner or every department member loses all devices.
3. Whether SSO-only accounts can unlock vaults and how passkeys/MFA interact with second-factor policy.
4. Device trust, session duration, offline cache, clipboard, export, and attachment handling.
5. Backup encryption, key custody, restore exercises, and admin audit protection.
6. Independent threat review and penetration testing scope.

**Residual risk:** Critical. This is a design artifact only. No implementation or security control has been verified. Do not use a review build for production credentials until the above decisions are implemented and independently reviewed.
