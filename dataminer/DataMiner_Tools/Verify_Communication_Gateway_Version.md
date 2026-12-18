---
uid: Verify_Communication_Gateway_Version
description: "Learn about the Verify Communication Gateway Version prerequisite check and how to resolve it before upgrading DataMiner."
---

# Verify Communication Gateway Version

From DataMiner 10.7.1/10.8.0 onwards<!-- RN 46798 -->, the *Verify Communication Gateway Version* prerequisite check is included in upgrade packages. It verifies that the installed [CommunicationGateway DxM](xref:DataMinerExtensionModules#communicationgateway) is version 5.3.5 or higher. If an older version is installed, the upgrade is blocked.

If the installed CommunicationGateway DxM version is older than 4.0.0, the check also identifies the following connectors that use an outdated version of the `Skyline.DataMiner.DataSources.OpenConfig.Gnmi.Protocol` NuGet package:

- Arista eOS Manager versions older than 1.0.0.5
- CISCO Nexus versions older than 3.0.7.3

## Fixing a failing prerequisite check

To resolve this, do the following:

- Upgrade the CommunicationGateway DxM to version 5.3.5 or higher. See [Upgrading nodes to the latest DxM versions](xref:Managing_cloud-connected_nodes#upgrading-nodes-to-the-latest-dxm-versions).

- If any elements use one of the listed connectors, configure them to use a connector version that uses version 6.0.0 or higher of the NuGet package.

- Remove listed connector versions that are not in use.

> [!NOTE]
> The additional connector check only detects the connectors listed above. Make sure that no other connectors in use depend on a version of the NuGet package older than 6.0.0.
