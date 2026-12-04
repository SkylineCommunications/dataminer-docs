---
uid: AIAgent_App_Agent_Deploying
description: "Package, upload, publish, update, roll back, and remove an app built with the DataMiner App agent, and learn about the current limitations."
---

# Deploying a DataMiner App agent app

When the [DataMiner App agent](xref:AIAgent_App_Agent) has finished a build, you can upload the packaged app directly to your DataMiner System from the [DataMiner landing page](xref:Accessing_the_web_apps#dataminer-landing-page) (supported from DataMiner 10.5.0 [CU22]/10.6.0 [CU10]/10.7.1 onwards).

## Step 1: Check the build and package

Before you upload the app, verify the build and ZIP package in your workspace:

- The build output contains only static files (`index.html`, JavaScript, CSS, fonts, and images) and uses relative asset paths, e.g., `base: './'` in `vite.config.ts`.
- An *App.info.json* file is present at the root of the ZIP file, containing the following metadata (see [App.info.json](xref:skyline_dataminer_sdk_web_application_project#appinfojson)):

  - `Name` (required): The display name of the app.
  - `Color` (required): The accent color, specified as a hexadecimal or RGB string.
  - `Icon` (required): An icon name prefixed with `ms-Icon--`, or a relative path to an image in the app assets.
  - `ID` (optional): A GUID identifying the app. If it identifies an existing app, uploading the package will deploy or overwrite a staging version of that app.
  - `Description` (optional): A summary of the app's functionality.
  - `DefaultDocument` (optional): The relative or virtual path to the home page in the assets folder.
  - `Manifest` (optional): The relative path to the web app manifest in the assets folder.
  - `Sections` (optional): A list of section names for the landing page. If this list is empty, the app will be placed in the section where it was uploaded.

- All built assets and *App.info.json* are packaged together into a ZIP file. If the agent has not already created the ZIP file for you, ask the agent to package it or zip the build output folder together with *App.info.json*.

## Step 2: Upload the app as a draft

Upload and publish the ZIP file as detailed under [Uploading and publishing an integrated app](xref:Uploading_an_integrated_app).

## Step 3: Test and publish the app

1. Test the opened draft app with real data and interactions in DataMiner.

1. Configure which users or groups can access the app under its [security settings](xref:LowCodeApps_security_config).

1. When you are ready to make the app available, click the *Publish app* icon in the upper-right corner of the header bar.

   The draft version will be published and will appear automatically on the DataMiner landing page for users with permission to access it.

## Updating an app

1. Ask the agent for the change, and wait until the new build is ready, the tests pass, and the updated ZIP package is created.

   Make sure *App.info.json* keeps the same `ID` as the existing app.

1. Upload the new ZIP file via *Add* > *Upload App* on the landing page.

   Uploading a ZIP file with the same `ID` overwrites only the draft version of the app. The published version remains unchanged for users until you publish the new draft.

1. Test the new draft in DataMiner, and click *Publish app* in the header bar when ready.

> [!TIP]
> To roll back to an earlier version of an app, open the options menu in the header bar of the app and select *History*.

## Removing an app

You can delete the app from the DataMiner landing page:

1. On the DataMiner landing page, click the ellipsis ("...") button next to the app and select *Delete*.

1. Click *Confirm*.

## Current limitations

The improvements that are currently planned for this agent include Model Context Protocol (MCP) tools for automatic deployment and enhanced data discovery.

At present, the DataMiner App agent also **only builds the frontend**. Automation scripts, connectors, ad hoc data sources, and DOM definitions that the app uses must be created and deployed separately.
