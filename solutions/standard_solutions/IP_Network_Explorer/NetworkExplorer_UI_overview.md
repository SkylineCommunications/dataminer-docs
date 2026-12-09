---
uid: IpNetworkExplorer_UI_overview
description: Discover the IP Network Explorer UI and quickly understand topology health, port insights, flow tracking, and settings for smarter network operations.
---

# IP Network Explorer UI overview

## Topology

The **Topology** page provides an overview of your network status based on real-time alarm data from your DataMiner System.

Network devices and connections are color-coded to indicate their status.

Click any [device](#device-details) or [connection](#connection-details) to view more details.

![Topology overview showing the status of network devices and connections](~/solutions/images/NS_manual_topology.png)

### Topology selection

A topology selector is available on the left side of the header bar. Use the dropdown list to choose which topology to display.

Topologies make it possible to:

- Visualize the same network segments in different ways.
- Focus on specific parts of the network.
- Create clearer overviews for different operational needs.
- Separate logical, geographical, or functional network structures.

When you select a topology, the view updates immediately to reflect the chosen configuration.

### Topology settings

You can adjust the network visualization in the settings window:

- *Link Color*: Color links according to their operational status or the output utilization of the interface.
- *Link Labels*: Always show the interface output bitrate and utilization, or show this information only when you hover over the link.
- *Parallel Links*: Group parallel links to keep the topology clear, or show them individually. When links are grouped, you can hover over a connection to display the individual links.

![Topology connection analytics showing link status and utilization](~/solutions/images/NS_manual_topology_analytics.png)

### Device details

The **Device Details** pane provides an overview of the overall health of a device.

![Device details pane showing the overall health of a device](~/solutions/images/NS_manual_device-details.png)

### Connection details

The **Connection Details** pane provides detailed insights into a connection.

Click *Expand* above a trend graph to open its interactive view.

![Connection details pane showing information and trend graphs for a connection](~/solutions/images/NS_manual_connection-details.png)

### Manage topology

Use *Manage Topologies* in the topology dropdown list to create, update, or delete topologies.

In the topology overview, use the pencil icon to edit a topology or the garbage can icon to delete a topology.

![Manage Topologies window with options to edit or delete topologies](~/solutions/images/NS_topology_settings.png)

### Creating a topology

To create a topology:

1. In *Manage Topologies*, click *Add Topology*.

   A pop-up window will open.

1. Enter a unique name in *Name*.

   The name will be shown in the topology dropdown list.

1. Select a view in *View filter*.

   Only elements in the selected view or its subviews will be included in the topology. This allows you to create a purpose-driven network visualization based on your existing view structure.

1. Click *Save*.

   The new topology will appear immediately in the topology selector.

![Pop-up window for creating a topology](~/solutions/images/NS_manual_add_topology.png)

### Refreshing the connections

To refresh the connections between network devices, click *Scan connections* under the scan button in the upper right of the UI.

The system will analyze the existing LLDP and CDP data from known devices and update the connection information when applicable.

By default, removed connections will not be automatically deleted. You can adjust this behavior in the [application settings](xref:IpNetworkExplorer_UI_overview#application-settings).

## Flows

The **Flows** page is similar to the **Topology** page, but it is specifically used to track multicast traffic in the network.

Use the filter box on the left side of the page to find a multicast flow. Multicast flows are grouped by group address, and the available source addresses are shown under each group address.

To highlight a multicast route temporarily, click the multicast. To highlight a route permanently, click the pin icon.

Pinned multicast routes are shown above the multicast list. You can:

- Click the colored dot to change the route color.
- Use the grid icon to the left of the colored dot to drag a route up or down when routes overlap.
- Click the icon to the right of a pinned route to remove it.

![Flows page showing multicast routes and pinned routes](~/solutions/images/NS_manual_flows.png)

## Ports

The **Ports** page shows an overview of all ports for the selected network device.

To switch devices, use the dropdown list in the upper-left corner.

![Ports page showing the ports of the selected network device](~/solutions/images/NS_manual_ports.png)

Click *Compare* in the upper-right corner to view the ports of two devices side by side.

![Port comparison for two network devices](~/solutions/images/NS_manual_ports_compare.png)

## Dashboard

The **Dashboard** page provides an overview of the selected devices in the current topology.

At a glance, you can see:

- The number of devices.
- The overall health status.
- The number of alarms.
- The devices with the highest number of active alarms.

The alarm history shows how the number of alarms in your network has evolved over time.

At the bottom of the page, the dashboard shows the distribution of brands, models, and operating system versions.

![Dashboard showing device health, alarms, alarm history, and device distribution](~/solutions/images/NS_manual_dashboard.png)

## Application settings

To open the application settings, click the cogwheel button in the upper-right corner of the header bar.

In the application settings window, you can manage topology visualization options and access the advanced settings menu. The advanced settings allow you to change the default IP scan range and adjust the automatic removal behavior for removed connections.

![Application settings window showing topology and advanced settings](~/solutions/images/NS_manual_settings.png)
