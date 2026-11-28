# External Integrations

**Analysis Date:** 2026-11-28 (verified against `publicERANET-server` branch `zssk_test`)

---

## Domain Context

This system is a **Slovak public-procurement management platform** (ERANET / ZSSK — "Systém riadenia obstarávaní"). The domain involves:
- Procurement tenders and qualification systems (supplier management)
- Electronic auctions with real-time bidding
- Document generation and archiving
- Integration with Slovak government e-government infrastructure

---

## Authentication & Identity

### 1. Custom Local Authentication

**Approach:** Username/password login backed by the application's own `SystemUser` table in MySQL.
- Passwords hashed with salted SHA-256 (`DigestUtils.sha256Hex(password + salt)`, `commons-codec 1.8`)
- Auth history tracked in `SystemUserAuthHistory` entity
- Implementation: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/AuthenticationService.java` (`@Path("auth")`: `login`, `logout`, `doRegistration`, `sendResetPasswordPrompt`, `resetPassword/{uuid}`, ...)
- Container realm / security domain: `PublicZsskRM` (FORM auth, `web.xml`)

### 2. SAML 2.0 SSO — Slovak Government (slovensko.sk / ÚPVS)

**Provider:** Slovak eGovernment portal — ÚPVS (Ústredný portál verejnej správy)
- IdP endpoints (production metadata): `https://prihlasenie.slovensko.sk/oamfed/idp/samlv20` and `.../oamfed/idp/soap`
- IdP metadata: `publicERANET-server/src/main/resources/META-INF/idp.metadata.xml` (loaded by `AuthenticationService` and `UpvsSsoService`)
- Dev/test IdP metadata: `META-INF/dev.idp.metadata.xml` (`auth.vyvoj.upvs.globaltel.sk`), with `dev.sp.metadata.xml` and `dev.jks`
- IdP metadata for VSE (partner institution, Microsoft Entra ID SAML at `login.microsoftonline.com`): `META-INF/idp.vse.metadata.xml`, with `sp.vse.metadata.xml` — present but not referenced by Java code in this checkout
- SP metadata: `publicERANET-server/src/main/resources/META-INF/sp.metadata.xml`
- Library: `opensaml 2.6.4` with a custom client (no OneLogin `java-saml` dependency)
- SAML logic: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/saml/` (`SAMLClient.java`, `SAMLInit.java`, `SAMLUtils.java`, `SAMLException.java`, `IdPConfig.java`, `SPConfig.java`, `AttributeSet.java`)
- Login entry: `webresources/auth/samlLogin` / `webresources/auth/samlRegistration` (`AuthenticationService`)
- SSO callbacks: `UpvsSsoService` (`@Path("/saml")`) in its own JAX-RS app `UpvsSsoApplication` (`@ApplicationPath("upvs")`) — `upvs/saml/post/ac`, `upvs/saml/redirect/slo`, `upvs/saml/redirect/sloresponse` (`publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/sso/`)
- SAML assertions: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/sso/SamlAssertionContainer.java`
- Signing keystore: `META-INF/prod.jks` (loaded by `SAMLClient`); other keystores in `META-INF/`: `alice2.jks`, `dev.jks`, `fix.jks`, `0ld_prod.jks`, plus `WEB-INF/alice.jks`

### 3. JWT Bearer Auth — External REST API (`api/v1`)

**Purpose:** Machine-to-machine access for an external system (internal requests / PNO)
- Endpoint: `webresources/api/v1/pno` — `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/api/rest/InternalRequestApiRestController.java` (DTOs in `api/dto/`, mappers in `api/mapping/`)
- Filter: `filter/JWTAuthFilter.java`, bound by `@JWTSecured` (`annotation/JWTSecured.java`); `filter/JWTAuthSessionInvalidateFilter.java` invalidates the session after the response
- Verification: `service/JWTVerificationService.java` — RSA public key (PEM) downloaded from the URL in the `PublicKeyDownloadUrlJwtAuth` setting
- Identity: the token subject must match a technical `SystemUser` login, which is logged in for the request
- Library: `jjwt 0.12.6` (`jjwt-api` / `jjwt-impl` / `jjwt-jackson`); `java-jwt 3.3.0` is declared in `pom.xml` but not imported

**No OIDC / OAuth2 login** exists in this checkout (no `OIDCService`, `OIDCConfiguration` or `nimbus-jose-jwt`). The client `bower.json` declares `angularjs-oauth2 ~1.2.3`, but it is not loaded in `index.html` or used by any script.

---

