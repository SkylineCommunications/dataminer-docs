---
uid: IpNetworkExplorer_getting_started
description: The first time you open the IP Network Explorer, scan your network to detect supported network switches and update connectivity information.
---

# Getting started with IP Network Explorer

IP Network Explorer displays the network switches and connections managed by your DataMiner System.

## Opening the app

1. Go to the root page of your DataMiner System.

1. Select *IP Network Explorer*.

   The *Topology* page will open and show the current network status. The devices and connections are color-coded based on real-time alarm data.

   ![Topology overview showing the network switches managed by the DataMiner System](~/solutions/images/NS_manual_topology.png)

For more information about the other pages and the available options, refer to the [IP Network Explorer UI overview](xref:IpNetworkExplorer_UI_overview).

## Initial topology data

The topology is based on the supported network devices and the discovery data that are already available in your DataMiner System.

For a device to appear in the topology, it must be monitored by a supported DataMiner connector. For more information, see [Supported devices and protocols](xref:IpNetworkExplorer_Supported_Devices_And_Protocols).

If the topology is incomplete, refresh the connection information. IP Network Explorer uses the existing Link Layer Discovery Protocol (LLDP) and Cisco Discovery Protocol (CDP) data from known devices.

## Refreshing connections

1. Open the *Topology* page.

1. Click *Scan* in the upper-right corner of the page, and then select *Scan connections*.

   ![Scan menu showing the Scan connections option](~/solutions/images/NS_manual_scan-network.png)

   IP Network Explorer will analyze the existing LLDP and CDP data and update the connection information when applicable.

## Opening the API specification

Open the following URL in a browser:

`http(s)://<DMA hostname or IP address>/public/api/ip-network-explorer/v1/openapi.json`

Replace `<DMA hostname or IP address>` with the hostname or IP address of a DataMiner Agent in your DataMiner System.
