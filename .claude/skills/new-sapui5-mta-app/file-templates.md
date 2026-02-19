# File Templates Reference

This document contains the complete template for every file in a generated SAPUI5 MTA project. Placeholders use `{PLACEHOLDER}` syntax.

## Placeholder Legend

| Placeholder | Example | Description |
|---|---|---|
| `{APP_NAMESPACE}` | `employee.leave` | Dot-separated namespace |
| `{APP_NAMESPACE_PATH}` | `employee/leave` | Slash-separated namespace (for paths) |
| `{APP_NAME_HYPHEN}` | `leave-app` | Hyphenated name for ui5.yaml metadata |
| `{MTA_ID}` | `employee.leave` | MTA project ID |
| `{APP_TITLE}` | `Employee Leave Management` | Human-readable title |
| `{APP_DESCRIPTION}` | `Employee Leave Management App` | Description |
| `{CF_ROUTE_PREFIX}` | `leave` | Short name for CF route |
| `{XSAPPNAME}` | `leave-app` | XSUAA app name |

---

## Root: package.json

```json
{
  "name": "com.epiuse.{APP_NAMESPACE}",
  "version": "1.0.0",
  "author": "EPI-USE",
  "description": "{APP_DESCRIPTION}",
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
    "deploy:cf": "cross-var cf deploy mta_archives/{MTA_ID}_$npm_package_version.mtar"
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

---

## Root: tsconfig.json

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
      "{APP_NAMESPACE}/*": ["./uimodule/webapp/*"]
    },
    "types": ["@sapui5/types"]
  },
  "include": ["./uimodule/webapp/**/*"],
  "exclude": ["node_modules"]
}
```

---

## Root: mta.yaml

```yaml
ID: {MTA_ID}
_schema-version: 3.2.0
version: 1.0.0
parameters:
  enable-parallel-deployments: true
modules:
  - name: {APP_NAME_HYPHEN}
    type: nodejs
    path: approuter
    parameters:
      disk-quota: 512M
      memory: 256M
      buildpack: nodejs_buildpack
      stack: cflinuxfs4
      routes:
        - route: {CF_ROUTE_PREFIX}-${org}.${default-domain}
    properties:
      SESSION_TIMEOUT: 20
      destinations: # set in mta extension
    requires:
      - name: {CF_ROUTE_PREFIX}-destination
      - name: {CF_ROUTE_PREFIX}-xsuaa
    build-parameters:
      builder: custom
      commands:
        - npm install
        - npm run build:ui --prefix ..
resources:
  - name: {CF_ROUTE_PREFIX}-destination
    type: org.cloudfoundry.managed-service
    parameters:
      service-plan: lite
      service: destination
      config:
        HTML5Runtime_enabled: true
        version: 1.0.0
  - name: {CF_ROUTE_PREFIX}-xsuaa
    type: org.cloudfoundry.managed-service
    parameters:
      path: security/xs-security.json
      service: xsuaa
      service-plan: application-e
```

---

## Root: .gitignore

```
node_modules/
dist/
approuter/uimodule/
mta_archives/
default-env.json
*.mtar
```

---

## approuter/package.json

```json
{
  "name": "com.epiuse.{APP_NAMESPACE}",
  "version": "0.0.1",
  "author": "EPI-USE",
  "description": "{APP_DESCRIPTION} - App Router",
  "engines": {
    "node": "^22.13.0"
  },
  "scripts": {
    "start": "node node_modules/@sap/approuter/approuter.js",
    "env": "run-s env-plugin env-set",
    "env-plugin": "cf install-plugin DefaultEnv -f",
    "env-set": "cf default-env {APP_NAME_HYPHEN}"
  },
  "dependencies": {
    "@sap/approuter": "^20.8.4"
  }
}
```

---

## approuter/xs-app.json

