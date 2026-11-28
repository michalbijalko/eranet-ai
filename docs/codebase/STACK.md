# Technology Stack

**Analysis Date:** 2026-11-28

---

## Overview

This repo contains two sibling subprojects:
- `publicERANET-client/` — AngularJS single-page application
- `publicERANET-server/` — Java EE 7 REST + WebSocket backend, packaged as a WAR

---

## Client — publicERANET-client/

### Language

**Primary:**
- JavaScript (ES5) — all application code under `publicERANET-client/app/scripts/`

### Runtime

**Environment:**
- Node.js `>=0.10.0` (declared in `publicERANET-client/package.json` `engines` field)
- Travis CI tested against Node.js `0.8` and `0.10` (`publicERANET-client/.travis.yml`)

**Package Manager:**
- npm — `publicERANET-client/package.json` (devDependencies only; no runtime npm packages)
- Bower — `publicERANET-client/bower.json` (runtime JS/CSS dependencies)
- Lockfile: none (no `package-lock.json`, no `bower.lock`)

### Framework

**Core:**
- AngularJS `~1.5.5` — SPA framework (`publicERANET-client/bower.json`)
  - `angular-route ~1.5.5` — client-side routing
  - `angular-resource ~1.5.5` — `$resource` REST helper
  - `angular-sanitize ~1.5.5` — HTML sanitisation
  - `angular-i18n ~1.5.5` — locale support
  - `angular-translate ~2.15.1` + `angular-translate-loader-static-files ~2.15.1` — i18n message loading

### Key Bower Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `jquery` | `~2.0.0` | DOM utilities |
| `jquery-ui` | `~1.10.0` | UI widgets |
| `bootstrap` | `~3.2.0` | CSS framework |
| `angular-bootstrap` | `~1.3.3` | Bootstrap directives for AngularJS |
| `angular-ui-select` | `~0.17.1` | Select2-style dropdowns |
| `angular-ui-select2` | `~0.0.5` | Legacy Select2 wrapper |
| `ng-table` | `~0.3.3` | Data tables |
| `ng-file-upload` | `~12.0.4` | Multipart file upload |
| `ng-ckeditor` | git `4dee2e10` | Rich-text editor (CKEditor wrapper) |
| `lodash` | `~4.17.20` | Utility functions |
| `angular-websocket` | `~2.0.0` | WebSocket service |
| `angularjs-oauth2` | `~1.2.3` | OAuth2 client flow |
| `cookieconsent2` | `~1.0.10` | GDPR cookie banner |
| `ngdropzone` | `~1.0.5` | Drag-and-drop file upload |
| `iframe-resizer` | `~4.3.11` | Cross-origin iframe sizing |

Bower devDependencies: `angular-mocks ~1.5.5`, `angular-scenario ~1.5.5` (test only).

Source: `publicERANET-client/bower.json`

### Build Tooling

**Task Runner:** Grunt `~0.4.1` — `publicERANET-client/package.json`, `publicERANET-client/Gruntfile.js`

**Key Grunt plugins** (all in `publicERANET-client/package.json` devDependencies):

| Plugin | Purpose |
|--------|---------|
| `grunt-contrib-concat` | Bundle JS files |
| `grunt-contrib-uglify` | Minify JS |
| `grunt-contrib-cssmin` | Minify CSS |
| `grunt-contrib-connect` | Dev server on port 9000 |
| `grunt-contrib-watch` | File watching + live-reload |
| `grunt-bower-install` | Auto-inject Bower components into `index.html` |
| `grunt-ngmin` | AngularJS DI-safe pre-minification |
| `grunt-ng-constant` | Inject build-time constants (`config.js` in `dist/scripts/`) |
| `grunt-rev` | Cache-busting asset fingerprinting |
| `grunt-usemin` | Replaces `build:*` blocks in HTML |
| `grunt-svgmin` | Minify SVG assets |
| `grunt-autoprefixer` | CSS vendor prefixes |
| `grunt-contrib-jshint` | JS linting |
| `grunt-contrib-clean` / `grunt-contrib-copy` / `grunt-contrib-htmlmin` | Build housekeeping, copying, HTML minification |
| `grunt-concurrent` / `grunt-newer` | Parallel tasks, run only on changed files |
| `grunt-google-cdn` | CDN rewrite of Bower references |
| `grunt-karma` | Runs Karma from `grunt test` |

**Build output:** `publicERANET-client/dist/`

**Build commands:**
```bash
npm install          # Install Grunt plugins
bower install        # Install runtime dependencies
grunt serve          # Dev server at localhost:9000 with live-reload
grunt test           # JSHint + Karma unit tests
grunt build          # Full production build to dist/
```

### Testing

