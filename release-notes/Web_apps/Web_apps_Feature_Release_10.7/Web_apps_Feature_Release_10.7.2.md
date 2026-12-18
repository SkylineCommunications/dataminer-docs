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

#### DataMiner Assistant: One-shot background chat jobs [ID 47353]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

DataMiner Assistant now supports one-shot background chat jobs. A caller, such as an automation script, can hand off a chat turn to DataMiner Assistant and continue without waiting for the result. The response confirms whether the job was accepted, not whether it has completed. The Assistant runs an accepted job in a user session with history enabled, so the response is added to the conversation history when the job finishes.

When starting a job, you can optionally specify a `modelName`, `reasoningLevel`, and `executionTimeout`. If the job is accepted, the endpoint returns HTTP 202 with the `sessionId` and the status `accepted`.

The execution timeout defaults to one hour, and must be longer than zero and no longer than 24 hours. Invalid agents, models, options, or timeouts are rejected before acceptance. Requests larger than 64 KiB are rejected with HTTP 413, and requests received while the runner is stopping or not ready are rejected with HTTP 503.

It is also possible to request the cancellation of a running job. The endpoint returns HTTP 202 with the status `cancellationRequested` for a job owned by the caller. It returns HTTP 404 for an unknown, unowned, non-job, or completed session. Cancellation is cooperative, so a native Automation script that has already started may continue running.

After a job has been accepted, disconnecting the caller or ending the initiating script will not cancel it.

## Changes

### Enhancements

#### DataMiner Assistant: Cluster-wide REST API access [ID 46639]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

DataMiner Assistant now uses API Gateway's cluster-wide load balancing. The Assistant DxM no longer needs to be installed on every DataMiner Agent in a cluster for its REST API to be available from every Agent.

When a request reaches an Agent without a local Assistant DxM, API Gateway forwards it to an Agent where the DxM is running.

