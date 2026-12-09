---
uid: skyline_dataminer_sdk_web_application_project
description: "Create a DataMiner web application project with the SDK, configure App.info.json and its output folder, then package and install it on your system."
keywords: Skyline.DataMiner.Sdk, Web Application, WebApplication, esproj, App.info.json
---

# Skyline DataMiner Web Application Project

A DataMiner web application is a standalone (static) website that fully runs in the browser. It is developed in a separate project, typically a JavaScript project (*.esproj*), and deployed by including it in a [DataMiner Package Project](xref:skyline_dataminer_sdk_dataminer_package_project).

## Prerequisites

- Use Skyline DataMiner **SDK 2.8.1 or higher** for the package project. The web application template is available starting from **Skyline.DataMiner.VisualStudioTemplates 2.10.0**.
- The JavaScript template requires **Node.js** and **npm** on the development machine and on any build machine.
- To install web applications through the package installer’s default ZIP flow, the installation Agent must run **DataMiner Web 10.6.0 [CU10]/10.7.1 or higher**<!--RN 45878-->, and the package project must use **Skyline.DataMiner.Core.AppPackageInstaller 4.5.2 or higher**. The installer checks the web version of the Agent, not the core version, as the web version can be updated separately. If the web version is too old, the installer skips the web application and logs a message; other package content can still be installed.