## Data Storage

### Primary Application Database — MySQL

- **Type:** MySQL (Docker image `mysql:8.0.39`)
- **Container name:** `eranet_mysql` (suffixed `_${BRANCH}` when set)
- **Database name:** `eranet_db` (Docker); local WildFly dev DB `zssk`
- **JTA data source JNDI:** `PublicZsskDS` (WildFly) / `PublicDS` (GlassFish legacy)
- **Port (Docker):** `${MYSQL_PORT:-3307}:3306`
- **Config:** `publicERANET-server/docker-compose.yml`
- **Charset:** `utf8mb4`, collation `utf8mb4_slovak_ci`
- **ORM:** EclipseLink 2.7.3 JPA (static weaving plugin pinned to 2.6.4); persistence unit `PublicTestPU`
- **Persistence descriptor:** `publicERANET-server/src/main/resources/META-INF/persistence.xml`
- **Schema migrations:** Liquibase — master changelog `publicERANET-server/src/main/sql/db.changelog-master.xml`; migration script runner `configS.bat`

### JCR Content Repository (Jackrabbit) Database — MySQL

- **Type:** MySQL 5.7 (dedicated instance for Apache Jackrabbit)
- **Container name:** `jackrabbit_mysql` (suffixed `_${BRANCH}` when set)
- **Database name:** `jackrabbit_db`
- **Port (Docker):** `${JACKRABBIT_PORT:-3308}:3306`
- **Config:** `publicERANET-server/docker-compose.yml`
- **Purpose:** Stores binary documents/files managed through the JCR API (`javax.jcr 2.0`, provided scope; `jackrabbit-jcr-commons 2.19.3`)
- **Usage:** `EcontractService` looks up the repository via JNDI `jcr/repository` and stores versioned e-contract documents; repository config `publicERANET-server/src/main/setup/jackrabbit/repository.xml`
- **Note:** `publicERANET-server/buildPath.json` flag `"documentStore": false` suggests the JCR store can be toggled off

---

## File Storage

### Aspose Document Generation

Commercial Aspose libraries are used to generate and process Office/PDF documents server-side:
- `aspose-words 16.3.0` — Word document generation
- `aspose-pdf 10.6.2` — PDF generation
- `aspose-email 5.9.0` — Email/MSG file processing
- `aspose-cells 8.5.2` — Excel file generation
- License: `publicERANET-server/src/main/resources/META-INF/Aspose.Total.Java.lic` (loaded at startup in `AuthenticationService.java`)
- JARs served from local Maven repo: `publicERANET-server/lib/`

- PDF builders: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/pdf/` (`*PdfGeneratingService`)

### Apache POI

- `poi 3.11` + `poi-ooxml 3.11` — additional Excel (OOXML) processing
- Source: `publicERANET-server/pom.xml`

### WOPI — Office Online document editing

**Purpose:** In-browser editing of e-contract documents through a WOPI host (Office Online Server)
- Service: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/WopiService.java` (`@Path("wopi")`: `getAccessToken/{contractId}/{fileName}/{readonly}`, `files/{fileGuid}`, `files/{fileGuid}/contents`, `accessStatistics`)
- Settings: `WopiHost`, `WopiDiscoveryUrl`; discovery file refreshed daily at 00:29 (`@Schedule`); `META-INF/wopi.xml` bundled
- Client: `publicERANET-client/app/scripts/controllers/econtracts/` (`editDocument.js`, `editEcontract.js`)

---

## Email (SMTP)

