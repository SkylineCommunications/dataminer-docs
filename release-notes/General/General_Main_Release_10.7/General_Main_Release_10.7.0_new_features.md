---
uid: General_Main_Release_10.7.0_new_features
description: "New features in DataMiner General Main Release 10.7.0, including capabilities and BPA tests planned for this preview release."
---

# General Main Release 10.7.0 – New features - Preview

> [!IMPORTANT]
> We are still working on this release. Some release notes may still be modified or moved to a later release. Check back soon for updates!

## Highlights

#### New upgrades flow [ID 46556] [ID 46961] [ID 47017] [ID 47251]

<!-- MR 10.7.0 - FR 10.7.1 -->

A new, improved upgrade flow is now available. With this new flow, DataMiner Agents will remain **online as long as possible** during an upgrade, and rolling updates are possible.

##### Enabling the new upgrades flow

At present, the new upgrades flow is not yet enabled by default. To try it out, enable the *New upgrades* option when you run an upgrade using System Center or DataMiner Taskbar Utility.

##### Upgrade phases

The new upgrades flow splits DataMiner upgrades into different phases:

- **Prerequisites**: DataMiner checks whether the Agents are ready for the upgrade.
- **Orchestrator update**: The components that coordinate the upgrade are updated.
- **Online update**: The parts of DataMiner that can be updated without stopping the Agent are updated.
- **Offline update**: The parts of DataMiner that require the Agent to stop or restart are updated.

The DataMiner Agents are only offline during the last phase of the upgrade, so this is the most important phase to take into account when planning your maintenance window.

For a detailed overview of the upgrade phases, see [Upgrade phases](xref:Upgrade_phases).

##### Partial upgrades

If you upgrade via System Center using the new upgrades flow, you can choose to only upgrade specific Agents instead of the entire DataMiner System.