See also: [API Gateway: Cluster-wide load balancing [ID 46620]](xref:General_Feature_Release_10.7.2#api-gateway-cluster-wide-load-balancing-id-46620)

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

#### DataMiner apps: Authenticated requests to user-defined APIs [ID 47192]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

Uploaded DataMiner apps can now call user-defined APIs under `/api/custom/` through the app's request interface. Requests use the signed-in user's session for authentication.

#### DataMiner Assistant: User-facing visibility flag for agents [ID 47194]

Agent front matter now supports an optional `userFacing` flag in schema version 1.2. This flag defaults to `true` and is returned in agent list and info responses, allowing clients to hide agents with `userFacing: false` from agent selectors.

The service does not filter agents based on this flag. Agents marked as non-user-facing remain available for direct chat through `AgentChatHelper`, for example for automation via the Web API, and for delegation.

For custom agents, you can set the flag when creating, updating, or importing an agent. Omitting the flag, including when updating an agent, makes the agent user-facing. The field is always written when an agent is saved. You cannot change this flag for built-in DataMiner agents.

#### DataMiner Assistant: More efficient request processing [ID 47231]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

DataMiner Assistant's context has been streamlined to reduce unnecessary loading and processing while preserving its existing capabilities.

- Element and service guidance is now integrated into the corresponding skills, avoiding separate playbook loads.
- Alarm-state table formatting guidance is now included in the Insights agent, avoiding separate formatting resource loads.

#### Dashboards app and Monitoring app: Updated header bar [ID 47236]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

The Dashboards app and Monitoring app now use an updated header bar. This is a visual update: the app menu, user menu, search bar, help menu, and home button retain their existing functionality.

#### DataMiner Assistant: Kebab-case front matter fields in schema 2.0 [ID 47239]

DataMiner Assistant now uses front matter schema 2.0 with consistent kebab-case field names. Built-in agents and skills use schema 2.0, and explicitly saving an artifact writes the canonical field names.

The following fields have been renamed:

| Schemas 1.x | Schema 2.0 |
| --- | --- |
| `userFacing` | `user-facing` |
| `scriptName` | `script-name` |
| `inputArguments` | `input-arguments` |
| `requiresUserValidation` | `requires-user-validation` |
| `dataSource` | `data-source` |
| `columns[].strictDiscretes` | `columns[].strict-discretes` |
| `columns[].discretes[].displayValue` | `columns[].discretes[].display-value` |

Supported schema 1.x content is automatically migrated in memory when loaded or imported. Loading does not rewrite source files. Imports and explicit saves persist the normalized content. Migration preserves the artifact version and Markdown body, but front matter formatting and comments are not guaranteed to be preserved.

To declare schema 2.0, specify `schema-version: '2.0'`. Omitting `schema-version` selects legacy schema 1.0, not schema 2.0. The schema version is separate from the artifact version and the DataMiner Assistant package version.

Migration rejects legacy documents containing both spellings of the same field. In schema 2.0, legacy spellings generate unknown-field warnings and do not populate the renamed properties.

> [!IMPORTANT]
> Consumers that only support schema 1.x cannot read schema 2.0 content.

#### DataMiner Assistant: Direct data-source selection [ID 47240]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

Agents with access to standard data sources now receive the full list of built-in sources, with descriptions where available, and any explicitly added custom sources in their system prompt. These agents can select a source directly without using a separate data-source discovery tool, reducing the number of steps needed to answer data questions.

Agents without access to standard data sources continue to use only their explicitly added sources.

#### DataMiner Assistant: Unified query previews and CSV exports [ID 47257]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

DataMiner Assistant now generates a query-result preview and a CSV file from a single data retrieval. Rows omitted from the preview can be analyzed using the CSV without running the query again.

The preview follows these limits:

- The CSV header is always included.
- For results of up to 100 data rows, all rows are included only if they fit within the 16 KiB preview budget.
- For results with more than 100 data rows, at most the first 15 data rows are included, subject to the same budget.

The header counts toward the preview budget but is retained in full even if it exceeds the limit. The result explicitly indicates whether the preview contains every row in the CSV.

CSV retrieval is limited to 100,000 data rows. The result reports the number of rows written and indicates whether the CSV contains the complete query result or additional rows remain available.

#### DataMiner apps: External HTTPS requests through the network bridge [ID 47311]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

Uploaded DataMiner apps can now load third-party resources from external HTTPS services through the network bridge without requesting access or sharing authentication credentials.

The existing `fetch` action now accepts external HTTPS URLs, subject to the following restrictions:

- Only `GET` requests are supported, without custom headers or a request body.
- Credentials are omitted, the provider's CORS policy applies, and redirects are rejected.
- Responses retain the existing `type: "fetch"` format, with the body transferred as an `ArrayBuffer`.

External WebSockets remain unsupported. Existing rules for DataMiner API requests are unchanged.

Network connections are also no longer unnecessarily interrupted during iframe navigation. An iframe `load` event alone no longer resets the connection.

Apps can explicitly release the document's pending requests and sockets by sending `{ network: { id: "disconnect-1", action: "disconnect" } }` on `pagehide`, before calling `port.close()`.

Before closing an established channel, the wrapper now sends `{ network: { type: "reset" } }`. Clients should reject pending operations and discard socket handles for that channel when they receive this notification.

#### DataMiner Assistant: 'Recents' sidebar label renamed to 'Recent' [ID 47326]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

In the Assistant sidebar, the *Recents* label has been renamed to *Recent*.

#### Web apps: Improved header bar styling [ID 47360]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

The header bar in the Dashboards app, Monitoring app, and low-code apps has been refined:

- Background and font colors are now based on the app's theme color, so header bar components blend in better and foreground elements have more contrast.
- The connection status icon is now positioned closer to the lower-right corner of the user icon.

#### DataMiner apps: User and app scopes for stored settings [ID 47378]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

Custom DataMiner apps now store settings for the signed-in user and current app by default. Apps can also choose to share settings across apps, users, or both.

All storage scopes are limited to the same browser profile and DataMiner site.

> [!NOTE]
> Existing app-only settings are not migrated.

### Fixes

#### Web API: Error logged when reading settings for apps saved in an older format [ID 47193]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

When the Web API read settings for an app saved in an older format, for example when you opened the apps list, DataMiner could log a parsing error.

These settings will now be read without logging this error.

#### DataMiner Assistant: Error when sending a message during chat startup or cancellation [ID 47206]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

Sending a second message while an Assistant chat was still starting or being canceled could cause an error indicating that a request was already in progress.

From now on, sending another message will be blocked until chat startup or cancellation has completed:

- While a new chat is starting, the *Cancel* button will be hidden and the *Send* button will be disabled with a loading indicator. Pressing Enter will not send another message.
- After you click *Cancel* on an active response, the *Send* button will remain disabled with a loading indicator, and pressing Enter will not send a message until cancellation has completed on the server.

#### DataMiner apps: Duplicate backup errors during upgrades [ID 47216]

<!-- MR 10.8.0 - FR 10.7.2 -->

During a DataMiner upgrade, the web backup tool could log an "already exists" error when an app's published and draft versions pointed to the same folder. The tool would try to copy that folder twice. This could affect older apps that retained these settings after an upgrade.

From now on, when the published and draft versions point to the same folder, that folder will be backed up only once. Apps with a separate draft will still have both versions backed up.

#### Uploaded DataMiner apps: Incorrect missing-version warnings during upgrades [ID 47225]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

During a DataMiner upgrade, the web backup tool could incorrectly log "Version folder not found" warnings for uploaded DataMiner apps.

The web backup tool will now skip uploaded DataMiner apps instead of logging these unnecessary warnings. Low-code apps will still be backed up as before.

#### DataMiner Assistant: Incorrect back navigation after canceling a discard confirmation [ID 47233]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

In the DataMiner Assistant editors for agents, tools, and skills, canceling the discard confirmation after clicking the browser's back button could incorrectly change the browser history. The next click of the back button could then navigate to the wrong page.

Repeated clicks of the back button could also open multiple discard confirmations and move back several pages.

Canceling the confirmation will now leave the browser history unchanged. Repeated clicks will show only one confirmation, and discarding the changes will navigate back only one page.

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

#### DataMiner Assistant: Replies not displayed after reconnecting [ID 47295]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

After a brief connection interruption, new questions in DataMiner Assistant could remain on *One moment...*, even after the connection had recovered.

Replies will now be displayed in the same conversation after reconnection, without requiring a page refresh.

#### DataMiner Assistant: Previous agent's example questions remained clickable after switching agents [ID 47309]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

When you switched agents in the Assistant chat, the previous agent's example questions could remain visible and clickable.

The selected agent's name and example questions will now appear immediately, even on a slow connection. Sending messages and clicking example questions will be disabled until the models and reasoning levels have finished loading.

#### DataMiner Assistant: Incorrect column type validation for DOM and ad hoc tools [ID 47328]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

DOM data-source tools could incorrectly reject the native `long`, `ResourceId`, `reservationInstanceId`, and `serviceDefinitionId` column types. Schema 2.0 now accepts these types when creating, updating, loading, importing, or synchronizing definitions with the live DOM schema, while preserving existing column metadata.

Schema 2.0 now validates DOM and ad hoc data-source definitions against their respective supported GQI column types:

- The unsupported column type names `int32`, `int64`, `number`, `date`, and `dropdown` are rejected rather than converted.
- Ad hoc columns also reject DOM-only types.

Schemas 1.0, 1.1, and 1.2 retain their original shared list of allowed column types. Files without a schema version still default to schema 1.0. DOM definitions using the newly supported types must explicitly declare `schema-version: '2.0'`.

When loading or importing legacy definitions, Assistant first validates them against their declared schema, then validates them against schema 2.0 after migration. Type aliases are not converted, and source files are not rewritten. Definitions using column types unsupported by schema 2.0 must be corrected to match the live source.

Argument behavior is unchanged, and custom DOM input parameters remain unsupported.

#### DataMiner Assistant: Loading error when creating a data tool [ID 47338]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

When you created a data tool in DataMiner Assistant on a system without ad hoc data sources, a loading error could be displayed.

The data source dropdown list will now be empty instead, matching the behavior of script tools and DOM data tools.

#### Uploaded DataMiner apps: Outdated name, icon, and color after redeployment [ID 47345]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

After you redeployed an uploaded DataMiner app with the same app ID, the app overview could still show its previous name, icon, and color.

The overview will now reflect the updated details without requiring you to remove and redeploy the app. For draft deployments, the published version's details will remain visible until the draft is published.

#### Custom web apps: Repeated sign-in redirects [ID 47348]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

After you signed in to DataMiner, custom web apps hosted under `/public` (such as PTP Monitor) could repeatedly redirect you to the sign-in page instead of opening.

These apps will now open correctly after sign-in, without repeated redirects.

#### DataMiner apps: Browser Back reopened the authorization screen [ID 47389]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

When you opened a DataMiner app (e.g., the Monitoring app, the Assistant app, a low-code app, etc.) from a dashboard and granted access, clicking the browser's *Back* button could reopen the authorization screen instead of returning to the dashboard.

The *Back* button will now return directly to the dashboard.

#### Web DcM: Dashboard PDF exports could time out [ID 47396]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

Dashboard PDF exports that took more than 30 seconds to finish could time out.

The Web DcM now allows 60 seconds instead of 30 for exports to complete, giving slower reports more time to finish.

#### DataMiner Assistant: Datetime tool parameter examples were stored as epoch milliseconds [ID 47412]

<!-- MR 10.6.0 [CU11] - FR 10.7.2 -->

Datetime examples configured for data tool input parameters were stored as epoch milliseconds instead of ISO 8601 UTC values.

These examples will now be stored as ISO 8601 dates in UTC.

#### DataMiner Assistant: Chat errors when WebSockets were disabled [ID 47456]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

When WebSockets were unavailable and DataMiner Assistant used polling instead, Assistant chats could fail because polling forwarded null notification responses that were not sent over WebSocket connections.

Polling will now omit these responses, aligning its behavior with WebSocket connections.
