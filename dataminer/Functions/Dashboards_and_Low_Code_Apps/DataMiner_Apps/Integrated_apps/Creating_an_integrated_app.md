---
uid: Creating_an_integrated_app
description: Learn how to create an integrated app for your DataMiner System with AI assistance, deploy one from the Catalog, or build one yourself.
---

# Creating an integrated app

From DataMiner 10.5.0 [CU22]/10.6.0 [CU10]/10.7.1 onwards<!-- RN 45878 -->, you can add [integrated apps](xref:Integrated_apps) to your DataMiner System. Integrated apps are built outside DataMiner. Once you have an app, you can [upload and publish it](xref:Uploading_an_integrated_app).

You can get an integrated app in the following ways:

- [Create it with AI assistance](#creating-an-app-with-ai-assistance)
- [Deploy it from the Catalog](#deploying-an-app-from-the-catalog)
- [Build it as a developer](#building-an-app-as-a-developer)

## Creating an app with AI assistance

With the DataMiner App agent, you can describe the app you want, and the agent will build it for you. It builds static frontend applications that can be deployed in DataMiner. It knows how apps connect to DataMiner and how to retrieve the data you want to show.

For detailed information on how to use the App agent, refer to [DataMiner App agent](xref:AIAgent_App_Agent).

## Deploying an app from the Catalog

You can deploy an existing app from the Catalog. To do so, click the arrow next to the *Add* button on the DataMiner landing page and select the option to browse the Catalog.

## Building an app as a developer

If you want to build an app yourself, see [Web application projects](xref:skyline_dataminer_sdk_web_application_project). This page describes how to create a web application project, configure the *App.info.json* file, and package the app so that you can upload it.
