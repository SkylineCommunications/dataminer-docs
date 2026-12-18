---
uid: Using_a_rolling_update_script
description: "Run an automation script before and after each Agent goes offline during a rolling update, for example to move elements away from that Agent first."
---

# Using a rolling update script

During a [rolling update](xref:Upgrade_phases#offline-update), Agents go offline one at a time. You can have DataMiner run an automation script before and after each Agent goes offline. For example, you can use this script to swarm the elements away from an Agent before it is updated, and to swarm them back afterwards. This helps limit the impact of the upgrade on your monitoring.<!-- RN 46556 -->

To start a rolling update, see [New upgrades in System Center](xref:New_upgrades_in_System_Center#running-the-upgrade).

## How the script works

When the script is available, DataMiner runs it:

- Before the first Agent goes offline.
- Between each Agent that finishes its update and the next Agent that goes offline.
- After the last Agent has finished its update and has reconnected.

The Agents are updated one at a time, in an order determined by DataMiner. You cannot change this order.

The following diagram shows the sequence for three Agents. The linked-file icon represents a run of the script, and the maintenance icon represents the offline update of an Agent.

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

## Requirements

DataMiner only runs the script if all of the following conditions are met:

- You use the new upgrades flow with the *Rolling* option, and you upgrade at least two Agents.
- The upgrade package contains an offline phase. Web upgrade packages do not.
- The version you upgrade to supports rolling updates. See [Partial and rolling update support](xref:New_upgrades_in_System_Center#partial-and-rolling-update-support).
- The script is installed in the DataMiner System.

The script is optional. If one of these conditions is not met, the upgrade simply continues without it.

## Setting up the script

### Installing the script

Install the automation script in your DataMiner System in the same way as any other automation script. By default, DataMiner looks for a script named `Upgrades - Inter-batch script`.

When you start a rolling update in DataMiner Cube, the *Rolling* options show the script that will be used if it is installed. If the script is not found, a link to the documentation is provided instead.

For an example script that swarms elements away from an Agent before it is updated and swarms them back afterwards, you can use the [Rolling Upgrades with High Availability](https://catalog.dataminer.services/details/2c1c3d86-b4c1-4dd8-8b88-4df002b9df35) script from the DataMiner Catalog.

### Using a different script name

If you want to use a script with a different name:

1. On **every DataMiner Agent in the system**, create or edit the file `appsettings.custom.json` in the folder `C:\Program Files\Skyline Communications\DataMiner Orchestrator`.

1. Add the following content, with the name of your script:

   ```json
   {
     "DataMinerUpgradeOptions": {
       "InterBatchScriptName": "My rolling update script name"
     }
   }
   ```

1. Restart the Orchestrator module on every Agent.

## Writing the script

The script must have an entry point named `OnBatchedUpgradeStep` that accepts a `BatchedUpgradeStepInput` object. This object tells your script which Agents have already been updated, which Agent is next, and which Agents still have to be updated.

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

A "batch" is a group of Agents that are updated at the same time. During a rolling update, each batch currently contains exactly one Agent.

The input contains the following lists:

- `PreviousBatch`: The Agent that finished its offline update right before the script ran.
- `NextBatch`: The Agent that will be updated next.
- `CompletedAgents`: All Agents that have already been updated.
- `RemainingAgents`: All Agents that still have to be updated.

Each Agent in these lists has the following properties:

- `DataMinerId`: The DataMiner ID of the Agent.
- `NodeId`: The unique identifier of the Agent in the DataMiner System.

The first time the script runs, `PreviousBatch` and `CompletedAgents` are empty. The last time it runs, `NextBatch` and `RemainingAgents` are empty.

## When something goes wrong

- If the script is not installed, the upgrade continues without it.
- If you have configured a custom script name but that script does not exist, the upgrade fails before the first Agent goes offline.
- If the script returns an error or does not respond, the rolling update stops and is marked as failed. The Agents that have already been updated stay updated, so your system can temporarily run different DataMiner versions. For recovery guidance, see [Troubleshooting – New upgrades](xref:Troubleshooting_New_upgrades).
