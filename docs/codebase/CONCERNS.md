# Codebase Concerns

**Analysis Date:** 2026-11-28 (re-verified against the ZSSK checkouts, nested repos on branch `zssk_test`)

> Secret values are deliberately not reproduced here — concerns name the file and line only.

---

## EOL / Deprecated Frameworks & Build Tooling

### AngularJS 1.x (End of Life)

- **Severity:** HIGH
- **Issue:** The entire frontend is built on AngularJS 1.5.11 (confirmed via `publicERANET-client/app/bower_components/angular/angular.js` header). AngularJS reached end-of-life in December 2021. No security patches, no browser-compatibility fixes, and no community support will be issued.
- **Files:** `publicERANET-client/bower.json` (`"angular": "~1.5.5"`), all of `publicERANET-client/app/scripts/`
- **Impact:** Any future browser security changes or JavaScript engine updates may silently break the application. CVEs discovered in AngularJS will not be patched upstream.
- **Fix approach:** Full migration to Angular 2+ (or React/Vue). This is a multi-sprint effort requiring a rewrite of the ~741-file JS codebase under `publicERANET-client/app/scripts/`.

### Bower (Deprecated)

- **Severity:** HIGH
- **Issue:** Bower was officially deprecated in 2017. It is no longer maintained, its registry may go offline, and new packages are not published to it. The project uses `publicERANET-client/bower.json` exclusively for frontend dependency management (several entries are pinned git URLs, e.g. `ng-ckeditor`).
- **Files:** `publicERANET-client/bower.json`, `publicERANET-client/Gruntfile.js` (task: `bowerInstall`)
- **Impact:** Dependency resolution at install time may fail or produce inconsistent results. Security auditing (e.g., `npm audit` equivalent) is not available for Bower packages. `app/bower_components/` is gitignored, so a fresh checkout depends on `bower install` still working.
- **Fix approach:** Migrate to npm/yarn; consolidate vendored assets.

### Grunt 0.4.x (Legacy)

- **Severity:** MEDIUM
- **Issue:** Grunt `~0.4.1` (specified in `publicERANET-client/package.json`) was released in 2013. The plugin ecosystem (grunt-contrib-* series) has not been actively maintained for years.
- **Files:** `publicERANET-client/package.json`, `publicERANET-client/Gruntfile.js`
- **Specific old plugins:** `grunt-ngmin ~0.0.2`, `grunt-rev ~0.1.0`, `grunt-bower-install ^1.5.0`, `grunt-autoprefixer ~0.4.0` — all abandoned.
- **Impact:** The build pipeline cannot be updated incrementally. The Gruntfile was scaffolded on 2015-03-26 (`// Generated on 2015-03-26 using generator-angular 0.8.0`) and has not been modernised.
- **Fix approach:** Migrate build pipeline to Webpack or Vite when migrating off AngularJS.

### Karma / ng-scenario (Obsolete Test Runner)

- **Severity:** MEDIUM
- **Issue:** `karma ~0.12.31` and `karma-ng-scenario ~0.1.0` are used for client-side tests. `ng-scenario` was the original AngularJS e2e runner, replaced by Protractor (itself deprecated) and later Cypress. Only two spec files exist: `publicERANET-client/test/spec/controllers/main.js` (yeoman stub) and `publicERANET-client/test/spec/controllers/procurement/evaluationPhase/criteriaSupplierInput/pricesSupplierInputSpec.js`.
- **Files:** `publicERANET-client/karma.conf.js`, `publicERANET-client/karma-e2e.conf.js`, `publicERANET-client/package.json`
- **Impact:** Effectively no automated test coverage for the frontend.

---

## Security Concerns

### Hardcoded Keystore Passwords in Source Code

