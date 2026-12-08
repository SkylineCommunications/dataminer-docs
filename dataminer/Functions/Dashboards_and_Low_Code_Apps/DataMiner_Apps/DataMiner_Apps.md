---
uid: DataMiner_Apps
description: "Learn how to open DataMiner apps, navigate between them, adjust your settings, and find information on creating and managing apps."
---

# DataMiner Apps

DataMiner apps provide access to functionality and data tailored to your needs. These can be ready-made apps that you deploy from the [DataMiner Catalog](https://catalog.dataminer.services/) or apps that have been custom-created to match the exact needs of your system. You can access them from the DataMiner landing page, DataMiner Cube, or other DataMiner web apps, using your DataMiner sign-in.

![A map of Europe shows Starlink and OneWeb terminal locations. A list beside the map shows whether each terminal is online or offline.](~/dataminer/images/IntegratedApp.png)<br>*Example of a DataMiner app in DataMiner 10.7.1*

> [!TIP]
> To view, add, edit, delete, or publish apps, users need the necessary [User-definable apps permissions](xref:DataMiner_user_permissions#modules--user-definable-apps) as well as the [DataMiner web apps](xref:DataMiner_user_permissions#general--dataminer-web-apps) user permission.

## Adding apps

To add a DataMiner app to your system, you can:

- [Deploy it from the Catalog](xref:Deploying_a_catalog_item).
- Create it [using the DataMiner App agent](xref:AIAgent_App_Agent) and [upload it](xref:Uploading_and_publishing_an_app#uploading-an-app) (supported from DataMiner 10.5.0 [CU22]/10.6.0 [CU10]/10.7.1 onwards<!-- RN 45878 -->).
- [Build your own app](xref:Develop_DataMiner_Apps#building-and-packaging-the-app) outside of DataMiner and [upload it](xref:Uploading_and_publishing_an_app#uploading-an-app) (supported from DataMiner 10.5.0 [CU22]/10.6.0 [CU10]/10.7.1 onwards<!-- RN 45878 -->).
- Create it [using the low-code editor](xref:Creating_custom_apps).

## Opening an app

To open a DataMiner app, do any of the following:

- On the [DataMiner landing page](xref:Accessing_the_web_apps#dataminer-landing-page), click the app.

  > [!NOTE]
  > Draft apps are not shown by default. To show them, enable the *Show drafts* toggle next to the search bar. Prior to DataMiner 10.4.0 [CU21]/10.5.0 [CU9]/10.5.12<!--RN 43966-->, click the cogwheel button on the landing page and activate *Show draft applications*.

  > [!TIP]
  > To make apps easier to find, you can [customize how apps are shown in sections](xref:LowCodeApps_organizing_landing_page) on the landing page.

- In DataMiner Cube, open the [*Apps* pane](xref:DataMiner_Cube_sidebar#apps-pane) in the sidebar and select the app.

- In a DataMiner web app, such as the Dashboards app, the Monitoring app, or a low-code app:

  1. Click the icon in the upper-left corner of the app.

     The icon depends on the app you have opened. For example, in the Dashboards app, this is a waffle icon, while in a low-code app, this is the icon that was selected for that app.

     A compact overview of all available web apps and DataMiner Apps will be displayed.

  1. Select the app.

     You can use the quick filter box in this overview to narrow down the list.

## Header bar, theme, and embedding

DataMiner apps can use the standard [web app header bar](xref:Accessing_the_web_apps#web-app-header-bar). Depending on the app, the header bar may use the app's accent color or your selected theme. An app can also use its own header bar or hide the standard header bar.

![A searchable table lists Starlink and OneWeb terminals with their connection status, uplink and downlink speeds, latency, and alert counts.](~/dataminer/images/Integrated_App2.png)<br>*Example of a DataMiner app with a custom header bar in DataMiner 10.7.1*

From DataMiner 10.6.0 [CU10]/10.7.1 onwards<!--RN 46917-->, the theme you select in your user settings (*Light*, *Dark*, or *System*) can also apply to app content that supports both light and dark color schemes. If an app manages its own theme, the user settings will show the message "Theme setting is managed by the app.", and your selected theme will not affect that app<!--RN 46973-->.

> [!TIP]
> If you add `?embed` to the URL of an app, the header bar is hidden. This is useful when you want to embed the app in another page.
