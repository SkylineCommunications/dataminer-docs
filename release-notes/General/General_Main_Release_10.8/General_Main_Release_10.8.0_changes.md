---
uid: General_Main_Release_10.8.0_changes
description: "Changes in DataMiner General Main Release 10.8.0, including breaking changes, enhancements, and fixes planned for this preview release."
---

# General Main Release 10.8.0 – Changes (preview)

> [!IMPORTANT]
> We are still working on this release. Some release notes may still be modified or moved to a later release. Check back soon for updates!

## Changes

### Enhancements

#### DataMiner upgrade: Prerequisite check for Communication Gateway DxM version [ID 46798]

<!-- MR 10.8.0 - FR 10.7.1 -->

During a DataMiner upgrade, a new prerequisite check will verify the version of the installed Communication Gateway DxM. If the installed version is older than 5.3.5, the upgrade will be blocked.

If the installed Communication Gateway DxM version is older than 4.0.0, the check will also identify the following connectors that use an outdated version of the `Skyline.DataMiner.DataSources.OpenConfig.Gnmi.Protocol` NuGet package:

- Arista eOS Manager versions older than 1.0.0.5
- CISCO Nexus versions older than 3.0.7.3

To resolve these issues, upgrade Communication Gateway DxM to version 5.3.5 or higher. If any elements use a listed connector, configure them to use a connector version that uses version 6.0.0 or higher of the NuGet package. Remove listed connectors that are not in use.

The additional connector check only detects these known connectors. Make sure no other connectors in use depend on a version of the NuGet package older than 6.0.0.

#### DataMiner upgrade: Web-only upgrades to 10.7.x or later require at least 10.6.0 [ID 46910]

<!-- MR 10.8.0 - FR 10.7.1 -->

Web-only upgrade packages for version 10.7.x or later will now be blocked on DataMiner Agents running a server version older than 10.6.0. The error message will indicate this minimum version requirement.

For example, before installing a 10.7.x web-only upgrade on a DataMiner Agent running 10.5.0, you will first have to perform a full upgrade to 10.6.0 or later.

This validation does not affect full DataMiner upgrades.

#### Automation: Clearer error messages when script compilation fails [ID 46989]

<!-- MR 10.8.0 - FR 10.7.1 -->

When an automation script fails to compile, DataMiner will now report the `SL_AUTOMATION_SCRIPT_COMPILATION_FAILED` error, including the compiler diagnostics, when loading the script. Previously, the script would fail at runtime with a "No Assembly found for cookie" error and be retried 100 times.

The compilation error will be displayed when you execute the script in DataMiner Cube and returned when you execute it through code.

#### DataMiner upgrade: Removal of unused SLScripting DLL files [ID 47015]

<!-- MR 10.8.0 - FR 10.7.1 -->

DataMiner upgrades will now remove the following unused DLL files from `C:\Skyline DataMiner\Files\SLScripting\x86`:

- *Skyline.DataMiner.Core.DMAObjects.Config.dll*
- *Skyline.DataMiner.Core.StorageModule.dll*

These files are no longer required following changes to the dependencies of SLNetTypes. They will be removed during both legacy and orchestrator upgrades.

#### Clustering: Additional compatibility checks when adding a DataMiner Agent [ID 47019]

<!-- MR 10.8.0 - FR 10.7.2 -->

When you add a DataMiner Agent to a cluster, DataMiner will now perform the following additional compatibility checks:

- The Agent must be standalone, i.e., not already part of another cluster.
- The Agent must not be part of a Failover pair.
- All Agents already in the cluster must run the same DataMiner version.
- The Agent being added must run the same DataMiner version as the cluster.

If any of these checks fail, the Agent will not be added, and SLNet will log the reason. The existing compatibility checks also remain in effect.

#### Storage as a Service: More efficient write operations [ID 47088]

<!-- MR 10.8.0 - FR 10.7.2 -->

DataMiner now groups operations into batches earlier in the write process when using Storage as a Service (STaaS). This reduces the overhead of sending individual requests to cloud storage.

For data types written directly to storage, delete operations can now be batched together with write operations instead of being sent separately and pausing writes. Operations affecting the same ID retain their order.

For data types sent through the event hub, queued operations can now be offloaded to files if the database becomes unhealthy, preventing these operations from being lost when DataMiner restarts.

#### Service & Resource Management: Excluding entire bookings from eligible resource calculations [ID 47217]

<!-- MR 10.8.0 - FR 10.7.2 -->

The `GetEligibleResources` API can now exclude all resource usages from one or more bookings using the new `CompleteReservationIdsToIgnore` property on `EligibleResourceContext`.

Ignored booking usages will be omitted from concurrency, capacity, range-capacity, and time-dependent capability calculations, as well as from returned usage details. Booking IDs in `CompleteReservationIdsToIgnore` that do not match an overlapping booking will be ignored.

The existing `ReservationIdToIgnore` property remains dedicated to excluding the usage of one specific service node and now also works with regular `ReservationInstance` objects.

You cannot combine complete-reservation and node-specific exclusions in the same context. If both properties are filled in, the context will be rejected and an error of type `ConflictingReservationExclusions` will be added to the response.

#### Automation: Script Runner timeout now follows Engine.Timeout [ID 47280]