- **Severity:** HIGH (CRITICAL)
- **Issue:** The SAML signing credential initialisation (`intializeCredentials()`) hardcodes both the keystore password and the private key alias password as string literals in Java source (both literals are identical).
- **Files:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/saml/SAMLClient.java` lines 946–947 (keystore loaded from `META-INF/prod.jks` at line 953)
- **Impact:** Any developer with repository access has the keystore and private key passwords. Rotating credentials requires a code change and redeployment.
- **Fix approach:** Move both passwords to JNDI resources or environment variables. Remove all `.jks` files from the repository and serve them from a secrets vault or application server configuration.

### Keystore Files Committed to Repository

- **Severity:** HIGH (CRITICAL)
- **Issue:** Seven Java KeyStore files (including backups of an old production keystore) are tracked in the server repo. They contain private keys used for SAML signing.
- **Files:** `publicERANET-server/src/main/resources/META-INF/` — `prod.jks`, `dev.jks`, `fix.jks`, `alice2.jks`, `0ld_prod.jks`, `old_prod.jks.bckp`; plus `publicERANET-server/src/main/webapp/WEB-INF/alice.jks`
- **Impact:** Private keys for SAML identity federation (eID/UPVS) are stored in version control. Anyone who clones the repo can impersonate the service provider in SAML assertions.
- **Fix approach:** Rotate SAML signing certificates, remove keystores from git history (`git filter-repo` or BFG), and inject keystore paths/passwords via server configuration at deploy time. Delete the stale `0ld_prod`/`old_prod` backups.

### Database Password in `configS.bat`

- **Severity:** HIGH
- **Issue:** `configS.bat` (workspace root, tracked in the umbrella repo) runs Liquibase `update` with the MySQL `root` password in plaintext in the `--password` flag.
- **File:** `C:\Innovis\zssk\configS.bat`
- **Impact:** The database root password is stored in a committed script. The JDBC URL also uses `ssl=false`, disabling TLS for the MySQL connection.
- **Fix approach:** Use a Liquibase `.properties` file (excluded from version control) or environment variable substitution. Enable SSL/TLS on the MySQL connection.

### Hardcoded Database Credentials in GlassFish Resources

- **Severity:** HIGH
- **Issue:** `glassfish-resources.xml` contains the database username and password in plaintext (also embedded again in the JDBC URL).
- **File:** `publicERANET-server/src/main/setup/glassfish-resources.xml` lines 7–9
- **Impact:** Trivial default credentials. Any developer or process reading this file gains database access.
- **Fix approach:** Use GlassFish JNDI credential aliases or environment variable substitution; remove credentials from committed XML.

### Docker Compose Exposes Plaintext Passwords

- **Severity:** MEDIUM
- **Issue:** `docker-compose.yml` sets `MYSQL_PASSWORD` and `MYSQL_ROOT_PASSWORD` to a trivial literal for both the app DB and the Jackrabbit DB containers.
- **File:** `publicERANET-server/docker-compose.yml` lines 16–17, 32–33
- **Impact:** Development environments with these defaults may be reused or cloned to staging/production. `.env` is gitignored, but `.env.example` only defines `BRANCH`, `MYSQL_PORT`, `JACKRABBIT_PORT` — passwords are not parameterised.
- **Fix approach:** Reference `${MYSQL_PASSWORD}` / `${MYSQL_ROOT_PASSWORD}` in docker-compose; document them in `.env.example`.

### Transport Guarantee Set to NONE (No HTTPS Enforcement)

- **Severity:** HIGH
- **Issue:** `web.xml` explicitly sets `<transport-guarantee>NONE</transport-guarantee>` for the security constraint protecting `/webresources/sc/*`. The container will not redirect HTTP to HTTPS, and sensitive data (including session cookies) can be transmitted in cleartext if the front-end proxy is misconfigured.
- **File:** `publicERANET-server/src/main/webapp/WEB-INF/web.xml` line 25
- **Fix approach:** Change to `<transport-guarantee>CONFIDENTIAL</transport-guarantee>` and ensure TLS termination is handled at the application server or reverse proxy layer.

### Session Cookie Not Marked Secure or HttpOnly

- **Severity:** MEDIUM
- **Issue:** `web.xml` renames the session cookie to `SESSIONID` but does not set `<secure>true</secure>` or `<http-only>true</http-only>` on the cookie configuration.
- **File:** `publicERANET-server/src/main/webapp/WEB-INF/web.xml` lines 6–8
- **Fix approach:** Add `<secure>true</secure>` and `<http-only>true</http-only>` inside `<cookie-config>`.

### JWT API Logs Technical Users In With a Derived Password

- **Severity:** MEDIUM
- **Issue:** For the `webresources/api/v1/...` API, `JWTAuthFilter` verifies the bearer token, then performs a container login via `request.login(login, login + salt)`. This implies technical users' realm passwords are derived from their login and salt rather than being independent secrets. It also logs every technical-user login at `WARNING` level.
- **Files:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/filter/JWTAuthFilter.java`, `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/JWTVerificationService.java` (public key fetched from the URL in a server setting)
- **Impact:** Anyone who learns a technical user's login and salt could authenticate as that user through the normal FORM login, bypassing JWT.
- **Fix approach:** Confirm technical accounts cannot use the FORM login path, or establish the security identity for JWT requests without a password-based `request.login`.

### SAML Library (OpenSAML 2.6.4) End of Life

- **Severity:** HIGH
- **Issue:** `opensaml` 2.6.4 (released ~2014) is used for SAML processing. OpenSAML 2.x reached end-of-life in 2016; the current stable is 4.x+. Known vulnerability classes in old SAML stacks include XML signature wrapping and XXE.
- **Files:** `publicERANET-server/pom.xml` lines 46–48
- **Fix approach:** Upgrade to a supported OpenSAML (Java 11+ required); the API is not backward-compatible — `SAMLClient.java` must be rewritten.

---

## Outdated / Vulnerable Java Dependencies

### jackson-databind / jackson-jaxrs-json-provider 2.12.0

- **Severity:** MEDIUM
- **Issue:** `jackson-databind` 2.12.0 predates fixes for known CVEs such as CVE-2020-36518 and CVE-2022-42003/42004 (deep-nesting / unwrapping DoS), fixed in later 2.12.x/2.13.x patch releases.
- **File:** `publicERANET-server/pom.xml` lines 127–129 (databind), 71–73 (jaxrs provider)
- **Fix approach:** Upgrade to the latest Java 8–compatible 2.x release (2.17.x) for both artifacts together.

### commons-io 2.4

- **Severity:** MEDIUM
- **Issue:** Version from 2012 (CVE-2021-29425 path traversal in `FileNameUtils.normalize`, fixed in 2.7). Current is 2.16+.
- **File:** `publicERANET-server/pom.xml` lines 86–88

### Apache HttpClient 4.5

- **Severity:** MEDIUM
- **Issue:** CVE-2020-13956 (improper handling of malformed authority component) affects versions before 4.5.13. Upgrade to 4.5.14.
- **File:** `publicERANET-server/pom.xml` lines 121–123

### Guava 30.1-jre

- **Severity:** MEDIUM
- **Issue:** CVE-2020-8908 and CVE-2023-2976 (insecure temp directory/file creation) are fixed only in 32.0+.
- **File:** `publicERANET-server/pom.xml` lines 132–134

### Spring Beans 2.5.6.SEC03

- **Severity:** HIGH
- **Issue:** Spring 2.5.6 (2010) is many years out of support and receives no patches. Only `Utils.java` imports `org.springframework`, so the dependency footprint is small.
- **File:** `publicERANET-server/pom.xml` lines 91–93
- **Fix approach:** Replace the single usage in `Utils.java` with a JDK/commons equivalent and drop the dependency.

### RESTEasy 2.2.1.GA

- **Severity:** MEDIUM
- **Issue:** RESTEasy 2.2.1 (and `resteasy-multipart-provider` 2.2.0.GA) are from 2011. No security patches are available for 2.x.
- **File:** `publicERANET-server/pom.xml` lines 61–68

### Unused / Duplicate JWT Library (Auth0 java-jwt 3.3.0)

- **Severity:** LOW
- **Issue:** `com.auth0:java-jwt` 3.3.0 is declared but not imported anywhere; JWT handling uses `io.jsonwebtoken` (jjwt 0.12.6). The stale artifact still ships in the WAR.
- **File:** `publicERANET-server/pom.xml` lines 230–232
- **Fix approach:** Remove the dependency.

### EclipseLink Version Mismatch for Static Weaving

- **Severity:** LOW
- **Issue:** The runtime dependency is EclipseLink 2.7.3, but `eclipselink-staticweave-maven-plugin` weaves with EclipseLink 2.6.4.
- **File:** `publicERANET-server/pom.xml` lines 51–53 vs 368–370
- **Impact:** Classes woven by an older EclipseLink than the one at runtime can cause subtle lazy-loading/change-tracking issues.
- **Fix approach:** Align the plugin's EclipseLink dependency with the runtime version.

### MySQL 5.7 in Docker (Jackrabbit DB)

- **Severity:** LOW
- **Issue:** The app DB container uses `mysql:8.0.39`, but the Jackrabbit DB container still uses `mysql:5.7` (EOL October 2023).
- **File:** `publicERANET-server/docker-compose.yml` lines 7 (8.0.39), 23 (5.7)
- **Fix approach:** Move the Jackrabbit container to MySQL 8.0 as well.

### Java 8 (Source/Target)

- **Severity:** MEDIUM
- **Issue:** `pom.xml` targets Java 1.8 (`<java.version>1.8</java.version>`, compiler `<source>/<target>1.8`). Java 8 reached Oracle end-of-life for public updates in 2019; many current libraries (Spring 6, OpenSAML 4+) require Java 11/17+.
- **File:** `publicERANET-server/pom.xml` lines 15, 300–301

---

## Technical Debt

### God-Class Service Files

- **Severity:** HIGH
- **Issue:** Several service classes are extremely large, combining REST endpoint definition, business logic, validation, and data access in a single file.
- **Files and sizes:**
  - `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/ProcurementService.java` — 7,229 lines
  - `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/UvoService.java` — 6,407 lines
  - `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/CompanyInProcurementService.java` — 5,282 lines
  - `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/pdf/ProcurementAllPdfGeneratingService.java` — 4,819 lines
  - `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/pdf/InternalRequestBasePdfGeneratingService.java` — 4,607 lines
  - `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/ParticipantConditionInProcurementService.java` — 4,178 lines
- **Impact:** High cyclomatic complexity, zero automated tests, fragile to any change.
- **Fix approach:** Extract business logic into dedicated domain service classes; separate REST layer from business logic layer; introduce unit tests incrementally.

### Large AngularJS Controller Files

- **Severity:** MEDIUM
- **Issue:** Several frontend controller files are 1,100–2,200 lines, violating single-responsibility.
- **Files:**
  - `publicERANET-client/app/scripts/controllers/procurement/preparationPhase/procurementDefinition/procurementOverviewDialog.js` — 2,194 lines
  - `publicERANET-client/app/scripts/controllers/communication/communication.js` — 1,691 lines
  - `publicERANET-client/app/scripts/controllers/planning/editInternalRequest/editInternalRequestBase.js` — 1,634 lines
  - `publicERANET-client/app/scripts/controllers/planning/annualPlan/editAnnualPlanBase.js` — 1,276 lines
  - `publicERANET-client/app/scripts/controllers/procurement/preparationPhase/procurementDefinition/basicSettings.js` — 1,242 lines
  - `publicERANET-client/app/scripts/app.js` — 1,873 lines (SmartAdmin/jQuery shell; routing lives in `ng.app.js`, 1,067 lines)

### Statistics Service Uses String-Concatenated SQL

- **Severity:** MEDIUM
- **Issue:** `StatisticsService.java` (2,600 lines) builds SQL by `StringBuilder` concatenation (from ~line 952) and substitutes ID lists into `IN (#)` templates via `String.replace("#", ...)` (lines ~2066–2171). The IDs come from previous typed query results (reducing injection risk), but the approach bypasses `PreparedStatement` parameterisation.
- **Files:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/StatisticsService.java`
- **Secondary:** 53 inline `.sqlQuery(...)` templates in `StatisticsService` plus 55 `setSqlQuery()` calls across the 71 field classes in `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/serialization/dto/statistics/`, all using the `IN (#)` substitution.
- **Fix approach:** Validate that all `#` substitution values are provably integer-typed before execution; alternatively convert to `PreparedStatement` with `setInt()`.

### Aspose Libraries as In-Project JARs

- **Severity:** MEDIUM
- **Issue:** Four Aspose commercial JARs (`aspose-words-16.3.0`, `aspose-pdf-10.6.2`, `aspose-email-5.9.0`, `aspose-cells-8.5.2`) are stored in `publicERANET-server/lib/` and installed via a local file-system Maven repository (`<url>file://${project.basedir}/lib</url>`). These are ~decade-old versions.
- **Files:** `publicERANET-server/lib/com/aspose/`, `publicERANET-server/pom.xml` lines 19–22, 206–227
- **Impact:** No automated security patching. The license file is committed twice: `publicERANET-server/src/main/resources/META-INF/Aspose.Total.Java.lic` and `publicERANET-server/src/main/webapp/WEB-INF/Aspose.Total.Java.lic`. Old Aspose versions have known bugs with newer PDF/DOCX formats.
- **Fix approach:** Use Aspose's official Maven repository or upgrade to current versions; keep the license out of the repo.

### `System.out.println` in SOAP Handler

- **Severity:** LOW
- **Issue:** `LoggingHandler.java` prints all inbound and outbound SOAP headers and bodies to `System.out`. This is a debug artifact left in production code; SOAP messages may contain sensitive data.
- **File:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/serialization/dto/proebiz/LoggingHandler.java` lines 27–46
- **Fix approach:** Replace with `logger.fine()`; gate behind a flag or remove entirely.

### `e.printStackTrace()` in Production Code

- **Severity:** LOW
- **Issue:** 16 occurrences of `e.printStackTrace()` across 8 files, most critically in `SAMLClient.intializeCredentials()` — a keystore load failure leaves `signingCredential` null and causes NPEs later in SAML operations.
- **Files:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/saml/SAMLClient.java` line 969; also `service/AgreementService.java`, `service/CompanyProposalHashService.java`, `service/EcontractService.java`, `service/UndeliveredEmailNotificationSchedulerService.java`, `ws/EvoEndpoint.java`, `ws/PingEndpoint.java`, `ws/RealTimeEndpoint.java`
- **Fix approach:** Replace with proper logger error calls and rethrow or fail-fast.

### Empty Catch Blocks

- **Severity:** MEDIUM
- **Issue:** 8 empty `catch {}` blocks silently swallow exceptions: 7 in `SAMLClient.java` (lines 765–766, 781–782, 797–798, 937) and 1 in `MessageDao.java` (line 230).
- **Files:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/saml/SAMLClient.java`, `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/dao/MessageDao.java`
- **Fix approach:** At minimum log the exception; preferably rethrow as a typed application exception.

---

## TODO / FIXME Markers

### Unresolved Business Logic (UvoService)

- **Severity:** MEDIUM
- **Issue:** Three TODO comments in `UvoService.java` reference an unimplemented requirement: the UVO payload should now send the identifier of a dropdown field stating that conditions are not in the tender documents.
- **Files:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/UvoService.java` lines 3066, 3306, 3313

### Deferred Work Items (InternalRequestService)

- **Severity:** LOW
- **Issue:** TODOs reference Jira tickets that are deferred but not resolved.
- **File:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/InternalRequestService.java` lines 1952, 1956 (`EP-3908`), 2240 (`EP-3569`)

### Consul Configuration Never Implemented

- **Severity:** LOW
- **Issue:** Several `TODO consul` markers point to values that were meant to be loaded from Consul but are still hardcoded/local.
- **Files:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/ScheduleService.java` line 219; client `controllers/planning/annualPlan/editAnnualPlanBase.js` line 766, `controllers/planning/changeInternalRequestCategory.js` line 44, `controllers/planning/editInternalRequest/editInternalRequestBase.js` line 146, `controllers/procurement/preparationPhase/procurementDefinition/basicSettings.js` line 1158 (all under `publicERANET-client/app/scripts/`)

### LoggingHandler Unhandled Exception

- **Severity:** LOW
- **File:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/serialization/dto/proebiz/LoggingHandler.java` lines 36, 48 (`// TODO: What do I have to do in this case?`)

### Stale Frontend Function

- **Severity:** LOW
- **File:** `publicERANET-client/app/scripts/app.js` line 557 (`// TODO: delete this function later on - no longer needed (?)`)

---

## Test Coverage Gaps

### No Java Unit or Integration Tests

- **What's not tested:** The entire `publicERANET-server` backend — ~992 Java source files, all REST endpoints, all business logic (`junit` 4.6 is declared but unused).
- **Files:** `publicERANET-server/src/test/java/` directory exists but is empty.
- **Risk:** Any refactoring, dependency upgrade, or bug fix has no automated regression safety net.
- **Priority:** HIGH

### Frontend Tests Are Near-Empty

- **What's not tested:** ~429 AngularJS controller files, all services, all directives.
- **Files:** Only `publicERANET-client/test/spec/controllers/main.js` (yeoman stub) and one procurement spec (`pricesSupplierInputSpec.js`) exist.
- **Risk:** UI regressions are undetectable programmatically.
- **Priority:** MEDIUM

---

## Fragile Areas

### SAML Authentication (`SAMLClient.java`)

- **Files:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/saml/SAMLClient.java` (972 lines)
- **Why fragile:** Uses EOL `opensaml 2.6.4`, hardcoded keystore passwords, `e.printStackTrace()` on credential failure (leaves `signingCredential` null → NPE on first SAML operation), 7 empty catch blocks, and repeated `intializeCredentials()` calls (lines 163, 443, 518, 581) rather than singleton initialization.
- **Safe modification:** Any change must be tested against a live or mocked SAML IdP. Verify SAML SSO and SLO flows end-to-end after any modification.

### Statistics SQL Engine (`StatisticsService.java`, `StatisticsField.java`)

- **Files:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/StatisticsService.java`, `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/serialization/dto/StatisticsField.java`, `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/serialization/dto/statistics/` (71 field classes)
- **Why fragile:** Hand-built SQL query construction using `StringBuilder` with filter chaining and string-replaced `IN (#)` ID lists. Any change to filter logic risks breaking query structure. No tests exist.
- **Safe modification:** Only modify one filter path at a time; test with the full statistics export UI after every change.
- **Two render paths — Excel ≠ on-screen.** The Excel export is server-rendered (`getFormattedValue` / `codebookService.translate` in `StatisticsService`), but the on-screen report is **client-rendered**: header from the `statisticsField` codebook (`service/codebookGenerator.js`), value from a `filters[identificator]` codebook filter (`controllers/statistics/showStatisticsList.js`). A new codebook statistics attribute needs the server `StatisticsField` **and** three client additions (`service/constants.js` identificator, `codebookGenerator.js` `statisticsField` header entry, `showStatisticsList.js` value filter) — otherwise Excel is correct while the browser report shows raw codes and a blank column header. (Learned on the SEAS instance, EP-13137; the same structure exists here.)

### File Binary Storage in MySQL (`FileDao.java`)

- **Files:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/dao/FileDao.java` (line 81)
- **Why fragile:** Binary file data is stored as BLOBs directly in MySQL (`SELECT data FROM file WHERE id = ?`). Large file uploads cause memory pressure. The DAO uses `PreparedStatement` correctly (no injection risk), but the pattern does not scale. E-contract documents additionally live in a Jackrabbit (JCR) repository (`EcontractService`, `WopiService`), so there are two document stores to keep consistent.
- **Test coverage:** None.

### `ServerSettings` global cache is app-wide — don't invalidate it for a local need

- **Files:** `publicERANET-client/app/scripts/service/resources/serverSettings.js`
- **Why fragile:** `ServerSettings.loadSettings()` loads all settings once and caches them (`loaded` flag); many feature areas read that shared cache lazily via `getSetting()` / `isSettingTruthy()`. Forcing a full reload (resetting `loaded` and re-querying) makes unrelated screens re-fetch their dependent data — a visible cascade.
- **Safe modification:** Never reset the global cache for a localized refresh. This checkout has **no** single-setting loader (`loadSettingByName` exists only on the SEAS instance); if a fresh value is needed, add a targeted `setting/query` helper rather than reloading the cache. (Learned on SEAS, EP-13135.)

---

## Performance Notes

### Binary File Storage in Database

- **Severity:** MEDIUM
- **Problem:** File attachments are stored as MySQL BLOBs in the `file` table. At scale this severely impacts database size, backup time, and memory consumption when streaming large files.
- **Files:** `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/dao/FileDao.java`
- **Improvement path:** Migrate to filesystem or object storage (the Jackrabbit store already used for e-contracts is a candidate); store only file metadata in the DB.

### No Frontend Build Minification in Development

- **Severity:** LOW
- **Problem:** `app/scripts/` contains ~741 unminified JavaScript files loaded individually in development. The bundled build (`dist/`) is needed for production performance, but the Grunt build tooling is frozen at 2013 vintage.

---

## Missing Critical Features

### No HTTPS Enforcement

- **Problem:** `transport-guarantee` is `NONE` in `publicERANET-server/src/main/webapp/WEB-INF/web.xml`. The application relies entirely on external infrastructure (reverse proxy) to enforce HTTPS. If deployed without a TLS proxy, all traffic — including credentials and session cookies — is unencrypted.

### No CORS Configuration

- **Problem:** No CORS filter or `Access-Control-*` headers exist anywhere in the Java backend; the `filter/` package contains only JWT and request-logging filters. The application only works when frontend and backend share an origin (or a proxy adds CORS).
- **Risk:** Prevents multi-origin deployment (including third-party callers of `api/v1` from browsers) without infrastructure-level CORS handling.

---

## Dependencies at Risk

| Package | Current Version | Risk | Impact |
|---------|----------------|------|--------|
| `opensaml` | 2.6.4 | EOL since 2016 | SAML auth completely unpatched |
| `spring-beans` | 2.5.6.SEC03 | EOL | No patches (single usage in `Utils.java`) |
| `resteasy-jaxrs` | 2.2.1.GA | EOL | REST layer unpatched |
| `jackson-databind` | 2.12.0 | CVE-2020-36518, CVE-2022-42003/42004 | Deserialization DoS |
| `commons-io` | 2.4 | CVE-2021-29425 | Path traversal in `normalize` |
| `httpclient` | 4.5 | CVE-2020-13956 | Malformed authority handling |
| `guava` | 30.1-jre | CVE-2020-8908, CVE-2023-2976 | Insecure temp file creation |
| `com.auth0:java-jwt` | 3.3.0 | Unused | Dead weight in the WAR |
| MySQL (Jackrabbit container) | 5.7 | EOL Oct 2023 | No DB security patches (dev only) |
| AngularJS | 1.5.11 | EOL Dec 2021 | No frontend security patches |
| CKEditor (`scripts.no.min/ckeditor`, loaded by `index.html`) | 4.6.2 | Superseded by 4.x LTS | Known XSS vulnerabilities in old builds |

---

## Persistence / Search Caveats

### Searching message text & the `@Lob byte[]` mapping

`Message.body` is mapped as `@Lob byte[]` over a binary column (`dto/Message.java` lines 63–68). No text search over it exists in this checkout. If one is added, or the column type changed, expect this chain (hit on the SEAS instance during EP-13104):

1. **Case-insensitive search needs a character column.** `LOWER()` on a MySQL `BLOB` is a
   no-op (binary), so `LIKE`/`LOWER` on a `BLOB` is case-*sensitive*. A character type
   (`LONGTEXT`) is required for case-insensitive search.
2. **`@Lob byte[]` does not map a `LONGTEXT` column** — EclipseLink reads it as `String` and
   throws `ConversionException`. Keep the `byte[]` field/API by adding a JPA
   `AttributeConverter<byte[], String>` (SEAS added `MessageBodyConverter`; it does not exist here).
3. **A new JPA `@Converter` must be listed in `persistence.xml`** — this PU enumerates every
   managed class, so an unlisted converter fails predeployment (EclipseLink-7351).
4. **`BLOB → LONGTEXT` relabels the existing bytes without transcoding** — pin the charset
   (`CHARACTER SET utf8mb4`) in the Liquibase change so UTF-8 (Slovak) text stays correct
   regardless of the table default. `modifyDataType` can't express charset — use a `<sql>`
   change with a `<rollback>`.

---

## Server Dependency Caveats

### Third-party JARs must load on Java 8 / WildFly, not just compile

A WAR can build on Java 8 yet fail at class-load if a dependency contains Java 9+ bytecode.
JBoss Modules eagerly links classes, so a Java-10 class on the classpath throws
`UnsupportedClassVersionError` (class file 54.0 vs 52.0) at runtime even if never called.
Verify new deps by loading them under JDK 8, not just `mvn clean package`.

- Example from SEAS (EP-13100): `owasp-java-html-sanitizer` 20240325.1 ships a Java-10 shim
  (`org.owasp.shim.ForJava9AndLater`) → crash; 20220608.1 is the last shim-free release.
  That library is not a dependency in this checkout, and Guava here is already 30.1-jre.

---

*Concerns audit: 2026-11-28*
