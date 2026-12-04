---
uid: DataMiner_Apps
description: Learn how to open DataMiner apps, navigate between them, adjust your settings, and find information on creating and managing apps.
---

# DataMiner Apps

DataMiner apps provide access to functionality and data tailored to your needs. You can open them from the DataMiner landing page, DataMiner Cube, or another DataMiner web app, using your DataMiner sign-in.

![A stacked bar chart shows daily Starlink data usage by category. A list ranks terminals by data usage, and a table shows usage by service line or product.](~/dataminer/images/Integrated_App.png)<br>*Example of a DataMiner app: Terminal Control Center in DataMiner 10.7.1*

## Opening an app

To open a DataMiner app, do any of the following:

- On the [DataMiner landing page](xref:Accessing_the_web_apps#dataminer-landing-page), click the app.

  > [!NOTE]
  > Draft apps are not shown by default. To show them, enable the *Show drafts* toggle next to the search bar. Prior to DataMiner 10.4.0 [CU21]/10.5.0 [CU9]/10.5.12<!--RN 43966-->, click the cogwheel button on the landing page and activate *Show draft applications*.

- In DataMiner Cube, open the [*Apps* pane](xref:DataMiner_Cube_sidebar#apps-pane) in the sidebar and select the app.

- In a DataMiner web app, such as the Dashboards app, the Monitoring app, or a low-code app:

  1. Click the icon in the upper-left corner of the app.

     The icon depends on the app you have opened. For example, in the Dashboards app, this is a waffle icon, while in a low-code app, this is the icon that was selected for that app.

     A compact overview of all available web apps and DataMiner Apps will be displayed.

  1. Select the app.

     You can use the quick filter box in this overview to narrow down the list.

## Header bar, theme, and embedding

DataMiner apps can use the standard [web app header bar](xref:Accessing_the_web_apps#web-app-header-bar). Depending on the app, the header bar may use the app's accent color or your selected theme. An app can also use its own header bar or hide the standard header bar.

From DataMiner 10.6.0 [CU10]/10.7.1 onwards<!--RN 46917-->, the theme you select in your user settings (*Light*, *Dark*, or *System*) can also apply to app content that supports both light and dark color schemes. If an app manages its own theme, the user settings will show the message "Theme setting is managed by the app.", and your selected theme will not affect that app<!--RN 46973-->.

> [!TIP]
> If you add `?embed` to the URL of an app, the header bar is hidden. This is useful when you want to embed the app in another page.

## Creating apps

There are different ways to create an app:

- Build and edit an app directly in the [low-code editor](xref:Creating_custom_apps) by configuring pages, components, and actions. This is useful when you want to build and adjust apps in DataMiner without writing code.

- [Build an integrated app](xref:Creating_an_integrated_app) outside DataMiner, for example with the DataMiner App agent or by developing it yourself, and upload it to your system. This can be useful for apps that need a custom look and feel or functionality beyond what the low-code editor offers.

## Managing apps

The following topics apply to DataMiner apps:

- [Configuring app security](xref:LowCodeApps_security_config): Specify which users can view or edit an app.

- [Organizing the apps on the landing page in sections](xref:LowCodeApps_organizing_landing_page): Group apps in sections on the DataMiner landing page.

To view, add, edit, delete, or publish apps, users also need the necessary [User-definable apps permissions](xref:DataMiner_user_permissions#modules--user-definable-apps) as well as the [DataMiner web apps](xref:DataMiner_user_permissions#general--dataminer-web-apps) user permission.