**Library:** Apache Commons Email `1.5` (`HtmlEmail`)
**Sender:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/MessageService.java` (also `HarmonogramInProcurementService`, `HarmonogramInQualificationSupplierService`)

SMTP config is injected from server-level JNDI bindings (`@Resource(lookup = ...)`, defined in WildFly naming config — not in the DB):
- `java:global/smtp.hostname` — SMTP server hostname
- `java:global/smtp.port` — SMTP port
- `java:global/smtp.login` — SMTP account login
- `java:global/smtp.password` — SMTP account password
- `java:global/smtp.ssl` — SSL toggle (`"true"`)
- `java:global/smtp.from` — sender address

Recipients who disabled notifications are filtered out before sending (`filterNotificationsDisabledRecipients`).

Used extensively throughout the codebase for:
- Procurement notifications (invitations, status updates)
- Qualification system approval emails
- Company registration / password reset prompts
- Internal request email confirmations
- URSO publishing emails (recipient from the `UrsoEmail` setting)
- `UndeliveredEmailNotificationSchedulerService.java` exists but is inactive (no `@Schedule`, endpoint commented out; test-only IMAP bounce check)

---

## Slovak Government / Regulatory Integrations

### UVO — Úrad pre verejné obstarávanie (Slovak Public Procurement Office)

**Purpose:** Publish procurement notices to the official Slovak procurement bulletin via an UVO connector
- Service: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/UvoService.java` (`@Path("sc/uvo")`: `validateLogin`, `buyerList`, `ordersList`, `sendDocument`)
- Document check: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/UvoScheduleService.java` (`sc/uvoCheck/check`; its `@Schedule` is commented out, so it runs only on demand)
- Config (`Setting` table): `UvoConnectorUrl`, `CheckUvoDocuments`, `UvoEmailsToNotify`, credentials in `Attribute3` / `Attribute4`
- HTTP client: Unirest (`com.mashape.unirest 1.4.7`)

### EVO — UVO electronic procurement system

**Purpose:** Create orders and pull state/offers/documents from UVO's EVO system via a connector
- Service: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/EvoService.java` (`@Path("sc/evo")`: `buyerList`, `createOrder`, `state/{procurementId}`, `offers/{procurementId}`, `setupSuppliers/{procurementId}`)
- Connector URL: JNDI `java:/PublicServer/EvoConnectorUrl`
- Progress pushed to the user over WebSocket `websockets/evo/{userId}` (`ws/EvoEndpoint.java`)
- HTTP client: Unirest

### EKS — Elektronické kontraktačné systém (Electronic Contracting System)

**Purpose:** Integration with the Slovak national electronic contracting platform
- Service: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/EksService.java` (`@Path("sc/eks")`: `downloadAttachments`, `sendDocument`)
- Connector URL: `EksConnectorUrl` setting
- Request/response DTOs: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/dao/helpDto/EksRequest.java`, `EksZipFileResponse.java`
- HTTP client: Unirest

### URSO — Úrad pre reguláciu sieťových odvetví (Regulatory Office for Network Industries)

**Purpose:** Publish/reporting to the Slovak network industries regulator
- Service: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/UrsoPublishingService.java` (`@Path("sc/ursoPublishing")`, `{id}/urso`)
- Mechanism: generates a PDF (Aspose PDF) and sends it by email to the address in the `UrsoEmail` setting; feature toggled by `UrsoPublishing`

---

## Real-Time / WebSocket

**Protocol:** JSR-356 Java WebSocket (endpoints are `@Singleton` EJBs in `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/ws/`)
- Configurator: `ws/CustomConfigurator.java` (passes the authenticated principal into the session)
- Client library: `angular-websocket ~2.0.0` (`publicERANET-client/bower.json`); URL built from the `Host` setting with `http(s)` → `ws(s)`

**`PingEndpoint`** — `<host>/websockets/ping/{groupId}` where `groupId` = procurement ID (client: `controllers/procurement/evaluationPhase/onlineOpening.js`)
- Live online-presence tracking of companies during procurement opening sessions
- Real-time chat messages in opening rounds (`ProcurementOpeningChatMessage`)
- Broadcast signals: `refreshPage`, `closeOpening`, `refreshMessage`, `refreshUsers`, `refreshMessagesAndCompanies`

**`EvoEndpoint`** — `<host>/websockets/evo/{userId}` (client: `directives/progressBarDialog.js`); per-user progress messages from `EvoService`

**`RealTimeEndpoint`** — `<host>/websockets/realtime`; broadcasts `{newTime}` every second (`@Schedule`); no client consumer found

---

## External SOAP Web Service — ProEBiz Auction Engine

**Purpose:** SOAP integration with ProEBiz — a third-party electronic auction platform
- Service: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/ProebizService.java` (extends `AuctionBaseService`)
- WSDL: `publicERANET-server/src/main/resources/META-INF/proebiz_schema.wsdl`, loaded from the classpath when the client is built
- Generated JAX-WS client: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/serialization/dto/proebiz/WebserviceService.java`
- Type classes: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/serialization/dto/proebiz/types/` (ArrayOfAuctionName, ArrayOfRounds, ArrayOfItems, etc.)
- Config (`Setting` table): `ProebizUrl`, credentials in `Attribute1` / `Attribute2`, admin hash `Attribute5`
- `serialization/dto/proebiz/LoggingHandler.java` registered as SOAP handler for message logging

## External REST Auction Engines — iTender and ERANET Auction

