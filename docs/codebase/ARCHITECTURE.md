<!-- refreshed: 2026-11-28 -->
# Architecture

**Analysis Date:** 2026-11-28 (verified against `publicERANET-server` branch `zssk_test`)

## System Overview

```text
┌──────────────────────────────────────────────────────────────────────┐
│              Browser — AngularJS 1.x SPA                             │
│  publicERANET-client/app/index.html                                  │
│  ng-app="eranetPublic"  (bootstrap: ng.app.js)                       │
│                                                                      │
│   Controllers          Services (Resource)        Views              │
│  `scripts/controllers/`  `scripts/service/`     `views/**/*.html`   │
│                                                                      │
│  $http / $resource ──── JSON over HTTP/REST ──► webresources/**     │
│  angular-websocket ───── WebSocket ─────► websockets/ping | evo     │
└──────────────────────────────────────────────────────────────────────┘
                              │  HTTP (same host, context-root /public_zssk)
                              ▼
┌──────────────────────────────────────────────────────────────────────┐
│          Java EE 7 WAR — publicERANET-server                         │
│          Deployed on WildFly 26 (legacy GlassFish descriptor kept)  │
│                                                                      │
│  JAX-RS (RESTEasy) REST layer                                        │
│  `src/main/java/sk/innovis/eranetpublic/server/service/*Service.java`│
│           @Path("webresources")  @ApplicationPath("webresources")    │
│                                                                      │
│  EJB Business/Service layer                                          │
│  `src/main/java/sk/innovis/eranetpublic/server/service/BaseService` │
│                                                                      │
│  JPA (EclipseLink) DAO layer                                         │
│  `src/main/java/sk/innovis/eranetpublic/server/dao/*Dao.java`        │
│                                                                      │
│  JPA Entities / DTOs                                                 │
│  `src/main/java/sk/innovis/eranetpublic/server/dto/*.java` (248 cls)│
└──────────────────────────────────────────────────────────────────────┘
                              │  JTA / JDBC
                              ▼
┌──────────────────────────────────────────────────────────────────────┐
│   MySQL database  (JNDI: PublicZsskDS / PublicDS)                    │
│   Persistence unit: PublicTestPU                                     │
│   `src/main/resources/META-INF/persistence.xml`                      │
└──────────────────────────────────────────────────────────────────────┘
```

## Component Responsibilities

| Component | Responsibility | File / Path |
|-----------|----------------|-------------|
| AngularJS SPA bootstrap | Module declaration, `$routeProvider` config, global `$rootScope` run block | `publicERANET-client/app/scripts/ng.app.js` |
| SmartAdmin shell | jQuery-based layout, sidebar, widgets, date pickers | `publicERANET-client/app/scripts/app.js`, `app.config.js` |
| Angular controllers | Screen-level logic, UI state, calling services | `publicERANET-client/app/scripts/controllers/**/*.js` (15 top-level files + 20 feature subdirs) |
| Angular resource services | `$resource` wrappers mapping to server REST URLs | `publicERANET-client/app/scripts/service/resources/*.js` (158 files) |
| Angular business services | Client-side business logic, caching, result manipulation | `publicERANET-client/app/scripts/service/business/*.js` |
| Angular directives | Reusable table widgets, file upload tables, form helpers | `publicERANET-client/app/scripts/directives/*.js` |
| Angular filters | Display formatting (status icons, numeric, date) | `publicERANET-client/app/scripts/filters.js` |
| `ApplicationConfig.java` | JAX-RS `Application` subclass — registers all REST resource classes | `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/ApplicationConfig.java` |
| `BaseService<T>` | Abstract ancestor for all REST services: date formats, EJB injection, find/copy helpers | `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/BaseService.java` |
| Concrete `*Service.java` | `@Stateless` EJBs annotated with `@Path`: expose CRUD + query endpoints for each domain object | `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/*.java` (193 top-level files + `pdf/`, `excel/`, `supplier/`, `logic/`, `help/`, `enums/`, `comparator/`) |
| `BaseDao<T>` | Generic JPA CRUD, criteria-builder queries, pagination | `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/dao/BaseDao.java` |
| Concrete `*Dao.java` | Entity-specific queries extending BaseDao | `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/dao/*.java` (167 files) |
| JPA entities / DTOs | `@Entity` classes mapped to MySQL tables; also serialized directly as JSON responses | `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/dto/*.java` (248 top-level classes) |
| `AuthenticationService` (`@Path("auth")`) | Form-login, ÚPVS SAML login/logout, registration, password reset; loads the Aspose licences | `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/AuthenticationService.java` |
| SAML/SSO | Slovak government ÚPVS SSO: custom OpenSAML client (`saml/`) + separate JAX-RS app `UpvsSsoApplication` (`@ApplicationPath("upvs")`) hosting `UpvsSsoService` | `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/saml/`, `.../server/sso/` |
| `RolesAllowedRequestFilter` | JAX-RS `ContainerRequestFilter` that re-enforces `@RolesAllowed` / `@PermitAll` / `@DenyAll` in the JAX-RS pipeline (workaround for WildFly EJB authorization being skipped on some overridden methods) | `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/interceptor/RolesAllowedRequestFilter.java` |
| JWT API auth | `@JWTSecured` name-binding + `JWTAuthFilter` verifies `Authorization: Bearer` tokens (`JWTVerificationService`, jjwt) and logs in a technical user; `JWTAuthSessionInvalidateFilter` drops the session afterwards | `.../server/filter/`, `.../server/annotation/JWTSecured.java`, `.../server/service/JWTVerificationService.java` |
| External REST API (`api/v1`) | DTO + mapper based API, separate from the entity-as-DTO services; currently `InternalRequestApiRestController` at `webresources/api/v1/pno` | `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/api/` |
| WebSocket endpoints | `PingEndpoint` (`/websockets/ping/{groupId}`, online opening), `EvoEndpoint` (`/websockets/evo/{userId}`, EVO progress), `RealTimeEndpoint` (`/websockets/realtime`, 1-second server tick) | `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/ws/` |
| Scheduled jobs | EJB `@Schedule` timers for notifications, status checks, report generation, WOPI discovery refresh | `ScheduleService.java`, `EcontractScheduleService.java`, `WopiService.java` (all in `service/`) |
| PDF generation services | Aspose Words/PDF document generation (16 `*PdfGeneratingService` classes) | `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/pdf/` |
| Excel export | Apache POI + Aspose Cells, used directly from services; `excel/` holds only `ExcelExportFormatting` | `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/excel/` |

## Pattern Overview

**Overall:** Three-tier SPA + REST backend with direct entity serialization

**Key Characteristics:**
- Client and server are separate Git repositories under a parent workspace root
- The AngularJS SPA is served as static files; the legacy GlassFish descriptor uses `alternatedocroot` to serve the client from an external path (`glassfish-web.xml`, line 35). The active target is WildFly (`jboss-web.xml`)
- REST base path is `webresources/` — all client `$resource` URLs are relative, e.g. `webresources/sc/company/:companyId`
- JPA entities are used directly as REST response bodies (Jackson serialization) — there is no separate DTO/mapper layer between entity and HTTP
- EJB `@Stateless` beans are simultaneously JAX-RS resources (dual role: container-managed transactions + HTTP endpoints)

## Layers

**Client — Routing Layer:**
- Purpose: Hash-based `ngRoute` routing; maps URL fragments to controller + template pairs
- Location: `publicERANET-client/app/scripts/ng.app.js` (lines 39–750)
- Contains: ~196 `$routeProvider.when(...)` declarations
- Depends on: Angular `ngRoute`, `ui.bootstrap`
- Used by: Browser address bar; `$location.url()` calls in controllers

**Client — Controller Layer:**
- Purpose: Screen-specific logic, user interaction, calls services, sets `$scope` for view binding
- Location: `publicERANET-client/app/scripts/controllers/`
- Contains: 15 top-level controller files plus 20 feature subdirectories (e.g. `procurement`, `qualification`, `planning`, `planningExternal`, `procurementManagement`, `econtracts`, `eks`, `communication`, `statistics`, `supplierSection`)
- Depends on: Angular services from `service/resources/` and `service/business/`
- Used by: View templates via `ng-controller` or route config

**Client — Service / Resource Layer:**
- Purpose: `$resource` factory wrappers (`*Resource` factories) + business-logic service objects that cache results and expose named methods
- Location: `publicERANET-client/app/scripts/service/resources/` (158 files), `publicERANET-client/app/scripts/service/business/` (3 files)
- Pattern: Each resource file exports two factories — `XyzResource` (raw `$resource`) and `Xyz` (higher-level service wrapping it), e.g. `CompaniesResource` / `Companies`
- Depends on: `$resource`, `$http`, `$rootScope`, `ResultManipulator`, `Utils`, `FilterHelper`
- Used by: Controllers

**Client — Directive Layer:**
- Purpose: Reusable UI widgets (data tables, file attachment grids, approval tables)
- Location: `publicERANET-client/app/scripts/directives/` (43 files + `tableFilters/` subdir)
- Depends on: Angular services, `ngTable`
- Used by: View templates

**Client — View Layer:**
- Purpose: HTML templates with Angular bindings; mirrors controller directory structure
- Location: `publicERANET-client/app/views/` (mirrors `scripts/controllers/` hierarchy)
- Contains: `.html` partial templates loaded by `$routeProvider` or `ng-include`

**Server — REST/EJB Service Layer:**
- Purpose: HTTP endpoints + business logic in a single `@Stateless @Path` class; handles authorization, calls DAOs, sends emails
- Location: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/`
- Contains: 193 top-level service files; most extend `BaseService<T>` (a few, e.g. `WopiService`, `UrsoPublishingService`, `UndeliveredEmailNotificationSchedulerService`, are standalone beans)
- Depends on: DAO layer via `@EJB` injection; `EntityManager` indirectly via DAOs
- Used by: JAX-RS container via `ApplicationConfig.java`

**Server — DAO Layer:**
- Purpose: JPA/EclipseLink data access; `BaseDao<T>` provides generic CRUD, pagination, criteria-builder queries
- Location: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/dao/`
- Contains: 167 DAO files; all extend `BaseDao<T>`
- Depends on: `EntityManager` (`@PersistenceContext(name="PublicPU")`)
- Used by: Service layer via `@EJB`

**Server — Entity (DTO) Layer:**
- Purpose: `@Entity` JPA classes mapped to MySQL; also serialized as JSON responses via Jackson
- Location: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/dto/`
- Contains: 248 top-level classes (plus `face/`, `procurementManagement/`, `externalprocurement/`); entities registered explicitly in `persistence.xml` (252 `<class>` entries)
- Depends on: EclipseLink, Jackson, Apache Commons BeanUtils (for copy/clone helpers)

## Data Flow

### Authenticated REST CRUD request

1. Browser calls `ng-app` bootstrap → `eranetPublic` module loaded from `publicERANET-client/app/scripts/ng.app.js`
2. Route change → controller instantiated, calls `XyzResource.query(postData)` in `scripts/service/resources/xyz.js`
3. Angular `$resource` issues `POST webresources/sc/xyz/query` (or `GET/PUT/DELETE` for others)
4. HTTP request crosses to the WildFly WAR context `/public_zssk` (legacy GlassFish descriptor: `/public`); the `web.xml` constraint requires an authenticated role for `/webresources/sc/*`
5. JAX-RS filters registered in `ApplicationConfig` run: `RolesAllowedRequestFilter` (role check against the matched method/class), `LogRequestFilter` (for `@LogRequest`), `JWTAuthFilter` (only on `@JWTSecured` methods). There is no input-sanitizing interceptor
6. RESTEasy dispatches to the `XyzService.java` method registered via `ApplicationConfig.addRestResources()`
7. `XyzService` (EJB `@Stateless`) is also guarded by `@RolesAllowed`, delegates to `XyzDao.java`
8. `XyzDao` uses `EntityManager` (EclipseLink, JTA data source `PublicZsskDS`) to query MySQL
9. Entity returned → Jackson serializes to JSON → response sent to client
10. Angular `$resource` resolves promise → controller updates `$scope` → Angular digest cycle re-renders view

### WebSocket real-time notification

1. Client builds the socket URL from the `Host` setting (`http(s)://` → `ws(s)://`) and opens it with `angular-websocket` (`$websocket`):
   - `websockets/ping/{procurementId}` from `controllers/procurement/evaluationPhase/onlineOpening.js`
   - `websockets/evo/{currentUserId}` from `directives/progressBarDialog.js`
2. `PingEndpoint` (`@Singleton`, `@ServerEndpoint(value = "/websockets/ping/{groupId}", configurator = CustomConfigurator.class)`) groups sessions per procurement; `EvoEndpoint` keys sessions by the logged-in user (principal passed by `CustomConfigurator`)
3. Server pushes JSON flags (`refreshPage`, `closeOpening`, `refreshMessage`, `refreshUsers`, `refreshMessagesAndCompanies`) to a procurement group, or EVO progress messages to one user (`EvoService` → `EvoEndpoint.sendMessageToUser`)
4. Client reacts by reloading data / updating the progress dialog
5. `RealTimeEndpoint` (`/websockets/realtime`) broadcasts `{newTime}` every second via `@Schedule`; no client consumer was found in this checkout

### Authentication (form-login / SSO)

1. Unauthenticated user sees `views/login.html` (controlled by `$root.logged` flag in `ng.app.js`)
2. Credentials posted to `webresources/auth/login` (`AuthenticationService.java`, called from `controllers/login.js`)
3. Server validates via Java EE FORM login realm / security domain `PublicZsskRM` (stored password = SHA-256 of password + salt); ÚPVS SAML SSO starts at `webresources/auth/samlLogin` (`SAMLClient`, `saml/`) and returns to `upvs/saml/post/ac` (`UpvsSsoService`). There is no OIDC flow in this checkout
4. On success, `$root.logged = true`; `$rootScope.currentUser` populated
5. Logout: `webresources/auth/logout` → `window.location.href = result.content` redirect (a SAML logout request when the session came from ÚPVS)

### External API (JWT)

1. Caller sends `Authorization: Bearer <jwt>` to `webresources/api/v1/pno/...`
2. `JWTAuthFilter` verifies the token with the public key downloaded from the `PublicKeyDownloadUrlJwtAuth` setting (`JWTVerificationService`)
3. The token subject is resolved to a technical `SystemUser`, logged in via `request.login(...)` for the request; `JWTAuthSessionInvalidateFilter` invalidates the session on response

**State Management:**
- `$rootScope` holds global session state: `logged`, `currentUser`, `procurementId`, `currentProcurement`, `globalTabId`, `showProcurementMenu`, `showQualificationMenu`, etc.
- `WebStorage` service (localStorage wrapper) persists UI preferences such as current tab, language, return path
- No client-side store (NgRx/Redux) — all domain data is fetched on demand from REST endpoints

## Key Abstractions

**`$resource` + paired service pattern (client):**
- Purpose: Each domain object has two factories — `XyzResource` (raw REST binding) and `Xyz` (caching/business-logic wrapper)
- Examples: `publicERANET-client/app/scripts/service/resources/companies.js`, `agreements.js`
- Pattern:
  ```javascript
  angular.module('services').factory('XyzResource', ['$resource', function($resource) {
      return $resource('webresources/sc/xyz/:id', {id: '@id'}, { query: { method: 'POST', url: 'webresources/sc/xyz/query' } });
  }]);
  angular.module('services').factory('Xyz', ['XyzResource', '$rootScope', ... function(XyzResource, ...) { ... }]);
  ```

**`BaseService<T>` + `@Stateless @Path` (server):**
- Purpose: Unifies REST endpoint + EJB into one class; BaseService injects shared helpers
- Examples: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/CompanyService.java`, `ProcurementService.java`

**`BaseDao<T>` (server):**
- Purpose: Generic JPA CRUD; subclasses add entity-specific named queries
- Location: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/dao/BaseDao.java`

**Tab controller pattern (client):**
- Purpose: Many routes share `views/general/tabs.html` with a named controller — the same generic tab shell hosts different feature areas
- Examples: `$routeProvider.when('/home/:tabId', { templateUrl: 'views/general/tabs.html', controller: 'HomeController' })`

## Entry Points

**Client SPA:**
- Location: `publicERANET-client/app/index.html`
- Bootstrap: `data-ng-app='eranetPublic'` on `<html>` tag; Angular bootstraps `eranetPublic` module from `ng.app.js`
- Main controller: `MainController` on `<body>` (`scripts/controllers/main.js`)
- SmartAdmin shell init: `app.config.js` (global jQuery config) + `app.js` (SmartAdmin jQuery plugin init)

**Server WAR:**
- Deployment descriptor: `publicERANET-server/src/main/webapp/WEB-INF/web.xml` (servlet 3.0, FORM auth, session timeout 30 min)
- GlassFish deployment (legacy): `publicERANET-server/src/main/webapp/WEB-INF/glassfish-web.xml` (context root `/public`, alternatedocroot for client files)
- WildFly/JBoss deployment (active): `publicERANET-server/src/main/webapp/WEB-INF/jboss-web.xml` (context root `/public_zssk`, security domain `PublicZsskRM`); WAR artifact `eranet-server-zssktest`
- JAX-RS app classes: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/ApplicationConfig.java` (`@ApplicationPath("webresources")`) and `.../server/sso/UpvsSsoApplication.java` (`@ApplicationPath("upvs")`, ÚPVS SAML callbacks)
- JPA config: `publicERANET-server/src/main/resources/META-INF/persistence.xml` (persistence unit `PublicTestPU`, JTA data source `PublicZsskDS`, EclipseLink, 252 entity registrations)
- JDBC pool setup (legacy GlassFish): `publicERANET-server/src/main/setup/glassfish-resources.xml` (MySQL, database `public`, JNDI `PublicDS`). On WildFly the `PublicZsskDS` datasource lives in the server configuration (local DB `zssk`)
- CDI beans: `publicERANET-server/src/main/webapp/WEB-INF/beans.xml`

## Multi-Module Server Structure

The `publicERANET-server` root `pom.xml` is a **single-module Maven WAR project** (artifact `eranet-server-zssktest`). There are no submodule source trees in this checkout — all server code lives in `src/main/java/`.

| Directory | Maven role | Content |
|-----------|-----------|---------|
| `src/main/java/` | Active WAR source | All Java server code (`service`, `dao`, `dto`, `api`, `ws`, `saml`, `sso`, `filter`, `interceptor`, `annotation`, `exception`, `serialization`, `configuration`) |
| `src/main/sql/` | Liquibase changelogs + INSERT scripts | `db.changelog-master.xml` and versioned changelog folders |
| `src/main/setup/` | Server setup files | `glassfish-resources.xml` (legacy), `jackrabbit/repository.xml` |
| `lib/` | Local Maven repository | Aspose JARs under `lib/com/aspose/` (Words 16.3, PDF 10.6.2, Email 5.9, Cells 8.5.2) not in Maven Central |

## Architectural Constraints

- **Threading:** Java EE container manages threads; EJBs are `@Stateless` (pool-managed). WebSocket endpoint is `@Singleton`. No manual threading.
- **Global state (client):** `$rootScope` holds all session state. Access it through the `MainController` which is bound to `<body>`.
- **Global state (server):** `WebStorage` (client localStorage) persists UI prefs across reloads. Server is stateless per request except for the container-managed HTTP session (30-min timeout, cookie name `SESSIONID`).
- **Entity = JSON DTO:** JPA entities are serialized directly as REST responses. Changing entity field names or Jackson annotations affects both persistence and API simultaneously.
- **No Spring:** The pom.xml includes `spring-beans 2.5.6.SEC03`, used only for `BeanWrapper` in `Utils.java` — CDI (`@Inject`) and EJB (`@EJB`) are used for dependency injection throughout.
- **REST URL convention:** Session-secured endpoints are under `/webresources/sc/` — the `web.xml` security constraint covers this prefix. Public endpoints live outside it (`auth/*`, `publicListRecord/*`, `wopi/*`); the external API under `/webresources/api/v1/` is secured per method with `@JWTSecured`.
- **Role enforcement is doubled:** `@RolesAllowed` is checked by both the EJB container and `RolesAllowedRequestFilter`; every role used in `@RolesAllowed` must also be declared in `web.xml` `<security-role>`.
- **HTTP method coverage:** `@PATCH` is a custom annotation (`annotation/PATCH.java`) because JAX-RS 2.0 does not include it.

## Anti-Patterns

### Dual-purpose EJB/JAX-RS classes

**What happens:** Every `*Service.java` file is simultaneously a `@Stateless` EJB and a `@Path` JAX-RS resource. Business logic, transaction management, and HTTP response building are all mixed in the same class.
**Why it's wrong:** Changing a REST path requires touching business logic files; transaction-heavy methods sit next to HTTP response builders; unit testing business logic requires mocking the JAX-RS context.
**Do this instead:** Separate JAX-RS resource classes (thin HTTP layer) from EJB service classes (business logic). Reference: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/BaseService.java`

### Entities as REST DTOs

**What happens:** JPA `@Entity` classes in `dto/` are returned directly from REST endpoints and also used in persistence queries. There is no mapping layer.
**Why it's wrong:** Schema changes break API contracts without warning; `@JsonIgnore` and lazy-loaded collections interact unpredictably with Jackson serialization during transaction scope; adding a new entity column automatically exposes it in the API.
**Do this instead:** Create separate response DTOs for REST layers. Reference existing DTO face interfaces as a starting point: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/dto/face/`

## Error Handling

**Strategy:** JAX-RS exception mapping via `AccessLocalExceptionHandler` (registered in `ApplicationConfig.java`); `WebApplicationException` thrown from services; HTTP status codes returned via `Response.status(...)`.

**Patterns:**
- Services throw `WebApplicationException` with appropriate HTTP status for auth/validation failures
- `BaseDao` logs and rethrows on `ConstraintViolationException`
- Client-side: Angular `$http` interceptors (`mainInterceptor`, `htmlCacheInterceptor`) registered in `ng.app.js`

## Cross-Cutting Concerns

**Logging:** SLF4J with JDK14 binding (`slf4j-jdk14 1.7.7`); `org.slf4j.Logger` produced by `LoggerProducer.java` and injected via CDI `@Inject` in DAOs and services
**Validation:** Java Bean Validation (`validation-mode=NONE` in persistence.xml — disabled for JPA); manual validation in service methods
**Authentication:** Java EE FORM-based login (realm `PublicZsskRM`); roles: `administrator`, `user`, `supplier`, `statutory`, `confirmancePerson`, `responsiblePerson`, `systemAdministrator`, `dataRetentionAdministrator`; SAML 2.0 via a custom client on `opensaml 2.6.4` (no OneLogin `java-saml`); JWT bearer auth for `api/v1` via `jjwt 0.12.6` (`java-jwt 3.3.0` is declared but not imported). No OIDC
**i18n:** `angular-translate` with `pascalprecht.translate`; Slovak locale default (`sk`); translation files loaded from `scripts.no.min/langs/` as static JS files
**Document generation:** Aspose Words/PDF/Cells (local JAR repository `lib/`) + Apache POI for Excel; PDF builders in `service/pdf/`
**Scheduling:** non-persistent EJB `@Schedule` timers — `ScheduleService` (quarter-hourly procurement state checks + responsible-person notifications; nightly 23:00–23:40 notification/report batches; 00:00:01 annual-plan period open/close), `EcontractScheduleService` (07:15 e-contract approval deadlines), `WopiService` (00:29 WOPI discovery refresh), `RealTimeEndpoint` (1-second tick)

---

*Architecture analysis: 2026-11-28*