This defines the routing. Customize routes based on requirements. Always keep the SF OData routes and static file/user API routes.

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
      "identityProvider": "httpssalesdemo.successfactors.eusfid"
    },
    {
      "source": "^/api/wf/(.*)$",
      "target": "$1",
      "destination": "SF_OAuth_API",
      "csrfProtection": false,
      "identityProvider": "httpssalesdemo.successfactors.eusfid"
    },
    {
      "source": "^/uimodule/(.*)$",
      "target": "$1",
      "localDir": "uimodule/webapp"
    },
    {
      "source": "^/services/userapi/currentUser$",
      "target": "/currentUser",
      "service": "sap-approuter-userapi"
    }
  ]
}
```

---

## security/xs-security.json

```json
{
  "xsappname": "{XSAPPNAME}",
  "tenant-mode": "dedicated",
  "scopes": [
    {
      "name": "$XSAPPNAME.read",
      "description": "With this scope, users can access the {APP_TITLE}."
    }
  ],
  "role-templates": [
    {
      "name": "{CF_ROUTE_PREFIX}",
      "description": "{APP_TITLE} Role",
      "scope-references": [
        "$XSAPPNAME.read"
      ]
    }
  ],
  "role-collections": [
    {
      "name": "{CF_ROUTE_PREFIX}",
      "description": "{APP_TITLE} User",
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

---

## uimodule/ui5.yaml

```yaml
specVersion: '3.0'
metadata:
  name: "{APP_NAME_HYPHEN}"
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
          url: "https://api55preview.sapsf.eu/odata/v2"
        - name: "SF_OAuth_API"
          url: "https://api55preview.sapsf.eu/odata/v2"
```

---

## uimodule/ui5_mock.yaml

```yaml
specVersion: '3.0'
metadata:
  name: "{APP_NAME_HYPHEN}"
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
```

---

## uimodule/tsconfig.json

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
      "{APP_NAMESPACE}/*": ["./webapp/*"]
    },
    "types": ["@sapui5/types"]
  },
  "include": ["./webapp/**/*"]
}
```

---

## webapp/manifest.json

The manifest defines data sources, models, routing, and app metadata. Customize based on requirements.

**Key rules:**
- The default model (`""`) should bind to `sfService` (the SuccessFactors OData source)
- The `wfModel` binds to `sfapiService` for workflow/secondary SF API access
- Only add `javaapiService`/`javaModel` if the user explicitly requests a custom Java backend
- Data sources define `localUri` pointing to the mock server metadata files
- Routing config maps URL patterns to views

```json
{
  "_version": "1.60.0",
  "sap.app": {
    "id": "{APP_NAMESPACE}",
    "type": "application",
    "i18n": {
      "bundleName": "{APP_NAMESPACE}.i18n.i18n",
      "supportedLocales": [""],
      "fallbackLocale": ""
    },
    "title": "{{appTitle}}",
    "description": "{{appDescription}}",
    "applicationVersion": {
      "version": "1.0.0"
    },
    "dataSources": {
      "sfService": {
        "uri": "/api/sf",
        "type": "OData",
        "settings": {
          "odataVersion": "2.0",
          "localUri": "localService/sf/metadata.xml"
        }
      },
      "sfapiService": {
        "uri": "/api/wf",
        "type": "OData",
        "settings": {
          "odataVersion": "2.0",
          "localUri": "localService/sf/metadata.xml"
        }
      }
    }
  },
  "sap.ui": {
    "technology": "UI5",
    "deviceTypes": {
      "desktop": true,
      "tablet": true,
      "phone": true
    }
  },
  "sap.ui5": {
    "contentDensities": {
      "compact": true,
      "cozy": true
    },
    "dependencies": {
      "minUI5Version": "1.141",
      "libs": {
        "sap.ui.core": {},
        "sap.m": {}
      }
    },
    "rootView": {
      "viewName": "{APP_NAMESPACE}.view.App",
      "type": "XML",
      "id": "app"
    },
    "models": {
      "i18n": {
        "type": "sap.ui.model.resource.ResourceModel",
        "settings": {
          "bundleName": "{APP_NAMESPACE}.i18n.i18n",
          "supportedLocales": [""],
          "fallbackLocale": ""
        }
      },
      "": {
        "dataSource": "sfService",
        "settings": {
          "defaultBindingMode": "TwoWay",
          "defaultCountMode": "Inline",
          "refreshAfterChange": false,
          "disableHeadRequestForToken": true,
          "earlyTokenRequest": true,
          "async": true
        }
      },
      "wfModel": {
        "dataSource": "sfapiService",
        "settings": {
          "defaultBindingMode": "TwoWay",
          "defaultCountMode": "Inline",
          "refreshAfterChange": false,
          "disableHeadRequestForToken": true,
          "earlyTokenRequest": true,
          "async": true
        }
      }
    },
    "resources": {
      "css": [
        { "uri": "css/style.css" }
      ]
    },
    "routing": {
      "config": {
        "routerClass": "sap.m.routing.Router",
        "type": "View",
        "viewType": "XML",
        "path": "{APP_NAMESPACE}.view",
        "controlId": "app",
        "controlAggregation": "pages"
      },
      "routes": [],
      "targets": {}
    }
  }
}
```

---

## webapp/Component.ts

```typescript
import UIComponent from "sap/ui/core/UIComponent";
import JSONModel from "sap/ui/model/json/JSONModel";
import Device from "sap/ui/Device";

