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

You can create custom data tools on the *Tools* page of the Assistant app with the *+ New tool* button or edit them using the pencil button next to a tool (see [Creating and managing tools](xref:Intelligence_Tools)).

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
  - **DOM**: [DOM](xref:DOM) instances of a specific DOM definition.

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

For an ad hoc source, the data source must be a GQI [ad hoc data source](xref:GQI_Ad_hoc_data_sources) registered in the DataMiner System. For a DOM source, select the [DOM](xref:DOM) definition whose instances the tool should query.

## Configuring data tool files

Instead of using the Assistant app, you can also add or edit data tools directly as Markdown files in the following folders:

- Ad hoc: `C:\ProgramData\Skyline Communications\DataMiner Assistant\Synced Documents\Context\Custom\Adhoc`
- DOM: `C:\ProgramData\Skyline Communications\DataMiner Assistant\Synced Documents\Context\Custom\Dom`

These files are automatically discovered and synchronized across the cluster.

The files must be configured as follows:

- A data tool file is a Markdown (`.md`) file with YAML front matter.
- Any content below the front matter is optional and is configured similarly to the *Context* field in the Assistant app.
- Each file must contain one data source definition.

### Common front matter fields

Both ad hoc and DOM files share the following front matter fields:

- `name`: Required. The data source name. It must follow the same naming restrictions as the **Name** field in the Assistant app. This is also used as the tool name and as the display name written in generated queries.
- `description`: Required. A brief description of the data source that helps the agent decide when to pick this tool.
- `columns`: Optional. A list of output columns, each described by a `name` and `type`, and optionally a `description`. This information helps the agent pick the appropriate data source and interpret the returned data.

### Ad hoc data source files

Ad hoc data source files are stored in the `Adhoc` folder and describe a GQI ad hoc data source. Each ad hoc data source is defined by a C# class in an automation script library that implements specific interfaces.

For this source type, the front matter must contain the following additional fields:

- `dataSource`: Required. A JSON-encoded object identifying the backing GQI ad hoc data source: `DataSourceInterface`, `ScriptName`, `LibraryName`, `TypeFullName`, and `TypeName`.
- `inputArguments`: Required if the data source accepts parameters; otherwise omitted. A list of input arguments, each described by its `name`, `type`, and `description`.

For example:

```yaml
---
name: "customer-orders"
description: "Retrieve customer orders filtered by date range and customer type"
dataSource: "{\"DataSourceInterface\":\"Skyline.DataMiner.Analytics.GenericInterface.IGQIDataSource\",\"ScriptName\":\"GQI-CustomerOrders\",\"LibraryName\":\"GQICustomerOrders\",\"TypeFullName\":\"CustomerOrders\",\"TypeName\":\"CustomerOrders\"}"
columns:
  - name: "OrderID"
    type: "Int32"
    description: "Unique order identifier"
inputArguments:
  - name: "StartDate"
    type: "DateTime"
    description: "Start of the date range filter"
    example: "2024-01-01"
---

# Customer orders data source

This data source returns customer orders based on the provided input parameters.
```

### DOM data source files

DOM data source files are stored in the `Dom` folder and describe all instances of a specific DOM definition within a specific DOM module.

For this source type, the front matter must contain the following additional fields:

- `module`: Required. The name of the DOM module that contains the DOM definition.
- `definition`: Required. The ID (GUID) of the DOM definition whose instances the tool retrieves.

For DOM files, `columns` is derived automatically from the fields defined on the DOM definition; only the column descriptions can be customized afterward.

## Authoring data tools through an Intelligence project

For data tools managed in source control or deployed through an Intelligence project, see [Authoring tools](xref:Adding_tools_to_an_intelligence_agent).