**Purpose:** Alternative e-auction back-ends; which engine is used is chosen by the `AuctionType` / `AuctionTypeForDutchAndJapan` settings (`AuctionSettingService`, `AuctionService`)
- iTender: `service/ItenderService.java` (REST via Unirest, API-key header)
- ERANET Auction: `service/EranetAuctionService.java` (REST via Unirest, e.g. `<url>/createAuction`)
- Shared base: `service/AuctionBaseService.java`
- Config: `ConfigurationService` reads JNDI `java:/PublicServer/<AppName>/Itender/{Url,ClientId,Hash,CreationDelay}` and `.../EranetAuction/...` into `configuration/AuctionConfiguration.java`

---

## Scheduled Jobs (EJB `@Schedule`, non-persistent)

| Bean | When | What |
|------|------|------|
| `ScheduleService.everyHour` | every 15 min | Procurement state checks; responsible-person notifications |
| `ScheduleService.everyDay*` | 23:23, 23:30, 23:37, 23:40 | Qualification/internal-request/procurement/agreement/e-contract deadline notifications, agreement sum recalculation, DNS expiry |
| `ScheduleService.everyDayStatistics` | 23:00 | Periodic planning-list report generation |
| `ScheduleService.everyDay5` | 00:00:01 | Open/close annual-plan periods |
| `EcontractScheduleService.everyDay` | 07:15 | E-contract approval deadline notifications |
| `WopiService.everyDay` | 00:29 | Refresh WOPI discovery file |
| `RealTimeEndpoint.ticktack` | every second | WebSocket time tick |

---

## CI / Deployment

### CI Pipeline

- No CI configuration detected in either nested repo (no `.travis.yml` in `publicERANET-client`, none in the server)
- Server `pom.xml` includes the OWASP `dependency-check-maven 6.1.0` plugin for manual dependency scans

### Database Migration

- Liquibase CLI (external tool, not Maven-managed)
- Run via `configS.bat` at project root
- Connects to `localhost:3306/zssk` with the WildFly 26.1.3-bundled MySQL connector (`mysql-connector-java-8.0.22.jar`), search path `publicERANET-server/src/main/sql/`

### Containerisation

- Docker Compose: `publicERANET-server/docker-compose.yml` — MySQL containers only; no application container defined
- Project name pattern: `publiceranet-server${BRANCH:+-}${BRANCH-}` — supports branch-based parallel environments

---

## Environment Configuration

**Required env vars** (see `publicERANET-server/.env.example`):
- `BRANCH` — branch name suffix for container naming (example: `stable`)
- `MYSQL_PORT` — host port for application MySQL container (compose default `3307`, example `3309`)
- `JACKRABBIT_PORT` — host port for JCR MySQL container (compose default `3308`, example `3310`)

**Additional config stored in DB (`Setting` entity, names in `dto/Setting.java`):**
- `Host` — public base URL (also used to build WebSocket URLs)
- UVO / EKS connector URLs and UVO credentials (`UvoConnectorUrl`, `EksConnectorUrl`, `Attribute3`/`Attribute4`)
- ProEBiz URL and credentials (`ProebizUrl`, `Attribute1`/`Attribute2`/`Attribute5`)
- `UrsoPublishing`, `UrsoEmail`; `WopiHost`, `WopiDiscoveryUrl`; `PublicKeyDownloadUrlJwtAuth`
- Many feature toggles (e.g. `AuctionType`, `NewAgreements`, `QualificationType`, `ProcurementManagementShow*`, `InstanceInTesting`)

**Config from server JNDI bindings (WildFly naming):**
- SMTP: `java:global/smtp.*`
- EVO connector: `java:/PublicServer/EvoConnectorUrl`
- Auction engines: `java:/PublicServer/<AppName>/Itender/*`, `.../EranetAuction/*`
- JCR repository: `jcr/repository`

**Secrets location:**
- SMTP password in the WildFly JNDI binding `java:global/smtp.password`; UVO / ProEBiz credentials in the MySQL `Setting` table (runtime)
- SAML keystores: `publicERANET-server/src/main/resources/META-INF/prod.jks` (production) plus `alice2.jks`, `dev.jks`, `fix.jks`, `0ld_prod.jks` — committed to repo
- Aspose license: `publicERANET-server/src/main/resources/META-INF/Aspose.Total.Java.lic` — committed to repo

---

## Google Fonts (CDN)

The client HTML loads a Google Fonts stylesheet at runtime:
- `https://fonts.googleapis.com/css?family=Roboto:400,700`
- Source: `publicERANET-client/app/index.html`

---

*Integration audit: 2026-11-28*