/**
 * @namespace {APP_NAMESPACE}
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

---

## webapp/index.html

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<title>{APP_TITLE}</title>
	<script
		id="sap-ui-bootstrap"
		src="resources/sap-ui-core.js"
		data-sap-ui-theme="sap_horizon"
		data-sap-ui-compat-version="edge"
		data-sap-ui-async="true"
		data-sap-ui-on-init="module:sap/ui/core/ComponentSupport"
		data-sap-ui-resource-roots='{
			"{APP_NAMESPACE}": "./"
		}'>
	</script>
</head>
<body class="sapUiBody" id="content">
	<div data-sap-ui-component data-name="{APP_NAMESPACE}" data-id="container" data-settings='{"id" : "{SHORT_ID}"}'></div>
</body>
</html>
```

Where `{SHORT_ID}` is a short identifier derived from the app name (e.g. for `employee.leave` → `leave`).

---

## webapp/index.ts

```typescript
import ComponentContainer from "sap/ui/core/ComponentContainer";

new ComponentContainer({
    name: "{APP_NAMESPACE}",
    settings : {
        id : "{SHORT_ID}"
    },
    async: true
}).placeAt("content");
```

---

## webapp/index-cdn.html

Same as index.html but with CDN source:
```html
src="https://sapui5.hana.ondemand.com/1.142.1/resources/sap-ui-core.js"
```

---

## webapp/css/style.css

```css
html[dir="ltr"] .myApp .myCustomButton.sapMBtn {
    margin-right: 0.125rem
}
html[dir="rtl"] .myApp .myCustomButton.sapMBtn {
    margin-left: 0.125rem
}
.myApp .myCustomText {
    display: inline-block;
    font-weight: bold;
}
```

---

## webapp/model/formatter.ts

```typescript
import ResourceBundle from "sap/base/i18n/ResourceBundle";
import Controller from "sap/ui/core/mvc/Controller";
import ResourceModel from "sap/ui/model/resource/ResourceModel";

export default {
    statusText: function (this: Controller, status: string): string | undefined {
        const resourceBundle = (this?.getOwnerComponent()?.getModel("i18n") as ResourceModel)?.getResourceBundle() as ResourceBundle;
        switch (status) {
            case "A":
                return resourceBundle.getText("statusA");
            case "B":
                return resourceBundle.getText("statusB");
            case "C":
                return resourceBundle.getText("statusC");
            default:
                return status;
        }
    }
};
```

---

## webapp/view/App.view.xml

```xml
<mvc:View
	controllerName="{APP_NAMESPACE}.controller.App"
	xmlns="sap.m"
	xmlns:mvc="sap.ui.core.mvc"
	displayBlock="true">
	<Shell>
		<App
			class="myApp"
			id="app"/>
	</Shell>
</mvc:View>
```

---

## webapp/controller/App.controller.ts

```typescript
import Controller from "sap/ui/core/mvc/Controller";
import Component from "../Component";

/**
 * @namespace {APP_NAMESPACE}.controller
 */