If you do so, make sure no additional upgrade operation is started until this first upgrade has been fully completed. Partial upgrades are also only supported in specific cases. See [Partial and rolling update support](#partial-and-rolling-update-support).

##### Parallel or rolling updates

If you upgrade via System Center using the new upgrades flow, you can choose between the following update types to determine how the offline phase is run:

- **Parallel**: All selected Agents go offline and are updated at the same time. This is the default behavior.

- **Rolling**: The Agents are updated one at a time. The other Agents keep running while an Agent is being updated, and the next Agent only starts when the previous one has finished. DataMiner determines the order, and you cannot change it. Rolling updates are only possible for certain version transitions. See [Partial and rolling update support](#partial-and-rolling-update-support).

  You can also [use a rolling update script](#using-a-rolling-update-script), for example to move elements away from an Agent before it goes offline and back afterwards.

> [!NOTE]
> A rolling update does not guarantee uninterrupted service. Availability depends on your system, the package, and whether you [use a rolling update script](#using-a-rolling-update-script) to move elements away from each Agent before it goes offline.

##### Partial and rolling update support

You can upgrade individual Agents only (a **partial** update) or take Agents offline one at a time (a **rolling** update) for certain version changes:

- **Within the same release series**, both are possible. For example, you can go from one Cumulative Update (CU) to another in the same Main Release, or from one Feature Release to a newer one in the same Feature Release series.

- **To a new Main Release, another release series, or a lower version**, partial and rolling updates are **not possible**. In that case, upgrade all Agents in the cluster at the same time.

For more details, refer to [Partial and rolling update support](xref:New_upgrades_in_System_Center#partial-and-rolling-update-support).

##### Using a rolling update script

During a rolling update, you can have DataMiner run an automation script before and after each Agent goes offline. For example, you can use this script to swarm the elements away from an Agent before it is updated, and to swarm them back afterwards. This helps limit the impact of the upgrade on your monitoring.

The script must be available in the DataMiner System, and it will only be run for full DataMiner upgrades that use rolling updates. DataMiner will run the script before each Agent goes offline, and after the last Agent has finished its update and has reconnected. The Agents are updated one at a time, in an order determined by DataMiner.

By default, DataMiner will look for a script named `Upgrades - Inter-batch script` to use it as the rolling update script, but you can customize this script name. It must be a script with an entry point named `OnBatchedUpgradeStep` that accepts a `BatchedUpgradeStepInput` object. This object tells your script which Agents have already been updated, which Agent is next, and which Agents still have to be updated.

For more details, refer to [Using a rolling update script](xref:Using_a_rolling_update_script).

##### Limitations

- The new upgrades flow is not available for DataMiner Systems that contain a [DataMiner Probe (DMP)](xref:Adding_a_DataMiner_Probe).
- The new upgrades flow is only available via **System Center** and **DataMiner Taskbar Utility**, not in the Update Center in Cube. In System Center, it is not available if you use a [remote access URL](xref:Accessing_DMS_remotely_with_Cube).
- Rolling and partial updates are only possible if you upgrade via **System Center**.

#### Introducing DataMiner Intelligence [ID 46765] [ID 46817] [ID 47196]

<!-- MR 10.7.0 - FR 10.7.1 -->

DataMiner Intelligence brings conversational AI into DataMiner, helping teams explore operational data, find trusted insights and guidance, and carry out guided actions. It combines AI agents with DataMiner context and selectable capabilities to support different tasks and workflows.

##### Meet the Assistant in your workflow

- **In DataMiner**: Open the Assistant app from the DataMiner landing page to start a conversation or return to an earlier session. Choose a native or specialized agent, select an available AI model and reasoning level, or dictate a question with speech-to-text. Suggested prompts help you get started with native agents, and the chat shows the tools being used as it works. See [Assistant app](xref:Intelligence_Assistant_app) and [Agents](xref:Intelligence_Agents).

- **In Microsoft Teams or Microsoft Copilot**: Chat with agents available on your DataMiner System without opening the DataMiner web interface. Sign in with your linked DataMiner account, select the organization and system you want to use, and ask questions about DataMiner or request live system information. You can change agents in natural language, configure the model, and follow links in responses to the relevant monitoring page. See [DataMiner Assistant for Microsoft 365](xref:Intelligence_Assistant_M365).

- **In dashboards and low-code apps**: Add an Assistant chat component so you can ask questions without leaving your workflow. Depending on the configuration, select an agent and model, choose a response style, or use voice input. An app event can also start a conversation with a fixed prompt or a dynamic value, such as text entered in another component or a URL parameter. See [Assistant chat component](xref:DashboardAssistantChat).

##### Explore system information and guidance

The built-in [DataMiner Insights agent](xref:Intelligence_InsightsAgent) helps you understand and investigate operational data. It can summarize information and surface comparisons, trends, and patterns across alarms, elements, parameters, services, views, service-level agreements, connectivity, and anomalies. The available data depends on the configured sources, system setup, and your user permissions. DataMiner Insights is read-only and does not change the DataMiner System.

The built-in [DataMiner Docs agent](xref:Intelligence_DocumentationAgent) searches the official DataMiner documentation to answer product questions and help you find feature, configuration, and troubleshooting guidance.

##### Tailor agents for your workflows

You can create [specialized agents](xref:Intelligence_Specialized_Agents) for an operational domain or workflow, with tailored instructions and a chosen set of capabilities. Reusable [skills](xref:Intelligence_Skills) provide domain knowledge and step-by-step procedures. [Data tools](xref:Intelligence_DataTools) give agents access to selected information sources; custom tools can expose supported Object Manager data or registered GQI data sources.

When a workflow needs to do more than retrieve information, [script tools](xref:Intelligence_ScriptTools) let a specialized agent run selected DataMiner automation scripts, for example to start maintenance or apply a configuration. A tool can be configured to request user confirmation before it runs. DataMiner permissions continue to govern access and actions.

##### Availability

DataMiner Intelligence is available when the following requirements are met:

- Your DataMiner System is [connected to dataminer.services](xref:Connecting_your_DataMiner_System_to_the_cloud).

- The *DataMiner Intelligence* system setting is enabled via the web apps user menu. To use specialized agents, the *Specialized agents* setting must also be enabled in the system settings of the Assistant app. (See [Web apps: System-wide DataMiner Intelligence setting [ID 47084]](xref:Web_apps_Feature_Release_10.7.1#web-apps-system-wide-dataminer-intelligence-setting-id-47084).)

> [!TIP]
> For more details, see [Getting started with DataMiner Intelligence](xref:Intelligence_Getting_Started) and the [FAQ](xref:Intelligence_FAQ).

#### User permissions

The following new user permissions control access to DataMiner Intelligence features:

- *General > DataMiner Intelligence > Access*: Grants access to DataMiner Intelligence features.
- *General > DataMiner Intelligence > Assistant app*: Grants access to the Assistant app, if the *Access* permission mentioned above is also granted.

> [!NOTE]
> The first time a system is upgraded to DataMiner 10.7.0/10.7.1 or later, DataMiner will automatically grant these new permissions to all existing groups with the *Admin Tools* permission.

## New features

#### DataMiner key vault [ID 44075] [ID 44349] [ID 44350] [ID 44351] [ID 44352] [ID 44353] [ID 44354] [ID 44701] [ID 44702] [ID 44911] [ID 46047] [ID 46061]

<!-- MR 10.7.0 - FR 10.6.10 -->

From DataMiner 10.7.0/10.6.10 onwards, all credentials managed through the Credentials Library (SNMPv2/community, SNMPv3, username/password, and token credentials) will be protected using encryption at rest.

Key enhancements include:

- Secure storage of secrets as authenticated ciphertext (AES-256-CBC with HMAC-SHA-256) in a dedicated encrypted store managed by the DataMiner StorageModule, with support for Cassandra, cloud storage, and XML-based deployments. Encryption keys are stored per node and protected using Windows DPAPI.

- Introduction of the DMS backup password, needed to restore encrypted backups on clean machines while maintaining secure key custody. The restore wizard will automatically detect when the password is required and will validate it during restore operations.

- Automatic migration of existing credentials from *Library.xml* to the encrypted store during upgrades, and reconstruction of *Library.xml* during downgrades for backwards compatibility.

- Cluster-wide secret re-encryption support through the SLNetClientTest tool, allowing administrators to rotate encryption keys and re-encrypt all stored secrets without changing credential identifiers.

- Additional security and robustness improvements, including permission enforcement for credential management, duplicate-name protection, decryption failure detection, and extensive reliability enhancements.

> [!IMPORTANT]
> The DMS backup password should be stored securely outside DataMiner (for example, in a password manager). If it is lost, encrypted credentials in any backup taken with that password can no longer be recovered on a clean host. In a multi-node cluster, a peer DataMiner Agent can re-synchronize the encryption material to a restored node, but this should not be relied upon as a substitute for a properly configured DMS backup password.

<!-- See also Cube RNs [ID 45704] [ID 45997] -->

#### Service & Resource Management: New PatchReservationInstanceProperties method to update properties of a reservation instance [ID 44084]

<!-- MR 10.7.0 - FR 10.6.1 -->

The ResourceManagerHelper now contains a new `PatchReservationInstanceProperties` method. This method can be used to update properties of a reservation instance.

See the following example:

```csharp
Guid bookingId = ...; 
var propertiesToPatch = new JSONSerializableDictionary();
propertiesToPatch.AddOrUpdate("Key to update", "New value");

var result = rmHelper.PatchReservationInstanceProperties(bookingId, propertiesToPatch);

if (result.UpdatePropertiesResult != UpdatePropertiesResult.Success)
{
    // Handle failure
}
else
{
    // Call returns the booking with the updated properties
    var booking = result.UpdatedInstance;
}
```

> [!NOTE]
>
> - Only the properties passed to the `propertiesToPatch` dictionary will be updated.
> - The result of the property update will contain the updated booking with all its properties (including those that were not updated).
> - This new method does not allow you to removed properties from a reservation instance.

#### User-defined APIs are now capable of returning bytes instead of a string [ID 44158]

<!-- MR 10.7.0 - FR 10.6.1 -->

User-defined APIs are now capable of returning bytes instead of a string.

The `ApiTriggerOutput` class now has a `ResponseBodyBytes` property of type byte[], which, when set, will take precedence over `ResponseBody` of type string. Both `ResponseBodyBytes` and `ResponseBody` are limited to 29 MB.

By default, a Content-Type header of type `application/octet-stream` will be returned. If necessary, this can be overridden by means of the `Headers` property in `ApiTriggerOutput`.

> [!NOTE]
>
> - `TriggerUserDefinableApiRequestMessage` is now also capable of returning bytes.
> - When a user-defined API being tested in the SLNetClientTest tool returns bytes, the following message will appear: "Response body is in bytes and cannot be displayed".

#### Automation: New message to retrieve information about the available automation scripts [ID 44209]

<!-- MR 10.7.0 - FR 10.6.2 -->

A new `GetAvailableAutomationScriptsRequestMessage` now allows you to retrieve the following information about each automation script available in the DataMiner System:

- The folder containing the script's XML file.
- Whether or not the script supports a dedicated log file.

> [!NOTE]
> The above-mentioned message can only be used on systems with an *Automation* license by users who have the following permissions:
>
> - *Modules > Automation > UI available*
> - *Modules > Automation > Execute*

#### Automation: Credentials can now be added within the XML code of an automation script [ID 44282] [ID 46229]

<!-- MR 10.7.0 - FR 10.6.10 -->

Automation scripts now support adding credentials from the Credentials Library directly in the script's XML code.

See the following example:

```xml
<Credentials>
    <Credential id="1">
        <Name>MyCredential</Name>
        <CredentialId>8d15e7d8-f8f6-41f6-985c-fddbd3ea94ae</CredentialId>
        <Type>Token</Type>
    </Credential>
</Credentials>
```

| Element | Attribute | Content |
|---|---|---|
| Credential | id | ID of the credential (integer, unique per script) |
| Name | - | Name of the credential (string, unique per script) |
| CredentialId | - | GUID of the linked credential from the Credentials Library |
| Type | - | Type of credential: `UserNameAndPassword` or `Token` |

> [!NOTE]
>
> - If users add or import a script, and they do not have access to one or more of the specified credentials, those credentials will be cleared, and the script will becomes non-executable until valid credentials are assigned.
> - At runtime, automation scripts can now use the new `engine.GetCredential()` method to retrieve secrets from `UserNameAndPassword` and `Token` credentials stored in the Credentials Library.

#### SLNet subscription logging [ID 44361]

<!-- MR 10.7.0 - FR 10.6.3 -->

In the *SLNetClientTest* tool, you can now specify that all SLNet subscription events have to be logged in the *SLSubscriptionLog.txt* log file.

To activate SLNet subscription event logging, do the following:

1. Open the *SLNetClientTest* tool, and connect to the DataMiner Agent.

1. Open the *Advanced* menu, and select *Options* > *SLNet options*.

1. Open the *Option values for* selection box, and select "SubscriptionLogOptions".

   You will see a list of all DMAs in the cluster. For each of those DMAs, the list will show whether the selected option is active, and what options are set.

1. In the *Value* column, right-click the value you want to edit, and select *Edit value*.

1. In the edit box, add or update the necessary options, and click *OK*. For a list of available options, see below.

##### Event type and cache key filtering

The entries in the *SLSubscriptionLog.txt* log file can be filtered by event type (e.g., *ParameterChangeEventMessage*) and/or cache key (e.g., DataMinerID/ElementID/ParameterID). To do so, you have to provide a value with a *filter=* prefix. If you want to provide multiple values, they have to be separated by a semicolon (";").

Options for filtering by event type:

| Option | Event type |
|--------|------------|
| element   | *ElementInfoEventMessage*     |
| alarm     |  *AlarmEventMessage*          |
| dma       | *DataMinerExtendedStateEvent* |
| parameter | *ParameterChangeEventMessage* |
| alarmfocusevent      | *Skyline.DataMiner.Analytics.AlarmFocus.AlarmFocusEvent*  |
| radgroupinfoevent    | *Skyline.DataMiner.Analytics.Rad.RadGroupInfoEvent*       |
| stateiconchangeevent | *Skyline.DataMiner.Analytics.Arrows.StateIconChangeEvent* |

Apart from the above-mentioned options, you can also use any other message type from the *Skyline.DataMiner.Net.Messages* namespace.

Formats for filtering by cache key:

- HostingDataMinerID/DataMinerID/ElementID/ParameterID
- DataMinerID
- DataMinerID/ElementID
- DataMinerID/ElementID/ParameterID

These filtering options are saved in the `<SLNet>` section of the *MaintenanceSettings.xml* file, in an element named `<SubscriptionLogOptions>`. The contents of this element are not synchronized across the DMAs in the cluster.

> [!WARNING]
> Always be extremely careful when using the SLNetClientTest tool, as it can have far-reaching consequences on the functionality of your DataMiner System.

#### New BPA test: Detect unsupported connector versions [ID 44607]

<!-- MR 10.7.0 - FR 10.6.4 -->

From now on, a new BPA test named *Detect unsupported connector versions* will run every day to check for elements that are using connector versions that have been removed from the Catalog.

When a connector version is removed from the Catalog, this means that it is no longer supported by Skyline Communications. Using unsupported connector versions can lead to compatibility issues, lack of support, and potential security vulnerabilities. It is important to regularly check for unsupported connector versions and update them to supported versions to ensure optimal performance and security of the system.

#### Swarming scheduled tasks [ID 44620]

<!-- MR 10.7.0 - FR 10.6.3 -->

Scheduled tasks can now be swarmed between Agents in the cluster, but only when those tasks are stored in a database. Therefore, if you want to allow your scheduled tasks to be swarmed, you should first migrate them from *Schedule.xml* to a database ([STaaS](xref:STaaS) or [dedicated clustered storage](xref:Dedicated_clustered_storage)).

You can identify the Agent that is currently hosting a scheduled task by checking the *ExecutingDmaId* property on the task. This value is displayed in the Scheduler module in Cube in the *DataMiner* column. If you want the task to run on a different Agent, you can swarm it to another Agent in the cluster.

During the swarming process, DataMiner removes the task from the Microsoft Task Scheduler on the current hosting Agent. This means the task will not be triggered while swarming is in progress. Once the task has been swarmed, the task will be recreated on the new hosting Agent, and it will be executed at its next scheduled runtime.

##### Checking the current storage type

The storage type used for a specific DMA is shown in the Scheduler configuration file `C:\Skyline DataMiner\Scheduler\Config.xml`. The `Storage` value will either be set to "Xml" or "Database".

If this configuration file is missing, scheduled tasks default to XML storage. Newly installed DataMiner Agents also by default use XML storage.

If you want to switch from XML to database storage, do not adjust this directly in this file. Instead, use the migration procedure detailed below.

##### Migrating from XML to database storage

You can migrate the scheduled tasks from *Schedule.xml* to a database ([STaaS](xref:STaaS) or [dedicated clustered storage](xref:Dedicated_clustered_storage)) using the SLNetClientTest tool.

1. Open the SLNetClientTest tool and connect to the DMS.
1. From the *Advanced* menu, select *Migration*.
1. In the *Scheduler XML to database* section, click the *Start Migration* button to launch the migration wizard.

   - During migration, no scheduled tasks will be triggered, but tasks that are already running will continue to run. However, we recommend not starting a migration while tasks are still running.
   - A window will show the migration actions that have been scheduled. If you close this window, the migration will continue in the background.
   - You can cancel the migration process at any time by clicking the *Cancel Migration* button.
   - The progress of the migration will be shown in the *MigrationStatus* table in SLNetClientTest tool, where a row will be created for each Agent in the cluster where the scheduled tasks will be migrated.
   - If one of the DataMiner Agents in the cluster cannot be reached for some reason, the migration will be canceled.
   - Once the migration is complete on all Agents, the storage will automatically switch from XML to database, and incoming messages will be unblocked.

If the migration fails for any reason, the migration status object in the SLNetClientTest tool window will get a red background color. The *SLMigrationManager.txt* and *SLScheduler.txt* log files will contain more information. Scheduler Manager will not switch the configuration, so XML storage will still be used after a failed migration.

If a *MigrationStatus* is stuck in the *InProgress* state, you will need to cancel the migration to make all Scheduler Manager instances start or to trigger the migration again. You can do so with the *Cancel Migration* button in the *Scheduler XML to database* section of the SLNetClientTest tool window.

> [!NOTE]
>
> - Scheduler will be restarted during the migration.
> - Incoming requests to the Scheduler Manager will be blocked while the migration is in progress.

> [!WARNING]
> Always be extremely careful when using SLNetClientTest tool, as it can have far-reaching consequences on the functionality of your DataMiner System.

##### Configuring a script to swarm scheduled tasks

If scheduled tasks are stored in the database, you can use an automation script to initiate the swarming process.

In this script, create a SwarmingHelper using the new hosting Agent ID along with the scheduled task IDs. See the following example.

```csharp
using System;
using System.Linq;
using Skyline.DataMiner.Automation;
using Skyline.DataMiner.Net;
using Skyline.DataMiner.Net.Swarming.Helper;

public class Script
{
    public void Run(Engine engine)
    {
        var newHostingAgent = 123;

        var scheduledTaskIds = new List<ScheduledTaskID>
        {
            // DmaId, TaskId
            new ScheduledTaskID(..., ...),
            new ScheduledTaskID(..., ...),
        };

        var swarmingResults = SwarmingHelper.Create(engine.GetUserConnection()).SwarmScheduledTasks(scheduledTaskIds.ToArray()).ToAgent(newHostingAgent);

        if (swarmingResults == null)
        {
            engine.ExitFail("Swarming failed: result was null");
        }

        // There should be a result for each scheduled task.
        if (swarmingResults.Length != scheduledTaskIds.Count)
        {
            var sentIds = string.Join(", ", scheduledTaskIds
                    .OrderBy(t => t.DmaId)
                    .ThenBy(t => t.TaskId)
                    .Select(t => $"{t.DmaId}/{t.TaskId}"));


            // 'ToString' of a SwarmingResult will contain the ID of the object, the message and whether swarming succeeded for the object or not.
            var results = string.Join(", ", swarmingResults.Select(s => s.ToString()));

            engine.ExitFail($"Did not receive enough swarming responses. Requested to swarm {scheduledTaskIds.Count} scheduled tasks, but got {swarmingResults.Length} responses.{Environment.NewLine}" +
                            $"Sent ids: {sentIds}{Environment.NewLine}Results: {results}");
        }

        var unsuccessfulResults = swarmingResults.Where(s => !s.Success).ToList();
        if (unsuccessfulResults.Count > 0)
        {
            var failedScheduledTasks = string.Join(", ", unsuccessfulResults.Select(s => s.ToString()));
            engine.ExitFail($"Failed to swarm some scheduled tasks. Failed results: {failedScheduledTasks}");
        }
    }
}
```

> [!NOTE]
>
> - To swarm a scheduled task, the new hosting Agent must be up and running. In case the current hosting Agent is unreachable, swarming will still take place, but an error will be logged in the *SLScheduler* log file.
> - To be able to trigger swarming for a scheduled task, you need the *Modules > Swarming* user permission.

#### Automation: Time zone of the client can now be passed to the automation script that is executed [ID 44742]

<!-- MR 10.7.0 - FR 10.6.4 -->

When an automation script is executed, it is now possible to pass the time zone of the client to that script.

In the `ExecuteScriptMessage`, you can add the time zone information to the string parameter array in the following format:

`CLIENT_TIME_ZONE:<Serialized TimeZone String>`

Example: `CLIENT_TIME_ZONE:Tokyo Standard Time;540;(UTC+09:00) Osaka, Sapporo, Tokyo;Tokyo Standard Time;Tokyo Summer Time;;`

In the automation script, the time zone will be available on the `IEngine` input argument:

`engine.ClientInfo.TimeZone`

> [!NOTE]
>
> - If the script was executed from a source other than a web app, or if the time zone information could not be parsed, the `TimeZone` property can be null.
> - In case a subscript is executed, the `ClientInfo` of the parent script will also be available in the subscript.

#### Offloading data is now partially supported when Swarming is enabled [ID 44751]

<!-- MR 10.7.0 - FR 10.6.4 [CU0] -->

Up to now, it was not possible to offload data on systems with Swarming enabled. From now on, provided the `info` and `alarm` tables have a compatible primary key definition, offloading data will be supported when Swarming is enabled, except for the following tables:

- `alarm_property`
- `brainlink`
- `interface_alarm`
- `service_alarm`

When Swarming is enabled, the `alarm` and `info` tables in the offload database will need an updated primary key that includes the *eid* column next to the *id* and *dmaid* columns. Swarming prerequisites will complain if the primary key is incorrect.

The `CentralTable*.*` scripts in `C:\Skyline DataMiner\tools\` have been updated to initialize any new offload database with the expected primary keys right from the start.

#### SLNet: Minimum number of worker threads and I/O threads is now configurable [ID 44843]

<!-- MR 10.7.0 - FR 10.6.4 -->

In the *SLNet.exe.config* file, it is now possible to configure the minimum number of worker threads and I/O threads for the SLNet process.

Configuring a specific minimum number of threads will especially be useful for systems that experience bursts of high message throughput, which can lead to thread starvation under default .NET ThreadPool behavior. Examples of such systems include SRM systems on which a large number of bookings start simultaneously.

See the following example:

```xml
<configuration>
   ...
    <appSettings>
        ...
        <add key="ThreadPoolMinWorkerThreads" value="64" />
        <add key="ThreadPoolMinIOThreads" value="64" />
    </appSettings>
    ...
</configuration>
```

On startup, SLNet adds an entry mentioning the configured thread pool values in the SLNet.txt log file. See the following example:

`2026-02-23 10:26:07.802|5|ConfigureMinThreadPoolThreads|Setting ThreadPool minimum worker threads to 64 and minimum IO threads to 64`

If no value (or an invalid value) is configured, SLNet will fall back to the default behavior to avoid issues related to excessively high thread counts. By default, the minimum number of I/O and completion port threads will be set to at least 16 if the default chosen by .NET would be less than that.

#### Automation: DEBUG preprocessor directive will now be added to a C# code block when you select the 'Compile in DEBUG mode' option [ID 44958]

<!-- MR 10.7.0 - FR 10.6.5 -->

From now on, when you select the *Compile in DEBUG mode* option in the *Advanced* section of a C# code block, a `DEBUG` preprocessor directive will automatically be added inside that code block. In that preprocessor directive, you can then add code that will only be compiled when in DEBUG mode.

```csharp
#if DEBUG
    engine.Log("This code is only compiled in DEBUG mode.");
#endif
```

#### DataMiner Object Models: DomDefinitionReferences and FieldValueReferences can now be marked as read-only [ID 45275]

<!-- MR 10.7.0 - FR 10.6.6 -->

When you configure DOM security, you can now set `DomDefinitionReferences` and `FieldValueReferences` to read-only. This way, you can give user groups safe, controlled access based on a specific reference, allowing users to see and inspect data but not change it.

To support this, the DOM API now includes a `ReadOnly` property (of type boolean) in the `DomDefinitionReference` and `FieldValueReference` classes.

With *Read* access, users can:

- Read the DOM instances
- Retrieve specific fields from the DOM instances
- Count the DOM instances
- Receive the events when subscribed to DOM instance changes
- Retrieve DOM attachments linked to DOM instances
- Read the DOM instance history
- Count the DOM instance history records

With *Write* access, which is the default behavior when the `ReadOnly` property is not enabled, users can:

- Create, update, or delete DOM instances
- Add or remove DOM attachments on a DOM instance

#### User-defined APIs: Token-based rate limiting [ID 45470]

<!-- MR 10.7.0 - FR 10.6.7 -->

API tokens can now be configured with a rate limit to control how frequently they can be used to trigger user-definable API endpoints.

A rate limit consists of:

- A limit: The maximum number of requests allowed within the configured time window. Supported range: 1 to 100
- A window: The time span in which the configured number of requests is allowed. Supported range: 1 second to 1 day

##### Behavior when the limit is exceeded

When the rate limit is exceeded, the *UserDefinableApiEndpoint* DxM will return an HTTP 429 message ("Too Many Requests").

In this case, the API trigger will not be forwarded to SLNet, and the API script will not be executed. The response message will indicate that the rate limit was exceeded and will include internal error code 1014.

Every request that can be linked to a token counts toward that token's rate limit, regardless of whether the request results in a successful API script trigger.

##### Sliding window behavior

Rate limiting uses a sliding window. This means that, when a request is received, the system checks how many requests were made with the same token during the preceding configured window. If the configured limit has already been reached within that period, the request is blocked.

For example, with a limit of 5 requests per 1 minute, a client using the token can trigger the API up to 5 times within any rolling 1-minute period.

Keep in mind that different limit/window combinations can result in different behavior, even when they allow the same average number of requests. See the following examples:

- Limit 10 and window 60 seconds: Bursts of up to 10 requests are allowed in a short time, after which the client must wait until requests fall outside the 60-second window.
- Limit 1 and window 6 seconds: The requests are spread more evenly, allowing 1 new request every 6 seconds.

##### Performance considerations

Configuring a high rate limit, such as 100 requests per second, does not guarantee that DataMiner can process that number of API triggers.

The actual throughput depends on factors such as API script runtime, server hardware, current system load, the number of agents in the cluster, and other system-specific conditions.

##### Configuration and API changes

A new `RateLimit` property has been added to the `ApiToken` class. This property can be used to define the `Limit` and `Window` values.

If an invalid rate limit is configured, an `ApiTokenError` with reason `InvalidRateLimit` will be returned. The new `Message` property on the error contains an English description of the invalid configuration.

Currently, rate limits cannot yet be configured in the UI, and must be configured via the C# API. If an API token with a configured rate limit is updated through the UI, the rate limit will be cleared.

##### Updating an existing rate limit

When an existing rate limit is changed, the updated limit is only applied after a next trigger both starts and finishes after the update has been applied.

If a long window was configured and the limit has already been reached, the client may need to wait until the window has passed before another trigger can be executed and the updated limit can take effect.

#### Automation: Added support for running scripts in separate SLAutomation.ScriptRunner processes by SolutionId [ID 45557]

<!-- MR 10.7.0 - FR 10.6.9 -->

To help prevent DLL version conflicts between solutions, scripts can now run their C# code in separate `SLAutomation.ScriptRunner` child processes grouped by the script's `SolutionId` tag.

When a script has a `SolutionId`, DataMiner will create a runner process for that `SolutionId` (or reuse an existing one), and execute the script code in that process instead of the main `SLAutomation` process.

When you update a script that uses `SolutionId`, you can send an `InvalidateScriptRunnerMessage` to force creation of a new runner process on the next execution, ensuring the latest DLLs are loaded. A maximum of 10 runner processes can exist at the same time per `SolutionId`, and 50 runner processes in total.

Runner processes are automatically stopped after they have been idle for one hour. In the *SLNetClientTest* tool, you can view the current runners via *Advanced* > *Automation...* > *Script Runners Overview*.

#### User-Defined APIs can now use dynamic route segments to expose path parameters to the trigger script [ID 45681]

<!-- MR 10.7.0 - FR 10.6.8 -->

From now on, user-defined APIs can use dynamic route segments to expose path parameters to the trigger script.

A route such as `items/{id}` or `a/{x}/b/{y}` no longer needs to be fully literal, and the values that appear in the request path are forwarded to the automation script.

A dynamic route segment is written as `{parameterName}`. The parameter name is captured as-is and becomes available in `ApiTriggerInput.RouteParameters` within the API trigger automation script. For example, a request to `items/42` against the route `items/{id}` will provide `id = 42`.

##### Dynamic route matching

Route matching now distinguishes between static and dynamic routes:

- Static routes continue to work as before.
- Static routes always win over dynamic routes when both match the same request.
- Literal route segments are matched case-insensitively.
- The full number of segments must match. Partial matches are not accepted.
- Dynamic routes are evaluated in specificity order, so that more literal routes win over more generic templates.

That means `items/special` will match the static route `items/special` before the dynamic route `items/{id}`, and, in case of `foo/bar`, `foo/{bar}` will win over `{foo}/bar` because the first literal segment is more specific.

##### Route parameters

When a dynamic route matches, the captured path values are passed through to the script as a dictionary of route parameters.

Route parameters:

- Are exposed on `ApiTriggerInput.RouteParameters`.
- Use the parameter name from the template as the key.
- Preserve the exact incoming path segment as the value.
- Are empty for static route matches.

##### Route validation and conflicts

Routes are validated more strictly before create and update:

- A route cannot be null, empty, or whitespace only.
- A route cannot start or end with `/`.
- A route cannot contain empty path segments.
- A parameter segment must be written as a well-formed `{name}` placeholder.
- Parameter names cannot use route syntax characters such as `/`, `{`, `}`, `?`, `*`, `:`, or `=`.
- A route template cannot reuse the same parameter name more than once within the same route.

Route conflicts are also detected across all existing definitions. Any two templates that can match the same request path are rejected, including conflicts between literal and parameterized routes and between overlapping parameterized templates. If a route with `ticket/{id}` already exists, a new route like `ticket/{ticketId}` will be rejected.

When a conflict is found, the API definition is rejected with `ApiDefinitionError.Reason.RouteInUse`, and the error includes both the conflicting definition ID and the route that was rejected.

#### Spectrum analysis: New measurement point cycle parameter and sync event [ID 46183]

<!-- MR 10.7.0 - FR 10.6.10 -->

In order to notify client applications when the measurement point cycle changes, a new spectrum parameter has been added: `SPA_SPARAM_MEASPOINT_CYCLE` (PID 64227).

This will especially improve synchronization in shared sessions, keeping measurement point cycle updates aligned across connected clients.

### New GetCloudDmsInformationRequest message to retrieve information from a cloud-connected DMS [ID 46393]

<!-- MR 10.7.0 - FR 10.6.11 -->

The new `GetCloudDmsInformationRequest` SLNet message allows you to retrieve information from a cloud-connected DMS, including the organization name, DMS name, and remote-access URL.

This request requires a CloudGateway version that supports it.

### Interactive automation scripts: New WebUILayout property [ID 46602]

<!-- MR 10.7.0 - FR 10.6.12 -->

From now on, you can select the web UI layout for each dialog in an interactive automation script using the `UIBuilder.WebUILayout` property.

For example:

```csharp
var uiBuilder = new UIBuilder
{
    WebUILayout = WebUILayout.Grid
};
```

The following values are supported:

- `Default` and `Table`: Components are arranged in a table. TAB navigation proceeds from left to right across each row before moving to the next row.
- `Grid`: Selects a CSS Grid layout that keeps visual placement independent of keyboard navigation. The order in which blocks are added to the `UIBuilder` determines the TAB order. To navigate through one column before continuing to the next, add the blocks from top to bottom in the first column, followed by the blocks in the next column.

If you do not set this property, `Default` is used, preserving the existing table layout and navigation behavior. Existing scripts therefore continue to behave as before.

> [!NOTE]
> Support for the `Grid` layout in the DataMiner web apps will be introduced separately.

### New BPA test: DataMiner Agent Versions [ID 46808]

<!-- MR 10.7.0 - FR 10.6.12 -->

A new BPA test, *DataMiner Agent Versions*, now runs daily to check whether all DataMiner Agents in the cluster are running the same DataMiner version. The check also includes offline Failover Agents.

The test fails if it detects different versions. If the information required for the check is missing or incomplete, the result is inconclusive. In both cases, the output includes details.

#### User-Defined APIs: Triggering APIs in user context [ID 47268]

<!-- MR 10.7.0 - FR 10.7.2 -->

User-defined APIs can now be triggered in the context of an authenticated DataMiner user, in addition to the existing API-token context.

##### Configuration and authorization

API definitions can specify which DataMiner security groups are allowed to trigger the API in user context. A user must belong to at least one allowed group. An empty or missing list does not grant group-based access.

You can also trigger an API from the SLNetClientTest tool or by sending a `TriggerUserDefinableApiRequestMessage` without a token secret. The API will run in the context of the user sending the request, provided that user has access. An administrator connection can trigger any API.

##### Automation script execution

The linked automation script runs using the user's connection, so the user's DataMiner permissions apply. This supports both scripts with an `OnApiTrigger` entry point and script actions without an entry point.

For scripts with an `OnApiTrigger` entry point, the token ID in the trigger context is empty. If a script returns HTTP 401 in user context, the response is treated as invalid Automation output instead of being returned to the API caller.

##### Rate limiting and compatibility

User-context requests do not require an API token and are not subject to token rate limiting. The general API Gateway limit still applies.

User-context triggers are handled only by the local DataMiner Agent, rather than being load-balanced across the cluster.

Existing API-token triggering, token authorization, and token rate limiting remain unchanged. When no user-context connection is supplied, the existing token-based flow is used.

#### User-defined APIs: HTTP request headers available to API scripts [ID 47332]

<!-- MR 10.7.0 - FR 10.7.2 -->

When you trigger a user-defined API, the automation script can now access HTTP request headers through `ApiTriggerInput.RequestHeaders`.

Header names are case-insensitive. Use `TryGetValue` to retrieve a header value. This method returns `false` if the header is missing or has no values.

The `Authorization` and `Cookie` headers are not passed to the script. Headers such as `Host` and `Connection`, as well as specific headers used by API Gateway and IIS, are also filtered out.
