---
uid: AIAgent_App_Agent_Getting_Started
---

# Getting started with the DataMiner App agent

## Prerequisites

- A supported AI client with the `dataminer-apps` plugin installed. See [Installing the agent](#installing-the-agent).
- A DataMiner System running DataMiner 10.7.0/10.7.1 or higher, with DataMiner Intelligence enabled. See [Getting started with DataMiner Intelligence](xref:Intelligence_Getting_Started).
- [Node.js](https://nodejs.org/en/download) (LTS version) and [Git](https://git-scm.com/install/) installed on the machine where you run the AI client.
- A DataMiner user account that the agent can use to discover data.
- Access to the file system of the DataMiner Agent, so that you can [deploy the app](xref:AIAgent_App_Agent_Deploying).

## Installing the agent

1. Install a supported AI client, e.g., Visual Studio Code with GitHub Copilot.

1. Register the following marketplace source in your AI client, as described under [AI Agent marketplace - Getting started](xref:AIAgentMarketplace#getting-started):

   ```text
   https://github.com/SkylineCommunications/agent-marketplace.git
   ```

1. Install the `dataminer-apps` plugin.

1. Check that *DataMiner App agent* is available in the agent picker of your AI client.

## Next steps

- [Using the App agent](xref:AIAgent_App_Agent_Using): The workflow of a typical session with the agent.
- [Best practices](xref:AIAgent_App_Agent_Best_Practices): Tips for good prompts and reliable results.
- [How App agent apps work](xref:AIAgent_App_Agent_How_It_Works): A short technical explanation of the apps the agent builds.
- [Deploying an app](xref:AIAgent_App_Agent_Deploying): How to add the app to your DataMiner System, and the current limitations.
