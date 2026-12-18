---
uid: Intelligence_custom_data_tools
description: "Create custom data tools that let DataMiner Intelligence agents query GQI ad hoc data sources and DataMiner Object Model (DOM) instances."
---

# Custom data tools

You can define new data tools yourself to give an agent access to a data source that is not covered by a native data tool, or to expose an existing data source with a different description, parameters, or columns tailored to a specific use case.

The following data sources are supported:

- **GQI ad hoc data sources**: Any GQI data sources registered in your DataMiner System. You select the data source from a list, without needing to know its underlying implementation details.
- **DOM instances of a DOM definition**: All instances of a specific DOM definition within a specific DOM module. The tool's output columns are derived from the fields defined on that DOM definition.

## Creating or editing custom data tools in the Assistant app

On the *Tools* page of the Assistant app, you can create custom data tools with the *+ New tool* button or edit them using the pencil button next to a tool (see [Creating and managing tools](xref:Intelligence_Tools)).

When you create or edit a data tool, configure the following fields:

- **Name**: A unique identifier for the tool, which must meet the following restrictions:

  - Must be lowercase and may only contain letters, digits, and hyphens.
  - Cannot start or end with a hyphen.
  - Cannot contain consecutive hyphens (`--`).
  - Maximum 128 characters.

- **Type**: *Data*. For information about the *Script* type, refer to [Script tools](xref:Intelligence_ScriptTools).

- **Description**: A brief description of when to use the data source. This helps the agent decide when to pick this tool. Maximum 1,024 characters.

- **Source type**: The kind of data source the tool queries. Two options are available:

  - **Ad hoc**: A GQI [ad hoc data source](xref:GQI_Ad_hoc_data_sources) registered in the DataMiner System, defined by a C# class in an automation script library that implements specific interfaces.
  - **DOM**: The [DOM](xref:DOM) definition whose instances the tool should query..

- **Data source**: The specific GQI data source or DOM definition to query. Select the appropriate entry from the dropdown list. DOM definitions are listed in `module / definition` format.

- **Parameters**: Input arguments for the data source. Only available for the **Ad hoc** source type. For each parameter, the following fields are available:

  - **Name**: The parameter name.
  - **Type**: The data type, such as `string`, `Int32`, or `DateTime`.
  - **Example**: A value used to retrieve the columns for this data source and show the agent the expected format.
  - **Description**: A description that helps the agent determine the appropriate input value. Maximum 1,024 characters.

- **Columns**: The output columns returned by the data source. For each column, the following fields are available:

  - **Name**: The column name.
  - **Type**: The data type, such as `string`, `Int32`, or `DateTime`.
  - **Description**: A description that helps the agent interpret the returned data. Maximum 1,024 characters.

- **Context**: Additional instructions for the agent on how to use the data source and interpret the results. Maximum 8,192 characters.

## Authoring data tools through files or an Intelligence project

For data tools managed through files or an Intelligence project, see [Authoring tools](xref:Authoring_Intelligence_tools).
