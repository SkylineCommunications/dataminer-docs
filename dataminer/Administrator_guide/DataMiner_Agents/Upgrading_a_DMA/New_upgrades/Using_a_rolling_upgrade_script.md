---
uid: Using_a_rolling_upgrade_script
description: "Configure and use the automation script that runs before and after each Agent in a New upgrades Rolling upgrade."
---

# Using a rolling upgrade script

During a New upgrades Rolling upgrade, you can run an automation script before and after each Agent's offline upgrade. This lets you perform actions such as swarming elements away from an Agent before that Agent is upgraded.

For the complete upgrade procedure, see [New upgrades in System Center](xref:Upgrading_a_DataMiner_System#running-the-upgrade).

## How the script works

In this context, a **batch** is an internal group of Agents whose offline upgrade runs together. The Orchestrator currently always places exactly one Agent in each batch during a Rolling upgrade. You cannot configure the batch size or the Agent order.

When the script is enabled, Orchestrator runs it:

- Before every batch, including the first one.
- After every batch, including the last one, when the Agents in that batch have reconnected.

The following diagram illustrates the sequence for three Agents. The linked-file icon represents the script call, and the maintenance icon represents an Agent offline upgrade. The durations are examples only and are not drawn to scale.

<div style="overflow-x: auto; color: inherit; background-color: transparent;">
<table role="presentation" style="min-width: 900px; width: 100%; border: 0; border-collapse: collapse; color: inherit; background-color: transparent;">
<tr>
<td style="border: 0; padding: 0 8px; text-align: center; vertical-align: middle; background-color: transparent;"><img src="/dataminer/images/LinkedFile_Duo_Light.svg" alt="Inter-batch script" width="80" height="80" style="display: block; margin: 0 auto;"></td>
<td aria-hidden="true" style="border: 0; padding: 0 4px; text-align: center; vertical-align: middle; color: inherit; background-color: transparent;">&rarr;</td>
<td style="border: 0; padding: 0 8px; text-align: center; vertical-align: middle; background-color: transparent;"><img src="/dataminer/images/Maintenance_Duo_Light.svg" alt="Agent offline upgrade" width="80" height="80" style="display: block; margin: 0 auto;"></td>
<td aria-hidden="true" style="border: 0; padding: 0 4px; text-align: center; vertical-align: middle; color: inherit; background-color: transparent;">&rarr;</td>
<td style="border: 0; padding: 0 8px; text-align: center; vertical-align: middle; background-color: transparent;"><img src="/dataminer/images/LinkedFile_Duo_Light.svg" alt="Inter-batch script" width="80" height="80" style="display: block; margin: 0 auto;"></td>
<td aria-hidden="true" style="border: 0; padding: 0 4px; text-align: center; vertical-align: middle; color: inherit; background-color: transparent;">&rarr;</td>
<td style="border: 0; padding: 0 8px; text-align: center; vertical-align: middle; background-color: transparent;"><img src="/dataminer/images/Maintenance_Duo_Light.svg" alt="Agent offline upgrade" width="80" height="80" style="display: block; margin: 0 auto;"></td>
<td aria-hidden="true" style="border: 0; padding: 0 4px; text-align: center; vertical-align: middle; color: inherit; background-color: transparent;">&rarr;</td>
<td style="border: 0; padding: 0 8px; text-align: center; vertical-align: middle; background-color: transparent;"><img src="/dataminer/images/LinkedFile_Duo_Light.svg" alt="Inter-batch script" width="80" height="80" style="display: block; margin: 0 auto;"></td>
<td aria-hidden="true" style="border: 0; padding: 0 4px; text-align: center; vertical-align: middle; color: inherit; background-color: transparent;">&rarr;</td>
<td style="border: 0; padding: 0 8px; text-align: center; vertical-align: middle; background-color: transparent;"><img src="/dataminer/images/Maintenance_Duo_Light.svg" alt="Agent offline upgrade" width="80" height="80" style="display: block; margin: 0 auto;"></td>
<td aria-hidden="true" style="border: 0; padding: 0 4px; text-align: center; vertical-align: middle; color: inherit; background-color: transparent;">&rarr;</td>
<td style="border: 0; padding: 0 8px; text-align: center; vertical-align: middle; background-color: transparent;"><img src="/dataminer/images/LinkedFile_Duo_Light.svg" alt="Inter-batch script" width="80" height="80" style="display: block; margin: 0 auto;"></td>
</tr>
<tr>
<td style="border: 0; padding: 8px; text-align: center; vertical-align: top; color: inherit; background-color: transparent;">Script before Agent 1</td>
<td style="border: 0; padding: 0; background-color: transparent;"></td>
<td style="border: 0; padding: 8px; text-align: center; vertical-align: top; color: inherit; background-color: transparent;">Agent 1<br>offline upgrade</td>
<td style="border: 0; padding: 0; background-color: transparent;"></td>
<td style="border: 0; padding: 8px; text-align: center; vertical-align: top; color: inherit; background-color: transparent;">Script between Agent 1 and 2</td>
<td style="border: 0; padding: 0; background-color: transparent;"></td>
<td style="border: 0; padding: 8px; text-align: center; vertical-align: top; color: inherit; background-color: transparent;">Agent 2<br>offline upgrade</td>
<td style="border: 0; padding: 0; background-color: transparent;"></td>
<td style="border: 0; padding: 8px; text-align: center; vertical-align: top; color: inherit; background-color: transparent;">Script between Agent 2 and 3</td>
<td style="border: 0; padding: 0; background-color: transparent;"></td>
<td style="border: 0; padding: 8px; text-align: center; vertical-align: top; color: inherit; background-color: transparent;">Agent 3<br>offline upgrade</td>
<td style="border: 0; padding: 0; background-color: transparent;"></td>
<td style="border: 0; padding: 8px; text-align: center; vertical-align: top; color: inherit; background-color: transparent;">Script after Agent 3</td>
</tr>
</table>
</div>

The script runs only with rolling upgrades.

## Requirements

The script is used only when all of the following conditions apply:

- The New upgrades flow is selected.
- Rolling is selected for at least two Agents.
- The upgrade package contains an offline phase.
- The upgrade package target version is compatible with the DataMiner System. For more information, see [Partial and Rolling upgrade support](xref:Upgrading_a_DataMiner_System#partial-and-rolling-upgrade-support).
- The configured automation script is available in the DataMiner System. The script is optional; if it is not installed, Orchestrator skips it.

If any of these conditions is not met, the script is skipped or is not applicable.

## Configuring the script

The default script name is `Upgrades - Inter-batch script`.

To use a different script name, create or edit `appsettings.custom.json` on **every Orchestrator in the System**. On each Orchestrator, place the file in the same directory as that Orchestrator's `appsettings.json` file:

```json
{
  "DataMinerUpgradeOptions": {
    "InterBatchScriptName": "My rolling upgrade script"
  }
}
```

Restart the Orchestrator DxM on every Orchestrator after changing this setting.

Install the automation script in the DataMiner System using the normal automation script installation procedure. In Cube, the Rolling options show the configured script when it is available. If no configured script is found, Cube provides a link to this documentation.

For an example automation script that swarms elements away from an Agent before it is upgraded and returns them afterward, see the [swarming script in the DataMiner Catalog](https://catalog.dataminer.services/details/2c1c3d86-b4c1-4dd8-8b88-4df002b9df35).

## Automation entry point

The script must expose the `OnBatchedUpgradeStep` entry point and accept a `BatchedUpgradeStepInput` object. The input contains the Agents immediately before and after the current batch, as well as the Agents that have completed or remain to be upgraded.

```csharp
using Skyline.DataMiner.Automation;
using Skyline.DataMiner.Net.Automation;
using Skyline.DataMiner.Net.Upgrade;

public class Script
{
    [AutomationEntryPoint(AutomationEntryPointType.Types.OnBatchedUpgradeStep)]
    public BatchedUpgradeStepOutput OnBatchedUpgradeStep(
        IEngine engine,
        BatchedUpgradeStepInput input)
    {
        foreach (var agent in input.NextBatch)
        {
            engine.GenerateInformation($"Next Agent: {agent.DataMinerId} ({agent.NodeId})");
        }

        return new BatchedUpgradeStepOutput();
    }
}
```

Each Agent in the input has:

- `DataMinerId`: the DataMiner ID.
- `NodeId`: the unique identifier of the Agent in the DataMiner System.

The lists in `BatchedUpgradeStepInput` have the following meaning:

- `PreviousBatch`: the batch that completed its offline upgrade immediately before the script ran.
- `NextBatch`: the batch that will execute its offline upgrade next.
- `CompletedAgents`: all Agents whose offline upgrade has completed.
- `RemainingAgents`: all Agents that still need to execute their offline upgrade.

On the first call, `PreviousBatch` and `CompletedAgents` are empty. On the final call, `NextBatch` and `RemainingAgents` are empty.

## Script failures and skipped executions

- If the default script is not installed, Orchestrator skips the script and continues the upgrade.
- If a custom script name is configured but the script does not exist, the upgrade fails before the first offline batch starts.
- If the script returns an error or does not respond, the rolling upgrade stops and is marked as failed. Agents upgraded before the failure remain upgraded, so the cluster may be running mixed DataMiner versions. For troubleshooting and recovery guidance, see [Troubleshooting New upgrades](xref:Troubleshooting_Orchestrator_upgrades).
- If the package has no offline phase, the script is skipped.