**Framework:** Karma `~0.12.31` (via `grunt-karma ~0.10.1`) — `publicERANET-client/karma.conf.js`
- Test framework: Jasmine
- E2E config: `publicERANET-client/karma-e2e.conf.js`
- Preprocessors: `karma-ng-html2js-preprocessor`, `karma-ng-scenario`
- Browser: Chrome (configured in `karma.conf.js`)
- See `TESTING.md` — only two spec files exist

### Code Quality

**Linting:** JSHint — `publicERANET-client/.jshintrc`, `publicERANET-client/test/.jshintrc`
**Editor standards:** `publicERANET-client/.editorconfig`

### Project Generator

Scaffolded from `generator-angular 0.8.0` (Yeoman), noted at top of `publicERANET-client/Gruntfile.js`.

---

## Server — publicERANET-server/

### Language

**Primary:**
- Java 8 (`source`/`target` = `1.8`) — `publicERANET-server/pom.xml` `<java.version>1.8</java.version>`

### Build Tool

**Maven** — `publicERANET-server/pom.xml`
- Group: `sk.innovis`, Artifact: `eranet-server-zssktest`, Version: `1.0-SNAPSHOT`
- Packaging: **WAR**
- In-project local repo: `publicERANET-server/lib/` (hosts Aspose commercial JARs)
- Central repo: `https://repo1.maven.org/maven2`

**Maven plugins:**
| Plugin | Version | Purpose |
|--------|---------|---------|
| `maven-compiler-plugin` | 3.1 | Compile Java 8 (endorsed dirs); EclipseLink JPA modelgen annotation processor runs from the classpath |
| `maven-war-plugin` | 2.3 | Package WAR, bundle SQL into `WEB-INF/sql/`, set logging profile `zssk_profile` |
| `maven-dependency-plugin` | 2.6 | Copy endorsed JARs |
| `eclipselink-staticweave-maven-plugin` | 1.0.3 | EclipseLink static weaving for JPA entities (plugin itself pins `eclipselink` 2.6.4; the app dependency is 2.7.3) |

> **Build JDK:** the Maven build must run under **JDK 8** (e.g. `JAVA_HOME=…\jdk1.8.0_351`). A
> default JDK 21/23 can break the Java 8 annotation processing / EclipseLink static weaving
> with `NoSuchFieldError … JCImport qualid`.

### Application Server

**Target Runtime:** WildFly 26.1.3 (JNDI name pattern `PublicZsskDS` in `persistence.xml`; WildFly path referenced in `configS.bat`)
- Originally also configured for GlassFish (legacy `publicERANET-server/src/main/setup/glassfish-resources.xml`)
- Application context path: `/webresources` (`@ApplicationPath("webresources")` in `ApplicationConfig.java`)

### API Framework

**JAX-RS:** JBoss RESTEasy `2.2.1.GA` — REST endpoints
- All resources registered manually in `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/service/ApplicationConfig.java`
- REST base path: `webresources/`
- Multipart provider: `resteasy-multipart-provider 2.2.0.GA`

**WebSocket (JSR-356):** `javax.websocket` (Java EE 7 provided)
- Server endpoint: `publicERANET-server/src/main/java/sk/innovis/eranetpublic/server/ws/PingEndpoint.java`
- Path: `/websockets/ping/{groupId}`
- Used for real-time procurement opening room chat and online-presence tracking
- Other endpoints: `EvoEndpoint` (`/websockets/evo/{userId}`), `RealTimeEndpoint` (`/websockets/realtime`); all in `server/ws/`

### Persistence

**JPA Provider:** EclipseLink `2.7.3` — `publicERANET-server/pom.xml` (plus `org.eclipse.persistence.jpa.modelgen.processor` 2.7.3; JPA API `javax.persistence` 2.1.0 provided)
- Persistence unit: `PublicTestPU` (JTA)
- JTA data source JNDI: `PublicZsskDS`
- Static weaving enabled (`eclipselink.weaving=static`, `eclipselink.target-server=JBoss`)
- Persistence descriptor: `publicERANET-server/src/main/resources/META-INF/persistence.xml`
- ~240 `@Entity` classes under package `sk.innovis.eranetpublic.server.dto` (and its sub-packages)

**Database Schema Migrations:** Liquibase (external CLI, not Maven plugin)
- Master changelog: `publicERANET-server/src/main/sql/db.changelog-master.xml`
- Versioned changelogs from `1.0` through `2.5.0` under `publicERANET-server/src/main/sql/` (plus `db.changelog-hurtuk.xml`, `db.changelog-spireng.xml`)
- Run via `configS.bat` using WildFly-bundled MySQL connector

### Component Model

**Java EE CDI/EJB (javax.enterprise, javax.ejb):**
- Services are `@Stateless` EJBs
- Dependency injection via `@EJB` and `@Inject`
- Scheduling via `@Schedule` (e.g., WebSocket keepalive)

### Key Server Dependencies (pom.xml)

