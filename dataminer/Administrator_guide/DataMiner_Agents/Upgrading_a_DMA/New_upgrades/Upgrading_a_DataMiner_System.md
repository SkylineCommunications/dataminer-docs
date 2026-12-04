---
uid: Upgrading_a_DataMiner_System
description: "Use New upgrades in System Center to stage a package, check prerequisites, and run a parallel or rolling upgrade for a supported version transition."
---

# New upgrades in System Center

With *New upgrades*, Orchestrator coordinates the upgrade across the selected Agents.

The New upgrades flow can run a full DataMiner upgrade or a package that contains only the phases it needs, such as a web upgrade package. The package determines which phases appear in the *Progress* tab. For more information about web upgrade packages, see [Upgrading the DataMiner web apps](xref:Upgrading_Downgrading_Webapps).

## Prerequisites

- Make sure the DataMiner System meets the requirements in [Preparing to upgrade a DataMiner Agent](xref:Preparing_to_upgrade_a_DataMiner_Agent).

- Make sure the user starting the upgrade has the *Upgrade/Restore* permission.

- If the DataMiner System contains a [DataMiner Probe (DMP)](xref:Adding_a_DataMiner_Probe), upgrade your system using the [Classic upgrade](xref:Classic_upgrade_in_System_Center) instead. The *New upgrades* option is not available for systems that contain a DMP.

- If you connect to Cube through a Remote Cube relay, upgrade your system using the [Classic upgrade](xref:Classic_upgrade_in_System_Center) instead. The *New upgrades* option is not available over a Remote Cube relay.

- DataMiner 10.7.0/10.7.1 or higher.

- Orchestrator DxM version 1.11.0 or higher.

  > [!TIP]
  > See also: [Upgrading nodes to the latest DxM versions](xref:Managing_cloud-connected_nodes#upgrading-nodes-to-the-latest-dxm-versions)

## Running the upgrade

1. In DataMiner Cube, go to *Apps* > *System Center*.

1. In System Center, select the *Agents* page.

1. Click the *Upgrade* button in the lower-right corner. You do not need to select an Agent first.

1. Enable the *New upgrades* switch in the upper-right corner of the *Upgrade* window.

   If the toggle button is not shown, verify that all [prerequisites](#prerequisites) are met.

1. In the *Schedule* tab, under *Upgrade package*, select an upgrade package in one of the following two ways:

   - Select *Available packages* and then select one of the available packages in the list.

   - Select *New package* and click the ellipsis button ("...") to select the DataMiner upgrade package (extension *.dmupgrade*).

   > [!NOTE]
   >
   > - From DataMiner 10.3.0/10.3.3 onwards, you can [upgrade the DataMiner web apps](xref:Upgrading_Downgrading_Webapps) separately from the core software, by means of a package available on the [DataMiner Software](https://community.dataminer.services/downloads/) page. However, note that when you install a full upgrade package, this will replace any previous web apps upgrade.
   > - To stage a package and optionally check its prerequisites before the maintenance window, see [Upload an upgrade package](xref:Preparing_to_upgrade_a_DataMiner_Agent#upload-an-upgrade-package).
   > - After you have used a specific package to execute an upgrade, it is marked as completed, and you will not be able to execute another upgrade with this package. However, it does remain displayed in the list of packages to make sure you have an overview of the upgrade history.
   > - If your system does not meet the prerequisites for a specific upgrade version, the upgrade package will not be accepted as a valid package.

1. Under *Upgrade DataMiner Agents*, select which Agents to upgrade:

   - To upgrade the entire cluster, select *All Agents in cluster*.

   - To upgrade one or more individual Agents (i.e., a partial upgrade), select *Individual Agents* and expand the *DataMiner Agents* section to select the Agents or add them by entering an external IP.

   > [!NOTE]
   >
   > - If you start an upgrade of one or more individual Agents, make sure no additional upgrade operation is started until this first upgrade has been fully completed.
   > - If you need a partial upgrade, check that the package and [version transition](#partial-and-rolling-upgrade-support) support it, then select only the Agents you want to upgrade. The other Agents will stay on their current versions. You can upgrade the selected Agents in parallel or, if the transition supports it, one at a time.

1. Specify how the selected Agents will run the [offline phase](xref:Understanding_upgrade_phases#offline-upgrade):

   - **Parallel (default)**: When the *Rolling* option is disabled, all selected Agents will run the offline phase at the same time.

   - **Rolling**: For a [supported version transition](#partial-and-rolling-upgrade-support), enable the *Rolling* checkbox. The online phase will run in parallel, but only one Agent at a time will run the offline phase. Orchestrator determines the order. You cannot change the order or the number of Agents that go offline together.

     A rolling upgrade does not guarantee uninterrupted service. Availability depends on your system, the package, and whether you [use a rolling upgrade script](xref:Using_a_rolling_upgrade_script) to move elements away from each Agent before it goes offline.

1. Click *Execute* or *Upgrade* to start the upgrade procedure.

   The upgrade will start with the prerequisite phase even if you have already run a separate check. Uploaded packages are deleted only after the upgrade completes successfully on all Agents.

## Partial and Rolling upgrade support

The following rules apply to full DataMiner upgrade packages. Other package types can have different rules.

| Versions in the System | Target transition | Partial | Rolling |
|---|---|---|---|
| Mixed versions | A version already running on an Agent | Supported | Supported<sup>*</sup> |
| Mixed versions | A version not already running on an Agent | Not supported | Not supported |
| All Agents run the same version | A newer Cumulative Update (CU) in the same Main Release | Supported | Supported |
| All Agents run the same version | A newer Feature Release in the same Feature Release series | Supported | Supported |
| All Agents run the same version | An older Cumulative Update (CU) in the same Main Release | Supported | Supported |
| All Agents run the same version | A lower Main Release or Feature Release | Not supported | Not supported |
| All Agents run the same version | Main Release to Feature Release, or Feature Release to Main Release | Not supported | Not supported |
| All Agents run the same version | A new Main Release or another release series | Not supported | Not supported |

<sup>*</sup> Partial and Rolling upgrades both require the target version to already be running on an Agent in a mixed-version System. Rolling has one additional requirement: every participating Agent must be compatible with the target release. For mixed Cumulative Updates within one Main Release, this condition is automatically met. It matters when the mixed versions include incompatible Main Release/Feature Release types or release series: Partial can target an existing version, while Rolling is blocked.

> [!NOTE]
> A full-cluster Parallel upgrade is supported regardless of the versions currently running in the System or the target version. This applies when all Agents participate in the upgrade; normal package, prerequisite, and health checks still apply.

The first move from a System earlier than DataMiner 10.7.0/10.7.1 to DataMiner 10.7.0/10.7.1 cannot be performed as a Rolling upgrade.

If a transition is not allowed, the error is reported when the upgrade is started and validated, before any Agent upgrade steps run. The flow does not automatically switch to another upgrade method.

## Monitoring and troubleshooting

The *Progress* tab shows the status of each [upgrade phase](xref:Understanding_upgrade_phases) and its steps. For log locations and recovery guidance, see [Troubleshooting New upgrades](xref:Troubleshooting_Orchestrator_upgrades).
