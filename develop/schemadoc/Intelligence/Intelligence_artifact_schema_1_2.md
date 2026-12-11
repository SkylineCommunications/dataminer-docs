---
uid: Intelligence_artifact_schema_1_2
description: "Discover the YAML fields, body limits, and validation rules for DataMiner Intelligence artifact schema 1.2."
---

# Schema 1.2

This reference describes Intelligence artifact schema 1.2. Schema 1.2 is available from DataMiner 10.6.0 [CU11]/10.7.2 onward<!-- RN 47194 -->. Compared with [Schema 1.1](xref:Intelligence_artifact_schema_1_1), it adds the optional agent `userFacing` visibility field. Other artifact fields are unchanged.

For compatibility and deployment behavior, see [Intelligence artifact schemas](xref:Intelligence_artifact_schemas).

## Version fields

These version fields apply to every artifact type:

- `version`: Artifact revision in `MAJOR.MINOR.PATCH` format, using non-negative 32-bit integers without leading zeros. Prerelease and build suffixes are not supported. Defaults to `1.0.0` when omitted.
- `schema-version`: Use `'1.2'` for this contract and declare it explicitly. If it is omitted in a legacy artifact, loading interprets the artifact as schema 1.0, not 1.2. Check that the installed SDK validator and target Assistant support 1.2 before using it.

## Artifact types and body limits

In an Intelligence SDK project, the folder determines the artifact type:

| Artifact | Folder | Body purpose | Maximum body length |
|--|--|--|--|
| Agent | `Agents` | Behavior, supported tasks, and boundaries. | 32,768 characters |
| Skill | `Skills` | Reusable knowledge or procedures. | No schema-defined limit |
| Script tool | `Scripts` | Instructions for using an automation script. | 8,192 characters |
| Ad hoc data source tool | `AdHoc` | Instructions for querying a GQI source. | 8,192 characters |
| DOM tool | `Dom` | Instructions for retrieving DOM data. | 8,192 characters |

## Agent schema

Schema 1.2 supports the following agent front matter fields:

| Field | Required | Shape and constraints |
|--|--|--|
| `name` | Yes | Scalar; maximum 128 characters; no control characters. |
| `description` | No | Scalar description. |
| `tools` | No | List of tool identifiers. |
| `skills` | No | List of skill identifiers. |
| `agents` | No | Delegation targets; list of non-empty GUID strings. |
| `userFacing` | No | Boolean visibility metadata. Defaults to `true` when omitted. |

The `userFacing` field controls whether clients show an agent in agent selectors. It does not prevent direct chat or delegation, and it cannot be changed for DataMiner-provided agents. Delegation target availability, reserved agents, self-delegation, and active delegation cycles are checked by the Assistant service, not by the field schema.

## Common validation rules

- Required fields must be present and non-empty. The exception is `columns[].discretes[].value`, which must be present but can be an empty string.
- Scalar fields require scalar values, object fields require mappings, and lists require the documented entry shape. Optional fields can be omitted or null; optional lists can be empty.
- Names are trimmed before validation. Skill and tool names use kebab case: lowercase letters or digits separated by single hyphens, with no leading or trailing hyphen. Agent names do not require kebab case but cannot contain control characters.
- `description` and input argument `example` values have a maximum length of 1,024 characters wherever those fields are supported.
- Boolean fields accept YAML boolean values. `true` and `false` are preferred for clarity.
- Unknown fields produce warnings and are retained. A warning does not mean that the runtime uses an unknown field.
- Malformed YAML, cyclic aliases, nesting beyond 64 levels, and alias expansion beyond 100,000 nodes are rejected.

## Skill schema

| Field | Required | Shape and constraints |
|--|--|--|
| `name` | Yes | Kebab-case scalar; maximum 64 characters. |
| `description` | Yes | Non-empty scalar description. |

Put reusable instructions in the body. A skill describes knowledge or a procedure; it does not by itself expose a callable tool.

## Script tool schema

| Field | Required | Shape and constraints |
|--|--|--|
| `name` | Yes | Kebab-case scalar; maximum 128 characters. |
| `description` | No | Scalar description. |
| `scriptName` | No | Scalar identity of the backing automation script. |
| `sync` | No | Boolean. |
| `requiresUserValidation` | No | Boolean. |
| `inputArguments` | No | List of mappings with the fields below. |
| `inputArguments[].name` | Yes, per entry | Non-empty scalar input identity. |
| `inputArguments[].description` | No | Scalar description of the value to supply. |
| `inputArguments[].example` | No | Scalar example; quote serialized input values. |

Script input argument entries do not define a `type` field. Derive argument identities and formats from the backing script's XML definition and code. Schema validation does not verify that the script exists, that inputs bind correctly, or that execution is authorized. Do not expose an operator-interactive script as a non-interactive tool.

