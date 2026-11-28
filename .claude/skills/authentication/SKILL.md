---
name: authentication
description: How authentication works in ZSSK - local username/password, SAML 2.0 SSO via slovensko.sk (ÚPVS), and JWT bearer auth for the external api/v1 REST API. Use whenever touching login flows, session handling, protected endpoints, or SSO. Do not reinvent — work with the existing AuthenticationService, UpvsSsoService and JWTVerificationService.
---

# Authentication

ZSSK supports three authentication mechanisms, all implemented in the existing codebase.
Do not build a new auth system — extend or fix the existing one.

## Mechanisms

### 1. Local login (username + password)

- User record in `SystemUser` table; passwords hashed with SHA-256 via Apache Commons Codec `DigestUtils`.
- Login history tracked in `SystemUserAuthHistory`.
- Implementation: `AuthenticationService.java`.
- Do not store passwords in plaintext; never log passwords.

### 2. SAML 2.0 SSO — Slovak government (slovensko.sk / ÚPVS)

- Identity provider: `https://prihlasenie.slovensko.sk/oam/fed` (ÚPVS — Ústredný portál verejnej správy).
- Library: `opensaml 2.6.4` with a custom client (no OneLogin `java-saml`).
- SP and IdP metadata: `publicERANET-server/src/main/resources/META-INF/` (`sp.metadata.xml`, `idp.metadata.xml`, VSE variants).
- SAML signing keystores: `alice2.jks` (test), `dev.jks` (dev), `prod.jks` (production) and others in `META-INF/` — all committed to the repo.
- Code: `publicERANET-server/.../saml/` (`SAMLClient`, `SAMLInit`, `SAMLUtils`) and `.../sso/` (`UpvsSsoApplication` at `/upvs`, `UpvsSsoService`).
- Changes here require careful testing — the ÚPVS integration is government-regulated.

### 3. JWT bearer auth — external REST API (`api/v1`)

- Used by external systems calling the `api/v1` endpoints (e.g. `InternalRequestApiRestController`), not by the browser login.
- Methods opt in with `@JWTSecured`; `filter/JWTAuthFilter.java` (registered in `ApplicationConfig`) validates the token via `JWTVerificationService.java`.
- Library: `jjwt 0.12.6` (`java-jwt 3.3.0` is declared in the pom but not imported).
- There is **no OIDC / OAuth2 login** in this instance (no `OIDCService`, `OIDCConfiguration` or `nimbus-jose-jwt`); the Bower `angularjs-oauth2` dependency is unused.

## Rules

- Token validation and secret-bearing exchanges happen **server-side only** — never expose JWT signing keys or private keys to the browser.
- SMTP credentials come from WildFly JNDI (`java:global/smtp.*`); other integration settings live in the `Setting` DB table — never commit them to the repo.
- SAML keystores (`alice2.jks`, `prod.jks`) are already committed; treat them with care and never log their passphrases.
- Protected REST endpoints must carry `@RolesAllowed(SystemUserGroup.ROLE_NAME_USER)` (class-level default); use `@PermitAll` only for genuinely public endpoints.
- The `AccessLocalException` (EJB security rejection) is mapped to HTTP 403 by `AccessLocalExceptionHandler` — this is the existing security backstop; don't bypass it.

## What to check before changing auth

- Identify which mechanism is involved (local / SAML / JWT API) and read the relevant service class before writing code.
- SAML changes require re-testing the ÚPVS redirect flow; JWT API changes require re-testing an external `api/v1` call with a valid and an invalid token.
- Never change the password-hashing algorithm without a migration plan for existing hashes.
