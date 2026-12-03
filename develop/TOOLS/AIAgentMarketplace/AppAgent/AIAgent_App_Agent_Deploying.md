---
uid: AIAgent_App_Agent_Deploying
description: "Deploy an app built with the DataMiner App agent to your DataMiner System by uploading it on the landing page."
---

# Deploying a DataMiner App agent app

## First-time deployment

When the [DataMiner App agent](xref:AIAgent_App_Agent) has finished a build, it tells you the name of the **build folder** in your workspace, e.g., `site-overview`. That folder contains everything the app needs.

1. Before you deploy, check the build folder in your workspace:

   - It contains an `index.html` file at the top level, together with an `assets` subfolder.
   - It only contains static files (HTML, JavaScript, CSS, fonts, and images).
   - Its name is the same as the name in the app's base path. Open `vite.config.ts` in the project and check the `base` setting. For example, for the folder `site-overview`, the setting must be:

     ```ts
     base: '/public/site-overview/',
     ```

   > [!IMPORTANT]
   > If the folder name on the DataMiner Agent and the `base` setting do not match, the app loads a blank page because the browser cannot find its JavaScript and CSS files. Do not rename the folder after the build. To change the name, ask the agent to rebuild the app with the new name.

1. Create a ZIP file containing the following:

   - All assets required to run the app, such as HTML, JavaScript, and CSS files.
   - An *App.info.json* file at the root of the ZIP file, containing the following metadata:

     - `Name` (required): The display name of the app.
     - `Color` (required): The accent color, specified as a hexadecimal or RGB string.
     - `Icon` (required): An icon name prefixed with `ms-Icon--`, or a relative path to an image in the app assets.
     - `ID` (optional): A GUID identifying the app. If it identifies an existing app, uploading the package will deploy or overwrite a staging version of that app.
     - `Description` (optional): A summary of the app's functionality.
     - `DefaultDocument` (optional): The relative or virtual path to the home page in the assets folder.
     - `Manifest` (optional): The relative path to the web app manifest in the assets folder.
     - `Sections` (optional): A list of section names for the landing page. If this list is empty, the app will be placed in the section where it was uploaded.

1. Upload and publish the ZIP file as detailed under [Uploading and publishing an integrated app](xref:Uploading_an_integrated_app).

The app should now be available on the landing page.

## Updating a deployed app

1. Ask the agent for the change, and wait until the new build is ready and the tests pass.

1. Optionally, make a copy of the current folder on the DataMiner Agent, so that you can roll back if needed.

1. [Upload and publish](xref:Uploading_an_integrated_app) a ZIP file that includes the new build, similar to the [first-time deployment](#first-time-deployment).

1. Reload the app in the browser. If you still see the old version, clear the browser cache or press Ctrl+F5.

## Current limitations

The improvements that are currently planned for this agent include Model Context Protocol (MCP) tools for automatic deployment and better data discovery. At present, the following limitations still apply:

- **No version management**: DataMiner does not keep track of versions of the app. Use version control for the source, and keep a copy of the previous build folder if you want to be able to roll back.

- **Server-side items**: The agent only builds the frontend. Automation scripts, connectors, ad hoc data sources, and DOM definitions that the app uses must be created and deployed separately.
