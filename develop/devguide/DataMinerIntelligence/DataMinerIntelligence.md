---
uid: DataMinerIntelligence
description: "Develop DataMiner Intelligence artifacts and integrate Document Intelligence to provide reusable instructions, tools, and document context."
---

# DataMiner Intelligence

The DataMiner Assistant app is the primary way to interact with DataMiner Intelligence agents and tools. For an overview of the available capabilities and how to use them in the native DataMiner web apps, see [About DataMiner Intelligence](xref:DataMiner_Intelligence).

File-based authoring is useful when you need repeatable configuration, deployment automation, or companion resources that are not managed in the Assistant app.

## Intelligence artifacts

Intelligence artifacts are Markdown files containing YAML frontmatter and a Markdown body. They define the [agents](xref:Intelligence_Agents) and [tools](xref:Intelligence_Tools) used by DataMiner Intelligence. Agents define behavior, skills provide reusable knowledge or procedures, and tools describe access to existing automation scripts, GQI ad hoc data sources, or DOM data. These artifacts cannot be used as GitHub Copilot or Visual Studio Code custom agents.

Use an Intelligence SDK project to author and validate artifacts before packaging them for deployment. The metadata contract depends on the artifact type and declared schema version; a successful build does not establish that a referenced tool is available or authorized on a target system.

- [Getting started with Intelligence artifacts](xref:Creating_Intelligence_artifacts): Create and validate your first agent and reusable skill.
- [Authoring tools](xref:Adding_tools_to_an_intelligence_agent): Connect an agent to existing scripts, GQI sources, and DOM data.
- [Intelligence artifact schemas](xref:Intelligence_artifact_schemas): Metadata fields, version semantics, and validation constraints for each artifact type.

## Document Intelligence

The [Document Intelligence API](xref:Skyline.DataMiner.Net.Apps.DocumentIntelligence) can be used to analyze documents with custom instructions through the DataMiner Assistant DxM.

For information about the Assistant app and configuring agents, skills, and tools through the UI, see [About DataMiner Intelligence](xref:DataMiner_Intelligence).
