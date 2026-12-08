---
uid: Upgrade_phases
description: "Learn which phases a DataMiner upgrade goes through, when Agents stay available or go offline, and how parallel and rolling updates differ."
---

# Upgrade phases

When you upgrade DataMiner with the new upgrades flow, in either [System Center](xref:New_upgrades_in_System_Center) or [DataMiner Taskbar Utility](xref:New_upgrades_in_Taskbar_Utility), the upgrade runs in a number of phases. Knowing what each phase does helps you plan your maintenance window, as it shows when your DataMiner Agents stay available and when they do not.

The phases that are shown while the upgrade is running depend on the upgrade package. For example, a web upgrade package does not contain an offline phase.

## Overview

| Phase | What happens | Agent availability |
|---|---|---|
| [Prerequisites](#prerequisites) | DataMiner checks whether the Agents are ready for the upgrade. | Agents keep running. |
| [Orchestrator update](#orchestrator-update) | The components that coordinate the upgrade are updated. | Agents keep running, but the Orchestrator components can restart. |
| [Online update](#online-update) | The parts of DataMiner that can be updated without stopping the Agent are updated. | Agents keep running, but some parts of DataMiner can temporarily be degraded. |
| [Offline update](#offline-update) | The parts of DataMiner that require the Agent to stop or restart are updated. | Agents are temporarily unavailable. |

## Prerequisites

In this phase, DataMiner checks whether all Agents that take part in the upgrade are ready for the package. If a check fails, the upgrade is aborted before anything is changed. Correct the reported problem and start the upgrade again.

You can also run these checks in advance, as explained in [Upload upgrade packages before an upgrade](xref:Preparing_to_upgrade_a_DataMiner_Agent#upload-upgrade-packages-before-an-upgrade). However, the checks are always run again at the start of the actual upgrade. For more information on the checks themselves, see [Prerequisite checks](xref:Preparing_to_upgrade_a_DataMiner_Agent#prerequisite-checks).

## Orchestrator update

In this phase, the components that coordinate the rest of the upgrade (the [Orchestrator](xref:DataMinerCoreModules#orchestrator) modules) are updated first. The Agent from which you started the upgrade is updated first, followed by the other Agents.

You do not have to do anything during this phase. These components can restart, which can briefly interrupt the progress display.

## Online update

In this phase, the parts of DataMiner that do not require an Agent to stop are updated. All Agents run this phase at the same time. DataMiner stays available, but some functionality can temporarily be degraded. For example, the web apps can be briefly unavailable while IIS is restarted and the DataMiner web components are updated.

Both full upgrade packages and web upgrade packages contain this phase.

## Offline update

In this phase, the parts of DataMiner that require an Agent to stop or restart are updated. This is the only phase during which Agents can be temporarily unavailable, so this is the phase you need to take into account when planning your maintenance window.

How the offline phase is run depends on the update type you select:

- **Parallel**: All selected Agents go offline and are updated at the same time. This is the default.

- **Rolling**: The Agents are updated one at a time. The other Agents keep running while an Agent is being updated, and the next Agent only starts when the previous one has finished. DataMiner determines the order, and you cannot change it. Rolling updates are only possible for certain version transitions. See [Partial and rolling update support](xref:New_upgrades_in_System_Center#partial-and-rolling-update-support).

  You can also [use a rolling update script](xref:Using_a_rolling_update_script), for example to move elements away from an Agent before it goes offline and back afterwards.

> [!NOTE]
>
> - Web upgrade packages do not contain an offline phase. A rolling update therefore has no effect for these packages, even if the *Rolling* option is available.
> - The *Rolling* option is available in System Center, but not in DataMiner Taskbar Utility.

## Example timelines for rolling and parallel updates

The following diagrams show how the phases follow each other when you upgrade three Agents. The durations are only examples. They are not drawn to scale and vary with the package, the number of Agents, and your system.

In both examples, the prerequisite, Orchestrator update, and online phases start at the same time for all Agents, so a shorter phase can leave a gap before the next phase starts. The difference is in the offline phase: in a parallel update, it starts at the same time for all Agents, while in a rolling update, each Agent only starts when the previous one has finished.

### Rolling update

In a rolling update, the first three phases run in parallel across the participating Agents. The offline phase runs one Agent at a time.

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
    title Rolling update phases (example)
    dateFormat HH:mm
    axisFormat %H:%M

    section Agent 1
    Prerequisites :agent1Prerequisites, 00:00, 5m
    Orch update :active, agent1Orchestrator, 00:05, 7m
    Online update :done, agent1Online, 00:13, 8m
    Offline update :crit, agent1Offline, 00:22, 12m

    section Agent 2
    Prerequisites :agent2Prerequisites, 00:00, 5m
    Orch update :active, agent2Orchestrator, 00:05, 8m
    Online update :done, agent2Online, 00:13, 9m
    Offline update :crit, agent2Offline, 00:34, 11m

    section Agent 3
    Prerequisites :agent3Prerequisites, 00:00, 5m
    Orch update :active, agent3Orchestrator, 00:05, 6m
    Online update :done, agent3Online, 00:13, 7m
    Offline update :crit, agent3Offline, 00:45, 13m
```

### Parallel update

In a parallel update, all participating Agents run the phases concurrently, including the offline phase.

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
    title Parallel update phases (example)
    dateFormat HH:mm
    axisFormat %H:%M

    section Agent 1
    Prerequisites :parallelagent1Prerequisites, 00:00, 5m
    Orch update :active, parallelagent1Orchestrator, 00:05, 5m
    Online update :done, parallelagent1Online, 00:11, 8m
    Offline update :crit, parallelagent1Offline, 00:20, 12m

    section Agent 2
    Prerequisites :parallelagent2Prerequisites, 00:00, 5m
    Orch update :active, parallelagent2Orchestrator, 00:05, 6m
    Online update :done, parallelagent2Online, 00:11, 9m
    Offline update :crit, parallelagent2Offline, 00:20, 11m

    section Agent 3
    Prerequisites :parallelagent3Prerequisites, 00:00, 5m
    Orch update :active, parallelagent3Orchestrator, 00:05, 4m
    Online update :done, parallelagent3Online, 00:11, 7m
    Offline update :crit, parallelagent3Offline, 00:20, 13m
```
