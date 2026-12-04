---
uid: Web_apps_Feature_Release_10.7.2
description: "Release notes for DataMiner web apps Feature Release 10.7.2, with new features, enhancements, and fixes."
---

# DataMiner web apps Feature Release 10.7.2 - Preview

> [!IMPORTANT]
> We are still working on this release. Some release notes may still be modified or moved to a later release. Check back soon for updates!

This Feature Release of the DataMiner web applications contains the same new features, enhancements, and fixes as DataMiner web apps Main Release 10.6.0 [CU11].

> [!TIP]
>
> - For release notes related to the general DataMiner release, see [General Feature Release 10.7.2](xref:General_Feature_Release_10.7.2).
> - For release notes related to DataMiner Cube, see [DataMiner Cube Feature Release 10.7.2](xref:Cube_Feature_Release_10.7.2).

## Highlights

*No highlights have been selected yet.*

## New features

*No new features have been added yet.*

## Changes

### Enhancements

#### GQI DxM: Improved column selection for joined queries [ID 46791]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

When using the GQI DxM, queries containing joins now retrieve only the columns needed to produce the requested result from both sides of the join. This reduces unnecessary data retrieval and processing, which can improve performance for data sources with many columns.

Non-default columns from joined queries are now also available for selection in the query builder.

#### GQI DxM: Legacy booking columns hidden in the query builder [ID 47103]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

When using the GQI DxM, the following columns in the *Get bookings* data source are now marked as legacy and hidden in the query builder:

- *OccurrenceID*
- *ParentID*
- *DerivedFrom*
- *IsOverride*

These columns relate to reservation definitions, which have been End of Life since DataMiner 10.5.0.

> [!IMPORTANT]
> At present, the *Get bookings* data source is only available in preview, if the [GenericInterface](xref:Overview_of_Soft_Launch_Options#genericinterface) soft-launch option is enabled. For more information, see [Soft-launch options](xref:SoftLaunchOptions).

#### DataMiner apps: Frame styling and header button types [ID 47180]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

Uploaded DataMiner apps can now customize their iframe styling and header button appearance through the `postMessage` API.

##### Frame styling

Use `frameStyle.set` to replace previously supplied styles, or `frameStyle.update` to merge changes with existing styles. For example, send the following message to replace the frame styles:

```json
{
  "frameStyle": {
    "set": {
      "borderRadius": "12px",
      "overflow": "hidden",
      "opacity": 0.9
    }
  }
}
```

Set a property to `null` in an update to remove it, for example `{"frameStyle":{"update":{"opacity":null}}}`. Send `{"frameStyle":{"set":{}}}` to clear all previously supplied styles.

##### Header button types

Use the `buttonType` field in `header.set` or `header.update` to select one of the following header button types:

- `cta`: Call-to-action.
- `subtle`: Subtle.
- `danger`: Danger.

For example, send `{"header":{"update":[{"identifier":"save","buttonType":"cta"}]}}` to change an existing button to a call-to-action button.

On mobile screens, header buttons with icons will hide their labels. Text-only buttons will retain their labels.

#### DataMiner Assistant: 'Recents' sidebar label renamed to 'Recent' [ID 47326]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

In the Assistant sidebar, the *Recents* label has been renamed to *Recent*.

### Fixes

#### Web API: Error logged when reading settings for apps saved in an older format [ID 47193]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

When the Web API read settings for an app saved in an older format, for example when you opened the apps list, DataMiner could log a parsing error.

These settings will now be read without logging this error.

#### DataMiner apps: Duplicate backup errors during upgrades [ID 47216]

<!-- MR 10.8.0 - FR 10.7.2 -->

During a DataMiner upgrade, the web backup tool could log an "already exists" error when an app's published and draft versions pointed to the same folder. The tool would try to copy that folder twice. This could affect older apps that retained these settings after an upgrade.

From now on, when the published and draft versions point to the same folder, that folder will be backed up only once. Apps with a separate draft will still have both versions backed up.

#### Uploaded DataMiner apps: Incorrect missing-version warnings during upgrades [ID 47225]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

During a DataMiner upgrade, the web backup tool could incorrectly log "Version folder not found" warnings for uploaded DataMiner apps.

The web backup tool will now skip uploaded DataMiner apps instead of logging these unnecessary warnings. Low-code apps will still be backed up as before.

#### Low-Code Apps: Unwanted border below the header bar [ID 47238]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

An unwanted one-pixel border could appear between the header bar and the content of a low-code app. This border has now been removed.

#### GQI DxM: Query failure when aggregate columns were not used [ID 47246]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

When using the GQI DxM, a query could fail if it used an aggregation without grouping and none of the aggregate columns were needed in the final result.

The aggregation will now preserve a single row for subsequent operators, even when the input is empty.

#### GQI DxM: Query failure when selecting only grouping columns [ID 47247]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

When using the GQI DxM, a query that grouped rows and selected only the grouping columns could fail when processing more than 2,000 input rows.

The query will now return one row per distinct group without including the unselected aggregate columns.

#### Low-Code Apps: Unchanged app icon saved when opening a draft for editing [ID 47256]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

When you opened a low-code app draft for editing, the draft could be loaded twice and the app icon could be saved even though it had not changed.

From now on, the draft will be loaded only once, and opening it for editing will no longer save an unchanged app icon.

#### DataMiner Assistant: Working duration could differ in chat history [ID 47282]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

When you reopened a saved conversation in DataMiner Assistant, the displayed working duration could differ from the duration shown during the live chat.

Saved replies now retain the time the reply started rather than the time it finished, so the thinking and working durations better match those shown during the live chat.

#### Dashboards/Low-Code Apps - Node edge graph component: Connections could disappear during data refreshes [ID 47285]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

In a *Node edge graph* component, in some rare cases, connections could incorrectly disappear during data refreshes.

Data refreshes will no longer cause connections to disappear unexpectedly.

#### Dashboards/Low-Code Apps - Node edge graph component: Duplicate connections after node data refreshes [ID 47291]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

Restoring a connection in a *Node edge graph* component after the node data had refreshed could display the same connection more than once.

The component will now display a single edge for that connection.

#### DataMiner Assistant: Previous agent's example questions remained clickable after switching agents [ID 47309]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

When you switched agents in the Assistant chat, the previous agent's example questions could remain visible and clickable.

The selected agent's name and example questions will now appear immediately, even on a slow connection. Sending messages and clicking example questions will be disabled until the models and reasoning levels have finished loading.
