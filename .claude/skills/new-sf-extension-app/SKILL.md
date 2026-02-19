---
name: new-sf-extension-app
description: Generate SAP SuccessFactors extension apps using a proven reference architecture. Use this skill whenever the user asks to create a new SAP SuccessFactors (SF) extension app, BTP UI5 app connecting to SF OData, or any app that queries SF entities like EmpJob, User, EmpEmployment, FOCompany, FODepartment. Trigger when the user mentions "SF extension app", "SuccessFactors app", "sf extension", or wants a TypeScript UI5 app that connects to SuccessFactors OData.
---

# New SF Extension App Skill

Generate a complete, production-ready SAP SuccessFactors Extension App based on the **active-employees** reference architecture. The app uses SAPUI5 + TypeScript, runs on BTP Cloud Foundry with an SAP Approuter, and connects to SuccessFactors OData v2 endpoints.

---

## Reference Architecture Overview

Every SF extension app produced by this skill replicates the following structure exactly:

```
{app-id}/
├── .gitignore
├── mta.yaml                          # MTA deployment descriptor
├── package.json                      # Root build scripts
├── tsconfig.json                     # TypeScript config (root)
├── approuter/
│   ├── package.json                  # Approuter dependency
│   ├── xs-app.json                   # Route config (SF OAuth destinations)
│   └── default-env.json              # Local env (not committed)
├── security/
│   └── xs-security.json              # XSUAA scopes, roles, role-collections
└── uimodule/
    ├── tsconfig.json
    ├── ui5.yaml                      # UI5 tooling config (live + cf destination)
    ├── ui5_mock.yaml                 # UI5 tooling config (mock server)
    └── webapp/
        ├── index.html
        ├── index.ts
        ├── Component.ts
        ├── manifest.json
        ├── css/style.css
        ├── i18n/i18n.properties
        ├── model/formatter.ts
        ├── controller/
        │   ├── App.controller.ts
        │   ├── Home.controller.ts    # List/search/filter view
        │   └── Detail.controller.ts # Detail view with nav back
        ├── view/
        │   ├── App.view.xml
        │   ├── Home.view.xml         # Table + IconTabBar filter
        │   └── Detail.view.xml       # ObjectHeader + IconTabBar sections
        ├── localService/
        │   └── sf/
        │       ├── mockmetadata.xml  # OData metadata for mock server
        │       └── mockdata/         # JSON files per entity set
        └── test/                     # QUnit test scaffolding
```

---

## Step-by-Step Generation Process

### 1. Gather Requirements

Before writing any files, ask the user for (or infer from context):

| Parameter | Example | Used In |
|-----------|---------|---------|
| **App ID** (dot-notation) | `com.epiuse.active.employees` | `manifest.json`, `package.json`, `mta.yaml`, namespaces |
| **App name** (kebab-case) | `active-employees` | MTA module names, route URLs, XSUAA app name |
| **App title** | `Active Employee Overview` | `i18n.properties`, `index.html`, `manifest.json` |
| **Primary SF entity** | `EmpJob` | Table binding, OData path, mock data |
| **SF entities to expand** | `employmentNav,userNav` | `expand` parameters in manifest + controllers |
| **Columns / fields to display** | userId, firstName, company... | Table columns, Detail form fields |
| **Filters** | Company (FOCompany), Department (FODepartment) | ComboBox filters, `_applyFilters()` |
| **Default OData filters** | `emplStatus EQ 4595`, `effectiveLatestChange EQ true` | Initial table binding filters + `_applyFilters()` |
| **SF API base URL** | `https://api55preview.sapsf.eu/odata/v2` | `ui5.yaml` destinations |
| **Identity provider** | `httpssalesdemo.successfactors.eusfid` | `xs-app.json` routes |
| **CF org** (for route) | `epiuse-dev` | Used in `mta.yaml` route pattern |
| **Author** | `EPI-USE` | `package.json` |

If the user doesn't provide all values, use sensible defaults based on the reference app and clearly note what was assumed.

---

### 2. Generate All Files

Generate **every file** in the structure above. Never skip files. Use the templates below, substituting parameters.

#### Key Generation Rules

