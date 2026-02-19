---
name: new-sapui5-mta-app
description: Generate SAPUI5 MTA applications using a proven reference architecture. Use this skill whenever the user asks to create a new SAPUI5 app, MTA app, SAP Fiori app, BTP UI5 app, or any SAP Cloud Foundry frontend application. Also trigger when the user mentions SAPUI5, SAP UI5, Fiori, BTP app, MTA project, or wants a TypeScript UI5 app that connects to SuccessFactors OData. Even if they just say "create an app" in the context of SAP/SF/BTP development, use this skill.
---

# SAPUI5 MTA App Generator

Generate production-ready SAPUI5 MTA applications with TypeScript, SuccessFactors OData integration, mock server support, and SAP BTP Cloud Foundry deployment.

## When to Use

Use this skill when the user wants to:
- Create a new SAPUI5 / SAP Fiori application
- Scaffold an MTA project targeting SAP BTP Cloud Foundry
- Build a TypeScript UI5 app consuming SuccessFactors OData services
- Create any SAP frontend application with approuter + XSUAA authentication

## Architecture Overview

Every generated app follows this structure:

```
{project-name}/
├── package.json              # Root: build scripts, dev dependencies
├── tsconfig.json             # Root TypeScript config
├── mta.yaml                  # MTA deployment descriptor
├── approuter/
│   ├── package.json          # Approuter: @sap/approuter dependency
│   └── xs-app.json           # Route definitions (SF OData, static files, user API)
├── security/
│   └── xs-security.json      # XSUAA security config (scopes, roles, OAuth)
└── uimodule/
    ├── ui5.yaml              # UI5 build config (production with CF destination middleware)
    ├── ui5_mock.yaml          # UI5 mock config (local dev with mock server)
    ├── tsconfig.json          # UI module TypeScript config
    └── webapp/
        ├── manifest.json      # UI5 app descriptor (data sources, models, routing)
        ├── Component.ts       # Root UI5 component
        ├── index.html         # Entry point (local UI5 resources)
        ├── index.ts           # ComponentContainer bootstrap
        ├── index-cdn.html     # Entry point (CDN UI5 resources)
        ├── css/style.css      # Custom styles
        ├── i18n/i18n.properties  # Internationalization texts
        ├── model/formatter.ts # Formatters
        ├── view/*.view.xml    # XML views
        ├── controller/*.controller.ts  # TypeScript controllers
        ├── localService/
        │   ├── mockserver.ts  # Mock server initialization
        │   └── sf/
        │       ├── metadata.xml     # OData metadata for SF entities
        │       └── mockdata/*.json  # Mock data files per entity
        └── test/
            ├── mockServer.html       # Mock server test page
            ├── mockServer-cdn.html   # Mock server test page (CDN)
            ├── initMockServer.ts     # Mock server init module
            ├── testsuite.qunit.html  # QUnit test suite
            ├── testsuite.qunit.ts
            ├── testsuite.cdn.qunit.html
            ├── testsuite.cdn.qunit.ts
            ├── Test.qunit.html
            ├── Test.cdn.qunit.html
            └── unit/
                ├── unitTests.qunit.ts
                └── model/formatter.ts
```

## Step-by-Step Generation Process

### Step 1: Gather Requirements

Before generating, determine from the user:
1. **App name** — used for project folder, MTA ID, namespace (e.g. `employee.leave`)
2. **App title** — human-readable title for the app (e.g. "Employee Leave Management")
3. **SuccessFactors entities** — which SF OData entities the app needs (e.g. PerPersonal, EmpEmployment, EmpJob). Read `references/sf-entities.md` for a reference of common SF entities.
4. **Views and pages** — what pages/views the app should have (e.g. list page, detail page)

### Step 2: Generate the Project

Read `references/file-templates.md` for the complete file templates. Use these templates as the foundation, customizing:

- **Namespace**: Replace `employee.loans` with the new app namespace (e.g. `employee.leave`)
- **App ID / MTA ID**: Derive from namespace (e.g. `employee.leave` → MTA ID `employee.leave`)
- **Routes in xs-app.json**: Keep the SF OData routes (`/api/sf` and `/api/wf`). Remove the Java route unless explicitly needed.
- **Data sources in manifest.json**: Use `sfService` as the default model. Remove `javaapiService` unless explicitly needed.
- **SF metadata.xml**: Add EntityTypes for all required SF entities with their properties
- **Mock data JSON files**: Generate realistic mock data for each entity (5-10 records)
- **Views and controllers**: Create based on the user's requirements
- **i18n texts**: Add appropriate translations

### Step 3: Key Conventions

Follow these conventions strictly:

**TypeScript everywhere** — All controllers, Component, formatters, test files, and mock server use `.ts` extension.

**Namespace pattern** — Use dot notation like `employee.leave`. This namespace is used:
- In `manifest.json` → `sap.app.id`
- In `tsconfig.json` → `paths` mapping
- In `Component.ts` → `@namespace` JSDoc comment
- In views → `controllerName` attribute
- In `index.html` → `data-sap-ui-resource-roots`
- In `ui5.yaml` → `metadata.name` (but use hyphens: `leave-app`)

**SuccessFactors as primary data source** — The default model (`""`) in manifest.json should bind to `sfService`. This is the primary OData source for SF entities.

**Two SF OData services**:
- `sfService` (route `/api/sf`) — Main read/write OData service
- `sfapiService` (route `/api/wf`) — Secondary SF API service (workflow, etc.)
Both point to the same SF OData endpoint but via different BTP destinations.

**Mock server** — Always generate a working mock server with:
- `localService/mockserver.ts` that creates MockServer instances for each data source
- `localService/sf/metadata.xml` with proper OData V2 EDMX for all entities
- `localService/sf/mockdata/{EntityName}.json` with realistic data for each entity
- Mock server HTML pages in `test/` folder

**UI5 version** — Use `1.142.1` consistently across ui5.yaml, CDN HTML files, and framework config.

**SAPUI5 framework** — Use `SAPUI5` (not OpenUI5). Libraries: `sap.m`, `sap.ui.core`, `themelib_sap_horizon`.

**Theme** — Use `sap_horizon`.

**Build tooling** — Always include these dev dependencies:
```json
{
  "@sapui5/types": "^1.142.1",
  "@ui5/cli": "^4.0.34",
  "cross-var": "^1.1.0",
  "mbt": "^1.2.34",
  "npm-run-all": "^4.1.5",
  "typescript": "^5.9.3",
  "ui5-middleware-cfdestination": "^3.3.11",
  "ui5-middleware-serveframework": "^3.7.0",
  "ui5-task-zipper": "^3.5.0",
  "ui5-tooling-modules": "^3.34.0",
  "ui5-tooling-transpile": "^3.9.2"
}
```

**Approuter** — Node.js ^22.13.0, `@sap/approuter` ^20.8.4.

**CF stack** — Use `cflinuxfs4`.

### Step 4: Deliver Output

Generate all files as a complete project directory that the user can download. Place the output in `/mnt/user-data/outputs/{project-name}/`.

## Reference Files

For complete file templates and SF entity reference, read:
- `references/file-templates.md` — Complete template for every file in the project
- `references/sf-entities.md` — Common SuccessFactors OData entity definitions
