---
uid: New_upgrades_in_System_Center
description: "Use New upgrades in System Center to stage a package, check prerequisites, and run a parallel or rolling upgrade for a supported version transition."
---

# New upgrades in System Center

With the New Upgrades flow, Orchestrator coordinates the upgrade across the selected Agents. The upgrade runs in a number of [upgrade phases](xref:Upgrade_phases).

The New Upgrades flow can run a full DataMiner upgrade or a package that contains only the phases it needs, such as a web upgrade package. The package determines which phases appear in the *Progress* tab. For more information about web upgrade packages, see [Upgrading the DataMiner web apps](xref:Upgrading_Downgrading_Webapps).

## Prerequisites

- Make sure the DataMiner System meets the requirements in [Preparing to upgrade a DataMiner Agent](xref:Preparing_to_upgrade_a_DataMiner_Agent).

- Make sure the user starting the upgrade has the *Upgrade/Restore* permission.

- If the DataMiner System contains a [DataMiner Probe (DMP)](xref:Adding_a_DataMiner_Probe), upgrade your system using the [Classic Upgrade flow](xref:Classic_upgrade_in_System_Center) instead. The *New upgrades* option is not available for systems that contain a DMP.

- If you connect to Cube through a Remote Cube relay, upgrade your system using the [Classic Upgrade flow](xref:Classic_upgrade_in_System_Center) instead. The *New upgrades* option is not available over a Remote Cube relay.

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
   > - To stage a package and optionally check its prerequisites before the maintenance window, see [Upload an upgrade package](xref:Preparing_to_upgrade_a_DataMiner_Agent#upload-upgrade-packages-before-an-upgrade).
   > - After you have used a specific package to execute an upgrade, it is marked as completed, and you will not be able to execute another upgrade with this package. However, it does remain displayed in the list of packages to make sure you have an overview of the upgrade history.
   > - If your system does not meet the prerequisites for a specific upgrade version, the upgrade package will not be accepted as a valid package.

1. Under *Upgrade DataMiner Agents*, select which Agents to upgrade:

   - To upgrade the entire cluster, select *All Agents in cluster*.

   - To upgrade one or more individual Agents (i.e., a partial upgrade), select *Individual Agents* and expand the *DataMiner Agents* section to select the Agents or add them by entering an external IP.

   > [!NOTE]
   >
   > - If you start an upgrade of one or more individual Agents, make sure no additional upgrade operation is started until this first upgrade has been fully completed.
   > - If you need a partial upgrade, check that the package and [version transition](#partial-and-rolling-upgrade-support) support it, then select only the Agents you want to upgrade. The other Agents will stay on their current versions. You can upgrade the selected Agents in parallel or, if the transition supports it, one at a time.

1. Specify how the selected Agents will run the [offline phase](xref:Upgrade_phases#offline-upgrade):

   - **Parallel (default)**: When the *Rolling* option is disabled, all selected Agents will run the offline phase at the same time.

   - **Rolling**: Enable the *Rolling* checkbox to limit downtime. The online phase will run in parallel, but only one Agent at a time will go offline, so the other Agents keep running while each one is upgraded. Orchestrator determines the order. You cannot change the order or the number of Agents that go offline together.

     Rolling upgrades are only possible for certain version transitions. See [Partial and rolling upgrade support](#partial-and-rolling-upgrade-support).

     A rolling upgrade does not guarantee uninterrupted service. Availability depends on your system, the package, and whether you [use a rolling upgrade script](xref:Using_a_rolling_upgrade_script) to move elements away from each Agent before it goes offline.

1. Click *Upgrade* to start the upgrade procedure.

## Partial and rolling upgrade support

You can only upgrade individual Agents (a *partial* upgrade) or take Agents offline one at a time (a *rolling* upgrade) for certain version changes. In short:

- **Within the same release series**, both are possible. For example, you can go from one Cumulative Update (CU) to another in the same Main Release, or from one Feature Release to a newer one in the same Feature Release series.

- **To a new Main Release, another release series, or a lower version**, both are not possible. In that case, upgrade all Agents in the cluster at the same time (parallel).

The table below lists the exact cases. It applies to full DataMiner upgrade packages. Other package types can have different rules.

The first column describes the current state of your system. If the Agents already run different versions (e.g., because an earlier partial upgrade was not completed), the system is in a mixed state.

| Current state of the system | Version you want to upgrade to | Partial | Rolling |
|---|---|---|---|
| All Agents run the same version | A newer CU in the same Main Release | Supported | Supported |
| All Agents run the same version | An older CU in the same Main Release | Supported | Supported |
| All Agents run the same version | A newer Feature Release in the same Feature Release series | Supported | Supported |
| All Agents run the same version | A lower Main Release or Feature Release | Not supported | Not supported |
| All Agents run the same version | A switch from Main Release to Feature Release, or the other way around | Not supported | Not supported |
| All Agents run the same version | A new Main Release or another release series | Not supported | Not supported |
| Agents run different versions | A version that is already running on one of the Agents | Supported | Supported<sup>*</sup> |
| Agents run different versions | A version that is not running on any Agent yet | Not supported | Not supported |

\* Rolling is only supported if all participating Agents are compatible with the target version. This is always the case for different CUs within the same Main Release. If the Agents run versions from different Main Releases, Feature Releases, or release series, a partial upgrade to an existing version is still possible, but a rolling upgrade is blocked.

> [!NOTE]
>
> - A parallel upgrade of all Agents in the cluster is supported regardless of the current and target versions, provided the normal package, prerequisite, and health checks pass.
> - The first upgrade from a version earlier than DataMiner 10.7.0/10.7.1 to DataMiner 10.7.0/10.7.1 cannot be performed as a rolling upgrade.

If a transition is not allowed, an error will be reported when you start the upgrade, before any Agent is upgraded. The upgrade will not automatically switch to another upgrade method.
