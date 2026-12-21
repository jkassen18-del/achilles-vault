# Product scope — first team review

## Product shape

Achilles Vault has two pieces:

1. A self-hosted server deployed by a team on-premises or in a cloud account they control.
2. A Windows desktop client distributed as a downloadable installer. The client connects to a configured server URL.

The server provides identity, membership, encrypted item synchronization, administration, and audit. The client provides vault unlock and secret entry use. An EXE alone cannot provide team or department sharing; it needs a reachable Achilles Vault server.

## Users and ownership

- **Personal vault:** belongs to an individual user and is visible only to that user.
- **Department vault:** belongs to a department or team and is shared with explicitly assigned members.
- **Organization administrator:** manages identity configuration, departments, policies, and membership. Admin access does not automatically grant the ability to decrypt vault contents.
- **Vault roles:** owner, manager, and member. Define each permission explicitly in API authorization rules.

Permission checks must be enforced by the server for every operation. Hiding a control in the client is not authorization.

## Credential types

- Password and login (site URL, username, password, notes, tags).
- API key / token (service, environment, name, secret, expiry, rotation owner).
- Secure note.
- Recovery code set.
- Later candidates: SSH key, certificate, database connection, passkey metadata, file attachment.

Secret values must be encrypted before persistence. Search should use non-secret metadata by default. Any searchable secret feature requires a separate privacy and cryptographic design.

## Identity and MFA

- Support local accounts for initial setup and recovery.
- Support OIDC SSO; prioritize Microsoft Entra ID, while keeping the provider integration standards-based.
- Support TOTP and WebAuthn/passkeys. Allow organization policy to require one or more factors.
- SSO authenticates a person; it must not silently derive or replace the vault encryption key.
- Define first-admin bootstrap, account recovery, device enrollment, lost-factor recovery, and SSO outage behavior before real secrets are stored.
- Record identity-provider subject identifiers, not credentials from the identity provider.

## Sharing and revocation

- Share a personal item only by an explicit user grant.
- Share department items through a department vault with an explicit membership list and role.
- A user leaving a department must lose future access. Key rotation/re-encryption is required to protect future item versions from a removed member.
- Explain in the product that revocation cannot erase plaintext or keys already copied by a previously authorized member.
- Invitations must be scoped to one organization and expire. Prevent cross-organization membership and object-ID substitution.

## First review build acceptance

- The server can be configured and started by a team administrator.
- A desktop client can connect to one configured server and sign users in.
- Users can create personal vaults and department vaults; administrators can assign department members and roles.
- Users can create, view, edit, search by metadata, and delete supported credential types.
- MFA and OIDC SSO can be configured without weakening the vault unlock boundary.
- API authorization tests cover personal-vault isolation, department membership, role limits, and cross-tenant object access.
- Server and client logs contain no secret values.
- GitHub Actions produces a Windows installer and checksum for a numbered, clearly marked review release.
- Backup and restore instructions are documented and exercised before the build is used with real credentials.

## Out of scope for the first review build

- Browser extensions, mobile clients, autofill, public cloud hosting operated by the project, and external customer accounts.
- Claims of certification, audited security, or suitability for production secrets before independent review.
