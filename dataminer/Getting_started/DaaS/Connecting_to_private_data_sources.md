---
uid: Connecting_to_private_data_sources
description: "Learn how to let a DaaS system access private data sources using DataMiner Edge, a site-to-site VPN connection, or Azure virtual network (VNet) peering."
---

# Connecting to private data sources with DaaS

If you are using a DaaS system, by default you will only be able to connect to data sources that can be accessed from dataminer.services over the internet. To make sure DaaS can also access private data sources, you can choose one of the following options:

| Option | When to use |
|--|--|
| [DataMiner Edge](#about-dataminer-edge) | Your data sources are on premises or in a remote location. This is the **recommended** option, unless Edge does not support your use case. |
| [Site-to-site VPN](#site-to-site-vpn) | Edge does not support your use case, and you want to connect your on-premises network or a network hosted by another cloud provider to DaaS. |
| [Azure VNet peering](#azure-vnet-peering) | Edge does not support your use case, and you have your own Azure virtual network (VNet) that contains your data sources or that is connected to them. |

## About DataMiner Edge

DataMiner Edge extends DataMiner to remote and on-premises environments. You can use either of the following modes to connect a DaaS system to private data sources:

- [Edge Gateway mode](xref:About_Edge_Gateways) uses secure communication tunnels to connect integrations running centrally in DaaS to selected remote data sources. Edge Gateways are available on DaaS systems by default. They require an on-premises agent to establish the tunnels.

- [Edge Node mode](xref:About_Edge_Nodes) runs Python-based connector integrations locally, close to the data sources, and synchronizes the collected data with DataMiner. Edge Nodes are available in preview from **DataMiner 10.6.10/10.7.0** onwards.

For detailed information, refer to [About DataMiner Edge](xref:DataMiner_Edge).

> [!NOTE]
> Edge Gateways only support specific connection types and have some limitations. For details, see [Supported connection types and limitations](xref:About_Edge_Gateways#supported-connection-types-and-limitations). If Edge does not fit your use case, use a site-to-site VPN connection or VNet peering instead.

## Site-to-site VPN

A site-to-site VPN connection creates an encrypted tunnel over the internet between your own network and the virtual network (VNet) of your DaaS system. Your network can be on premises or hosted by the cloud provider of your choice. Once the tunnel is up, DaaS can reach the private IP addresses in your network, and the other way around.

The connection consists of two ends:

- **Your end**: A VPN device (e.g., a firewall or router) in your network, which you configure and manage.
- **The DaaS end**: An [Azure VPN Gateway](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways), which Skyline enables in the VNet of your DaaS system.

### Setting up the connection

> [!TIP]
> If you are not familiar with the terminology used in this section, refer to the [Azure VPN Gateway FAQ](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-vpn-faq).

1. Make sure the following prerequisites are met:

   - You have a [supported VPN device](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpn-devices) with a static public IP address or a fully qualified domain name (FQDN), e.g., a dynamic DNS (DDNS) address.

   - Your VPN device supports one of the [cryptographic algorithms and key strengths](https://learn.microsoft.com/en-us/azure/vpn-gateway/ipsec-ike-policy-howto#cryptographic-algorithms--key-strengths) supported by Azure.

   - The address space of your network does not overlap with the DaaS address space. By default, the DaaS address space is 172.23.0.0/16. If this overlaps with your network, mention this in your request so that a different DaaS address space can be used.

1. Send an email to <daas@dataminer.services> to request a site-to-site VPN connection, and include the following information:

   | Required information | Description |
   |--|--|
   | Public IP address or FQDN | The public IP address or fully qualified domain name (e.g., a DDNS address) of your VPN device. |
   | Pre-shared key | The key to use to authenticate the VPN connection. |
   | Address space | The address space of the network(s) that should be reachable by your DaaS system. |
   | Cryptographic settings | The preferred cryptographic algorithms and key strengths. We prefer the most secure and efficient settings available on your device. |

   You can also provide the following optional information:

   | Optional information | Description |
   |--|--|
   | BGP settings | Your ASN and BGP peer IP address, if you want to use BGP to exchange routes. |
   | Gateway SKU | The required [gateway SKU](#gateway-skus), if the default does not meet your requirements. |
   | Redundancy mode | Whether you want [Active-Active mode](#gateway-redundancy-modes) instead of the default Active-Standby mode. |
   | Custom IPsec/IKE policy | The required [custom policy](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-compliance-crypto#ipsecike-policy-faq), if you do not want to use the default settings. |

   Include any other information that might be relevant for your specific setup.

   > [!NOTE]
   > The IPsec Phase 1 (Main Mode) lifetime is fixed to 28800 seconds for Azure VPN Gateways.

1. Wait for Skyline to enable the VPN Gateway.

   Skyline will then send you the following information:

   - The public IP address of the Azure VPN Gateway (two addresses in Active-Active mode).

   - The DaaS address space.

   - The BGP ASN (if BGP is used).

1. Configure your VPN device with the information provided by Skyline, using the same pre-shared key and cryptographic settings.

   The tunnel will be established once both ends are configured.

1. Verify that your DaaS system can reach the private data sources.

   For example, create an element in DataMiner that connects to one of the data sources, and check that it can communicate with it. If it cannot, check the tunnel status on your VPN device and the firewall rules in your network, and contact <daas@dataminer.services> if the problem persists.

### Gateway SKUs

By default, DaaS deployments use the [generation 1 VPN Gateway SKU *VpnGw1AZ*](https://learn.microsoft.com/en-us/azure/vpn-gateway/about-gateway-skus):

- At most 30 tunnels can be created.
- Throughput benchmark of 650 Mbps.
- Zone redundant (as indicated by "AZ" in the SKU): Gateway instances are automatically distributed across multiple Azure availability zones, which protects against zone-level failures.

You can request a different SKU during the setup. It is also possible to scale up to *VpnGw2AZ* or *VpnGw3AZ* (generation 1) later if necessary.

### Gateway redundancy modes

| | Active-Standby (default) | Active-Active |
|--|--|--|
| **Gateway instances** | Two instances, but only one processes traffic. | Two instances, both processing traffic. |
| **Public IP addresses to connect to** | One | Two (your VPN device must establish a tunnel to each) |
| **Failure behavior** | Azure automatically fails over to the standby instance. This may cause a brief reconnection. | The other instance continues to process traffic without failover. |

Use Active-Active mode if you require higher availability.

### Protocol

By default, the IKEv2 protocol is used. IKEv1 is possible but not recommended.

## Azure VNet peering

If you have your own Azure virtual network (VNet), you can connect it directly to the VNet of your DaaS system using [Azure virtual network peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview). Traffic between the two VNets stays on the Microsoft backbone network, so no VPN device or public IP address is needed between them.

This is useful in the following cases:

- Your data sources are hosted in your Azure VNet.

- Your Azure VNet acts as a hub that is connected to your own sites, e.g., via your own site-to-site VPN or ExpressRoute. DaaS can then reach the data sources in those sites through your VNet:

  ```mermaid
  flowchart LR
      A[DaaS VNet] -- VNet peering --> B[Your Azure VNet]
      B -- Your own VPN or ExpressRoute --> C[Your site with data sources]
  ```

  This requires additional configuration, as mentioned in the note under [Prerequisites](#prerequisites) below.

Compared to a dedicated site-to-site VPN connection between DaaS and your network, VNet peering offers lower latency and higher throughput on the Azure side, and does not require a VPN gateway in the DaaS VNet.

### Prerequisites

- The address space of your VNet must not overlap with the address space of the DaaS VNet. By default, the DaaS address space is 172.23.0.0/16. If this overlaps with your VNet, mention this in your request so that a different DaaS address space can be used.

- Peering must be configured on both sides. You create a peering from your VNet to the DaaS VNet, and Skyline creates the matching peering from the DaaS VNet to your VNet.

- You need permission to create peerings on your VNet, i.e., the *Network Contributor* role or equivalent.

> [!NOTE]
> Peering is not transitive. By default, DaaS can only reach resources inside your peered VNet, not the sites or networks that are connected to your VNet through your own VPN or ExpressRoute. To also reach those, your VNet gateway must forward the DaaS traffic. This is called [gateway transit](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview#gateways-and-on-premises-connectivity) and needs to be enabled on both sides of the peering. Alternatively, you can use a network virtual appliance (e.g., a firewall) in your VNet to forward the traffic. If you need this, mention it in your request, and include the address space of the sites that DaaS must reach.

### Setting up the peering

1. Send an email to <daas@dataminer.services> to request VNet peering, and include the following information:

   - The Microsoft Entra tenant ID of your VNet.

   - The subscription ID of your VNet.

   - The resource ID of your VNet. This is available on the *Properties* page of the VNet in the Azure portal.

   - The address space of your VNet.

   - Any other information that might be relevant for your specific setup.

1. Wait for Skyline to send you the details of the DaaS VNet.

   Skyline will provide the following information:

   - The resource ID of the DaaS VNet.

   - The DaaS address space.

1. In the Azure portal, [create a peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering#create-a-peering) from your VNet to the DaaS VNet.

   - Select the option to allow traffic between the virtual networks.

   - If the DaaS VNet is in a different Microsoft Entra tenant, specify the resource ID of the DaaS VNet and sign in to the other tenant when prompted.

1. Inform Skyline that your side of the peering has been created.

   Skyline will create the matching peering on the DaaS side.

1. In the Azure portal, check that the status of your peering is *Connected*.

1. Verify that your DaaS system can reach the private data sources.

   For example, create an element in DataMiner that connects to one of the data sources, and check that it can communicate with it. If it cannot, check the network security group and firewall rules in your VNet, and contact <daas@dataminer.services> if the problem persists.

> [!TIP]
> Make sure that the network security groups (NSGs) and firewalls in your VNet allow inbound traffic from the DaaS address space on the ports required by your data sources.
