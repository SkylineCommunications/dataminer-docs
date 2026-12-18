---
uid: Cube_Feature_Release_10.7.2
description: "Release notes for DataMiner Cube Feature Release 10.7.2, with new features, enhancements, and fixes planned for this release."
---

# DataMiner Cube Feature Release 10.7.2 - Preview

> [!IMPORTANT]
> We are still working on this release. Some release notes may still be modified or moved to a later release. Check back soon for updates!

This Feature Release of the DataMiner Cube client application contains the same new features, enhancements, and fixes as DataMiner Cube Main Release 10.6.0 [CU11].

> [!TIP]
>
> - For release notes related to the general DataMiner release, see [General Feature Release 10.7.2](xref:General_Feature_Release_10.7.2).
> - For release notes related to the DataMiner web applications, see [DataMiner web apps Feature Release 10.7.2](xref:Web_apps_Feature_Release_10.7.2).

## Highlights

*No highlights have been selected yet.*

## New features

*No new features have been added yet.*

## Changes

### Enhancements

#### Security enhancements [ID 46995]

<!-- 46995: MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

A number of security enhancements have been made.

#### System Center: Clearer reasons when adding a DataMiner Agent to a cluster fails [ID 47034]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

When you try to add a DataMiner Agent to a cluster in *System Center*, DataMiner Cube will now display a more specific reason if the operation fails.

This makes it easier to identify issues such as:

- Connection problems.
- An Agent that is not running or is still starting up.
- A mismatch in the *ServiceSwarming* soft-launch option between the Agent and the cluster.
- A DataMiner version mismatch.
- DataMiner is currently upgrading.

#### More efficient property change subscriptions [ID 47053]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

DataMiner Cube will now avoid creating a subscription for a specific property when an existing subscription already covers all properties of the same object. This reduces redundant property change subscriptions.

#### Service & Resource Management: Reservation definitions no longer retrieved in Cube [ID 47086]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

DataMiner Cube will no longer retrieve reservation definitions for the following components:

- The Bookings app.
- The timeline, dynamic list, and service chain components in Visual Overview.
- The *Occupancy* tab in the Resources app.

This allows these components to work with server versions that no longer support reservation definitions.

