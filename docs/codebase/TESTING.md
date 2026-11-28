# Testing Patterns

**Analysis Date:** 2026-11-28

## Summary

This project has **minimal test coverage**. The client has Karma/Jasmine infrastructure configured and **two** spec files: the broken Yeoman scaffold stub and one real controller spec (`pricesSupplierInputSpec.js`, 7 tests). The server declares JUnit 4.6 (test scope) but its `src/test/java` directory is completely empty — zero server test classes. Testing is configured but largely absent in practice.

---

## Client Testing (AngularJS / Karma / Jasmine)

### Test Framework

**Runner:** Karma `~0.12.31` (run through `grunt-karma ~0.10.1`)
- Unit config: `publicERANET-client/karma.conf.js`
- E2E config: `publicERANET-client/karma-e2e.conf.js`

**Assertion/Test Library:** Jasmine (loaded via `karma.conf.js` `frameworks: ['jasmine']`)

**E2E framework:** `ng-scenario` (angular-scenario runner, deprecated — from karma-e2e.conf.js `frameworks: ['ng-scenario']`)

**Run Commands:**
```bash
# From publicERANET-client/
npm test           # Runs: grunt test
grunt test         # clean:server -> concurrent:test -> autoprefixer -> connect:test -> karma
grunt karma        # Runs karma unit config directly (singleRun: true in Gruntfile)
```

> **Caveat:** the Karma 0.12 suite does **not** start on modern Node (e.g. Node 24) — its bundled
> socket.io crashes (`Cannot read properties of undefined (reading 'prototype')`). Don't burn time
> forcing it; rely on manual browser smoke testing until the stack is upgraded.

### Test File Locations

**Unit tests:**
- Location: `publicERANET-client/test/spec/` (recursive)
- Pattern matched by Karma: `test/spec/**/*.js`
- Mock files: `test/mock/**/*.js` (referenced in Karma config, but the `test/mock/` directory does not exist)

**E2E tests:**
- Pattern in e2e config: `test/e2e/**/*.js`
- No `test/e2e/` directory exists — **e2e tests are configured but not created**

**What actually exists:**
```
publicERANET-client/test/
├── .jshintrc              # JSHint config for test files
├── runner.html            # Legacy e2e test runner HTML (references angular-scenario.js)
└── spec/
    └── controllers/
        ├── main.js        # Stub spec file (scaffold-generated, broken)
        └── procurement/evaluationPhase/criteriaSupplierInput/
            └── pricesSupplierInputSpec.js   # Real spec for PricesSupplierInputController (7 tests)
```

The test suite consists of **two spec files**: the generated stub and one hand-written controller spec.

### Existing Test Structure

The scaffold stub (`publicERANET-client/test/spec/controllers/main.js`):

```javascript
'use strict';

describe('Controller: MainCtrl', function () {

  // load the controller's module
  beforeEach(module('yoemanTestApp'));

  var MainCtrl, scope;

  // Initialize the controller and a mock scope
  beforeEach(inject(function ($controller, $rootScope) {
    scope = $rootScope.$new();
    MainCtrl = $controller('MainCtrl', {
      $scope: scope
    });
  }));

  it('should attach a list of awesomeThings to the scope', function () {
    expect(scope.awesomeThings.length).toBe(3);
  });
});
```

Note: `yoemanTestApp` does not exist in the actual application (the real module is `eranetPublic`). This test would **fail** if run against the actual codebase. It is a Yeoman scaffold artifact that was never updated.

The real spec (`test/spec/controllers/procurement/evaluationPhase/criteriaSupplierInput/pricesSupplierInputSpec.js`) tests `shouldShowCriteriaAttachmentSection` of `PricesSupplierInputController`. It loads only `module('controllers')`, stubs every collaborator with `$provide.value(...)` (`Alerts`, `Procurements`, `ServerSettings`, `$translate`, `$uibModal`, ...), seeds `$rootScope` (`currentUser`, `currentProcurement`, helper functions) and instantiates the controller with `$controller(...)`. This is the pattern to copy for new specs.

### How Karma is Configured

**Unit (karma.conf.js):**
- Loads: Angular core, angular-mocks, angular-resource, angular-cookies, angular-sanitize, angular-route (from `app/bower_components/`) — note `angular-cookies` is not in `bower.json`, so that pattern matches nothing
- Loads all app scripts: `app/scripts/*.js` and `app/scripts/**/*.js`
- Loads: `test/mock/**/*.js` and `test/spec/**/*.js`
- Browser: Chrome (not PhantomJS)
- `autoWatch: false`, `singleRun: false` (but overridden to `singleRun: true` in Gruntfile task config)
- Port: 8080

