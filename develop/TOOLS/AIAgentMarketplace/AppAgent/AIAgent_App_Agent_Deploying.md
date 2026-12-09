---
uid: AIAgent_App_Agent_Deploying
description: "Package, upload, publish, update, roll back, and remove an app built with the DataMiner App agent, and learn about the current limitations."
---

# Deploying a DataMiner App agent app

When the [DataMiner App agent](xref:AIAgent_App_Agent) has finished a build, you can deploy it by uploading the ZIP file to your DataMiner System.

## Step 1: Find the ZIP file

Find the ZIP file the agent created in your workspace. If there is no ZIP file, ask the agent to package the app. If you need to do it yourself, see [Building and packaging the app](xref:Develop_DataMiner_Apps#building-and-packaging-the-app).

## Step 2: Upload the app as a draft

Follow the steps for [uploading an app](xref:Uploading_and_publishing_an_app#uploading-an-app). The app will open as a draft.

## Step 3: Test and publish the app

1. Test the opened draft app with real data and interactions in DataMiner.

1. Configure which users or groups can access the app under its [security settings](xref:LowCodeApps_security_config).

1. When you are ready to make the app available, [publish the draft](xref:Uploading_and_publishing_an_app#publishing-an-app).

## Updating an app

1. Ask the agent for the change and tell it to keep the existing app ID.

1. Wait for the agent to test and package the updated app.

1. [Upload the updated ZIP file](xref:Uploading_and_publishing_an_app#uploading-an-app) to replace the draft without changing the published version.

1. [Test and publish the new draft](#step-3-test-and-publish-the-app).

> [!TIP]
> To roll back, see [Publishing an app](xref:Uploading_and_publishing_an_app#publishing-an-app).

## Removing an app

You can delete the app from the DataMiner landing page:

1. On the DataMiner landing page, click the ellipsis ("...") button next to the app and select *Delete*.

1. Click *Confirm*.

## Current limitations

The improvements that are currently planned for this agent include Model Context Protocol (MCP) tools for automatic deployment and enhanced data discovery.

At present, the DataMiner App agent also **only builds the frontend**. Automation scripts, connectors, ad hoc data sources, and DOM definitions that the app uses must be created and deployed separately.
