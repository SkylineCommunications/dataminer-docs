---
uid: Develop_DataMiner_Apps
description: "Learn how to build a static frontend, package it as a DataMiner app, and use the features DataMiner provides to hosted apps."
---

# Building a DataMiner app

If you want to build your own frontend rather than use the [low-code editor](xref:Application_framework) or the [DataMiner App agent](xref:AIAgent_App_Agent), you can build a static website that DataMiner hosts as a [DataMiner app](xref:DataMiner_Apps). For example, you could build an operations console that shows the elements in a view and puts a refresh button in the DataMiner header bar.

## Building and packaging the app

1. Build your frontend as a static site.

   DataMiner serves the built files as-is. Your app cannot rely on server-side rendering at runtime.

   Use relative asset paths so the site works under the path DataMiner assigns to the app.

1. Create an [App.info.json](xref:skyline_dataminer_sdk_web_application_project#appinfojson) file for direct upload.

1. Package the built assets in a ZIP file with *App.info.json* at the root.

1. Once the ZIP file is ready, [upload and publish the app](xref:Uploading_and_publishing_an_app).

   To include the app in a DataMiner package instead, see [Skyline DataMiner Web Application Project](xref:skyline_dataminer_sdk_web_application_project).

### Package restrictions

When the app is installed, DataMiner checks the package against the restrictions below. If the package exceeds the maximum size or contains a file with an extension that is not allowed, it is rejected.

The ZIP file cannot be larger than **50 MB**, and its unzipped content cannot be larger than **250 MB**.

The package can contain only files of the following types:

| Category | Extension (MIME type) |
|----------|-----------------------|
| Web files | `.html` (`text/html`) |
| | `.htm` (`text/html`) |
| | `.css` (`text/css`) |
| | `.js` (`text/javascript`) |
| | `.mjs` (`text/javascript`) |
| | `.webmanifest` (`application/manifest+json`) |
| | `.woff2` (`font/woff2`) |
| | `.wasm` (`application/wasm`) |
| Data files | `.json` (`application/json`) |
| | `.xml` (`application/xml`) |
| | `.txt` (`text/plain`) |
| | `.csv` (`text/csv`) |
| | `.pdf` (`application/pdf`) |
| Image files | `.jpg` (`image/jpeg`) |
| | `.jpeg` (`image/jpeg`) |
| | `.png` (`image/png`) |
| | `.gif` (`image/gif`) |
| | `.webp` (`image/webp`) |
| | `.avif` (`image/avif`) |
| | `.svg` (`image/svg+xml`) |
| | `.ico` (`image/x-icon`) |
| Audio files | `.mp3` (`audio/mpeg`) |
| | `.wav` (`audio/wav`) |
| | `.ogg` (`audio/ogg`) |
| | `.oga` (`audio/ogg`) |
| | `.opus` (`audio/opus`) |
| | `.m4a` (`audio/mp4`) |
| | `.aac` (`audio/aac`) |
| | `.flac` (`audio/flac`) |
| Video files | `.mp4` (`video/mp4`) |
| | `.webm` (`video/webm`) |
| | `.ogv` (`video/ogg`) |
| | `.mov` (`video/quicktime`) |
| | `.m4v` (`video/mp4`) |
| Compression | `.br` (`application/brotli`) |
| | `.gz` (`application/gzip`) |

## How DataMiner hosts the app

DataMiner displays your frontend in a sandboxed iframe with an **opaque origin**. This means the browser treats the app and the host page as separate origins, even though DataMiner serves both. Your app cannot access the host page's DOM, cookies, or browser storage directly. DataMiner handles sign-in and permissions and renders the surrounding interface, including the header bar.

The app and host communicate through `postMessage`. A message to `window.parent` contains a JavaScript object with case-sensitive field names, rather than a JSON string. Checking `event.source === window.parent` lets your app distinguish replies from other window messages. If you know the host's exact origin, you can use it instead of `"*"` as the target for ordinary window messages.

## Next steps

- [Adding controls to the header bar](xref:DataMiner_Apps_Header): Add app-specific actions and menus, and change their appearance or state.
- [Styling the app frame](xref:DataMiner_Apps_Frame_Style): Adjust how the frame around your app looks alongside the DataMiner header.
- [Storing app preferences](xref:DataMiner_Apps_Storage): Restore settings such as the last selected view on the same browser.
- [Working with URLs and navigation](xref:DataMiner_Apps_URLs): Keep the address bar in sync with the current app route or open a page through the host.
- [Retrieving DataMiner data](xref:DataMiner_Apps_Data): Retrieve DataMiner data, receive live updates, and load external resources through the network bridge.