**E2E (karma-e2e.conf.js):**
- Framework: `ng-scenario`
- Only loads `test/e2e/**/*.js`
- No proxy configuration (commented out)
- The e2e runner HTML at `test/runner.html` references `vendor/angular-scenario.js` which does not exist at that path

### Mocking Approach

The `angular-mocks` package (Bower devDependency) is loaded in `karma.conf.js`. The working pattern (from `pricesSupplierInputSpec.js`) is:

```javascript
beforeEach(module('controllers'));  // load only the controllers module

beforeEach(module(function ($provide) {
    $provide.value('Alerts', { error: angular.noop, info: angular.noop });
    // ...stub every injected service the controller uses
}));

beforeEach(inject(function ($controller, $rootScope) {
    $scope = $rootScope.$new();
    $controller('ControllerName', { $scope: $scope });
}));
```

No shared mock files exist — stubs are inline per spec. The `test/mock/` directory is referenced in Karma config but absent.

### JSHint for Tests

Test files use a separate JSHint config at `publicERANET-client/test/.jshintrc` which adds these globals (all set `false` = read-only):
- Jasmine globals: `describe`, `it`, `expect`, `beforeEach`, `afterEach`, `jasmine`, `spyOn`
- Angular globals: `inject`, `angular`, `browser`
- Setup hooks: `before`, `after`

### CI Configuration

**File:** `publicERANET-client/.travis.yml`

```yaml
language: node_js
node_js:
  - '0.8'
  - '0.10'
before_script:
  - 'npm install -g bower grunt-cli'
  - 'bower install'
```

- Tests Node.js 0.8 and 0.10 (severely outdated — both EOL)
- Does **not** include a `script:` section, so no test command runs on CI
- No browser installation step (Chrome required but not installed in CI)
- Travis CI configuration is effectively non-functional

---

## Server Testing (Java / Maven)

### Test Infrastructure

**Build tool:** Maven 3 with `maven-compiler-plugin` 3.1 (Java source/target 1.8)

**Test directory:** `publicERANET-server/src/test/java/` — **directory exists but contains no files** (0 test classes)

Test dependencies in `publicERANET-server/pom.xml`:
- `junit:junit` **4.6**, `<scope>test</scope>` — declared but unused
- No Mockito dependency
- No Arquillian dependency
- No explicit `maven-surefire-plugin` configuration (Maven's default surefire would run, finding nothing)

**Conclusion: Zero server-side tests exist. Only an old JUnit 4 dependency is declared.**

The server is a single Maven module (no `eranet-domain` / `public-eranet` sub-modules in this checkout).

---

## What Needs to Be Established Before Testing Can Be Done

### Client (AngularJS)

1. Update `test/spec/controllers/main.js` to reference `eranetPublic` (not `yoemanTestApp`)
2. Install Karma CLI and Chrome (or switch to `PhantomJS` or `ChromeHeadless` for CI)
3. `angular-mocks` is already a Bower devDependency — verify it resolves from `bower_components/angular-mocks/`; drop or add `angular-cookies` in `karma.conf.js`
4. Optionally create `test/mock/` files for commonly stubbed services
5. Minimal skeleton (for a fuller example with stubs, see `pricesSupplierInputSpec.js`):

```javascript
'use strict';

describe('Controller: CompanyProfileController', function () {

  beforeEach(module('eranetPublic'));

  var CompanyProfileController, scope, rootScope;

  beforeEach(inject(function ($controller, $rootScope) {
    rootScope = $rootScope;
    scope = $rootScope.$new();
    CompanyProfileController = $controller('CompanyProfileController', {
      $scope: scope
    });
  }));

  it('should define shouldShowTabs', function () {
    expect(typeof scope.shouldShowTabs).toBe('function');
  });
});
```

### Server (Java)

1. Upgrade the declared JUnit 4.6 (or move to JUnit 5) in `pom.xml`
2. Add Mockito for mocking EJB/CDI injection points
3. Add Arquillian if integration/container tests are needed (given `@Stateless` EJBs)
4. Add `maven-surefire-plugin` configuration if custom test patterns required

---

## Coverage

**Client:** No coverage configuration exists. `karma-coverage` plugin is not installed.

**Server:** No coverage configuration exists. JaCoCo or equivalent is not in `pom.xml`.

No coverage requirements are enforced anywhere in the build.

---

*Testing analysis: 2026-11-28 (re-verified for ZSSK)*