See also: [Service & Resource Management: Support for reservation definitions and parent/child reservations removed [ID 47086] [ID 47103]](xref:General_Feature_Release_10.7.2#service--resource-management-support-for-reservation-definitions-and-parentchild-reservations-removed-id-47086-id-47103)

#### DataMiner Cube start window: Runtime information included in update checks [ID 47139]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

The DataMiner Cube start window now includes the following information when checking for Cube updates:

- Its version.
- The highest installed .NET Framework release number.
- The installed x64 .NET Windows Desktop runtime versions.

This allows the update service to select compatible Cube builds.

The current runtime description and installed runtime information will also be recorded in the startup log.

#### Scripted connectors: Optional script schedules [ID 47150]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

Previously, any connector containing scripts required a valid Edge Node for deployment and scheduling. You can now enable or disable each script schedule individually using a checkbox under *Run Details > Schedule* in the element configuration.

An Edge Node is only required when at least one script schedule is enabled. If all schedules are disabled, you can create elements and edit and save their configurations without an Edge Node. Disabling an active schedule also disables it on the Edge Node.

Schedules for new elements remain enabled by default. Existing elements without schedules retain that state. If you switch such an element to a connector version that introduces new scripts, those scripts will start with their schedules disabled.

> [!IMPORTANT]
> At present, scripted connectors are only available in preview, if the [DataAPI](xref:Overview_of_Soft_Launch_Options#dataapi)soft-launch option is enabled. For more information, see [Soft-launch options](xref:SoftLaunchOptions).

#### Audio previews and audible alerts no longer require Windows Media Player [ID 47354]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

Audio previews and audible alerts in DataMiner Cube now use a shared playback library instead of Windows Media Player. Windows Media Player no longer needs to be installed for these features.

The `.wpl`, `.wmd`, `.wmz`, and `.wms` file types are no longer supported.

### Fixes

#### System Center: Indexing engine backup location would incorrectly be mandatory for external databases [ID 47026]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

In *System Center > Backup*, up to now, you could not leave the *Indexing Engine backup location* empty, even when Elasticsearch or OpenSearch was hosted externally and DataMiner was not responsible for backing it up.

From now on, this field can be left empty.

#### System Center: Agent names missing from upgrade monitoring tabs [ID 47030]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

When, in DataMiner Cube, you clicked the *Monitor* button or the upgrade banner while an Orchestrator-based upgrade was in progress, up to now, the tabs would display IP addresses or node IDs instead of DataMiner Agent names.

From now on, the tabs will display Agent names when available. This requires DataMiner Orchestrator 1.15.2 or higher. With older Orchestrator versions, the existing tab labels will still be used.

#### Trending: Unexpected diagonal lines in detailed trend graphs [ID 47130]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

When you viewed a month of trend data with *Show most detailed data* enabled, the average-value curve could show unexpected diagonal lines near the transition between five-minute and hourly records. A missing corner could cause two values to be connected diagonally instead of forming a horizontal line followed by a vertical change.

Cube will now restore missing corners when combining historical averages for detailed trending. Existing corners, gaps, live-data boundaries, and the previous point's minimum, maximum, and exception information will be preserved.

#### EPM: Information pane below topology diagrams did not match the Cube theme [ID 47171]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

The information pane below an EPM topology diagram did not use the correct background and foreground colors for the DataMiner Cube theme.

The pane will now use the correct colors in both light and dark mode.

#### System Center: Upgrade button did not open ongoing upgrade progress [ID 47173]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

Up to now, when you clicked *Upgrade* in *System Center > Agents* when an Orchestrator-based upgrade was in progress would incorrectly opened the window to start a new upgrade. Attempting to start another upgrade would then fail with the error "Failed to start upgrade execution because an execution is already in progress".

From now on, while an Orchestrator-based upgrade is in progress, the *Upgrade* button will be replaced by an *Updating* button that will open the progress of the ongoing upgrade. After the upgrade finishes, the normal *Upgrade* button will be restored.

This requires a DataMiner Agent running DataMiner 10.5.0 [CU20]/10.6.0 [CU8]/10.6.11 or higher and DataMiner Orchestrator 1.13.0 or higher. On older servers, the *Upgrade* button will retain its existing behavior.

#### EPM: Histogram windows did not match the Cube theme [ID 47179]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

When you opened a histogram in an EPM environment, the histogram window did not match the DataMiner Cube theme.

The window will now use the correct colors in both light and dark mode.

#### Scheduler: Changes to swarmed tasks could fail [ID 47210]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

In the Scheduler app in DataMiner Cube, saving changes to a swarmed task could fail because Cube sent the update to the original DataMiner Agent instead of the Agent currently hosting the task.

Once Scheduler has retrieved the updated task information, edits and enable/disable updates will now be sent to the Agent currently hosting the task. The *Edit* dialog will also show the current host instead of the original host.

#### Alarm templates: '#' characters missing from string thresholds [ID 47242]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

When a string parameter's alarm threshold contained a `#` character, DataMiner Cube incorrectly removed it when displaying the threshold in an alarm template. For example, `JOB #00482-RSP` was shown as `JOB 00482-RSP`.

Cube will now preserve `#` characters as literal text in string thresholds. A leading `#` will only be treated as the *Fixed* baseline override marker for parameters that support baselines. Existing *Fixed* thresholds on other parameters will continue to work as before.

#### DataMiner Cube start window: Configuration saves could interfere with backup creation [ID 47252]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

When the DataMiner Cube start window saved its configuration several times in quick succession, a queued save could interfere with the backup copy being created for an earlier save.

Configuration writes and backup creation are now synchronized within each start window, preventing its own queued saves from interfering with its backups.

#### Trending: Diagonal lines across gaps in data [ID 47284]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

In some cases, a trend graph could incorrectly connect the values before and after a gap in the trend data, displaying a diagonal line instead of a blank interval.

This could occur when the start of the gap had the same timestamp as the preceding value. Cube could then incorrectly discard the marker indicating where the line should stop.

Cube will now preserve this marker and correctly display the gap.

#### Correlation: Empty dashboard list in email actions [ID 47304]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

In DataMiner Cube, when you configured an email action for a correlation rule and selected *Include report or dashboard*, the dashboard dropdown list could be empty.

The dashboard list will now be loaded and refreshed each time you open the Correlation module.

#### Settings: Group settings windows did not match the Cube theme [ID 47342]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

In DataMiner Cube, the windows opened when you configured group settings or assigned settings from another group did not match the Cube theme.

These windows will now match the Cube theme.

#### Alarm Console: Audible alert configuration window did not match the Cube theme [ID 47344]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

In DataMiner Cube, the audible alert configuration window for an Alarm Console tab did not match the Cube theme. Also, the *Play* button did not clearly indicate when it was disabled.

The window will now match the Cube theme, and the *Play* button will have a clear disabled state.

#### System Center: Timeout when starting prerequisite checks or upgrades on slower systems [ID 47361]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

On slower systems, starting prerequisite checks or an upgrade using the new upgrade flow in DataMiner Cube could time out because extracting the full upgrade package took longer than 15 seconds.

The timeout for starting prerequisite or upgrade execution has now been increased from 15 to 60 seconds.

#### Cube could shut down unexpectedly while updating event subscriptions [ID 47364]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

While DataMiner Cube was updating event subscriptions, a race condition could cause a `KeyNotFoundException`, resulting in Cube shutting down unexpectedly.

Cube now synchronizes subscription updates and clearing to prevent this race condition.
