---
uid: skyline_dataminer_sdk_web_application_project
description: "Create a DataMiner web application project with the SDK, configure App.info.json and its output folder, then package and install it on your system."
keywords: Skyline.DataMiner.Sdk, Web Application, WebApplication, esproj, App.info.json
---

# Skyline DataMiner Web Application Project

A DataMiner web application is a standalone (static) website that fully runs in the browser. It is developed in a separate project, typically a JavaScript project (*.esproj*), and deployed by including it in a [DataMiner Package Project](xref:skyline_dataminer_sdk_dataminer_package_project).

## Creating a web application project

You can create a new web application project with the *DataMiner Web Application Project* template, either in Visual Studio or using the .NET CLI:

```bash
dotnet new dataminer-web-application-project -o MyWebApplication
dotnet sln add MyWebApplication
```

Any *.esproj* or *.csproj* project can be used as a web application project, as long as it has the following project property:

```xml
<DataMinerType>WebApplication</DataMinerType>
```

> [!TIP]
> For information on how to upload the resulting web application to a DataMiner System, see [Uploading and publishing an integrated app](xref:Uploading_an_integrated_app). For an overview of the ways to get an integrated app, see [Creating an integrated app](xref:Creating_an_integrated_app).

## App.info.json

Each web application project needs an *App.info.json* file in the root of the project. This file describes the web application:

```json
{
  "ID": "554e0e42-d497-49e9-b3c6-c00ea662b917",
  "Name": "My Web Application",
  "Description": "Example of a DataMiner web application.",
  "Color": "#2563EB",
  "Icon": "ms-Icon--Globe"
}
```

The following fields are mandatory:

- **ID**: A GUID that uniquely identifies the web application.
- **Name**: The name of the web application.
- **Color**: The color of the web application.
- **Icon**: The icon of the web application.

Optionally, you can also specify fields such as *Description*, *DefaultDocument*, *Manifest*, and *Sections*.

When a package is created, the SDK validates that the *App.info.json* file is present, that the mandatory fields have a value, and that the ID is a valid GUID. If this is not the case, the build of the package project fails.

## Application framework integration

From DataMiner 10.6.0 [CU10]/10.7.0/10.7.1 onwards<!-- RN 47153 -->, an uploaded app can make authenticated API requests and receive live updates through the application framework. The framework uses the signed-in session and provides an HTTP and WebSocket bridge through a connected `MessagePort`. The bridge supports HTTP requests and aborts, WebSocket open, send, and close operations, correlated replies, and binary transfers.

Requests use the framework's cookie context. For JSON ASMX calls, the framework supplies `connection: Guid.EMPTY`.

Bridge requests are restricted to same-origin URLs under `/API/v1/`. `ChangePassword`, connection methods, and Bulk calls are blocked. SOAP and redirect restrictions, quotas, and timeouts also apply. Opening a second WebSocket connection to the same endpoint returns `InvalidStateError`; reuse the original socket ID instead.

An app can also send URL messages to the framework using `postMessage`:

- `{ header: { set: items } }`: Replaces the custom header items. `[]` clears them. 
- `{ header: { update: changes } }` | Updates existing buttons or menu entries by `identifier`. 
- `{ url: { set: url } }` | Replaces the wrapper’s address bar entry without navigating the iframe or adding a history entry. Only same-origin URLs within the current app’s published or draft route are allowed. 
- `{ url: { open: url, target? } }` | Opens an HTTP(S) URL from the wrapper with `noopener`. `target` is `_blank` (default) or `_self`. Cross-origin destinations are allowed. Browser popup rules still apply. 
- `{ storage: { write: { key, data } } }` | Stores JSON-serializable `data` in host browser storage under `custom-app-<app-id>-<key>`. `key` is a string; `null` stores null rather than deleting the key. 
- `{ storage: { read: { key } } }` | Replies with `{ storage: { key, data } }`. `data` is `null` if the key is missing or storage is unavailable.
- `{ network: { action: 'connect' } }` | Transfers exactly one `MessagePort`. All further network traffic uses that port.

## Custom header controls

From DataMiner 10.6.0 [CU10]/10.7.1 onwards<!--RN 47099-->, an uploaded web application can add buttons, nested menus, spacers, and separators to the app's header bar through the `postMessage` API. In earlier versions, this API is not available.