export default class App extends Controller {
	onInit(): void {
        this.getView().addStyleClass((this.getOwnerComponent() as Component).getContentDensityClass())
    }
};
```

---

## webapp/localService/mockserver.ts

Generate one MockServer instance per data source. Both `sfService` and `sfapiService` share the same SF metadata and mock data.

```typescript
import MockServer from "sap/ui/core/util/MockServer";
import Log from "sap/base/Log";
export default {
    init: function () {
        const urlParams = new URLSearchParams(window.location.search);
        MockServer.config({
            autoRespond: true,
            autoRespondAfter: parseInt(urlParams.get("serverDelay") || "500")
        });
        const basePath = sap.ui.require.toUrl("{APP_NAMESPACE_PATH}/localService");

        // MockServer for sfService (/api/sf)
        const sfMockServer = new MockServer({
            rootUri: "/api/sf/"
        });
        sfMockServer.simulate(basePath + "/sf/metadata.xml", {
            sMockdataBaseUrl: basePath + "/sf/mockdata",
            bGenerateMissingMockData: true
        });
        sfMockServer.start();
        console.log("MockServer started for /api/sf");

        // MockServer for sfapiService (/api/wf) — reuses SF metadata
        const wfMockServer = new MockServer({
            rootUri: "/api/wf/"
        });
        wfMockServer.simulate(basePath + "/sf/metadata.xml", {
            sMockdataBaseUrl: basePath + "/sf/mockdata",
            bGenerateMissingMockData: true
        });
        wfMockServer.start();
        console.log("MockServer started for /api/wf");

        Log.info("Running the app with mock data");
        console.log("Running the app with mock data");
    }
};
```

---

## webapp/localService/sf/metadata.xml

Generate OData V2 EDMX metadata for all required SF entities. Follow this structure:

```xml
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<edmx:Edmx Version="1.0"
    xmlns:edmx="http://schemas.microsoft.com/ado/2007/06/edmx">
    <edmx:DataServices
        xmlns:m="http://schemas.microsoft.com/ado/2007/08/dataservices/metadata" m:DataServiceVersion="2.0">
        <Schema Namespace="SFOData"
            xmlns:d="http://schemas.microsoft.com/ado/2007/08/dataservices"
            xmlns:m="http://schemas.microsoft.com/ado/2007/08/dataservices/metadata"
            xmlns="http://schemas.microsoft.com/ado/2008/09/edm">

            <!-- Add EntityType definitions for each SF entity -->

            <EntityContainer Name="SFOData" m:IsDefaultEntityContainer="true">
                <!-- Add EntitySet entries for each entity -->
            </EntityContainer>
        </Schema>
    </edmx:DataServices>
</edmx:Edmx>
```

---

## webapp/test/mockServer.html

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<title>{APP_TITLE} - Mockserver Test Page</title>
	<script
		id="sap-ui-bootstrap"
		src="../resources/sap-ui-core.js"
		data-sap-ui-theme="sap_horizon"
		data-sap-ui-compat-version="edge"
		data-sap-ui-async="true"
		data-sap-ui-on-init="module:{APP_NAMESPACE_PATH}/test/initMockServer"
		data-sap-ui-resource-roots='{
			"{APP_NAMESPACE}": "../"
		}'>
	</script>
</head>
<body class="sapUiBody" id="content">
	<div data-sap-ui-component data-name="{APP_NAMESPACE}" data-id="container" data-settings='{"id" : "{SHORT_ID}"}'></div>
</body>
</html>
```

---

## webapp/test/mockServer-cdn.html

