---
uid: DataMinerAssistant_change_log
description: "Release notes for DataMiner Assistant, covering new features, enhancements, and fixes across versions of the conversational AI module."
---

# DataMiner Assistant change log

#### 22 January 2027 - Enhancement - DataMiner Assistant 4.4.7 - More efficient request processing [ID 47231]

<!-- MR 10.6.0 [CU11] / 10.7.0 [CU0] - FR 10.7.2 -->

DataMiner Assistant's context has been streamlined to reduce unnecessary loading and processing while preserving its existing capabilities.

- Element and service guidance is now integrated into the corresponding skills, avoiding separate playbook loads.
- Alarm-state table formatting guidance is now included in the Insights agent, avoiding separate formatting resource loads.

#### 22 January 2027 - DataMiner Assistant 4.4.9 - Kebab-case front matter fields in schema 2.0 [ID 47239]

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

#### 22 January 2027 - DataMiner Assistant 4.3.17 - User-facing visibility flag for agents [ID 47194]

Agent front matter now supports an optional `userFacing` flag in schema version 1.2. This flag defaults to `true` and is returned in agent list and info responses, allowing clients to hide agents with `userFacing: false` from agent selectors.

The service does not filter agents based on this flag. Agents marked as non-user-facing remain available for direct chat through `AgentChatHelper`, for example for automation via the Web API, and for delegation.

For custom agents, you can set the flag when creating, updating, or importing an agent. Omitting the flag, including when updating an agent, makes the agent user-facing. The field is always written when an agent is saved. You cannot change this flag for built-in DataMiner agents.

#### 21 January 2026 - DataMiner Assistant 2.1.21 - Issues when loading the configuration file [ID 44448]

A number of issues related to loading the DataMiner Assistant configuration file have been resolved:

- When, at startup, DataMiner Assistant tries to load an invalid configuration, it will no longer stop working. Instead, it will log an error, and fall back onto the default configuration.

- When, at startup, DataMiner Assistant tries to load an valid configuration containing unexpected data, it will no longer stop working abruptly. Instead, it will log an error, and shut down gracefully.

- When, at runtime, DataMiner Assistant detects that the configuration has been updated and now contains an unexpected value, it will no longer stop working. It will log an error, and keep using the latest valid value.

#### 18 December 2025 - DataMiner Assistant 2.1.9 - Document Intelligence failsafe [ID 44377]

DataMiner Assistant can analyze documents based on instructions you provide. A failsafe has now been introduced to prevent users from uploading very large files or files with unsupported extensions.

The table below lists all supported file types and their maximum allowed size:

| File type | Maximum allowed size |
| --- | --- |
| .bmp<br>.docx<br>.heic<br>.heif<br>.html<br>.jpeg<br>.jpg<br>.pdf<br>.png<br>.xslx | 5 MB |
| .pptx<br>.tif<br>.tiff | 20 MB |

#### 15 December 2025 - DataMiner Assistant 2.1.9 - Result sets of GQI queries limited to 100,000 records [ID 44346]

From now on, the result set of every query performed by DataMiner Assistant via GQI will be limited to maximum 100,000 records.

#### 9 October 2025 - DataMiner Assistant 2.0.0 - DataMiner Copilot has been renamed to DataMiner Assistant [ID 43922]

DataMiner Copilot has now been renamed to DataMiner Assistant.

#### 6 October 2025 - Enhancement - DataMiner Assistant 2.0.0 - Natural language to GQI: All datetime values will now be formatted according to the ISO 8601 standard [ID 43874]

Up to now, in some cases, the Large Language Model would format datetime values incorrectly.

From now on, all datetime values will be formatted according to the ISO 8601 standard.

#### 27 August 2025 - Fix - Copilot 1.4.8 - Natural language to GQI: Columns could get removed from the cache when repeatedly requesting queries against the same data source [ID 43616]

When you repeatedly requested GQI queries with aggregations like e.g., "group by" against the same data source, in some cases, certain columns could incorrectly get removed from the data sources cache.

#### 7 July 2025 - Fix - Copilot 1.4.0 - Automatically generated query name would not be a meaningful term [ID 43255]

When, in the Dashboards app or Low-Code Apps, you used the Natural language to GQI feature to create a query, in some cases, the automatically generated query name would not be a meaningful term.

#### 14 April 2025 - Copilot 1.0.0 - Natural language to GQI [ID 42234] [ID 42507]

The new Copilot DxM extends DataMiner with conversational AI. In this first release, it can translate a request in natural language into a GQI query.

Copilot is currently not included in DataMiner upgrade packages and [needs to be deployed separately](xref:Managing_cloud-connected_nodes#deploying-a-dxm-on-a-dms-node). It requires a DataMiner System connected to dataminer.services. To be able to create GQI queries, it also requires that the [GQI DxM](xref:GQI_DxM) is installed.

At present, the feature supports the *Aggregate*, *Filter*, *Join*, *Select*, *Sort by*, and *Top X* GQI operators. It can detect all GQI data sources in the system, including ad hoc data sources and object manager instances. However, data sources requiring the selection of a parameter are not supported (e.g., *Get parameter table by ID*).

In the Dashboards app and Low-Code Apps, from DataMiner 10.4.0 [CU13]/10.5.0 [CU1]/10.5.4 onwards, when you create a query, you will be able to enter your query in natural language in a text box and then click a button to automatically create the corresponding GQI query.

For more detailed information, refer to [Natural language to GQI](xref:Intelligence_NL2GQI).

> [!IMPORTANT]
> Copilot can make mistakes. We recommend manually checking the resulting queries and correcting or extending them to your liking when necessary. However, keep in mind that typing a new request and clicking the button a second time will override the query, causing all manual changes to be lost.
