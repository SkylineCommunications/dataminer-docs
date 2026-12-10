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

Each web application project needs an *App.info.json* file in the root of the project. The template creates this file and initializes its required fields. For example:

```json
{
  "ID": "554e0e42-d497-49e9-b3c6-c00ea662b917",
  "Name": "My Web Application",
  "Description": "Example of a DataMiner web application.",
  "Color": "#2563EB",
  "Icon": "ms-Icon--Globe"
}
```

### Mandatory fields

The SDK requires the following fields to be present as strings with a non-empty value:

| Field | Description |
|-------|-------------|
| `ID` | A GUID that uniquely identifies the app. |
| `Name` | The app's display name on the DataMiner landing page. |
| `Color` | The accent color used for the app. Specify it as a hexadecimal or RGB string, for example `#2563EB` or `rgb(37, 99, 235)`. |
| `Icon` | The icon displayed for the app on the DataMiner landing page. |

Property names are matched case-insensitively by the SDK.

The `Icon` value can be:

- An icon name prefixed with `ms-Icon--`, for example `ms-Icon--Globe`.
- The relative path to an image in the built app assets, for example `app-icon.png`.

Paths refer to files in the root of the built app, where *App.info.json* is located. The image must use a file type allowed by the [DataMiner app package restrictions](xref:Develop_DataMiner_Apps#package-restrictions).

The SDK only verifies that `Icon` is a non-empty string. It does not verify that the icon name exists or that an image path points to an existing file. Check the icon on the DataMiner landing page after installation.

### Optional fields

You can add the following fields:

| Field | Description |
|-------|-------------|
| `Description` | A summary of what the app does. |
| `DefaultDocument` | The relative or virtual path to the app's home page in the built assets. |
| `Manifest` | The relative path to the web app manifest in the built assets. |
| `Sections` | A list of landing page section names in which the app should be available. |

Paths for `Icon`, `DefaultDocument`, and `Manifest` are resolved from the root of the built app assets. If `Sections` is an empty list, a directly uploaded app is placed in the section where it was uploaded.

### App identity and updates

Keep the `ID` unchanged when you update an existing app. Use a new GUID when you create a new app.

For SDK packages, `ID` is mandatory. For a [directly uploaded app](xref:Develop_DataMiner_Apps#building-and-packaging-the-app), `ID` is optional when the app is new. To update an existing app through direct upload, set `ID` to the GUID of that app.

Changing `Name` updates the display name, while keeping `ID` identifies the package or upload as the same app.

When a package is created, the SDK validates the manifest and all four mandatory fields. The package build fails if *App.info.json* is missing or invalid, a mandatory field is missing or not a string, or `ID` is not a valid GUID.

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

1. It creates a zip file named *\<ProjectName>_\<ID>.zip* with the same layout as an app export from DataMiner. This zip file contains a *content.zip* file, which holds a *version.json* file and an *Apps\\\<ID>* folder with the content of the output folder and the *App.info.json* file.

1. It adds this zip file to the package, in the *AppInstallContent\ZipFiles\WebApp* folder.

The resulting *.dmapp* is written to the package project's output folder, typically *bin*. You can [install the application package](xref:Installing_an_app_package) on a DataMiner System or [publish it to the Catalog](xref:skyline_dataminer_sdk_dataminer_package_project#publishing-to-the-catalog).

### Output folder

The folder that is added to the package is determined as follows:

1. The *BuildOutputFolder* property, if specified in the web application project. A relative path is resolved from the project directory.

1. The *dist* folder for *.esproj* projects, or the *wwwroot* folder in the publish directory for other projects.

For example, to use the *build* folder instead:

```xml
<PropertyGroup>
  <DataMinerType>WebApplication</DataMinerType>
  <BuildOutputFolder>$(MSBuildProjectDirectory)\build</BuildOutputFolder>
</PropertyGroup>
```

The root *App.info.json* from the project is used even if the output folder contains a file with the same name.

The output folder must exist and contain files, or the package build will fail.

The content of the output folder must comply with the [DataMiner app package restrictions](xref:Develop_DataMiner_Apps#package-restrictions). Otherwise, DataMiner rejects the web application when the package is installed.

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