Send a `header.set` message from the app's iframe to configure its controls:

```json
{
  "header": {
    "set": [
      { "label": "Save", "icon": "save", "identifier": "save" },
      {
        "label": "Export",
        "children": [
          { "label": "Export PDF", "identifier": "export-pdf" }
        ]
      }
    ]
  }
}
```

Top-level buttons require a non-blank `label`, or both an `icon` and a `title`. Child menu items require a non-blank `label`. Items without children require a non-blank `identifier`; selecting one sends its identifier back to the iframe:

```json
{ "header": { "identifier": "save" } }
```

Items with children open a menu without sending an action message. Top-level buttons and leaf menu actions can use the boolean `isLoading` and `isDisabled` fields. Either state prevents activation. Nested submenu parents do not support these fields. Spacers and separators are supported only at the top level.

Each `header.set` replaces the previous custom controls and closes the active menu. Send `{"header":{"set":[]}}` to remove the custom controls without removing the framework header. To change existing controls without replacing them, send a `header.update` message with updates identified by unique identifiers:

```json
{
  "header": {
    "update": [
      { "identifier": "save", "label": "Saving", "isLoading": true },
      { "identifier": "export-pdf", "isDisabled": true }
    ]
  }
}
```

Updates can change `label`, `title`, `icon`, `isLoading`, and `isDisabled`, but not identifiers, children, or layout. Set a label, title, or icon to `null` to clear it, provided the control still meets its presentation requirements. Set `isLoading` or `isDisabled` to `false` to clear that state.

Updates are applied atomically. An invalid update or an unknown or duplicated identifier leaves all controls unchanged. A header command must contain exactly one of `set` or `update`.

Updates appear in place in the header and any open first-level menu. Reopen a deeper submenu to see updates there. Clicking outside a menu over the app's iframe dismisses the menu without activating the iframe content underneath. Custom controls are cleared when the host application model changes.

## Deploying a web application

A web application project does not produce its own DataMiner application package. To deploy it, include it in a [DataMiner Package Project](xref:skyline_dataminer_sdk_dataminer_package_project). By default, the [ProjectReferences.xml](xref:skyline_dataminer_sdk_dataminer_package_project_project_references) file of a package project includes all *.csproj* and *.esproj* projects of the solution.

When the package project is built, the SDK does the following for each included web application project:

1. It builds the web application project. For *.esproj* projects, the *Build* target is used (e.g., `npm run build`). For other projects, the *Publish* target is used.

1. It zips the output folder of the web application, together with the *App.info.json* file, into a file named *\<ProjectName>_\<ID>.zip*.

1. It adds this zip file to the package, in the *AppInstallContent\ZipFiles\WebApp* folder.

When the package is installed, the web application is installed on the DataMiner System. The default installation code (`installerHelper.InstallDefaultContent()`) installs all web applications included in the package.

### Output folder

The folder that is zipped is determined as follows:

1. The *BuildOutputFolder* property, if specified in the web application project.

1. The *dist* folder for *.esproj* projects, or the *wwwroot* folder in the publish directory for other projects.

For example, to zip the *build* folder instead:

```xml
<PropertyGroup>
  <DataMinerType>WebApplication</DataMinerType>
  <BuildOutputFolder>$(MSBuildProjectDirectory)\build</BuildOutputFolder>
</PropertyGroup>
```

> [!NOTE]
> Previously, web applications were deployed by placing the built website in the *PackageContent/CompanionFiles* folder of the package project and registering it with `installerHelper.WebApplications.RegisterStaticApp()`. This method is now deprecated. Use a web application project instead.

## Installing web applications during installation

The [Skyline.DataMiner.Utils.AppInstallerHelper](https://www.nuget.org/packages/Skyline.DataMiner.Utils.AppInstallerHelper) NuGet package also allows you to install the web applications included in the package separately in the installation code of the package project:

```csharp
var installerHelper = new AppInstallerHelper(Engine.SLNetRaw, context);

// Install all web applications included in the package.
installerHelper.WebApplications.InstallWebApplications();

// Or install specific web applications.
foreach (var webApplication in installerHelper.WebApplications.GetWebApplicationsToInstall())
{
    installerHelper.WebApplications.InstallWebApplication(webApplication);
}
```
