---
uid: IpNetworkExplorer_getting_started
---

# Getting started with IP Network Explorer

When you open the IP Network Explorer app, you will see a topology overview of the network switches managed by your DataMiner System.

![Topology overview showing the network switches managed by the DataMiner System](~/solutions/images/NS_manual_topology.png)

<!--
## Draft section, scanning is temporarily not available, it will be added again later
## Scanning the network

If you do not see any network switches or only a partial topology, scan your network to detect supported network switches and update the connectivity information:

1. In the upper-right corner of the *Topology* page, click *Scan*.

   ![Scan button in the upper-right corner of the Topology page](~/solutions/images/NS_manual_scan-network.png)

1. If this is the first time you run a scan, define a default IP scan range.

   Future scans will automatically use this range. You can update the default IP scan range at any time in the [application settings](xref:IpNetworkExplorer_UI_overview#application-settings).

   ![Window for setting the default IP scan range](~/solutions/images/NS_manual_default-scan-range.png)

To run a one-time custom scan, click the arrow next to *Scan* and select *Custom scan*.

![Custom scan option in the Scan menu](~/solutions/images/NS_manual_custom-scan.png)

Once the scan starts, IP Network Explorer will:

1. Identify supported network devices in your network.

1. Create an element for each discovered device.

1. Analyze the Link Layer Discovery Protocol (LLDP) information on the devices.

1. Analyze the Cisco Discovery Protocol (CDP) information on the Cisco IOS and NX OS devices.

1. Create the required DCF connections in DataMiner.
-->

## Refreshing the connections

To refresh the connections between network devices, click *Scan connections*.

The system will analyze the existing LLDP and CDP data from known devices and update the connection information when applicable.

By default, removed connections will not be automatically deleted. You can adjust this behavior in the [application settings](xref:IpNetworkExplorer_UI_overview#application-settings).
