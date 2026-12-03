---
uid: DataMiner_Apps
description: "Build and deploy a DataMiner app so you can bring your own web interface into DataMiner and use it alongside other apps."
---

# Creating a DataMiner app

If you want to build your own frontend rather than use the [low-code editor](xref:Application_framework), you can upload a static website as a DataMiner app. For example, you could build an operations console that shows the elements in a view and puts a refresh button in the DataMiner header bar.

## Creating and deploying the app

1. Build your frontend as a static site. Relative asset paths let it run under the path DataMiner assigns to the app.
1. Package the built assets in a ZIP file with an *App.info.json* file at the root. This file describes the app, including its name, color, and icon. Keep the same app ID when you package an update.
1. On the DataMiner landing page, select *Add* > *Upload app* and select the ZIP file.

   The app will be available as a draft.

1. Open and test the draft in DataMiner. When it is ready, select *Publish*.

For the ZIP metadata fields, see [Uploading and publishing an app](xref:Web_apps_Feature_Release_10.7.1#uploading-and-publishing-an-app). To include the app in a DataMiner package instead, see [Skyline DataMiner Web Application Project](xref:skyline_dataminer_sdk_web_application_project).

## How DataMiner hosts the app

DataMiner displays your frontend in a sandboxed iframe with an **opaque origin**. This means the browser treats the app and the host page as separate origins, even though DataMiner serves both. Your app cannot access the host page's DOM, cookies, or browser storage directly. DataMiner handles sign-in and permissions and renders the surrounding interface, including the header bar.

The app and host communicate through `postMessage`. A message to `window.parent` contains a JavaScript object with case-sensitive field names, rather than a JSON string. Checking `event.source === window.parent` lets your app distinguish replies from other window messages. If you know the host's exact origin, you can use it instead of `"*"` as the target for ordinary window messages.

## Supported features

These features are available from DataMiner web apps 10.6.0 [CU10] (Main Release) and 10.7.1 (Feature Release).

- [Add controls to the header bar](xref:DataMiner_Apps_Header): Add app-specific actions and menus and change their state.
- [Store app preferences](xref:DataMiner_Apps_Storage): Restore settings such as the last selected view on the same browser.
- [Work with URLs and navigation](xref:DataMiner_Apps_URLs): Keep the address bar in sync with the current app route or open a page through the host.
- [Retrieve DataMiner data](xref:DataMiner_Apps_Data): Make HTTP requests and receive live updates through the host's network bridge.
