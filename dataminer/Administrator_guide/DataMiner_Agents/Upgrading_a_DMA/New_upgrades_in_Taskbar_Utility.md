---
uid: New_upgrades_in_Taskbar_Utility
description: "Use the New Upgrades flow in DataMiner Taskbar Utility to select an upgrade package, choose the Agents to upgrade, and let Orchestrator run the upgrade."
---

# New upgrades in DataMiner Taskbar Utility

With the New Upgrades flow, Orchestrator coordinates the upgrade across the selected Agents. The upgrade runs in a number of [upgrade phases](xref:Upgrade_phases).

The New Upgrades flow can run a full DataMiner upgrade or a package that contains only the phases it needs, such as a web upgrade package. For more information about web upgrade packages, see [Upgrading the DataMiner web apps](xref:Upgrading_Downgrading_Webapps).

## Prerequisites

- Make sure the DataMiner System meets the requirements in [Preparing to upgrade a DataMiner Agent](xref:Preparing_to_upgrade_a_DataMiner_Agent).

- Make sure the local DataMiner Agent is running. An authenticated local connection is required.

- If the DataMiner System contains a [DataMiner Probe (DMP)](xref:Adding_a_DataMiner_Probe), upgrade your system using the [Classic Upgrade flow](xref:Classic_upgrade_in_Taskbar_Utility) instead. The *New upgrades* option is not available for systems that contain a DMP.

- DataMiner 10.7.0/10.7.1 or higher.

- Orchestrator DxM version 1.11.0 or higher.

  > [!TIP]
  > See also: [Upgrading nodes to the latest DxM versions](xref:Managing_cloud-connected_nodes#upgrading-nodes-to-the-latest-dxm-versions)

## Running the upgrade

1. In the Windows taskbar, right-click the DataMiner Taskbar Utility icon and click *Upgrade*.

1. In the upper-right corner of the upgrade window, turn on the *New upgrades* switch.

   If the switch is not shown, verify that all [prerequisites](#prerequisites) are met.

1. To the right of the *Package* box, click the ellipsis button ("...") and select the DataMiner upgrade package (extension *.dmupgrade*).

   > [!NOTE]
   >
   > - From DataMiner 10.3.0/10.3.3 onwards, you can [upgrade the DataMiner web apps](xref:Upgrading_Downgrading_Webapps) separately from the core software, by means of a package available on the [DataMiner Software](https://community.dataminer.services/downloads/) page. However, note that when you install a full upgrade package, this will replace any previous web apps upgrade.
   > - If your system does not meet the prerequisites for a specific upgrade version, the upgrade package will not be accepted as a valid package.

1. Open the dropdown next to *Agents to upgrade* and select which Agents you want to upgrade:

   - *cluster*: Upgrades all Agents in the DataMiner System. This is the recommended option.

   - *localhost*: Upgrades only the Agent on which you are running DataMiner Taskbar Utility.

   > [!NOTE]
   > DataMiner Taskbar Utility cannot run the upgrade one Agent at a time (rolling). To do so, use [New upgrades in System Center](xref:New_upgrades_in_System_Center#running-the-upgrade).

1. Click *Upgrade* to start the upgrade procedure.

1. Wait until the upgrade has finished.

   For more information on what happens during the upgrade, see [Upgrade phases](xref:Upgrade_phases). If an upgrade fails or does not progress, see [Troubleshooting – New upgrades](xref:Troubleshooting_New_upgrades).

> [!CAUTION]
> If an upgrade is started using DataMiner Taskbar Utility, a button allows you to abort the upgrade in progress. However, be very careful with this functionality, as aborting an upgrade can potentially cause a DMA to no longer start up.
