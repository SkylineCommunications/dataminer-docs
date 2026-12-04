---
uid: AIAgent_App_Agent_Getting_Started
description: "Get started with the DataMiner App agent: check the prerequisites, install the plugin in your AI client, and explore the next steps."
---

# Getting started with the DataMiner App agent

## Prerequisites

- A supported AI client with the `dataminer-apps` plugin installed. See [Installing the agent](#installing-the-agent).
- A DataMiner System running DataMiner 10.5.0 [CU22]/10.6.0 [CU10]/10.7.1 or higher. [DataMiner Intelligence](xref:Intelligence_Getting_Started) is not required by default, and is only needed if you want to use AI-assisted data discovery or [integrate the DataMiner Assistant into your app](xref:AIAgent_App_Agent_Example_Assistant).
- [Node.js](https://nodejs.org/en/download) (LTS version) and [Git](https://git-scm.com/install/) installed on the machine where you run the AI client.
- A DataMiner user account with the necessary [permissions](xref:DataMiner_user_permissions#modules--user-definable-apps) to access the DataMiner data and upload and publish apps.

## Installing the agent

1. Install a supported AI client, such as Visual Studio Code with GitHub Copilot, Claude Code, Cursor, or OpenAI Codex.

1. Register the AI Agent marketplace in your AI client as described under [AI Agent marketplace - Getting started](xref:AIAgentMarketplace#getting-started).

1. Install and activate the `dataminer-apps` plugin.

1. Check that *DataMiner App agent* is available in the agent picker of your AI client.

## Next steps

- [Using the App agent](xref:AIAgent_App_Agent_Using): The workflow of a typical session with the agent.
- [Best practices](xref:AIAgent_App_Agent_Best_Practices): Tips for good prompts and reliable results.
- [How App agent apps work](xref:AIAgent_App_Agent_How_It_Works): A short technical explanation of the apps the agent builds.
- [Deploying an app](xref:AIAgent_App_Agent_Deploying): How to upload and publish the app on your DataMiner System, and the current limitations.