- **Namespace**: The dot-notation App ID is used as the UI5 namespace everywhere (e.g. `active.employees`).
- **Kebab name**: Used for MTA module names, XSUAA `xsappname`, CF routes, and npm package names.
- **TypeScript throughout**: All controllers, Component, formatter, mockserver, and index files use `.ts`.
- **No separate CSS file logic** beyond the `css/style.css` stub — keep it minimal.
- **Two OData models**: `sfService` at `/api/sf` (default model `""`) and `sfapiService` at `/api/wf` (named `wfModel`). Both point to the same SF endpoint. Both get a MockServer in `mockserver.ts`.
- **Two UI5 yaml files**: `ui5.yaml` (includes `ui5-middleware-cfdestination`) and `ui5_mock.yaml` (no CF destination middleware).
- **Routing**: Always two routes — `home` (pattern `""`) and `detail` (pattern `"detail/{detailPath}"`).
- **Detail binding**: Uses `window.encodeURIComponent` / `window.decodeURIComponent` on the binding context path.

---

### 3. File Templates

#### `.gitignore`
```
node_modules/
dist/
approuter/uimodule/
mta_archives/
default-env.json
*.mtar
```

#### `mta.yaml`
```yaml
ID: {app-id-dots-as-dots}
_schema-version: 3.2.0
version: 1.0.0
parameters:
  enable-parallel-deployments: true
modules:
  - name: {app-kebab}-app
    type: nodejs
    path: approuter
    parameters:
      disk-quota: 512M
      memory: 256M
      buildpack: nodejs_buildpack
      stack: cflinuxfs4
      routes:
        - route: {app-kebab}-${org}.${default-domain}
    properties:
      SESSION_TIMEOUT: 20
      destinations: # set in mta extension
    requires:
      - name: {app-kebab}-destination
      - name: {app-kebab}-xsuaa
    build-parameters:
      builder: custom
      commands:
        - npm install
        - npm run build:ui --prefix ..
resources:
  - name: {app-kebab}-destination
    type: org.cloudfoundry.managed-service
    parameters:
      service-plan: lite
      service: destination
      config:
        HTML5Runtime_enabled: true
        version: 1.0.0
  - name: {app-kebab}-xsuaa
    type: org.cloudfoundry.managed-service
    parameters:
      path: security/xs-security.json
      service: xsuaa
      service-plan: application
```

#### `package.json` (root)
```json
{
  "name": "{app-id-dots}",
  "version": "1.0.0",
  "author": "{author}",
  "description": "{app-title}",
  "private": true,
  "scripts": {
    "------RUN LOCALLY------": "Run app locally. NOTE: Requires CF login and env set because approuter connects to CF services",
    "buildnrun": "run-s build:ui && cd approuter && npm start; cd ..",
    "start": "ui5 serve --config=uimodule/ui5.yaml --open index.html",
    "------RUN MOCKSERVER------": "Run app locally with mock data. Bypasses approuter, reads UI module files directly",
    "startMock": "ui5 serve --config=uimodule/ui5_mock.yaml --open test/mockServer.html",
    "------BUILD------": "Build commands",
    "build": "ui5 build --all --clean-dest",
    "build:mta": "mbt build -p=cf",
    "build:ui": "run-s build:uimodule",
    "build:uimodule": "ui5 build --config=uimodule/ui5.yaml --all --clean-dest --dest approuter/uimodule/webapp",
    "------DEPLOY------": "Deployment commands",
    "deploy": "run-s build:mta deploy:cf",
    "deploy:cf": "cross-var cf deploy mta_archives/{app-id-file-safe}_$npm_package_version.mtar"
  },
  "devDependencies": {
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
}
```

#### `tsconfig.json` (root)
```json
{
  "compilerOptions": {
    "target": "es2023",
    "module": "es2022",
    "moduleResolution": "node",
    "skipLibCheck": true,
    "allowJs": true,
    "strict": true,
    "strictNullChecks": false,
    "strictPropertyInitialization": false,
    "rootDir": "./uimodule/webapp",
    "baseUrl": "./",
    "paths": {
      "{namespace-slash}/*": ["./uimodule/webapp/*"]
    },
    "types": ["@sapui5/types"]
  },
  "include": ["./uimodule/webapp/**/*"],
  "exclude": ["node_modules"]
}
```
> `{namespace-slash}` = app ID with dots replaced by slashes, e.g. `active/employees`

