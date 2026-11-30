---
uid: Upgrading_a_DataMiner_System
description: "Learn how to upgrade a DataMiner System with Orchestrator, choose an upgrade flow, run Rolling upgrades, and troubleshoot failures."
---

# Upgrading a DataMiner System with Orchestrator

From DataMiner 10.7.0 onwards, Orchestrator-managed DataMiner System upgrades are available by default. They require Orchestrator DxM 1.11.0 or later.

The Classic and Orchestrator upgrade flows are both supported:

- The **Classic** flow upgrades Agents using the traditional upgrade process.
- The **Orchestrator** flow offers increased System availability during upgrades, optional separate prerequisite checks, and Rolling upgrades.

Rolling upgrades are only available in the Orchestrator flow. They do not guarantee uninterrupted DataMiner functionality. The availability of DataMiner functionality during an upgrade depends on your System and on any swarming performed by an Automation script.

## Selecting the upgrade flow

The upgrade flow is selected separately for each upgrade operation.

### In DataMiner Cube

1. Go to *Apps* > *System Center* and select the *agents* page.

1. Select an Agent and click *Upgrade*.

1. In the upgrade window, turn on *New upgrades* to use the Orchestrator flow.

   For more information about selecting an upgrade workflow, see [Choosing an upgrade workflow](xref:Upgrading_a_DataMiner_Agent#choosing-an-upgrade-workflow).

1. Under *Upgrade package*, select an available package. If the package is not listed, select *New package* and choose the upgrade package file.

1. Under *Upgrade DataMiner agents*, select all Agents in the cluster or select individual Agents.

1. Review the available upgrade options. For example, select *Rolling* to upgrade the Agents one at a time during the offline upgrade phase.

1. Use one of the available commands:

   - Click *Upload only* to distribute the package to the Agents without starting the upgrade.
   - Click *Check prerequisites* to check an uploaded package before the upgrade. You can repeat this check after correcting any reported problems.
   - Click *Execute* or *Upgrade* to start the upgrade. The upgrade will run its prerequisite phase even if you did not run a separate check.

For the Classic procedure in System Center, see [Upgrading a DataMiner Agent in System Center](xref:Upgrading_a_DataMiner_Agent_in_System_Center).

### In DataMiner Taskbar Utility

1. Right-click the DataMiner Taskbar Utility icon and select *Upgrade*.

1. If the *New upgrades* switch is available, set it as follows:

   - On: use the Orchestrator flow.
   - Off: use the Classic flow.
   
1. Select the DataMiner upgrade package.

1. Click Upgrade to start the upgrade procedure.

> [!IMPORTANT]
> Make sure that the local DataMiner Agent is running. An authenticated local connection is required.

> [!NOTE]
> Taskbar Utility supports upgrading the whole cluster or the local Agent. It does not provide a *Rolling* option.

For the Classic procedure, see [Upgrading a DataMiner Agent using DataMiner Taskbar Utility](xref:Upgrading_a_DataMiner_Agent_using_DataMiner_Taskbar_Utility).

## Before you start

1. Make sure the DataMiner System meets the requirements in [Preparing to upgrade a DataMiner Agent](xref:Preparing_to_upgrade_a_DataMiner_Agent).

1. Make sure the user starting the upgrade has the *Upgrade/Restore* permission.

1. If the DataMiner System contains a [DataMiner Probe (DMP)](xref:Adding_a_DataMiner_Probe), use the Classic flow. Orchestrator upgrades are not available for Systems that contain a DMP.

1. Make sure the Orchestrator DxM version is 1.11.0 or later.

## Checking prerequisites separately

The Orchestrator flow lets you distribute a package once and optionally check its prerequisites separately from the upgrade. This is useful when you want to identify and correct problems before the maintenance window, and check the same package again without uploading it again.

Running a separate prerequisite check is optional. The actual upgrade always starts with its prerequisite phase, whether or not you ran a separate check beforehand.

1. In the Orchestrator flow, select the package and click *Upload only*.

   The package will be distributed to the Agents. Unlike the Classic flow, this action does not execute the package's prerequisite checks.

1. Select the uploaded package under *Available packages*.

1. Click *Check prerequisites*.

   Cube will start a separate prerequisite execution and show its progress in the *Progress* tab. The package will remain available after the check.

1. Correct any reported problems and repeat the prerequisite check as needed.

1. Click *Execute* when the checks are successful to start the upgrade.

   You can also skip the separate check and click *Execute* after uploading the package. The upgrade will still start with its prerequisite phase.

The upgrade execution runs its prerequisite phase. A successful separate prerequisite check therefore does not guarantee that the later upgrade can start, and it does not by itself confirm that the selected Rolling transition is allowed. For the applicable rules of Rolling transitions, see [When can you use Rolling?](#when-can-you-use-rolling).

## Upgrade options

### Parallel upgrade

In a parallel upgrade, all participating Agents execute the offline phase concurrently. This is the default Orchestrator behavior.
In Cube, select *All agents in cluster* or select the required individual Agents, and leave *Rolling* cleared.
In Taskbar Utility, this is the only possible behavior.

### Rolling upgrade

In a Rolling upgrade, the online phase always runs in parallel across all selected Agents, but the Orchestrator executes the offline phase on one Agent at a time. The Orchestrator determines the order. You cannot set the order or configure the number of Agents handled together.

To select Rolling in Cube:

1. Select the Orchestrator flow.

1. Select the Agents to include in the upgrade.

1. In the options, select *Rolling*.

1. Click *Execute* or *Upgrade*.

Rolling is available only for supported Orchestrator executions. Extra requirements are applied, for more information see [When can you use Rolling?](#when-can-you-use-rolling).

### Individual Agent selection

You can select individual Agents instead of the whole cluster when the upgrade package and the selected flow support this. Partial selections have additional compatibility restrictions.

## When can you use Rolling?

The following rules apply to full DataMiner upgrade packages. Other package types can have different rules.

| Target transition | Rolling |
|---|---|
| Newer Cumulative Update (CU) in the same Main Release | Supported |
| Newer Feature Release in the same Feature Release series | Supported |
| Main Release to Feature Release, or Feature Release to Main Release | Not supported |
| A new Main Release or another release series | Not supported |
| An ordinary downgrade | Not supported |
| An older CU in the same Main Release | Supported, but not recommended |
| A System that already contains different DataMiner versions | Only supported when the target version is already running on a compatible Agent in the System; a new target version is not supported |

The first move from a pre-10.7 System to DataMiner 10.7.0 cannot be performed as a Rolling upgrade.

If a transition is not allowed, the error is reported when the upgrade is started and validated, before any Agent upgrade steps run. The flow does not automatically switch to another upgrade method.

## Upgrade phases

The exact phases depend on the contents of the package. A package can omit one or more phases. When all phases are present, they run in this order:

1. **Prerequisites**: the package checks the participating Agents.

1. **Orchestrator upgrade**: the upgrade infrastructure is updated first. This phase is necessary before the remaining upgrade work can proceed. The process can restart and resume this phase when necessary.

1. **Online upgrade**: package steps that can run while the Agents remain online are executed in parallel across all selected Agents.

1. **Offline upgrade**: package steps that require an Agent to stop or restart are executed. In a parallel upgrade, participating Agents execute these steps concurrently. In a Rolling upgrade, the Orchestrator executes them one Agent at a time.

The following Gantt chart illustrates the order and concurrency of the phases in a Rolling upgrade. The durations are examples only and are not drawn to scale. The exact steps depend on the contents of the package.

```mermaid
---
config:
  theme: base
  themeVariables:
    taskBkgColor: "#bfdbfe"
    taskBorderColor: "#1d4ed8"
    taskTextColor: "#172554"
    taskTextDarkColor: "#ffffff"
    taskTextOutsideColor: "#172554"
    activeTaskBkgColor: "#60a5fa"
    activeTaskBorderColor: "#2563eb"
    doneTaskBkgColor: "#2563eb"
    doneTaskBorderColor: "#1e40af"
    critBkgColor: "#1e40af"
    critBorderColor: "#1e3a8a"
  themeCSS: |
    .activeText0, .activeText1, .activeText2, .activeText3 {
      fill: #172554 !important;
    }
    .doneText0, .doneText1, .doneText2, .doneText3,
    .critText0, .critText1, .critText2, .critText3 {
      fill: #ffffff !important;
    }
    .taskTextOutsideLeft, .taskTextOutsideRight {
      fill: #172554 !important;
    }
    .titleText,
    .sectionTitle0, .sectionTitle1, .sectionTitle2, .sectionTitle3 {
      fill: currentColor !important;
    }
---
gantt
    title Rolling upgrade phases (illustrative)
    dateFormat HH:mm
    axisFormat %H:%M

    section Agent 1
    Prerequisites :agent1Prerequisites, 00:00, 5m
    Orchestrator upgrade :active, agent1Orchestrator, 00:05, 8m
    Online upgrade :done, agent1Online, 00:13, 5m
    Offline upgrade :crit, agent1Offline, 00:18, 10m

    section Agent 2
    Prerequisites :agent2Prerequisites, 00:00, 5m
    Orchestrator upgrade :active, agent2Orchestrator, 00:05, 8m
    Online upgrade :done, agent2Online, 00:13, 5m
    Offline upgrade :crit, agent2Offline, 00:28, 10m

    section Agent 3
    Prerequisites :agent3Prerequisites, 00:00, 5m
    Orchestrator upgrade :active, agent3Orchestrator, 00:05, 8m
    Online upgrade :done, agent3Online, 00:13, 5m
    Offline upgrade :crit, agent3Offline, 00:38, 10m
```

For comparison, the following Gantt chart illustrates a parallel upgrade. All participating Agents enter the offline phase at the same time. The durations are examples only and are not drawn to scale.

```mermaid
---
config:
  theme: base
  themeVariables:
    taskBkgColor: "#bfdbfe"
    taskBorderColor: "#1d4ed8"
    taskTextColor: "#172554"
    taskTextDarkColor: "#ffffff"
    taskTextOutsideColor: "#172554"
    activeTaskBkgColor: "#60a5fa"
    activeTaskBorderColor: "#2563eb"
    doneTaskBkgColor: "#2563eb"
    doneTaskBorderColor: "#1e40af"
    critBkgColor: "#1e40af"
    critBorderColor: "#1e3a8a"
  themeCSS: |
    .activeText0, .activeText1, .activeText2, .activeText3 {
      fill: #172554 !important;
    }
    .doneText0, .doneText1, .doneText2, .doneText3,
    .critText0, .critText1, .critText2, .critText3 {
      fill: #ffffff !important;
    }
    .taskTextOutsideLeft, .taskTextOutsideRight {
      fill: #172554 !important;
    }
    .titleText,
    .sectionTitle0, .sectionTitle1, .sectionTitle2, .sectionTitle3 {
      fill: currentColor !important;
    }
---
gantt
    title Parallel upgrade phases (illustrative)
    dateFormat HH:mm
    axisFormat %H:%M

    section Agent 1
    Prerequisites :parallelagent1Prerequisites, 00:00, 5m
    Orchestrator upgrade :active, parallelagent1Orchestrator, 00:05, 8m
    Online upgrade :done, parallelagent1Online, 00:13, 5m
    Offline upgrade :crit, parallelagent1Offline, 00:18, 10m

    section Agent 2
    Prerequisites :parallelagent2Prerequisites, 00:00, 5m
    Orchestrator upgrade :active, parallelagent2Orchestrator, 00:05, 8m
    Online upgrade :done, parallelagent2Online, 00:13, 5m
    Offline upgrade :crit, parallelagent2Offline, 00:18, 10m

    section Agent 3
    Prerequisites :parallelagent3Prerequisites, 00:00, 5m
    Orchestrator upgrade :active, parallelagent3Orchestrator, 00:05, 8m
    Online upgrade :done, parallelagent3Online, 00:13, 5m
    Offline upgrade :crit, parallelagent3Offline, 00:18, 10m
```

The *Progress* tab shows the phase and step status reported by the execution.

For monitoring and troubleshooting, see [Troubleshooting Orchestrator upgrades](xref:Troubleshooting_Orchestrator_upgrades).