| Library | Version | Purpose |
|---------|---------|---------|
| `jjwt-api` / `jjwt-impl` / `jjwt-jackson` (io.jsonwebtoken) | 0.12.6 | JWT parsing/validation (`JWTAuthFilter`, `JWTVerificationService`) |
| `java-jwt` (auth0) | 3.3.0 | Declared, but no imports in `src/main/java` |
| `opensaml` | 2.6.4 | SAML 2.0 (ÚPVS) — used directly by `server/saml/` and `server/sso/` |
| `eclipselink` | 2.7.3 | JPA ORM |
| `resteasy-jaxrs` | 2.2.1.GA | JAX-RS implementation |
| `resteasy-multipart-provider` | 2.2.0.GA | Multipart uploads |
| `jackson-jaxrs-json-provider` | 2.12.0 | JSON serialisation |
| `jackson-databind` | 2.12.0 | Object mapping |
| `gson` | 2.6.1 | JSON (Gson) used alongside Jackson |
| `gson-javatime-serialisers` | 1.1.1 | Java 8 time type support for Gson |
| `commons-email` | 1.5 | SMTP email sending |
| `commons-io` | 2.4 | File I/O utilities |
| `commons-beanutils` | 1.9.4 | Bean property utilities |
| `commons-lang` | 2.6 | String/object utilities |
| `commons-lang3` | 3.12.0 | String/object utilities (newer code) |
| `commons-codec` | 1.8 | Hashing (SHA, Base64) |
| `poi` + `poi-ooxml` | 3.11 | Excel file generation |
| `aspose-words` | 16.3.0 | Word document generation (commercial) |
| `aspose-pdf` | 10.6.2 | PDF generation (commercial) |
| `aspose-email` | 5.9.0 | Email processing (commercial) |
| `aspose-cells` | 8.5.2 | Excel processing (commercial) |
| `httpclient` | 4.5 | Outbound HTTP calls |
| `unirest-java` | 1.4.7 | HTTP client (Unirest) |
| `jcabi-http` | 1.10.3 | Fluent HTTP client (declared, no imports found) |
| `guava` | 30.1-jre | Google utilities (collections, net) |
| `spring-beans` | 2.5.6.SEC03 | Spring Bean IoC (minimal use) |
| `jcr` | 2.0 | JCR (Java Content Repository) API — provided scope |
| `jackrabbit-jcr-commons` | 2.19.3 | Jackrabbit JCR helpers |
| `exp4j` | 0.4.8 | Math expression evaluation |
| `EvalEx` | 2.5 | Expression evaluation |
| `jboss-ejb3-ext-api` | 2.0.0 | JBoss EJB annotations (`org.jboss.ejb3.annotation`) |
| `javaee-web-api` / `javaee-endorsed-api` | 7.0 | Java EE 7 APIs (web-api provided) |
| `slf4j-jdk14` | 1.7.7 | SLF4J logging bridge |
| `junit` | 4.6 | Test scope only (no tests exist) |

License: `publicERANET-server/src/main/resources/META-INF/Aspose.Total.Java.lic` (required at startup)

---

## Configuration

**Database (server):**
- Docker Compose: `publicERANET-server/docker-compose.yml` — two MySQL containers (names suffixed with `${BRANCH}`)
  - `eranet_mysql` — MySQL 8.0.39, application DB (`eranet_db`), default port 3307
  - `jackrabbit_mysql` — MySQL 5.7, JCR document store DB (`jackrabbit_db`), default port 3308
- Overridden via `.env` file; example `publicERANET-server/.env.example` sets `BRANCH=stable`, `MYSQL_PORT=3309`, `JACKRABBIT_PORT=3310`
- JNDI pool configured in `publicERANET-server/src/main/setup/glassfish-resources.xml` (legacy) and WildFly server config

**Migrations:**
- Run manually via `configS.bat` at project root using Liquibase CLI

**Client constants:**
- Build-time config injected into `dist/scripts/config.js` via `grunt-ng-constant` (`publicERANET-client/Gruntfile.js` `ngconstant` task)

**Logging:**
- Server: WildFly logging profile `zssk_profile` set via `MANIFEST.MF` (`maven-war-plugin` configuration)

---

## Platform Requirements

**Development:**
- JDK 8
- Maven 3.x
- Node.js 0.10+ (client build only)
- npm + Bower + Grunt CLI
- Docker (for MySQL containers via docker-compose)
- WildFly 26.1.3 (application server)
- Liquibase CLI (database migrations via `configS.bat`)

**Production:**
- WildFly application server (WAR deployment)
- MySQL (two instances: application DB — 8.0 in docker-compose — and JCR DB on 5.7)
- JCR content repository (Apache Jackrabbit, backed by `jackrabbit_mysql`)

---

*Stack analysis: 2026-11-28 (re-verified for ZSSK)*
