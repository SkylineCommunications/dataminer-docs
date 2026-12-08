---
uid: General_Main_Release_10.8.0_changes
description: "Changes in DataMiner General Main Release 10.8.0, including breaking changes, enhancements, and fixes planned for this preview release."
---

# General Main Release 10.8.0 – Changes (preview)

> [!IMPORTANT]
> We are still working on this release. Some release notes may still be modified or moved to a later release. Check back soon for updates!

## Important changes

- [Indexing database: Support for two-site redundant clusters (EMCO) removed [ID 47056]](#indexing-database-support-for-two-site-redundant-clusters-emco-removed-id-47056)

## Changes

### Breaking changes

#### Indexing database: Support for two-site redundant clusters (EMCO) removed [ID 47056]

<!-- MR 10.8.0 - FR 10.7.2 -->

Support for two-site redundant indexing clusters (EMCO), which had reached End of Life, has been removed.

During an upgrade, once the prerequisites confirm that only one active search database is present, the `SearchDatabaseNormalizer` upgrade action converts the indexing database configuration in *DB.xml* to the single-cluster format. It:

- Retains one eligible search database entry.
- Removes legacy EMCO metadata.
- Migrates the stored credentials to the standard single-search credential key.

The original *DB.xml* file is saved in the DataMiner RecycleBin. After the upgrade, DataMiner uses a single default search database configuration.

SLNet also no longer handles `SetDBConfigurationMessage`. Requests using this message will now return a not-supported error.

For information on the upgrade prerequisite and migration guidance, see [Verify EMCO End of Life](xref:VerifyEMCOEndOfLife).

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

#### Service & Resource Management: Excluding entire bookings from eligible resource calculations [ID 47217]

<!-- MR 10.8.0 - FR 10.7.2 -->

The `GetEligibleResources` API can now exclude all resource usages from one or more bookings using the new `CompleteReservationIdsToIgnore` property on `EligibleResourceContext`.

Ignored booking usages will be omitted from concurrency, capacity, range-capacity, and time-dependent capability calculations, as well as from returned usage details. Booking IDs in `CompleteReservationIdsToIgnore` that do not match an overlapping booking will be ignored.

The existing `ReservationIdToIgnore` property remains dedicated to excluding the usage of one specific service node and now also works with regular `ReservationInstance` objects.

You cannot combine complete-reservation and node-specific exclusions in the same context. If both properties are filled in, the context will be rejected and an error of type `ConflictingReservationExclusions` will be added to the response.

### Fixes

#### SLNet: CCA initialization alarm could remain active after a successful retry [ID 47046]

<!-- MR 10.8.0 - FR 10.7.1 -->

When initialization of `CCAEndpointManager` failed, the initialization alarm could remain active even after a subsequent retry succeeded.

An initialization alarm will now only be generated if all initialization retries fail.

#### SLAnalytics: Problem when processing delayed DVE child elements [ID 47157]

<!-- MR 10.8.0 - FR 10.7.2 -->

When SLAnalytics received a DVE child element before its parent element, it would keep the child element on hold until the parent arrived. If the parent then arrived but had not yet been stored, SLAnalytics could stop working while processing the child elements.

This could happen, for example, during the weekly alarm template cache cleanup.
