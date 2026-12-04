---
uid: Understanding_upgrade_phases
description: "Learn what each New upgrades phase does and how Parallel and Rolling upgrades affect DataMiner Agent availability and order."
---

# Understanding upgrade phases

The New upgrades flow divides an upgrade package into phases. A package can omit phases that it does not need, so the phases shown in the *Progress* tab depend on the package.
For example, a *Web Upgrade* package does not contain an offline phase.

## Prerequisites

The prerequisite phase checks whether the participating Agents are ready for the package. All participating Agents run these checks in parallel. If a check fails, the upgrade is aborted before any upgrade steps run. Correct the reported problem before starting the upgrade again.

You can also run this phase separately after uploading a package. A separate successful check does not replace the prerequisite phase at the start of the actual upgrade.

## Orchestrator upgrade

This phase updates the critical DxMs that coordinate the remaining upgrade work. When this phase is included:

1. The Agent that started the execution upgrades its Orchestrator components first.

1. The other participating Agents upgrade their Orchestrator components in parallel.

The Orchestrator components can restart during this phase. The upgrade execution can resume this phase when a restart is part of the package.

## Online upgrade

Both *Full Upgrade* and *Web Upgrades* packages include an online phase. This phase keeps the DataMiner Agents running, but some parts of DataMiner can temporarily be in a degraded state. For example, IIS can be stopped and restarted while the DataMiner web components are updated. All participating Agents run this phase in parallel.

## Offline upgrade

The offline phase applies package steps that require a DataMiner Agent to stop or restart. This is the phase that can temporarily reduce the availability of the upgraded Agents.

Web upgrade packages do not contain an offline phase. Therefore, a web package does not perform a Rolling upgrade, even if the *Rolling* option is available.

- In a **Parallel** upgrade, all participating Agents run the offline phase at the same time.
- In a **Rolling** upgrade, the Orchestrator runs the offline phase one internal batch at a time. In the current Cube flow, each batch contains one Agent. The next batch starts only after the previous batch has completed. When configured, an [inter-batch script](xref:Using_a_rolling_upgrade_script) runs between these internal batches, after one batch has completed and before the next batch starts.

## Illustrative timing

The following diagrams use the same phase blocks and common phase boundaries, with illustrative durations. The prerequisite, Orch upgrade, and online phases start at the same time for all Agents, so a shorter phase can leave a gap before the next phase starts. In a Parallel upgrade, all offline bars also start together. In a Rolling upgrade, later offline bars start after the previous batch completes. The durations are not guaranteed, are not drawn to scale, and can vary with the package, the number of Agents, and the System.

### Rolling upgrade

In a Rolling upgrade, the first three phases run in parallel across the participating Agents. The offline phase runs one Agent at a time.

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
    Orch upgrade :active, agent1Orchestrator, 00:05, 7m
    Online upgrade :done, agent1Online, 00:13, 8m
    Offline upgrade :crit, agent1Offline, 00:22, 12m

    section Agent 2
    Prerequisites :agent2Prerequisites, 00:00, 5m
    Orch upgrade :active, agent2Orchestrator, 00:05, 8m
    Online upgrade :done, agent2Online, 00:13, 9m
    Offline upgrade :crit, agent2Offline, 00:34, 11m

    section Agent 3
    Prerequisites :agent3Prerequisites, 00:00, 5m
    Orch upgrade :active, agent3Orchestrator, 00:05, 6m
    Online upgrade :done, agent3Online, 00:13, 7m
    Offline upgrade :crit, agent3Offline, 00:45, 13m
```

### Parallel upgrade

In a Parallel upgrade, all participating Agents run the phases concurrently, including the offline phase.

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
    Orch upgrade :active, parallelagent1Orchestrator, 00:05, 5m
    Online upgrade :done, parallelagent1Online, 00:11, 8m
    Offline upgrade :crit, parallelagent1Offline, 00:20, 12m

    section Agent 2
    Prerequisites :parallelagent2Prerequisites, 00:00, 5m
    Orch upgrade :active, parallelagent2Orchestrator, 00:05, 6m
    Online upgrade :done, parallelagent2Online, 00:11, 9m
    Offline upgrade :crit, parallelagent2Offline, 00:20, 11m

    section Agent 3
    Prerequisites :parallelagent3Prerequisites, 00:00, 5m
    Orch upgrade :active, parallelagent3Orchestrator, 00:05, 4m
    Online upgrade :done, parallelagent3Online, 00:11, 7m
    Offline upgrade :crit, parallelagent3Offline, 00:20, 13m
```