#### `approuter/package.json`
```json
{
  "name": "{app-id-dots}",
  "version": "0.0.1",
  "author": "{author}",
  "description": "{app-title} - App Router",
  "engines": {
    "node": "^22.13.0"
  },
  "scripts": {
    "start": "node node_modules/@sap/approuter/approuter.js",
    "env": "run-s env-plugin env-set",
    "env-plugin": "cf install-plugin DefaultEnv -f",
    "env-set": "cf default-env {app-kebab}-app"
  },
  "dependencies": {
    "@sap/approuter": "^20.8.4"
  }
}
```

#### `approuter/xs-app.json`
```json
{
  "welcomeFile": "uimodule/index.html",
  "authenticationMethod": "route",
  "logout": {
    "logoutEndpoint": "/do/logout"
  },
  "routes": [
    {
      "source": "^/api/sf/(.*)$",
      "target": "$1",
      "destination": "SF_OAuth",
      "csrfProtection": false,
      "identityProvider": "{identity-provider}"
    },
    {
      "source": "^/api/wf/(.*)$",
      "target": "$1",
      "destination": "SF_OAuth_API",
      "csrfProtection": false,
      "identityProvider": "{identity-provider}"
    },
    {
      "source": "^/uimodule/(.*)$",
      "target": "$1",
      "localDir": "uimodule/webapp",
      "identityProvider": "{identity-provider}"
    },
    {
      "source": "^/services/userapi/currentUser$",
      "target": "/currentUser",
      "service": "sap-approuter-userapi"
    }
  ]
}
```

#### `security/xs-security.json`
```json
{
  "xsappname": "{app-kebab}-app",
  "tenant-mode": "dedicated",
  "scopes": [
    {
      "name": "$XSAPPNAME.read",
      "description": "With this scope, users can access the {app-title}."
    }
  ],
  "role-templates": [
    {
      "name": "{app-kebab}",
      "description": "{app-title} Role",
      "scope-references": [
        "$XSAPPNAME.read"
      ]
    }
  ],
  "role-collections": [
    {
      "name": "{app-kebab}",
      "description": "{app-title} User",
      "role-template-references": [
        "$XSAPPNAME.Viewer"
      ]
    }
  ],
  "oauth2-configuration": {
    "redirect-uris": [
      "https://**.hana.ondemand.com/**",
      "https://**.applicationstudio.cloud.sap/**",
      "http://localhost:5000/login/callback",
      "http://localhost:5000",
      "http://localhost:5000/**",
      "http://localhost:5000/*",
      "localhost:5000",
      "https://accounts.sap.com/**"
    ]
  }
}
```

#### `uimodule/ui5.yaml`
```yaml
specVersion: '3.0'
metadata:
  name: "{app-kebab}-app"
type: application
resources:
  configuration:
    paths:
      webapp: uimodule/webapp
framework:
  name: SAPUI5
  version: "1.142.1"
  libraries:
    - name: sap.m
    - name: sap.ui.core
    - name: themelib_sap_horizon
builder:
  customTasks:
  - name: ui5-tooling-modules-task
    afterTask: replaceVersion
    configuration:
      addToNamespace: true
  - name: ui5-tooling-transpile-task
    afterTask: ui5-tooling-modules-task
server:
  customMiddleware:
  - name: ui5-tooling-transpile-middleware
    afterMiddleware: compression
  - name: ui5-middleware-serveframework
    afterMiddleware: compression
  - name: ui5-middleware-cfdestination
    afterMiddleware: compression
    configuration:
      allowServices: true
      debug: true
      port: 1091
      xsappJson: ../approuter/xs-app.json
      destinations:
        - name: "SF_OAuth"
          url: "{sf-api-base-url}"
        - name: "SF_OAuth_API"
          url: "{sf-api-base-url}"
```

#### `uimodule/ui5_mock.yaml`
Same as `ui5.yaml` but **omit** the `ui5-middleware-cfdestination` block entirely.

#### `uimodule/tsconfig.json`
```json
{
  "compilerOptions": {
    "target": "es2023",
    "module": "es2022",
    "moduleResolution": "node",
    "skipLibCheck": true,
    "allowJs": true,
    "strict": true,
    "strictNullChecks": false,
    "strictPropertyInitialization": false,
    "rootDir": "./webapp",
    "baseUrl": "./",
    "paths": {
      "{namespace-slash}/*": ["./webapp/*"]
    },
    "types": ["@sapui5/types"]
  },
  "include": ["./webapp/**/*"]
}
```

