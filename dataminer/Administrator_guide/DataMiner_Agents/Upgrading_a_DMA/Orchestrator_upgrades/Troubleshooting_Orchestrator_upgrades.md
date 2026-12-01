---
uid: Troubleshooting_Orchestrator_upgrades
description: "Monitor New upgrades executions, investigate failures, and collect the logs needed to troubleshoot DataMiner System upgrade problems."
---

# Troubleshooting New upgrades

For an overview of the upgrade flows and phases, see [Upgrading a DataMiner System with New upgrades](xref:Upgrading_a_DataMiner_System).

## Monitoring the upgrade in Cube

Use the *Progress* tab in the upgrade window to review general progress and per-Agent status.

While an upgrade is running, *Updating...* is shown next to the cluster name in the upper-left of the Cube header. Click it to reopen the upgrade window and view the *Progress* tab.

After a failure, *Update failed* is shown only to users with the *Upgrade/Restore* permission. In the current Cube flow, this text is a status indicator, not a link. Use the upgrade window and the logs below to investigate a possible failure.

## Common problems

- **Rolling validation fails immediately**: the selected target version is not allowed for Rolling. No Agent upgrade steps have run. Choose a supported version transition or clear *Rolling* and use another supported method.

- **A prerequisite check fails**: review the failing check in the *Progress* tab, correct the reported condition, and run *Check prerequisites* again. You do not need to upload the package again.

## If another execution is already in progress

If Orchestrator reports that an execution is already in progress, an upload, prerequisite check, or upgrade execution is still active for the System. Starting another execution is blocked until the current execution reaches a terminal state.

The Orchestrator log usually contains a line similar to the following. The operation name depends on the action that was being started:

```text
Failed to start <operation> execution with ID '<execution-id>' because an execution with ID '<current-execution-id>' is already in progress.
```

1. Open the upgrade window and review the *Progress* tab for the current execution.

1. Wait for the current execution to finish before starting another operation.

1. If the execution does not progress, collect the execution ID and the relevant Orchestrator logs before contacting DataMiner Support.

## If an execution appears stuck

Do not restart the Orchestrator DxM as the first troubleshooting step. New executions are normally not configured to resume after a restart, so an uncoordinated restart can cause the upgrade to fail or leave the System in an incomplete state.

1. Review the *Progress* tab and collect the logs listed below.

1. Contact [DataMiner Support](xref:Contacting_tech_support) with the execution ID, package name, selected Agents, and the collected logs.

1. Restart the Orchestrator DxM on every Agent in the System only when DataMiner Support instructs you to do so.

   Follow the recovery steps provided by Support after the restart. Do not restart only one Orchestrator DxM while the other Agents continue to participate in the execution.

## Orchestrator logs

On the Agent that initiated the execution, and on other participating Agents if requested by DataMiner Support, check the following locations:

- Upgrade execution: `%ProgramData%\Skyline Communications\DataMiner Orchestrator\Logs\Upgrades\<package>-<execution-id>\progress.log`
- Standalone prerequisite executions: `%ProgramData%\Skyline Communications\DataMiner Orchestrator\Logs\Prerequisites\<package>-<execution-id>\progress.log`
- Package uploads: `%ProgramData%\Skyline Communications\DataMiner Orchestrator\Logs\Uploads\<package>-<execution-id>\progress.log`
- General Orchestrator logging: `%ProgramData%\Skyline Communications\DataMiner Orchestrator\Logs\SLOrchestrator.txt`

The log files can be gathered via a log collector package.

## Classic upgrade logs

Classic upgrades use the logs for each Agent under `C:\Skyline DataMiner\Upgrades\Packages\<upgrade>\progress.log`. These logs are separate from the Orchestrator execution logs.
