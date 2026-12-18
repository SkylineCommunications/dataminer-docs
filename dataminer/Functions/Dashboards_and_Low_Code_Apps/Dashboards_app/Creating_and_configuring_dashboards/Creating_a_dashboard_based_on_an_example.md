---
uid: Creating_a_dashboard_based_on_an_example
description: "Create a DataMiner dashboard from an imported example, choose its name, location, and security settings, and customize its content and layout."
---

# Creating a dashboard based on an example

Instead of creating a dashboard from scratch, you can instead first import an example dashboard and then edit this dashboard.

> [!NOTE]
> Importing example dashboards is only possible if such dashboards have been placed in the folder `C:\Skyline DataMiner\ImportDashboards` on the server.

1. On the home page of the app, in the upper-right corner, click the downward arrow button next to *Add* and select *From import*. Prior to DataMiner 10.5.0 [CU11]/10.6.2<!--RN 44222-->, select *Start with an example dashboard*.

   ![Add dashboard from import (details pane)](~/dataminer/images/Add_dashboard_from_import.png)<br>*Dashboards app in DataMiner 10.6.3*

   Alternatively, you can also right-click the list of dashboards in the navigation pane on the left and select *Add* > *From import*. Prior to DataMiner 10.5.0 [CU11]/10.6.2<!--RN 44222-->, you can click the ellipsis button in the upper-right corner of the dashboard list and select *Import dashboard*.

   ![Add dashboard from import (navigation pane)](~/dataminer/images/Add_dashboard_from_import2.png)<br>*Dashboards app in DataMiner 10.6.3*

1. In the pop-up window, next to the dashboard you want to import, click the *Import* button.

1. Optionally, change the name of the dashboard.

1. If you wish to place the dashboard in a particular folder in the list of dashboards, specify the folder name in the *Location* box, or click the box and select the folder in the tree view below it.

   If you right-clicked a particular folder at the start of this procedure, this folder will automatically be selected.

1. In the *Security* box, select whether other users should be able to view and edit the dashboard.

   > [!NOTE]
   > - Once the dashboard has been created, you can further refine which users have which level of access in the dashboard options. See [Configuring security for a dashboard](xref:Configuring_dashboard_security).
   > - The built-in Administrator account always has full access to all dashboards.

1. Click *OK*.

1. Click the pencil icon in the upper-right corner to start editing the example dashboard.

1. Optionally, fine-tune the dashboard settings. See [Changing dashboard settings](xref:Changing_dashboard_settings).

1. Optionally, fine-tune the dashboard layout. See [Configuring the dashboard layout](xref:Configuring_the_dashboard_layout).

1. Configure the necessary components. See [Configuring components](xref:Configuring_components).

1. When the dashboard is ready, in the upper-right corner of the screen, click the “x” icon.

> [!NOTE]
> The following characters are not allowed in the name of a dashboard or dashboard folder: / \\ : ; \* ? \< \> \| °<br>If you do specify a backslash (“\\”) in a folder name, this will not become part of the folder name. Instead a subfolder will be created, with the characters after the backslash as its name.