#### `uimodule/webapp/index.html`
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>{app-title}</title>
  <script
    id="sap-ui-bootstrap"
    src="resources/sap-ui-core.js"
    data-sap-ui-theme="sap_horizon"
    data-sap-ui-compat-version="edge"
    data-sap-ui-async="true"
    data-sap-ui-on-init="module:sap/ui/core/ComponentSupport"
    data-sap-ui-resource-roots='{
      "{namespace-dots}": "./"
    }'>
  </script>
</head>
<body class="sapUiBody" id="content">
  <div data-sap-ui-component data-name="{namespace-dots}" data-id="container" data-settings='{"id" : "{app-kebab"}'></div>
</body>
</html>
```

#### `uimodule/webapp/Component.ts`
```typescript
import UIComponent from "sap/ui/core/UIComponent";
import JSONModel from "sap/ui/model/json/JSONModel";
import Device from "sap/ui/Device";

/**
 * @namespace {namespace-dots}
 */
export default class Component extends UIComponent {
    public static metadata = {
        "interfaces": ["sap.ui.core.IAsyncContentCreation"],
        "manifest": "json"
    };
    init(): void {
        super.init();
        const deviceModel = new JSONModel(Device);
        deviceModel.setDefaultBindingMode("OneWay");
        this.setModel(deviceModel, "device");
        this.getRouter().initialize();
    };
    getContentDensityClass(): string {
        return Device.support.touch ? "sapUiSizeCozy" : "sapUiSizeCompact";
    }
};
```

#### `uimodule/webapp/manifest.json`

Key fields:
- `sap.app.id`: `{namespace-dots}`
- `dataSources`: two entries — `sfService` at `/api/sf` and `sfapiService` at `/api/wf`, both OData v2
- `sap.ui5.models`: `""` (default, bound to sfService) and `wfModel` (bound to sfapiService)
- Routing: `home` (pattern `""`) and `detail` (pattern `"detail/{detailPath}"`)
- rootView: `{namespace-dots}.view.App`

#### `uimodule/webapp/controller/App.controller.ts`
```typescript
import Controller from "sap/ui/core/mvc/Controller";
import Component from "../Component";

/**
 * @namespace {namespace-dots}.controller
 */
export default class App extends Controller {
    onInit(): void {
        this.getView().addStyleClass((this.getOwnerComponent() as Component).getContentDensityClass())
    }
};
```

#### `uimodule/webapp/controller/Home.controller.ts`

This controller must:
- Import: `Controller`, `JSONModel`, `SearchField$SearchEvent`, `Filter`, `FilterOperator`, `ListBinding`, `Event`, `ColumnListItem`, `UIComponent`, `ComboBox`
- `onInit()`: set a `view` JSONModel (can include currency or app-specific defaults)
- `onSearch(event)`: calls `_applyFilters()`
- `onFilterChange()`: calls `_applyFilters()`
- `_applyFilters()` (private): builds array of base filters from the user's default filter spec, reads ComboBox values for each filter entity, reads SearchField query and creates an `OR` filter across searchable string fields, applies combined `AND` filter to the table binding
- `onPress(event)`: navigates to `detail` route using `encodeURIComponent` on the binding context path

#### `uimodule/webapp/controller/Detail.controller.ts`
```typescript
import Controller from "sap/ui/core/mvc/Controller";
import { Route$PatternMatchedEvent } from "sap/ui/core/routing/Route";
import History from "sap/ui/core/routing/History";
import UIComponent from "sap/ui/core/UIComponent";

/**
 * @namespace {namespace-dots}.controller
 */
export default class Detail extends Controller {
    onInit(): void {
        const router = UIComponent.getRouterFor(this);
        router.getRoute("detail").attachPatternMatched(this.onObjectMatched, this);
    }
    onObjectMatched(event: Route$PatternMatchedEvent): void {
        this.getView().bindElement({
            path: "/" + window.decodeURIComponent((event.getParameter("arguments") as any).detailPath),
            parameters: {
                expand: "{expand-string}"   // e.g. "employmentNav,userNav"
            }
        });
    }
    onNavBack(): void {
        const history = History.getInstance();
        const previousHash = history.getPreviousHash();
        if (previousHash !== undefined) {
            window.history.go(-1);
        } else {
            const router = UIComponent.getRouterFor(this);
            router.navTo("home", {}, true);
        }
    }
};
```

#### `uimodule/webapp/view/App.view.xml`
```xml
<mvc:View
  controllerName="{namespace-dots}.controller.App"
  xmlns="sap.m"
  xmlns:mvc="sap.ui.core.mvc"
  displayBlock="true">
  <Shell>
    <App class="myApp" id="app"/>
  </Shell>
