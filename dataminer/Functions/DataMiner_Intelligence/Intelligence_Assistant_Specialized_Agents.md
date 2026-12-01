---
uid: Intelligence_Specialized_Agents
description: "Create and manage specialized DataMiner Intelligence agents for specific workflows using the DataMiner Assistant app."
---

# Specialized agents

> [!IMPORTANT]
> Specialized agents are an experimental feature. Using them requires DataMiner 10.7.0/10.7.1 or later, the system-wide *DataMiner Intelligence* setting to be enabled, and the *General > DataMiner Intelligence > Access* permission. An administrator must also enable the *Specialized agents* setting in *Settings* > *System*.

A specialized agent is a DataMiner Intelligence agent that you configure with a name, description, instructions, and a selected set of references. When invoked, the agent operates according to its instructions and has access only to the references assigned to it, making it focused and predictable.

Unlike [native agents](xref:Intelligence_Agents#native-agents), which are built-in, specialized agents are fully user-defined and tailored to specific use cases or workflows.

## Enabling specialized agents

1. Open the user menu in the upper-right corner of the Assistant app.

1. Select *Settings* > *System*.

1. Enable the *Specialized agents* toggle button.

   ![System settings showing the DataMiner Intelligence and Specialized agents toggle buttons](~/dataminer/images/DataMiner_Intelligence_System_Settings.png)<br>*DataMiner Intelligence and Specialized agents toggle buttons in the system settings in DataMiner Web 10.7.1*

The change will be saved immediately without reloading the page. The Assistant chat, the *Agents* page, and the agent editor update immediately.

> [!NOTE]
> If you disable this setting and the selected agent is no longer available because of this, the chat will switch to the default agent.

## Why use specialized agents

Specialized agents are typically used for the following purposes:

- Create purpose-built agents for specific operational workflows or domains.
- Control exactly which tools and knowledge an agent can access.
- Provide tailored instructions so the agent behaves consistently for its intended task.
- Enable team members to interact with complex processes through a simple conversational interface.

For example, you could use them for the following use cases:

- **Incident triage agent**: An agent with instructions to guide users through incident classification, referencing data tools for alarm data and a skill with escalation procedures.
- **Capacity planning agent**: An agent that queries resource and booking data through data tools, applies planning logic from a skill, and generates reports using a script tool.
- **Customer health agent**: An agent designed for call center operators that pulls account data, recent alarms, and service-level metrics through data tools, cross-references known issues using a skill, and summarizes overall account health so the operator can quickly assist the customer.

## Agent components

A specialized agent consists of the following components:

- **Name**: A unique, human-readable name that identifies the agent. It cannot contain control characters such as tabs or new lines and has a maximum length of 128 characters.
- **Description**: A short summary of what the agent does and when it should be used. The maximum length is 1,024 characters.
- **Context**: The full agent instructions in Markdown format. This is the content loaded into the agent's context window during conversations. The maximum length is 32,768 characters.
- **References**: A list of resources the agent can access during execution. See [References](#references).

## References

References define what a specialized agent can use during execution. Each reference points to a tool or skill in DataMiner Intelligence:

- **[Data tools](xref:Intelligence_DataTools)**: Give the agent access to specific data sources, allowing it to query and retrieve information from your DataMiner System.
- **[Script tools](xref:Intelligence_ScriptTools)**: Give the agent access to specific automation scripts that are explicitly assigned to it.
- **[Skills](xref:Intelligence_Skills)**: Provide the agent with domain-specific workflows and best practices defined in skill files.

By assigning only the relevant references, you ensure that the agent stays focused on its intended purpose and does not access unrelated resources. Native tools can also be selected directly, in addition to the explicitly assigned references. When you add a native data tool to an agent, its required context is included automatically.

> [!IMPORTANT]
> If a skill references specific tools in its instructions, add those tools explicitly to the specialized agent. Skills provide instructions and context; they do not automatically grant access to tools.

## Creating and managing specialized agents in the Assistant app

You can create specialized agents on the *Agents* page of the Assistant app. This page displays all available agents in a searchable list.

![Agents page in the DataMiner Assistant app showing available agents and the new agent button](~/dataminer/images/Assistant_Agents_List.png)<br>*Available agents and the New agent button in the DataMiner Assistant app in DataMiner Web 10.7.1*

From this page, you can:

- **Search** for existing agents by name using the search bar.
- **Create a new specialized agent** by clicking the *+ New agent* button. You will then have to configure the necessary [agent components](#agent-components).
- **Edit a specialized agent** by clicking the pencil button next to the agent in the list.
- **Duplicate or delete a specialized agent** by clicking the ellipsis button (...) next to the agent in the list. Selecting *Duplicate* creates a copy of the agent, pre-filled with the original data and an automatically generated unique name. Selecting *Delete* removes the agent entirely.

> [!NOTE]
> The [Modules > System configuration > Tools > Admin tools](xref:DataMiner_user_permissions#modules--system-configuration--tools--admin-tools) user permission is not required to view existing agents, but it is required to create or edit specialized agents.

## Using agent context files

Instead of using the Assistant app, you can also add or edit specialized agents directly as Markdown files. These files are automatically discovered and synchronized across the cluster.

Each specialized agent file must be named `agent.md` and placed in a folder identified by the agent's GUID under:

`C:\ProgramData\Skyline Communications\DataMiner Assistant\Synced Documents\Context\Custom\Agents`

The file must contain YAML front matter followed by the agent instructions in Markdown. The front matter can contain the agent `name`, `description`, `tools`, and `skills` fields. Tool and skill references must resolve to existing artifacts.

For specialized agents managed in source control or deployed through an Intelligence project, see [Authoring specialized agents](xref:Authoring_Intelligence_specialized_agents).

## Interacting with specialized agents

To interact with specialized agents in the Assistant app, use the agent selector at the bottom of the chat window. All available specialized agents are listed there alongside the native agents.

Selecting a specialized agent directs your conversation to that agent, which will respond according to its instructions and references.
