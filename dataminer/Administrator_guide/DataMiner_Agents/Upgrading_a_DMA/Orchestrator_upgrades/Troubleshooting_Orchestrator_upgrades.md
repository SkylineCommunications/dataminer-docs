---
uid: Troubleshooting_Orchestrator_upgrades
description: "Monitor Orchestrator upgrades, investigate failures, and collect the logs needed to troubleshoot DataMiner System upgrade problems."
---

# Troubleshooting Orchestrator upgrades

For an overview of the upgrade flows and phases, see [Upgrading a DataMiner System with Orchestrator](xref:Upgrading_a_DataMiner_System).

## Monitoring the upgrade in Cube

Use the *Progress* tab in the upgrade window to review general progress and per-Agent status.

While an upgrade is running, *Updating...* is shown next to the cluster name in the upper-left of the Cube header. Click it to reopen the upgrade window and view the *Progress* tab.

After a failure, *Update failed* is shown only to users with the *Upgrade/Restore* permission. In the current Cube flow, this text is a status indicator, not a link. Use the upgrade window and the logs below to investigate a possible failure.

## Common problems

- **Rolling validation fails immediately**: the selected target version is not allowed for Rolling. No Agent upgrade steps have run. Choose a supported version transition or clear *Rolling* and use another supported method.

- **A prerequisite check fails**: review the failing check in the *Progress* tab, correct the reported condition, and run *Check prerequisites* again. You do not need to upload the package again.

## Orchestrator logs

On the Agent running the Orchestrator DxM, check the following locations:

- Upgrade execution: `%ProgramData%\Skyline Communications\DataMiner Orchestrator\Logs\Upgrades\<package>-<execution-id>\progress.log`
- Standalone prerequisite executions: `%ProgramData%\Skyline Communications\DataMiner Orchestrator\Logs\Prerequisites\<package>-<execution-id>\progress.log`
- Package uploads: `%ProgramData%\Skyline Communications\DataMiner Orchestrator\Logs\Uploads\<package>-<execution-id>\progress.log`
- General Orchestrator logging: `%ProgramData%\Skyline Communications\DataMiner Orchestrator\Logs\SLOrchestrator.txt`

When escalating, provide the selected flow, package name, execution ID, selected Agents, and the relevant log files. The log files can be gathered via a log collector package.

## Classic upgrade logs

Classic upgrades use the logs for each Agent under `C:\Skyline DataMiner\Upgrades\Packages\<upgrade>\progress.log`. These logs are separate from the Orchestrator execution logs.