</mvc:View>
```

#### `uimodule/webapp/view/Home.view.xml`

Structure:
1. `<Page>` with `title="{i18n>homePageTitle}"`
2. Inside `<content>`:
   - `<IconTabBar>` containing one `<IconTabFilter>` (icon `sap-icon://filter`, text from i18n) wrapping an `<HBox>` of `<VBox>`-wrapped `<ComboBox>` filters (one per filter entity) plus a `<SearchField>`
   - `<Table>` bound to `/{PrimaryEntity}` with `expand`, initial filters from default filter spec, `growing="true"`, `growingThreshold="20"` 
   - Table has a `<headerToolbar>` with `<Title>`, appropriate `<columns>`, and `<ColumnListItem type="Navigation" press=".onPress">` with `<cells>` for each display field

#### `uimodule/webapp/view/Detail.view.xml`

Structure:
1. `<Page>` with `showNavButton="true"` and `navButtonPress=".onNavBack"`
2. `<ObjectHeader>` showing primary name fields and ID
3. `<IconTabBar>` with one `<IconTabFilter>` per logical section (Personal Info, Employment Info, Job Info — or adapted to the app domain)
4. Each section uses `<f:SimpleForm layout="ResponsiveGridLayout">` with label/value pairs

#### `uimodule/webapp/model/formatter.ts`
Keep the standard `statusText` formatter. Adapt status codes to the app domain if needed.

#### `uimodule/webapp/i18n/i18n.properties`
Include keys for: app title/description, page titles, all table column headers, filter labels, search placeholder, filter bar header, detail page section names, all label fields shown in detail view, status values, no-data text, and table title.

#### `uimodule/webapp/localService/mockserver.ts`
Start **two** MockServers: one for `/api/sf/` and one for `/api/wf/`, both simulating from `localService/sf/mockmetadata.xml`.

#### `uimodule/webapp/localService/sf/mockmetadata.xml`
OData EDMX metadata file defining all entity types used. Must match the fields displayed and navigated in the app. Key entity types typically needed:
- `EmpJob` (primary, with navigation to `employmentNav` and `userNav`)
- `EmpEmployment`
- `User`
- `FOCompany`
- `FODepartment`

Include `EntityContainer`, `EntitySet`, `EntityType`, `Association`, and `AssociationSet` definitions.

#### `uimodule/webapp/localService/sf/mockdata/*.json`
One JSON file per EntitySet name (e.g. `EmpJob.json`, `User.json`, `EmpEmployment.json`, `FOCompany.json`, `FODepartment.json`). Each file is an array of realistic sample objects. Include at least 5 records for the primary entity. Dates use the OData `/Date(timestamp)/` format.

---

### 4. Output

After generating all files, provide:
1. The complete directory tree
2. All file contents
3. A quick-start section:
   - How to run with mock data: `npm run startMock`
   - How to run with live SF data (requires CF login + default-env): `npm start`
   - How to build and deploy: `npm run deploy`
4. A note on what to configure before deploying (SF API URL, identity provider, CF destinations)

---

## Important Conventions

- **Never use JavaScript** — all code files are TypeScript (`.ts`)
- **Always generate complete files** — no placeholders like `// TODO implement`
- **Namespace consistency**: the dot-notation namespace must be used identically in manifest.json, index.html, Component.ts, controller `@namespace` JSDoc comments, and view `controllerName` attributes
- **Two mock servers always**: even if the app only uses `sfService` today, scaffold both so the pattern is consistent
- **Mock data must be realistic**: use plausible employee IDs, names, departments, and dates
- **OData date format**: `/Date(milliseconds)/` — e.g. `"/Date(1548979200000)/"`
- **emplStatus for active employees**: `4595` (not `4600` which is terminated)
- **effectiveLatestChange**: always filter `EQ true` for latest job record
