---
uid: Upgrading_a_DataMiner_System
description: "Learn how to use New upgrades in DataMiner Cube or Taskbar Utility to upgrade a DataMiner System and choose Rolling upgrades."
---

# Upgrading a DataMiner System with New upgrades

From DataMiner 10.7.0/10.7.1 onwards, the **New upgrades** flow is available by default on eligible DataMiner Systems when Orchestrator DxM 1.11.0 or later is available.

Available by default means that the *New upgrades* switch is offered. It does not mean that every upgrade automatically uses this flow. Always check the switch in the upgrade window before starting an upgrade.

Cube can remember the previous selection of this switch. DataMiner Taskbar Utility starts each upgrade window with the switch turned off, so turn it on explicitly when you want to use New upgrades.

The Classic and New upgrades flows are both supported:

- The **Classic** flow uses the traditional DataMiner upgrade process.
- The **New upgrades** flow uses Orchestrator to coordinate the upgrade, supports separate prerequisite checks, and supports Rolling upgrades for compatible transitions.

The New upgrades flow can run a full DataMiner upgrade or a package that contains only the phases it needs, such as a web upgrade package. The package determines which phases appear in the *Progress* tab. For more information about web upgrade packages, see [Upgrading the DataMiner web apps](xref:Upgrading_Downgrading_Webapps).

For an explanation of the upgrade phases and how Parallel and Rolling upgrades affect them, see [Understanding upgrade phases](xref:Understanding_upgrade_phases).

Rolling upgrades do not guarantee uninterrupted DataMiner functionality. Availability depends on your System, the package, and any swarming performed by an automation script.

For a full System upgrade, leave *All Agents in cluster* selected unless you have a specific reason to perform a partial upgrade.

## Before you start

1. Make sure the DataMiner System meets the requirements in [Preparing to upgrade a DataMiner Agent](xref:Preparing_to_upgrade_a_DataMiner_Agent).

1. Make sure the user starting the upgrade has the *Upgrade/Restore* permission.

1. If the DataMiner System contains a [DataMiner Probe (DMP)](xref:Adding_a_DataMiner_Probe), use the Classic flow. The New upgrades flow is not available for Systems that contain a DMP.

1. If you connect to Cube through a Remote Cube relay, use the Classic flow. The New upgrades flow is not available over a Remote Cube relay.

If the *New upgrades* switch is not offered on a System running DataMiner 10.7.0/10.7.1 or later, verify that Orchestrator DxM 1.11.0 or later is available on the Agents. This version should already be available with DataMiner 10.7.0/10.7.1 and later. If it is not, update the Orchestrator DxM through dataminer.services using the [Admin app](https://admin.dataminer.services), as described in [Upgrading nodes to the latest DxM versions](xref:Managing_cloud-connected_nodes#upgrading-nodes-to-the-latest-dxm-versions).

## Checking prerequisites separately

The New upgrades flow lets you distribute a package once and optionally check its prerequisites separately from the upgrade. This is useful when you want to identify and correct problems before the maintenance window, and check the same package again without uploading it again.

Running a separate prerequisite check is optional. The actual upgrade always starts with its prerequisite phase, whether or not you ran a separate check beforehand.

1. In System Center, select New upgrades and select the package.

1. Click *Upload only*.

   The package will be distributed to the Agents. Unlike the Classic flow, this action does not execute the package's prerequisite checks.

1. Select the uploaded package under *Available packages*.

1. Click *Check prerequisites*.

   Cube will start a separate prerequisite execution and show its progress in the *Progress* tab. The package will remain available after the check.

1. Correct any reported problems and repeat the prerequisite check as needed.

1. Click *Execute* when the checks are successful to start the upgrade.

   You can also skip the separate check and click *Execute* after uploading the package. The upgrade will still start with its prerequisite phase.

A successful separate prerequisite check does not guarantee that the later upgrade can start or that the selected partial or Rolling upgrade is supported. See [Partial and Rolling upgrade support](#partial-and-rolling-upgrade-support).

> [!NOTE]
> Uploaded upgrade packages are deleted only after the upgrade has completed successfully on all Agents.

## Upgrade options

### Parallel upgrade

In a Parallel upgrade, all participating Agents execute the [offline phase](xref:Understanding_upgrade_phases#offline-upgrade) concurrently. This is the default New upgrades behavior.

In Cube, leave *Rolling* cleared. In Taskbar Utility, Parallel is the only available behavior.

### Rolling upgrade

In a Rolling upgrade, the online phase runs in parallel across all selected Agents, but the Orchestrator executes the [offline phase](xref:Understanding_upgrade_phases#offline-upgrade) on one internal batch at a time. In the current Cube flow, each batch contains one Agent. The Orchestrator determines the order. You cannot set the order or configure the number of Agents handled together.

To select Rolling in Cube:

1. Open the upgrade window from the *Agents* page.

1. Turn on *New upgrades*.

1. Leave *All Agents in cluster* selected, or select the Agents to include in the upgrade.

1. In the options, select *Rolling*.

1. Click *Execute* or *Upgrade*.

For supported transitions and additional requirements, see [Partial and Rolling upgrade support](#partial-and-rolling-upgrade-support).

### Partial upgrade

You can select individual Agents instead of the whole cluster when the package and the selected flow support this. A partial upgrade works with both the Parallel or Rolling option. Agents that are not selected remain on their current versions.

We strongly recommend upgrading the entire cluster at once. However, if you have a specific operational reason, you can select individual Agents instead.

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

The *Progress* tab shows the phase and step status reported by the execution. For monitoring, log locations, and recovery guidance, see [Troubleshooting New upgrades](xref:Troubleshooting_Orchestrator_upgrades).