Same as mockServer.html but with CDN source:
```
src="https://sapui5.hana.ondemand.com/1.142.1/resources/sap-ui-core.js"
```

---

## webapp/test/initMockServer.ts

```typescript
import mockserver from "../localService/mockserver";
mockserver.init();
import("sap/ui/core/ComponentSupport");
```

---

## webapp/test/testsuite.qunit.html

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<script
		src="../resources/sap/ui/test/starter/createSuite.js"
		data-sap-ui-testsuite="test-resources/{APP_NAMESPACE_PATH}/testsuite.qunit"
		data-sap-ui-resource-roots='{
			"test-resources.{APP_NAMESPACE}": "./"
		}'
	></script>
</head>
<body>
</body>
</html>
```

---

## webapp/test/testsuite.qunit.ts

```typescript
export default {
	name: "QUnit test suite for {APP_TITLE}",
	defaults: {
		page: "ui5://test-resources/{APP_NAMESPACE_PATH}/Test.qunit.html?testsuite={suite}&test={name}",
		qunit: {
			version: 2
		},
		ui5: {
			theme: "sap_horizon"
		},
		loader: {
			paths: {
				"{APP_NAMESPACE_PATH}": "../"
			}
		}
	},
	tests: {
		"unit/unitTests": {
			title: "{APP_TITLE} - Unit Tests"
		}
	}
};
```

---

## webapp/test/testsuite.cdn.qunit.html

Same as testsuite.qunit.html but with CDN source:
```
src="https://sapui5.hana.ondemand.com/1.142.1/resources/sap/ui/test/starter/createSuite.js"
```

---

## webapp/test/testsuite.cdn.qunit.ts

Same as testsuite.qunit.ts but with `Test.cdn.qunit.html` in the page path.

---

## webapp/test/Test.qunit.html

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<script
		src="../resources/sap/ui/test/starter/runTest.js"
		data-sap-ui-resource-roots='{
			"test-resources.{APP_NAMESPACE}": "./"
		}'
	></script>
</head>
<body class="sapUiBody">
	<div id="qunit"></div>
	<div id="qunit-fixture"></div>
</body>
</html>
```

---

## webapp/test/Test.cdn.qunit.html

Same as Test.qunit.html but with CDN source.

---

## webapp/test/unit/unitTests.qunit.ts

```typescript
import "./model/formatter";
```

---

## webapp/test/unit/model/formatter.ts

```typescript
import ResourceModel from "sap/ui/model/resource/ResourceModel";
import Controller from "sap/ui/core/mvc/Controller";
import formatter from "{APP_NAMESPACE}/model/formatter";

QUnit.module("Formatting function", {});

QUnit.test("Should return the translated texts", (assert) => {
    const resourceModel = new ResourceModel({
        bundleUrl: sap.ui.require.toUrl("{APP_NAMESPACE_PATH}/i18n/i18n.properties"),
        supportedLocales: [""],
        fallbackLocale: ""
    });

    const controllerMock = {
        getOwnerComponent() {
            return {
                getModel() {
                    return resourceModel;
                }
            };
        }
    } as any as Controller;

    const fnIsolatedFormatter = formatter.statusText.bind(controllerMock);

    assert.strictEqual(fnIsolatedFormatter("A"), "New", "The long text for status A is correct");
    assert.strictEqual(fnIsolatedFormatter("B"), "In Progress", "The long text for status B is correct");
    assert.strictEqual(fnIsolatedFormatter("C"), "Done", "The long text for status C is correct");
    assert.strictEqual(fnIsolatedFormatter("Foo"), "Foo", "The long text for status Foo is correct");
});
```

---

## webapp/i18n/i18n.properties

```properties
# App
appTitle={APP_TITLE}
appDescription={APP_DESCRIPTION}

# Pages
homePageTitle={APP_TITLE}
detailPageTitle={APP_TITLE} - Details

# Status
statusA=New
statusB=In Progress
statusC=Done
```

