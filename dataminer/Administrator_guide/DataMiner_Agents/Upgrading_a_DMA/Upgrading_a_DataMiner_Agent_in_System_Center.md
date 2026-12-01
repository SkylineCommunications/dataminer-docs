---
uid: Upgrading_a_DataMiner_Agent_in_System_Center
description: "Follow these instructions to upgrade a DataMiner Agent in System Center. Make sure you upgrade all DataMiner Agents in a DMS to the same version."
---

# Upgrading a DataMiner Agent in System Center

This page describes how to start a DataMiner upgrade from System Center. Select the tab for the upgrade flow you want to use.

From DataMiner 10.7.0/10.7.1 onwards, the *New upgrades* option is available by default on eligible DataMiner Systems when Orchestrator DxM 1.11.0 or later is available. You still need to turn on the *New upgrades* toggle to use this flow. For more information, see the [New upgrades](#tab/new-upgrades) tab below. If the option is not shown, the Classic flow is used.

## Performing a DataMiner upgrade

### [New upgrades](#tab/new-upgrades)

1. Go to *Apps* > *System Center*.

1. Select the *Agents* page.

1. Click *Upgrade...*.

   You do not need to select an Agent before opening the upgrade window.

1. Turn on *New upgrades* if this isn't the case already.

1. Under *Upgrade package*, select an available package. If the package is not listed, select *New package* and choose the upgrade package file.

1. If you want to stage the package before the maintenance window, click *Upload only*.

   This only uploads the package. Upgrade options are not applied during the upload. After the upload, select the package under *Available packages* before continuing with the upgrade. To check the staged package separately, click *Check prerequisites*.

1. Under *Upgrade DataMiner Agents*, leave *All Agents in cluster* selected.

   Upgrading the full System is recommended. Select individual Agents only when you have a specific operational reason and the package supports a partial upgrade.

1. Review the available upgrade options.

   For a Rolling upgrade, select *Rolling*. For more information, see [Upgrading a DataMiner System with New upgrades](xref:Upgrading_a_DataMiner_System).

1. Click *Execute* or *Upgrade* to start the upgrade procedure.

   The upgrade will run its prerequisite phase even if you did not run a separate check.

> [!NOTE]
> The New upgrades flow is not available yet when you connect to Cube through a Remote Cube relay or when the DataMiner System contains a DataMiner Probe (DMP).

### [Classic](#tab/classic)

1. Go to *Apps* > *System Center*.

1. In System Center, select the *Agents* page.

1. In the *Manage* tab, select the DMA you want to upgrade.

   > [!WARNING]
   > To make sure the system functions correctly, all DMAs in a cluster must run the same DataMiner version.

1. In the panel on the right, click the *Upgrade* button.

1. In the *Schedule* tab of the *Upgrade* window, under *Upgrade package*, select an upgrade package in one of the following two ways:

   - Select *Available packages* and then select one of the available packages in the list.

   - Select *New package* and click the ellipsis button ("...") to select the DataMiner upgrade package (extension *.dmupgrade*).

   > [!NOTE]
   >
   > - From DataMiner 10.3.0/10.3.3 onwards, you can [upgrade the DataMiner web apps](xref:Upgrading_Downgrading_Webapps) separately from the core software, by means of a package available on the [DataMiner Software](https://community.dataminer.services/downloads/) page. However, note that when you install a full upgrade package, this will replace any previous web apps upgrade.
   > - It is also possible to only upload a new package to the DMA, without installing it yet. To do so, when you have selected the package, click the *Upload only* button. However, note that if a package contains [prerequisite checks](xref:Preparing_to_upgrade_a_DataMiner_Agent#prerequisite-checks), these will also run when you upload the package.
   > - After you have used a specific package to execute an upgrade, it is marked as completed, and you will not be able to execute another upgrade with this package. However, it does remain displayed in the list of packages to make sure you have an overview of the upgrade history.
   > - If your system does not meet the prerequisites for a specific upgrade version, the upgrade package will not be accepted as a valid package.

1. Under *Upgrade DataMiner Agents*, select which Agents to upgrade:

   - To upgrade the entire cluster, select *All Agents in cluster*.

   - To upgrade one or more individual Agents, select *Individual Agents* and expand the *DataMiner Agents* section to select the Agents or add them by entering an external IP.

   > [!NOTE]
   > If you start an upgrade of one or more individual Agents, make sure no additional upgrade operation is started until this first upgrade has been fully completed.

1. If you do not want to use the default upgrade options settings, expand the *Advanced upgrade options* section and select the necessary upgrade options. For more information on these, options, see [default upgrade options](xref:Configuring_the_default_upgrade_options).

1. If you do not want to use the default policy for Agents in a Failover setup, open the section *Advanced Failover options* and select the Failover policy, which determines in what order the DMAs are upgraded. The following options are available:

   - *Default policy* (selected by default)

   - *Upgrade main and backup Agent simultaneously* (highly recommended; always use this option in case of a major upgrade, unless it is already the default policy)

   - *Upgrade backup Agent first, switch over and upgrade main* (legacy, and not recommended as it may lead to issues caused by different software versions within the cluster)

   - *Upgrade backup Agent first, switch over, upgrade main, then switch back again* (legacy, and not recommended as it may lead to issues caused by different software versions within the cluster)

1. Click *Upgrade* to start the upgrade procedure.

***

The upgrade process can take several minutes, depending on the network properties, the type of upgrade, and the size and complexity of your DataMiner System. You can follow the progress of the update in the *Progress* tab. From DataMiner 10.5.0 [CU20]/10.6.0 [CU8]/10.6.11 onwards<!--RN 46504/46843-->, the status of a cluster upgrade is also displayed next to the cluster name in the Cube header (*Updating*, *Update done*, or *Update failed*). Note that the *Update failed* status is only shown to users who have permission to view and launch upgrades.

During a full DMS upgrade, you can connect to any Agent that has completed its local upgrade. Prior to DataMiner 10.6.6/10.7.0<!--RN 45312-->, the only exception is the orchestrating Agent (i.e., the Agent from which the upgrade was triggered), which can only be accessed after all Agents in the cluster have been upgraded.