To prevent installation on an Agent with an unsupported web version, set [MinimumRequiredDmWebVersion](xref:skyline_dataminer_sdk_project_properties#minimumrequireddmwebversion) in the package project:

```xml
<MinimumRequiredDmWebVersion>10.7.1 (CU0)</MinimumRequiredDmWebVersion>
```

If your application package also contains content that depends on the DataMiner core version, also set [MinimumRequiredDmVersion](xref:skyline_dataminer_sdk_project_properties#minimumrequireddmversion).

## Creating a web application project

You can create a new web application project with the *DataMiner Web Application Project* template, either in Visual Studio or using the .NET CLI:

```powershell
dotnet new install Skyline.DataMiner.VisualStudioTemplates
dotnet new dataminer-web-application-project -o MyWebApplication
dotnet sln add MyWebApplication\MyWebApplication.esproj
```

The template creates a JavaScript project using Vite. In the project directory, use `npm run dev` to start the development server or `npm run build` to build the site into the *dist* folder. Install the project dependencies with `npm install` if needed.

You can also use an existing *.esproj* or *.csproj* project that builds a static website. Add the following property to a `PropertyGroup` in the project file:

```xml
<DataMinerType>WebApplication</DataMinerType>
```

Make sure the project builds the site into the [output folder](#output-folder) and that asset paths work when the app is hosted under an app-specific path. For example, the Vite template uses `base: './'` for relative asset paths.

> [!TIP]
> For information on how to upload the resulting web application to a DataMiner System, see [Uploading and publishing an app](xref:Uploading_and_publishing_an_app). For an overview of the ways to get an app, see [Creating an app](xref:Creating_an_app).

## App.info.json

Each web application project needs an *App.info.json* file in the root of the project. The template creates this file and generates a unique ID. For example:

```json
{
  "ID": "554e0e42-d497-49e9-b3c6-c00ea662b917",
  "Name": "My Web Application",
  "Description": "Example of a DataMiner web application.",
  "Color": "#2563EB",
  "Icon": "ms-Icon--Globe"
}
```

The following fields are mandatory for an SDK package:

- **ID**: A GUID that uniquely identifies the app. Keep the same ID when you update the app; use a different ID for a different app.
- **Name**: The app's display name.
- **Color**: The accent color, specified as a hexadecimal or RGB string.
- **Icon**: An icon name prefixed with `ms-Icon--`, or a relative path to an image in the app assets.

The same fields apply when you [package an app for direct upload](xref:Develop_DataMiner_Apps#building-and-packaging-the-app), except that `ID` is optional for a new app. To update an existing app, use its ID.

You can also specify `Description` (a summary of what the app does), `DefaultDocument` (the relative or virtual path to the home page), `Manifest` (the relative path to the web app manifest), and `Sections` (a list of landing page section names). Paths refer to files in the built app assets. If `Sections` is empty, a directly uploaded app appears in the section where it was uploaded.

When a package is created, the SDK validates that the *App.info.json* file is present and valid, that the mandatory fields have a value, and that the ID is a valid GUID. If this is not the case, the build of the package project fails.

## Deploying a web application

A web application project does not produce its own *.dmapp* file. Add a DataMiner Package Project to the solution and include the web application in its *PackageContent/ProjectReferences.xml* file. New package templates include both *.csproj* and *.esproj* project patterns. If an existing file explicitly includes only *.csproj* projects, add a reference to the web application, for example:

```xml
<ProjectReference Include="..\MyWebApplication\MyWebApplication.esproj" />
```

Alternatively, include `..\*\*.esproj` to match projects in directories one level below the package project's parent directory. Paths are relative to the package project directory, not to the *PackageContent* folder. See [ProjectReferences.xml](xref:skyline_dataminer_sdk_dataminer_package_project_project_references) for the complete XML structure and filtering options.

Make sure `GenerateDataMinerPackage` is set to `true` in the package project, and build the project. For example, run the following command from the solution directory, replacing the path with the path to your package project:

```powershell
dotnet build .\MyPackage\MyPackage.csproj
```

When the package project is built, the SDK does the following for each included web application project:

1. It builds the web application project. For *.esproj* projects, the *Build* target is used (e.g., `npm run build`). For other projects, the *Publish* target is used.

1. It creates a file named *\<ProjectName>_\<ID>.zip* with the same layout as an app export from DataMiner. This zip file contains a *content.zip* file, which holds a *version.json* file and an *Apps\\\<ID>* folder with the content of the output folder and the *App.info.json* file.

1. It adds this zip file to the package, in the *AppInstallContent\ZipFiles\WebApp* folder.

The ZIP file cannot be larger than **50 MB**, and its unzipped content cannot be larger than **250 MB**.

The resulting *.dmapp* is written to the package project's output folder, typically *bin*. You can [install the application package](xref:Installing_an_app_package) on a DataMiner System or [publish it to the Catalog](xref:skyline_dataminer_sdk_dataminer_package_project#publishing-to-the-catalog).

### Output folder

The folder that is added to the package is determined as follows:

1. The *BuildOutputFolder* property, if specified in the web application project. A relative path is resolved from the project directory.

1. The *dist* folder for *.esproj* projects, or the *wwwroot* folder in the publish directory for other projects.

The output folder must exist and contain files, or the package build will fail.

For example, to use the *build* folder instead:

```xml
<PropertyGroup>
  <DataMinerType>WebApplication</DataMinerType>
  <BuildOutputFolder>$(MSBuildProjectDirectory)\build</BuildOutputFolder>
</PropertyGroup>
```

The root *App.info.json* from the project is used even if the output folder contains a file with the same name.

### Supported asset types

The web application package can contain **only** files of the following types. Files with any other file type or extension are not allowed:

| Category | Extension | MIME type |
|----------|-----------|-----------|
| Web files | `.html` | `text/html` |
| Web files | `.htm` | `text/html` |
| Web files | `.css` | `text/css` |
| Web files | `.js` | `text/javascript` |
| Web files | `.mjs` | `text/javascript` |
| Web files | `.webmanifest` | `application/manifest+json` |
| Web files | `.woff2` | `font/woff2` |
| Web files | `.wasm` | `application/wasm` |
| Data files | `.json` | `application/json` |
| Data files | `.xml` | `application/xml` |
| Data files | `.txt` | `text/plain` |
| Data files | `.csv` | `text/csv` |
| Data files | `.pdf` | `application/pdf` |
| Image files | `.jpg` | `image/jpeg` |
| Image files | `.jpeg` | `image/jpeg` |
| Image files | `.png` | `image/png` |
| Image files | `.gif` | `image/gif` |
| Image files | `.webp` | `image/webp` |
| Image files | `.avif` | `image/avif` |
| Image files | `.svg` | `image/svg+xml` |
| Image files | `.ico` | `image/x-icon` |
| Audio files | `.mp3` | `audio/mpeg` |
| Audio files | `.wav` | `audio/wav` |
| Audio files | `.ogg` | `audio/ogg` |
| Audio files | `.oga` | `audio/ogg` |
| Audio files | `.opus` | `audio/opus` |
| Audio files | `.m4a` | `audio/mp4` |
| Audio files | `.aac` | `audio/aac` |
| Audio files | `.flac` | `audio/flac` |
| Video files | `.mp4` | `video/mp4` |
| Video files | `.webm` | `video/webm` |
| Video files | `.ogv` | `video/ogg` |
| Video files | `.mov` | `video/quicktime` |
| Video files | `.m4v` | `video/mp4` |
| Compression | `.br` | `application/brotli` |
| Compression | `.gz` | `application/gzip` |

> [!NOTE]
> Previously, web applications were deployed by placing the built website in the *PackageContent/CompanionFiles* folder of the package project and registering it with `installerHelper.WebApplications.RegisterStaticApp()`. Use a web application project to package and deploy the app as described on this page.

## Installing web applications during package installation

To install all supported package content, including web applications, create an `AppInstaller` instance and call `InstallDefaultContent()`:

```csharp
var installer = new AppInstaller(Engine.SLNetRaw, context);
installer.InstallDefaultContent();
```

If your custom installation code installs content separately, call `installer.InstallZipFiles()` to install ZIP content, including web applications. Do not call it separately when you use `InstallDefaultContent()`.

For more information about application package installation scripts, see [Creating application package scripts](xref:Creating_app_package_scripts).

You can access the app from the [DataMiner landing page](xref:Accessing_the_web_apps#dataminer-landing-page), depending on your DataMiner and app permissions.
