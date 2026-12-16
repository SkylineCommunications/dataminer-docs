---
uid: Upgrading_a_DataMiner_Agent_in_System_Center
description: "Find the System Center upgrade procedures available for your DataMiner version and learn how to monitor the progress of a cluster upgrade in Cube."
---

# Upgrading a DataMiner Agent in System Center

Before you start, [prepare your DataMiner System for the upgrade](xref:Preparing_to_upgrade_a_DataMiner_Agent) and make sure you have the [Upgrade/Restore](xref:DataMiner_user_permissions#modules--system-configuration--agents--upgrade--restore) permission.

## Upgrade procedures

There are two ways to upgrade DataMiner Agents in System Center:

- The [classic upgrade flow](xref:Classic_upgrade_in_System_Center) is the default procedure. Prior to DataMiner 10.7.0/10.7.1, it is the only procedure available in System Center.

- The [new upgrades flow](xref:New_upgrades_in_System_Center) is available alongside the classic upgrade flow from DataMiner 10.7.0/10.7.1 onwards<!--RN 46980 + 74250-->. It is not available if you connect via a [remote access URL](xref:Accessing_DMS_remotely_with_Cube) or if your system contains a [DataMiner Probe](xref:Adding_a_DataMiner_Probe).

> [!TIP]
>
> - To find out which flow to choose, see [When to choose the new upgrades flow](xref:Upgrading_a_DataMiner_Agent#when-to-choose-the-new-upgrades-flow).
> - For details about the phases of the new flow, see [Upgrade phases](xref:Upgrade_phases)
> - For troubleshooting information for the new flow, refer to [Troubleshooting – New upgrades](xref:Troubleshooting_New_upgrades).

## Monitoring the upgrade

You can follow the upgrade in the *Progress* tab. The upgrade can take several minutes, depending on the network, the type of upgrade, and the size and complexity of your DataMiner System.

From DataMiner 10.5.0 [CU20]/10.6.0 [CU8]/10.6.11 onwards<!--RN 46504/46843-->, Cube also displays the status of a cluster upgrade next to the cluster name in the header: *Updating*, *Update done*, or *Update failed*. Only users with permission to view and launch upgrades can see *Update failed*.

During a full DMS upgrade, you can connect to any Agent that has completed its local upgrade. Prior to DataMiner 10.6.6/10.7.0<!--RN 45312-->, the only exception is the orchestrating Agent (the Agent from which the upgrade was triggered). You can connect to that Agent only after all Agents in the cluster have been upgraded.