## Ad hoc data source tool schema

| Field | Required | Shape and constraints |
|--|--|--|
| `name` | Yes | Kebab-case scalar; maximum 128 characters. |
| `description` | No | Scalar description. |
| `dataSource` | No | YAML string containing the serialized JSON reference for the backing GQI implementation, not its display name. |
| `columns` | No | List of ad hoc column mappings. |
| `inputArguments` | No | List of mappings with the fields below. |
| `inputArguments[].name` | Yes, per entry | Non-empty scalar input identity. |
| `inputArguments[].type` | Yes, per entry | One of the input types below. |
| `inputArguments[].description` | No | Scalar description. |
| `inputArguments[].example` | No | Scalar example. |

Input types are case-insensitive: `string`, `int`, `int32`, `double`, `float`, `boolean`, `bool`, `datetime`, and `dropdown`.

### Ad hoc column fields

| Field | Required | Shape and constraints |
|--|--|--|
| `columns[].name` | Yes, per column | Non-empty scalar column identity. |
| `columns[].type` | No | One of the column types below. |
| `columns[].description` | No | Scalar description. |
| `columns[].strictDiscretes` | No | Boolean. |
| `columns[].discretes` | No | List of mappings describing discrete values. |
| `columns[].discretes[].value` | Yes, per entry | Scalar; an empty string is allowed. |
| `columns[].discretes[].displayValue` | No | Scalar display label. |
| `columns[].numeric` | No | Mapping with the fields below. |
| `columns[].numeric.kind` | Yes, when `columns[].numeric` is supplied | `Int`, `Long`, or `Double`; case-sensitive. |
| `columns[].numeric.unit` | No | Scalar unit. |
| `columns[].numeric.min`, `columns[].numeric.max`, `columns[].numeric.step` | No | Decimal values without exponents or thousands separators. |
| `columns[].numeric.decimals` | No | 32-bit integer without leading zeros. |

Column types are case-insensitive: `string`, `int`, `int32`, `int64`, `double`, `number`, `boolean`, `datetime`, `date`, `timeSpan`, `dropdown`, `domInstanceId`, and `domDefinitionId`.

Column types can be omitted for live GQI backfill. Numeric values must fit in a .NET decimal. Use quoted decimal strings such as `'0.5'` when you need to preserve their exact YAML representation.

The official item template's `dataSource` JSON contains `DataSourceInterface`, `ScriptName`, `LibraryName`, `TypeFullName`, and `TypeName`. Preserve the exact reference supplied by GQI for the deployed implementation and store it as a string, for example by enclosing the JSON in YAML single quotes. These properties identify the implementation, not its input argument values. See [Authoring tools](xref:Authoring_Intelligence_tools) for the JSON structure and field explanations.

Match arguments and columns to the source declarations, including optional and conditional arguments. Source resolution and comparison with live GQI columns are service-side checks, not schema rules.

## DOM tool schema

| Field | Required | Shape and constraints |
|--|--|--|
| `name` | Yes | Kebab-case scalar; maximum 128 characters. |
| `description` | No | Scalar description. |
| `module` | Yes | Non-empty scalar module identity. |
| `definition` | Yes | Non-empty scalar definition identity. |
| `columns` | No | List of DOM column mappings. |

Resolve module and definition identities against the target DOM model. These fields being non-empty does not prove that the model exists.

### DOM column fields

| Field | Required | Shape and constraints |
|--|--|--|
| `columns[].name` | Yes, per column | Non-empty scalar column identity. |
| `columns[].type` | No | One of the column types below. |
| `columns[].description` | No | Scalar description. |
| `columns[].strictDiscretes` | No | Boolean. |
| `columns[].discretes` | No | List of mappings describing discrete values. |
| `columns[].discretes[].value` | Yes, per entry | Scalar; an empty string is allowed. |
| `columns[].discretes[].displayValue` | No | Scalar display label. |
| `columns[].numeric` | No | Mapping with the fields below. |
| `columns[].numeric.kind` | Yes, when `columns[].numeric` is supplied | `Int`, `Long`, or `Double`; case-sensitive. |
| `columns[].numeric.unit` | No | Scalar unit. |
| `columns[].numeric.min`, `columns[].numeric.max`, `columns[].numeric.step` | No | Decimal values without exponents or thousands separators. |
| `columns[].numeric.decimals` | No | 32-bit integer without leading zeros. |

Column types are case-insensitive: `string`, `int`, `int32`, `int64`, `double`, `number`, `boolean`, `datetime`, `date`, `timeSpan`, `dropdown`, `domInstanceId`, and `domDefinitionId`.

Column types can be omitted for live GQI backfill. Numeric values must fit in a .NET decimal. Use quoted decimal strings such as `'0.5'` when you need to preserve their exact YAML representation.
