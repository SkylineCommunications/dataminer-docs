---
uid: KI_Swarmed_scheduled_task_executes_incorrect_action
description: Learn why a swarmed scheduled task can execute another task's action after it is edited and how to work around this issue.
---

# Swarmed scheduled task executes incorrect action after editing

## Affected versions

Feature Release versions from DataMiner 10.6.3 onwards.

## Cause

When a [scheduled task is swarmed](xref:SwarmingScheduledTasks) and subsequently edited, it can incorrectly be assigned the action ID of an existing scheduled task. As a result, two scheduled tasks can reference the same action, even though each action should be unique.

## Fix

Install DataMiner 10.7.0/10.7.1<!-- RN 46728 -->.

> [!IMPORTANT]
> Scheduled tasks that were swarmed and edited on a version without the fix may remain affected after the upgrade. Editing an affected task again will not resolve the issue; it must be recreated.

## Workaround

To prevent the issue on versions without the fix, avoid swarming scheduled tasks. If a task has already been swarmed, avoid editing it.

If a scheduled task is affected by the issue, recreate it so that it is assigned a new action ID.

## Description

A scheduled task can execute an incorrect action, for example, an automation script intended for another scheduled task.