Add additional i18n entries based on the app's specific entities and field labels.

---

## Example: List + Detail View Pattern

### view/Home.view.xml (List Page)

```xml
<mvc:View
	controllerName="{APP_NAMESPACE}.controller.Home"
	xmlns="sap.m"
	xmlns:mvc="sap.ui.core.mvc"
	displayBlock="true">
	<Page title="{i18n>homePageTitle}">
		<content>
			<Panel>
				<headerToolbar>
					<Toolbar>
						<Title text="{ENTITY_PLURAL}"/>
						<ToolbarSpacer/>
						<SearchField
							width="50%"
							search=".onFilter"/>
					</Toolbar>
				</headerToolbar>
				<Table
					id="mainTable"
					class="sapUiResponsiveMargin"
					width="auto"
					items="{path: '/{ENTITY_SET}'}"
					growing="true"
					growingThreshold="20">
					<columns>
						<!-- Add Column elements for each visible field -->
					</columns>
					<items>
						<ColumnListItem
							type="Navigation"
							press=".onPress">
							<cells>
								<!-- Add cell controls matching columns -->
							</cells>
						</ColumnListItem>
					</items>
				</Table>
			</Panel>
		</content>
	</Page>
</mvc:View>
```

### controller/Home.controller.ts (List Controller)

```typescript
import Controller from "sap/ui/core/mvc/Controller";
import JSONModel from "sap/ui/model/json/JSONModel";
import { SearchField$SearchEvent } from "sap/m/SearchField";
import Filter from "sap/ui/model/Filter";
import FilterOperator from "sap/ui/model/FilterOperator";
import ListBinding from "sap/ui/model/ListBinding";
import Event from "sap/ui/base/Event";
import ObjectListItem from "sap/m/ObjectListItem";
import UIComponent from "sap/ui/core/UIComponent";

/**
 * @namespace {APP_NAMESPACE}.controller
 */
export default class Home extends Controller {
    onInit(): void {
        const viewModel = new JSONModel({
            currency: "EUR"
        });
        this.getView()?.setModel(viewModel, "view");
    }

    onFilter(event: SearchField$SearchEvent): void {
        const filter = [];
        const query = event.getParameter("query");
        if (query) {
            filter.push(new Filter("{SEARCH_FIELD}", FilterOperator.Contains, query));
        }
        const list = this.byId("mainTable");
        const binding = list?.getBinding("items") as ListBinding;
        binding?.filter(filter);
    }

    onPress(event: Event): void {
        const item = event.getSource() as ObjectListItem;
        const router = UIComponent.getRouterFor(this);
        router.navTo("detail", {
            detailPath: window.encodeURIComponent(item.getBindingContext().getPath().substring(1))
        });
    }
};
```

### view/Detail.view.xml (Detail Page)

```xml
<mvc:View
  controllerName="{APP_NAMESPACE}.controller.Detail"
  xmlns="sap.m"
  xmlns:mvc="sap.ui.core.mvc">
  <Page
    title="{i18n>detailPageTitle}"
    showNavButton="true"
    navButtonPress=".onNavBack">
    <!-- Detail content here -->
  </Page>
</mvc:View>
```

### controller/Detail.controller.ts (Detail Controller)

```typescript
import Controller from "sap/ui/core/mvc/Controller";
import { Route$PatternMatchedEvent } from "sap/ui/core/routing/Route";
import History from "sap/ui/core/routing/History";
import UIComponent from "sap/ui/core/UIComponent";

/**
 * @namespace {APP_NAMESPACE}.controller
 */
export default class Detail extends Controller {
    onInit(): void {
        const router = UIComponent.getRouterFor(this);
        router.getRoute("detail").attachPatternMatched(this.onObjectMatched, this);
    }

    onObjectMatched(event: Route$PatternMatchedEvent): void {
        this.getView().bindElement({
            path: "/" + window.decodeURIComponent((event.getParameter("arguments") as any).detailPath)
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
