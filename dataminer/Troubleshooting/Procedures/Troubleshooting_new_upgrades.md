---
uid: Troubleshooting_New_upgrades
description: "Follow the progress of a new upgrade, resolve common problems, and collect the logs you need when an upgrade fails or does not progress."
---

# Troubleshooting – New upgrades

This page helps you follow the progress of an upgrade that uses the new upgrades flow, resolve common problems, and collect the information that DataMiner Support needs when an upgrade fails or does not progress.

For the upgrade procedures, see [New upgrades in System Center](xref:New_upgrades_in_System_Center) and [New upgrades in DataMiner Taskbar Utility](xref:New_upgrades_in_Taskbar_Utility). For more information on what happens during an upgrade, see [Upgrade phases](xref:Upgrade_phases).

## Monitoring the upgrade in DataMiner Cube

In the *Progress* tab of the *Upgrade* window, you can see the overall progress of the upgrade and the status of each Agent.

- While an upgrade is running, *Updating...* is displayed next to the cluster name in the upper-left corner of the DataMiner Cube header. Click it to reopen the upgrade window and go to the *Progress* tab.

- If an upgrade fails, *Update failed* is displayed in the same place, but only for users with the [Upgrade/Restore](xref:DataMiner_user_permissions#modules--system-configuration--agents--upgrade--restore) permission. This is a status message and not a link. To find out what went wrong, open the upgrade window and check the [logs](#orchestrator-logs).

## Common problems

### The upgrade is refused immediately because of the Rolling option

The version you want to upgrade to cannot be installed with a rolling update. No Agent has been changed. Either select a version transition that supports rolling updates, or clear the *Rolling* option and upgrade all Agents at the same time. See [Partial and rolling update support](xref:New_upgrades_in_System_Center#partial-and-rolling-update-support).

### A prerequisite check fails

1. In the *Progress* tab, check which prerequisite failed and why.

1. Correct the reported problem.

1. Run the prerequisite checks again by clicking *Check prerequisites*.

   You do not need to upload the package again.

### Agents run different DataMiner versions

The *DataMiner Agent Versions* BPA test checks daily whether all Agents in the cluster run the same DataMiner version and build, including offline Failover Agents. You can also run it in System Center, on the *Agents* > *BPA* tab. For details about the test results, see [DataMiner Agent Versions](xref:BPA_DataMiner_Agent_Versions).

The test reports an issue as soon as Agents run different versions or builds. This is expected during a partial or rolling update, or after a partial upgrade that has been completed. If the test cannot retrieve all version information, the result can be inconclusive instead.

If you did not expect Agents to run different versions, use the test details and the [upgrade logs](#orchestrator-logs) to find out which Agents are using a different version. Keep in mind that a system with different versions only supports certain upgrade targets. See [Partial and rolling update support](xref:New_upgrades_in_System_Center#partial-and-rolling-update-support).

### An upload, prerequisite check, or upgrade cannot be started because another one is in progress

Only one upload, prerequisite check, or upgrade can be active at a time. Until the current one has finished, no new one can be started.

In the Orchestrator log, you will find a message similar to the following, in which the operation name depends on what you tried to start:

```txt
Failed to start <operation> execution with ID '<execution-id>' because an execution with ID '<current-execution-id>' is already in progress.
```

1. Open the upgrade window and check the *Progress* tab for the execution that is currently running.

1. Wait until that execution has finished, and then start your operation again.

1. If the execution does not progress, note its execution ID, collect the relevant [Orchestrator logs](#orchestrator-logs), and [contact DataMiner Support](xref:Contacting_tech_support).

### An upgrade appears to be stuck

Do not restart the Orchestrator module as a first step. Upgrades are not automatically resumed after a restart, so restarting without coordination can cause the upgrade to fail or leave your system in an incomplete state.

1. Check the *Progress* tab and collect the [Orchestrator logs](#orchestrator-logs).

1. Contact [DataMiner Support](xref:Contacting_tech_support) and provide the execution ID, the package name, the selected Agents, and the logs.

1. Only restart the Orchestrator module if DataMiner Support asks you to do so.

   In that case, restart it on every Agent in the system, and follow the recovery steps provided by Support afterwards. Never restart it on only one Agent while the other Agents are still taking part in the upgrade.

## Orchestrator logs

Check the following locations on the Agent from which you started the upgrade. If DataMiner Support asks you to, also check them on the other Agents that take part in the upgrade.

| Log | Location |
|---|---|
| Upgrade | `%ProgramData%\Skyline Communications\DataMiner Orchestrator\Logs\Upgrades\<package>-<execution-id>\progress.log` |
| Separate prerequisite check | `%ProgramData%\Skyline Communications\DataMiner Orchestrator\Logs\Prerequisites\<package>-<execution-id>\progress.log` |
| Package upload | `%ProgramData%\Skyline Communications\DataMiner Orchestrator\Logs\Uploads\<package>-<execution-id>\progress.log` |
| General Orchestrator log | `%ProgramData%\Skyline Communications\DataMiner Orchestrator\Logs\SLOrchestrator.txt` |

You can also gather these logs using an [SLLogCollector package](xref:SLLogCollector).
