---
uid: General_Feature_Release_10.7.2
description: "Release notes for General Feature Release 10.7.2, including prerequisites, new features, enhancements, and fixes."
---

# General Feature Release 10.7.2 - Preview

> [!IMPORTANT]
> We are still working on this release. Some release notes may still be modified or moved to a later release. Check back soon for updates!

> [!TIP]
>
> - For release notes related to DataMiner Cube, see [DataMiner Cube Feature Release 10.7.2](xref:Cube_Feature_Release_10.7.2).
> - For release notes related to the DataMiner web applications, see [DataMiner web apps Feature Release 10.7.2](xref:Web_apps_Feature_Release_10.7.2).
> - For information on how to upgrade DataMiner, see [Upgrading a DataMiner Agent](xref:Upgrading_a_DataMiner_Agent).

## Prerequisites

Before you upgrade to this DataMiner version:

- Make sure **version 14.44.35211.0** or higher of the **Microsoft Visual C++ x86/x64 redistributables** is installed. Otherwise, the upgrade will trigger an **automatic reboot** of the DMA in order to complete the installation.

  The latest version of the redistributables can be downloaded from the [Microsoft website](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-microsoft-visual-c-redistributable-version):

  - [vc_redist.x86.exe](https://aka.ms/vs/17/release/vc_redist.x86.exe)
  - [vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe)

- Make sure all DataMiner Agents in the cluster have been migrated to the BrokerGateway-managed NATS solution.

  For detailed information, see [Migrating to BrokerGateway](xref:BrokerGateway_Migration).

  See also: [DataMiner Systems will now use the BrokerGateway-managed NATS solution by default [ID 43856] [ID 43861] [ID 44035] [ID 44050] [ID 44062]](xref:General_Feature_Release_10.6.1#dataminer-systems-will-now-use-the-brokergateway-managed-nats-solution-by-default-id-43856-id-43861-id-44035-id-44050-id-44062)

## Important changes

- [Indexing database: Support for two-site redundant clusters (EMCO) removed [ID 47056]](#indexing-database-support-for-two-site-redundant-clusters-emco-removed-id-47056)
- [Service & Resource Management: Support for reservation definitions and parent/child reservations removed [ID 47086] [ID 47103]](#service--resource-management-support-for-reservation-definitions-and-parentchild-reservations-removed-id-47086-id-47103)

## Highlights

*No highlights have been selected yet.*

## New features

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

## Changes

### Breaking changes

#### Indexing database: Support for two-site redundant clusters (EMCO) removed [ID 47056]

<!-- MR 10.7.0 - FR 10.7.2 -->

Support for two-site redundant indexing clusters (EMCO), which had reached End of Life, has been removed.

During an upgrade, once the prerequisites confirm that only one active search database is present, the `SearchDatabaseNormalizer` upgrade action converts the indexing database configuration in *DB.xml* to the single-cluster format. It:

- Retains one eligible search database entry.
- Removes legacy EMCO metadata.
- Migrates the stored credentials to the standard single-search credential key.

The original *DB.xml* file is saved in the DataMiner RecycleBin. After the upgrade, DataMiner uses a single default search database configuration.

SLNet also no longer handles `SetDBConfigurationMessage`. Requests using this message will now return a not-supported error.

For information on the upgrade prerequisite and migration guidance, see [Verify EMCO End of Life](xref:VerifyEMCOEndOfLife).

#### Service & Resource Management: Support for reservation definitions and parent/child reservations removed [ID 47086] [ID 47103]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

Support for reservation definitions (`ReservationDefinition`) and parent/child reservations has been removed. These features reached End of Life in DataMiner 10.5.0.

SLNet will now throw a `DataMinerException` for reservation definition requests and for calls to `ResourceManagerHelper` methods that add or remove child reservations.

The related methods, classes, and properties remain available in SLNetTypes so existing projects can still compile, but they are marked as obsolete and hidden from IntelliSense. On reservation instance objects, properties related to reservation definitions and parent/child reservations will be ignored by the resource manager, cloning, and equality comparisons.

When using the GQI DxM, the following columns in the *Get bookings* data source are now marked as legacy and hidden in the query builder:

- *OccurrenceID*
- *ParentID*
- *DerivedFrom*
- *IsOverride*

These columns relate to reservation definitions, which have been End of Life since DataMiner 10.5.0.

> [!IMPORTANT]
> At present, the *Get bookings* data source is only available in preview, if the [GenericInterface](xref:Overview_of_Soft_Launch_Options#genericinterface) soft-launch option is enabled. For more information, see [Soft-launch options](xref:SoftLaunchOptions).

See also: [Service & Resource Management: Reservation definitions no longer retrieved in Cube [ID 47086]](xref:Cube_Feature_Release_10.7.2#service--resource-management-reservation-definitions-no-longer-retrieved-in-cube-id-47086)

### Enhancements

#### API Gateway: Cluster-wide load balancing [ID 46620]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

API Gateway instances in a DataMiner cluster now discover each other automatically and forward requests between nodes. Modules that register for cluster-wide routing can be reached through any API Gateway in the cluster, even if they are not installed on every node.

##### Request routing

- **Local-first routing**: Requests are routed to a local module when one is available. Requests are only forwarded to another node when the module is not available locally.
- **Load balancing**: When no local module is available and the module runs on multiple other nodes, requests are distributed across the API Gateway instances on those nodes. Each instance then forwards the request to its local module.
- **Session affinity**: Separate cookies preserve the selected node and module instance across requests.

Communication between nodes requires fully trusted HTTPS (TLS) connections between nodes of the cluster.

##### Access logging

API Gateway now writes a separate access log, *SLAPIGateway.Access.txt*, with one entry per request in the IIS-compatible W3C extended log format.

Entries include the UTC date and time, HTTP method, path and query, authenticated username, client IP address, user agent, HTTP status, response size, request duration in milliseconds, and destination. The destination allows you to verify how requests are distributed.

The log rolls over daily and by file size. The log path, rollover interval, and retention are configurable (in the API Gateway appsettings).

#### Clustering: Additional compatibility checks when adding a DataMiner Agent [ID 47019]

<!-- MR 10.8.0 - FR 10.7.2 -->

When you add a DataMiner Agent to a cluster, DataMiner will now perform the following additional compatibility checks:

- The Agent must be standalone, i.e., not already part of another cluster.
- The Agent must not be part of a Failover pair.
- All Agents already in the cluster must run the same DataMiner version.
- The Agent being added must run the same DataMiner version as the cluster.

If any of these checks fail, the Agent will not be added, and SLNet will log the reason. The existing compatibility checks also remain in effect.

#### CloudGateway 4.3.0 [ID 47065] [ID 47290] [ID 47358]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

CloudGateway 4.3.0 includes a number of enhancements with regard to the DataMiner Assistant for Microsoft 365:

- The DataMiner Assistant for Microsoft 365 integration has now been improved with server version checks, clearer error messages, and enhanced chat recovery. It warns you to upgrade if your DataMiner server runs a version earlier than the required 10.7.1.

- When a conversation is no longer in local memory, including after a CloudGateway restart, CloudGateway now attempts to restore the context from chat history.

- If an Assistant node becomes unreachable, the current request now makes one attempt to reconnect to an online node so your chat can continue. If reconnection fails, an error message indicates that no Assistant was available.

#### Storage as a Service: More efficient write operations [ID 47088]

<!-- MR 10.8.0 - FR 10.7.2 -->

DataMiner now groups operations into batches earlier in the write process when using Storage as a Service (STaaS). This reduces the overhead of sending individual requests to cloud storage.

For data types written directly to storage, delete operations can now be batched together with write operations instead of being sent separately and pausing writes. Operations affecting the same ID retain their order.

For data types sent through the event hub, queued operations can now be offloaded to files if the database becomes unhealthy, preventing these operations from being lost when DataMiner restarts.

#### Service & Resource Management: Reduced memory usage when serializing properties [ID 47100]

<!-- MR 10.7.0 - FR 10.7.2 -->

Serialization of booking properties and other Service & Resource Management (SRM) property collections has been optimized. SLNet now reuses JSON serialization settings instead of recreating them for each conversion and writes property dictionaries as compact JSON, without indentation or line breaks outside string values.

These changes reduce temporary memory usage when bookings are created, updated, exchanged between DataMiner Agents, or read from or written to the database, especially during bursts of booking property updates.

Property values, JSON structure, and type information remain unchanged. Existing data, including data written by earlier DataMiner versions, remains readable. No data migration is required.

> [!NOTE]
> Custom scripts or integrations that compare the exact JSON text returned by `JSONSerializableDictionary.ToJson()` or `ToElasticJson()` may need to account for the removed whitespace.

#### DataMiner upgrade: Cleanup of DIS Inject folders [ID 47149]

<!-- MR 10.7.0 - FR 10.7.2 -->

During a DataMiner upgrade, the following folders used by DIS Inject will now be cleared:

- `Scripts\DISInject`, which contains injected automation script assemblies.
- `ProtocolScripts\DISInject`, which contains injected protocol QActions.

#### DataAPI 1.5.3 [ID 47151] [ID 47254] <span style="display: inline-block; vertical-align: middle; background-color: #d4a017; border: 1px solid #b38600; color: #1a1a1a; padding: 0.1em 0.4em; border-radius: 0.2em; font-size: 0.75em;">Preview</span>

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

The Data API module included in this DataMiner version has been upgraded to version 1.5.3. This module is currently still in preview.

Version 1.5.3 includes a fix for auto-generated connectors with mixed-up parameters in multi-instance Data API deployments. In addition, connector creations and updates are now logged in *SLDataApi.txt* with the connector name and checksum, and up to 10 snapshots of previous *protocol.xml* versions per connector are saved locally and included in DataMiner Log Collector packages.

For details, please refer to the [Data API change log](xref:DataAPI_change_log).

#### SLDMS now runs as a 64-bit process on Windows [ID 47165]

<!-- MR 10.8.0 - FR 10.7.2 -->

On Windows, SLDMS now runs as a 64-bit process. The executable has been moved from `C:\Skyline DataMiner\Files\SLDMS.exe` to `C:\Skyline DataMiner\Files\x64\SLDMS.exe`.

Supported 32-bit clients remain compatible. Both 32-bit and 64-bit COM proxies are retained, and COM identifiers, method signatures, and fixed-width payloads remain unchanged.

#### MessageBroker: OpenSSL updated to version 3.5.4 [ID 47169]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

The OpenSSL libraries used by MessageBroker (`libssl-3` and `libcrypto-3`) have been updated from version 3.5.0 to version 3.5.4.

#### Service & Resource Management: Excluding entire bookings from eligible resource calculations [ID 47217]

<!-- MR 10.8.0 - FR 10.7.2 -->

The `GetEligibleResources` API can now exclude all resource usages from one or more bookings using the new `CompleteReservationIdsToIgnore` property on `EligibleResourceContext`.

Ignored booking usages will be omitted from concurrency, capacity, range-capacity, and time-dependent capability calculations, as well as from returned usage details. Booking IDs in `CompleteReservationIdsToIgnore` that do not match an overlapping booking will be ignored.

The existing `ReservationIdToIgnore` property remains dedicated to excluding the usage of one specific service node and now also works with regular `ReservationInstance` objects.

You cannot combine complete-reservation and node-specific exclusions in the same context. If both properties are filled in, the context will be rejected and an error of type `ConflictingReservationExclusions` will be added to the response.

#### Security enhancements [ID 47222]

<!-- 47222: MR 10.6.0 [CU11] - FR 10.7.2 -->

A number of security enhancements have been made.

#### Edge Nodes: New user permissions [ID 47227] <span style="display: inline-block; vertical-align: middle; background-color: #d4a017; border: 1px solid #b38600; color: #1a1a1a; padding: 0.1em 0.4em; border-radius: 0.2em; font-size: 0.75em;">Preview</span>

<!-- MR 10.6.0 [CU11] / 10.7.0 - FR 10.7.2 -->

The following user permissions are now available under *Modules > System configuration > Edge*:

- *UI available*: Grants access to the *Edge* page and the information displayed there.
- *Node lifecycle*: Grants permission to activate, suspend, and remove Edge Nodes from the DataMiner System.
- *Configure*: Grants permission to rename Edge Nodes.

The permission presets have been updated as follows:

- *Operators*: None of the Edge permissions.
- *Power users*: Only the *UI available* permission.
- *Administrators (read-only access to Security)*: All Edge permissions.
- *Administrators*: All Edge permissions.

> [!IMPORTANT]
> At present, the Edge Nodes feature is only available in preview, if the [DataAPI](xref:Overview_of_Soft_Launch_Options#dataapi) soft-launch option is enabled. For more information, see [Soft-launch options](xref:SoftLaunchOptions).

#### UserDefinableApiEndpoint DxM: User-context API triggering [ID 47270]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

The UserDefinableApiEndpoint DxM has been upgraded to version 4.1.0. This version adds support for triggering user-defined APIs through the API Gateway in the context of an authenticated DataMiner user, without an API token.

User-context requests are not subject to token rate limiting. The general API Gateway limit still applies. Existing API-token triggering remains available.

> [!NOTE]
> For more details related to user-context triggering, see [User-Defined APIs: Triggering APIs in user context [ID 47268]](#user-defined-apis-triggering-apis-in-user-context-id-47268).

#### DataMiner upgrade: Clearer error messages for the VerifyNatsCluster prerequisite [ID 47276]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

The *VerifyNatsCluster* upgrade prerequisite check will now report more specific error messages instead of the generic "One or more errors occurred" message. This makes it easier to identify issues such as BrokerGateway not running on a local or remote DataMiner Agent.

#### Automation: Script Runner timeout now follows Engine.Timeout [ID 47280]

<!-- MR 10.7.0 - FR 10.7.2 -->

Automation scripts running on a dedicated Script Runner are no longer limited by a hardcoded 12-hour timeout. SLManagedAutomation now tracks the effective `Engine.Timeout` reported by the Script Runner when the engine is created, when `Engine.Timeout` is changed, and when `Engine.KeepAlive` is called.

SLManagedAutomation will wait until the script timeout, measured from the most recent keep-alive, has expired, plus one minute. This allows the Script Runner to time out the script first. If the host wait expires, the execution will fail with the usual `ScriptTimeoutException` (`SL_TIMEOUT`), but the Script Runner process will remain available for reuse.

This allows long-running scripts, such as database migrations, to run for more than 12 hours when configured accordingly.

#### DataMiner upgrade: Service startup checks after module installation [ID 47281]

<!-- MR 10.7.0 - FR 10.7.2 -->

After successful module installations or upgrades, DataMiner will now wait 10 seconds and check whether the services of the following modules are running:

- API Gateway
- BrokerGateway
- StorageModule
- Orchestrator

Only modules that were successfully installed or upgraded are checked. Skipped or failed installations are excluded.

If a checked service is stopped, DataMiner will log a notice and attempt to start it once. If any checked service is stopped or its status cannot be read, all eligible services will be checked again after another 10 seconds. Remaining failures will be logged as errors.

These checks apply to both SLNet-based and Orchestrator-based upgrades.

#### SLScheduler now runs as a 64-bit Windows service [ID 47331]

<!-- MR 10.8.0 - FR 10.7.2 -->

SLScheduler now runs as a 64-bit Windows service.

Existing 32-bit COM clients remain supported, and the schedule format is unchanged.

#### UserDefinableApiEndpoint DxM: HTTP request headers available to API scripts [ID 47333]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

The UserDefinableApiEndpoint DxM has been upgraded to version 4.2.0. This version adds support for making HTTP request headers available to user-defined API automation scripts through `ApiTriggerInput.RequestHeaders`.

Header names are case-insensitive. Use `TryGetValue` to retrieve a header value. This method returns `false` if the header is missing or has no values.

The endpoint does not pass the `Authorization` or `Cookie` headers to the script. It also filters out headers such as `Host` and `Connection`, as well as specific headers used by API Gateway and IIS.

#### Edge Nodes: Available nodes filtered by protocol compatibility and state [ID 47334] <span style="display: inline-block; vertical-align: middle; background-color: #d4a017; border: 1px solid #b38600; color: #1a1a1a; padding: 0.1em 0.4em; border-radius: 0.2em; font-size: 0.75em;">Preview</span>

<!-- MR 10.8.0 - FR 10.7.2 -->

When you send a `GetAvailableEdgeNodesRequestMessage` with a protocol name and version, it will now return only active Edge Nodes capable of running every Python script declared by that protocol version.

Suspended nodes will be excluded. Requests without a protocol will continue to return all active nodes.

> [!IMPORTANT]
> At present, the Edge Nodes feature is only available in preview, if the [DataAPI](xref:Overview_of_Soft_Launch_Options#dataapi) soft-launch option is enabled. For more information, see [Soft-launch options](xref:SoftLaunchOptions).

#### DMS Alerter: Audio playback no longer requires Windows Media Player [ID 47354]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

Audio playback in DataMiner Alerter now uses a shared playback library instead of Windows Media Player. Windows Media Player no longer needs to be installed for this feature.

The `.wpl`, `.wmd`, `.wmz`, and `.wms` file types are no longer supported.

#### CloudGateway: Configurable proxy IPv4 address [ID 47359]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

From CloudGateway 4.4.0 onwards, you can use *appsettings.custom.json* to configure the IPv4 address advertised to other DataMiner Extension Modules (DxMs) as the proxy endpoint. This supports servers behind network address translation (NAT), where the automatically detected local address may not be reachable by other DxMs.

If no address is configured, CloudGateway will continue to discover addresses automatically from active local network interfaces.

#### Orchestrator: Startup exceptions now logged in Windows Event Log [ID 47370]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

From Orchestrator 1.16.1 onwards, exceptions that occur during startup will be recorded as errors in the *Application* log of the Windows Event Log.

Each entry will include the exception message and stack trace, making it easier to diagnose startup failures, for example when *appsettings.runtime.json* is corrupt.

#### User-Defined APIs: Excluding Agents from load-balanced API handling [ID 47405]

<!-- MR 10.7.0 - FR 10.7.2 -->

You can now exclude a DataMiner Agent from the load-balanced execution of user-defined API requests in API-token context. This can be useful for Agents with different network access, geographic or latency constraints, or where you want to avoid additional load. Other Agents that have not been excluded will continue to handle these requests.

The new `UserDefinedApiHandling` soft-launch option controls this behavior. Setting it to `false` in the `SLNet` section of `C:\Skyline DataMiner\SoftLaunchOptions.xml` disables this handling on the Agent. Changes take effect after the Agent is restarted.

```xml
<SLNet>
  <UserDefinedApiHandling>false</UserDefinedApiHandling>
</SLNet>
```

If the option is omitted or set to `true`, handling remains enabled.

The Agent will still handle requests sent through its local UserDefinableApiEndpoint in authenticated user context, as well as requests sent directly to it using `TriggerUserDefinableApiRequestMessage`.

#### CloudGateway: Images in Microsoft Teams and Microsoft 365 Copilot chats [ID 47410]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

From CloudGateway 4.5.0 onwards, the DataMiner Assistant for Microsoft 365 supports images in chat conversations in Microsoft Teams and Microsoft 365 Copilot.

A warning is shown when using an older version of CloudGateway.

#### DataMiner Installer: Updated .NET prerequisites [ID 47433]

<!-- MR 10.8.0 - FR 10.7.2 -->

The DataMiner installer will now install the latest available .NET 10 Desktop Runtime and ASP.NET Core Hosting Bundle instead of fixed patch versions.

The ASP.NET Core Hosting Bundle 8 prerequisite will no longer be installed.

### Fixes

#### BrokerGateway: Applying a manual configuration could time out [ID 46939]

<!-- MR 10.7.0 [CU0] / 10.6.0 [CU11] - FR 10.7.2 -->

On large clusters, applying a manual BrokerGateway configuration using `applymanualconfig` could time out because too many `ForceRemoveNode` calls were sent. Each call notified all known nodes that the calling node should be removed.

From now on, only added, removed, or inconsistent nodes will call `ForceRemoveNode`. These actions will also be logged.

#### SLGlobal: Process crash when stopping an asynchronous notification queue [ID 47131]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

When SLDMS, SLDataMiner, or SLElement stopped the queue for asynchronous notifications to SLDataMiner, for example during process shutdown, the thread processing that queue could continue running after the queue had been removed. This could cause the process to crash.

From now on, stopping the queue will also stop its processing thread. DataMiner will wait up to 10 seconds for the thread to stop and discard any notifications still in the queue.

#### SLAnalytics: Problem when processing delayed DVE child elements [ID 47157]

<!-- MR 10.8.0 - FR 10.7.2 -->

When SLAnalytics received a DVE child element before its parent element, it would keep the child element on hold until the parent arrived. If the parent then arrived but had not yet been stored, SLAnalytics could stop working while processing the child elements.

This could happen, for example, during the weekly alarm template cache cleanup.

#### Edge Nodes: First scheduled execution of newly deployed scripted connectors could fail [ID 47161] <span style="display: inline-block; vertical-align: middle; background-color: #d4a017; border: 1px solid #b38600; color: #1a1a1a; padding: 0.1em 0.4em; border-radius: 0.2em; font-size: 0.75em;">Preview</span>

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

When a schedule was created on an Edge Node before the corresponding scripted connector had been deployed, the first scheduled execution could fail with an error indicating that the scripted connector could not be found.

Schedules are now saved without starting until the matching connector version has been initialized. Enabled schedules then start immediately. Disabled schedules and schedules for other connector versions remain inactive.

> [!IMPORTANT]
> At present, scripted connectors are only available in preview, if the [DataAPI](xref:Overview_of_Soft_Launch_Options#dataapi) soft-launch option is enabled. For more information, see [Soft-launch options](xref:SoftLaunchOptions).

#### EPM: SLElement could crash when restarting an element [ID 47162]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

SLElement could crash when you restarted an EPM element whose protocol contained a topology configuration.

#### SLXml could crash shortly after startup [ID 47163]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

In some cases, SLXml could crash shortly after it had been started, for example while DataMiner was being restarted or upgraded, or when SLXml was started again while DataMiner was being stopped.

From now on, requests that reach SLXml while it is still starting will wait until SLXml has fully started.

#### SNMP: Infinite loops during table polling [ID 47187]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

Table polling could get stuck in an infinite loop if one or more configured column OIDs could not be retrieved from the device. This could happen in either of the following situations:

- An element was stopped while SNMP++ was polling a table using `multipleGetNext` or `multipleGetBulk`. SLSNMPManager could keep polling indefinitely, eventually causing an SLDataMiner runtime error.
- A GetNext request returned an instance that had already been polled. This could occur with both SNMP++ and WinSNMP, even without stopping the element.

Both issues have now been fixed.

#### Alarm focus: Stale focus events could cause incomplete client data [ID 47219]

<!-- MR 10.7.0 - FR 10.7.2 -->

Previously, focus events for alarms on stopped or paused elements, or alarms that were no longer active, could remain in the SLNet alarm focus cache. SLNet sent all cached focus events to each connecting client, for example a Cube session connected via dataminer.services. If a large number of stale focus events caused a client to exceed the limit of 25,000 queued messages, other events could be dropped, resulting in incomplete or inconsistent alarm and element state information.

From now on, focus events will be removed from the cache when their element is stopped, paused, or deleted. Focus events that no longer have a matching active alarm will also be removed. This cleanup runs at SLAnalytics startup and once a day, so stale focus events from before an upgrade will also be removed. To avoid flooding connected clients, these events will be removed gradually, at most 1,000 every 5 seconds, and only if their alarm is still inactive at the time of removal.

When a stopped or paused element is started again, its alarms will be sent again and their focus events will be published again, as before.

#### Factory reset tool: Web version information was deleted [ID 47226]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

When you ran the factory reset tool *SLReset.exe* using the default reset settings, the `C:\Skyline DataMiner\Upgrades\VersionInfoWeb.json` file containing the web version information was incorrectly deleted.

The default whitelist now preserves this file. Existing *ResetConfig.txt* files are not updated automatically.

#### SLDataMiner: Problem when deleting or disabling DVE elements or virtual functions [ID 47228]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

In some rare cases, the SLDataMiner process could stop working unexpectedly when a DVE element or virtual function was deleted or disabled.

#### DataMiner configuration: Gateway and service startup issues on prepared images [ID 47229]

<!-- MR 10.8.0 - FR 10.7.2 -->

On prepared images, the initial DataMiner configuration tool (FirstStartupChoice) could use stale endpoint information when provisioning BrokerGateway, preventing DataMiner from starting. In addition, DataMiner services were not started automatically in all configuration plans.

FirstStartupChoice will now repair stale entries in *ClusterEndpoints.json* for single-Agent configurations before provisioning BrokerGateway. This also applies during preflight checks for cloud sign-in. If the endpoint changes, the managed NATS configuration will be regenerated and CloudGateway will be restarted afterwards. Manual NATS configurations and endpoint files for clusters with multiple DataMiner Agents will be preserved.

Service startup has also been corrected in all configuration plans:

- DataMiner services will start automatically, with Orchestrator started first. FirstStartupChoice will not start StorageModule.
- Running services that depend on registration will be restarted.
- The startup type of SLDataMiner and SLWatchDog will be set to *Automatic (Delayed Start)*.

#### Document Intelligence: 'Connection is closed' error after Failover [ID 47272]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

The first Document Intelligence request after a Failover switch could fail with a "Connection is closed" error because Document Intelligence reused messaging brokers that had already been disposed of.

Document Intelligence will now recreate its messaging resources during reinitialization, preventing this error on the first subsequent request.

#### Scheduler: Incorrect destination in migration history [ID 47288]

<!-- MR 10.7.0 - FR 10.7.2 -->

Previously, when you migrated scheduled tasks from XML to database storage, the migration history in the SLNetClientTest tool always showed Cassandra as the destination, even when the DataMiner System used Storage as a Service (STaaS).

The migration history will now show the actual configured destination: *CloudStorage* for STaaS or *Cassandra* for a Cassandra cluster.

#### SLNet: Service state events could be lost after a diagnostic cache refresh [ID 47293]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

When a diagnostic `DiagnoseMessageType.RefreshCachedData` request was sent to a DataMiner Agent, SLNet could incorrectly remove cached `ServiceStateEventMessage` objects for migrated services. This affected services of which the DataMiner ID differed from the ID of their hosting Agent.

The cache refresh will now preserve these service state events.

#### OpenSearch: Version 3.x incorrectly reported as unsupported [ID 47294]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

When OpenSearch 3.x was used as the indexing database, *SLErrors.txt* incorrectly logged that the version was not officially supported.

The version check will now correctly recognize OpenSearch 3.x as supported and will no longer log this error.

The minimum supported version reported in logging has also been updated from 1.0.0 to 2.0.0 to align with the OpenSearch support lifecycle.

#### DataMiner Taskbar Utility: Problem when switching to Orchestrator-based upgrades [ID 47322]

<!-- MR 10.7.0 - FR 10.7.2 -->

Starting an Orchestrator-based upgrade in the DataMiner Taskbar Utility could cause the utility to close unexpectedly if you had selected individual DataMiner Agents before enabling *New upgrades*.

Upgrade target selection will now be synchronized when switching upgrade modes, so Orchestrator-based upgrades target only the local Agent or the full cluster.

Upgrade initialization errors will now be displayed in a pop-up window, or logged during non-interactive execution, instead of causing the utility to close unexpectedly.

#### SLClusterTool: Removing a DataMiner Agent failed when progress.txt already existed [ID 47323]

<!-- MR 10.7.0 - FR 10.7.2 -->

Previously, removing a DataMiner Agent from a cluster using SLClusterTool with `--remove true` would fail if *progress.txt* already existed from an earlier cluster join. The tool would display the following error:

```text
The cluster tool has already run and progress.txt contains '...'. Running the tool again is not allowed
```

The check for an existing *progress.txt* file will now only apply when adding an Agent to a cluster. Removing an Agent will no longer be blocked by this file, and the file will be left unchanged.

#### SupportAssistant: File offloads could stop after re-registering a system [ID 47382]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

When a DataMiner System was unregistered from dataminer.services and then registered again while SupportAssistant remained running, file offloads could stop because a timer was not fully reset.

SupportAssistant has been upgraded to version 1.10.1, which updates a dependency to ensure that the timer is fully reset and file offloads continue after re-registration.

#### Alarm focus: Active alarms could disappear from incidents after swarming [ID 47395]

<!-- MR 10.7.0 - FR 10.7.2 -->

When an element was moved to another DataMiner Agent through swarming, its active alarms could incorrectly be removed from their incidents (alarm groups), causing those incidents to shrink or disappear.

Active alarms will now remain in their incidents when the element is swarmed.

#### SLDataMiner: Incorrect counters in progress log messages [ID 47431]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

During long-running batches of actions, such as starting elements during DataMiner startup or a Failover switch, or loading protocols, elements, or services, *SLDataMiner.txt* logged progress every 30 seconds as `Waiting for completion of <stage> : X/Y completed`. However, `X` always remained zero while `Y` decreased, making it impossible to follow progress.

These messages will now show the actual number of completed actions against a fixed total, for example `350/1200 completed` followed by `900/1200 completed`.

#### CoreGateway: Outdated SLNetTypes.dll remained loaded after an upgrade [ID 47446]

<!-- MR 10.8.0 - FR 10.7.2 -->

After a DataMiner upgrade, the *DataMiner CoreGateway* service could continue using the previous version of *SLNetTypes.dll* because the loaded assembly remained in memory.

DataMiner upgrades will now restart the service to ensure that it loads the updated DLL.

#### STaaS: Agents could get stuck in file offload when configuring Failover [ID 47468]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

On a system using Storage as a Service (STaaS), when a DataMiner Agent was added to a Failover pair, both Agents in the pair could get stuck in file offload. Resolving the issue required restarting the Agents.

From now on, configuring a Failover pair on a system using STaaS will no longer cause the Agents to get stuck in file offload.