<!-- MR 10.8.0 - FR 10.7.2 -->

Automation scripts running on a dedicated Script Runner are no longer limited by a hardcoded 12-hour timeout. SLManagedAutomation now tracks the effective `Engine.Timeout` reported by the Script Runner when the engine is created, when `Engine.Timeout` is changed, and when `Engine.KeepAlive` is called.

SLManagedAutomation will wait until the script timeout, measured from the most recent keep-alive, has expired, plus one minute. This allows the Script Runner to time out the script first. If the host wait expires, the execution will fail with the usual `ScriptTimeoutException` (`SL_TIMEOUT`), but the Script Runner process will remain available for reuse.

This allows long-running scripts, such as database migrations, to run for more than 12 hours when configured accordingly.

#### Edge Nodes: Available nodes filtered by protocol compatibility and state [ID 47334] <span style="display: inline-block; vertical-align: middle; background-color: #d4a017; border: 1px solid #b38600; color: #1a1a1a; padding: 0.1em 0.4em; border-radius: 0.2em; font-size: 0.75em;">Preview</span>

<!-- MR 10.8.0 - FR 10.7.2 -->

When you send a `GetAvailableEdgeNodesRequestMessage` with a protocol name and version, it will now return only active Edge Nodes capable of running every Python script declared by that protocol version.

Suspended nodes will be excluded. Requests without a protocol will continue to return all active nodes.

> [!IMPORTANT]
> At present, the Edge Nodes feature is only available in preview, if the [DataAPI](xref:Overview_of_Soft_Launch_Options#dataapi) soft-launch option is enabled. For more information, see [Soft-launch options](xref:SoftLaunchOptions).

#### User-Defined APIs: Excluding Agents from load-balanced API handling [ID 47405]

<!-- MR 10.8.0 - FR 10.7.2 -->

You can now exclude a DataMiner Agent from the load-balanced execution of user-defined API requests in API-token context. This can be useful for Agents with different network access, geographic or latency constraints, or where you want to avoid additional load. Other Agents that have not been excluded will continue to handle these requests.

The new `UserDefinedApiHandling` soft-launch option controls this behavior. Setting it to `false` in the `SLNet` section of `C:\Skyline DataMiner\SoftLaunchOptions.xml` disables this handling on the Agent. Changes take effect after the Agent is restarted.

```xml
<SLNet>
  <UserDefinedApiHandling>false</UserDefinedApiHandling>
</SLNet>
```

If the option is omitted or set to `true`, handling remains enabled.

The Agent will still handle requests sent through its local UserDefinableApiEndpoint in authenticated user context, as well as requests sent directly to it using `TriggerUserDefinableApiRequestMessage`.

#### DataMiner Installer: Updated .NET prerequisites [ID 47433]

<!-- MR 10.8.0 - FR 10.7.2 -->

The DataMiner installer will now install the latest available .NET 10 Desktop Runtime and ASP.NET Core Hosting Bundle instead of fixed patch versions.

The ASP.NET Core Hosting Bundle 8 prerequisite will no longer be installed.

### Fixes

#### SLNet: CCA initialization alarm could remain active after a successful retry [ID 47046]

<!-- MR 10.8.0 - FR 10.7.1 -->

When initialization of `CCAEndpointManager` failed, the initialization alarm could remain active even after a subsequent retry succeeded.

An initialization alarm will now only be generated if all initialization retries fail.

#### SLAnalytics: Problem when processing delayed DVE child elements [ID 47157]

<!-- MR 10.8.0 - FR 10.7.2 -->

When SLAnalytics received a DVE child element before its parent element, it would keep the child element on hold until the parent arrived. If the parent then arrived but had not yet been stored, SLAnalytics could stop working while processing the child elements.

This could happen, for example, during the weekly alarm template cache cleanup.

#### DataMiner configuration: Gateway and service startup issues on prepared images [ID 47229]

<!-- MR 10.8.0 - FR 10.7.2 -->

On prepared images, the initial DataMiner configuration tool (FirstStartupChoice) could use stale endpoint information when provisioning BrokerGateway, preventing DataMiner from starting. In addition, DataMiner services were not started automatically in all configuration plans.

FirstStartupChoice will now repair stale entries in *ClusterEndpoints.json* for single-Agent configurations before provisioning BrokerGateway. This also applies during preflight checks for cloud sign-in. If the endpoint changes, the managed NATS configuration will be regenerated and CloudGateway will be restarted afterwards. Manual NATS configurations and endpoint files for clusters with multiple DataMiner Agents will be preserved.

Service startup has also been corrected in all configuration plans:

- DataMiner services will start automatically, with Orchestrator started first. FirstStartupChoice will not start StorageModule.
- Running services that depend on registration will be restarted.
- The startup type of SLDataMiner and SLWatchDog will be set to *Automatic (Delayed Start)*.

#### CoreGateway: Outdated SLNetTypes.dll remained loaded after an upgrade [ID 47446]

<!-- MR 10.8.0 - FR 10.7.2 -->

After a DataMiner upgrade, the *DataMiner CoreGateway* service could continue using the previous version of *SLNetTypes.dll* because the loaded assembly remained in memory.

DataMiner upgrades will now restart the service to ensure that it loads the updated DLL.
