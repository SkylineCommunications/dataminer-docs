---
uid: AIAgent_App_Agent
description: "Discover the DataMiner App agent, an AI agent that builds static web apps that run inside DataMiner, and find out what you need to get started."
---

# DataMiner App agent

The DataMiner App agent is an AI agent from the [AI Agent marketplace](xref:AIAgentMarketplace) that builds custom web applications that run inside DataMiner. You describe the app you need in plain language, and the agent sets up the project, finds the right DataMiner data, implements the user interface, tests it, and produces a build that you can copy to your DataMiner Agent.

The agent is included in the `dataminer-apps` plugin. In your AI client, it is listed as *DataMiner App agent* (agent ID `dataminer-app-builder`).

The agent builds **static frontend applications** that consist of HTML, CSS, JavaScript, and other static assets:

- These are usually React apps, but you can use other client-side technologies, such as Vue, Svelte, or vanilla JavaScript, provided they do not rely on server-side rendering.
- The DataMiner web server hosts these apps, so no extra server, backend, proxy, or Node.js runtime is needed on the DataMiner Agent.
- The apps use the existing DataMiner sign-in page and the permissions of the signed-in user.
- The apps can retrieve data from the DataMiner System and perform actions by executing automation scripts, including interactive automation scripts. They can also query [custom ad hoc data sources](xref:GQI_Ad_hoc_data_sources), allowing access to additional data sources.
- The apps use DataMiner styling, so that they look and feel like other DataMiner apps.
- The apps come with automated end-to-end tests.

Typical use cases are operator screens, overviews with a very specific layout or interaction, wizards, and apps that combine data from several sources in one view. The following detailed walkthroughs are available:

- [Getting started with the DataMiner App agent](xref:AIAgent_App_Agent_Getting_Started)
- [Building an app from scratch](xref:AIAgent_App_Agent_Example_From_Scratch)
- [Replacing an existing low-code app](xref:AIAgent_App_Agent_Example_Replace_LCA)
- [Replacing a Visual Overview](xref:AIAgent_App_Agent_Example_Replace_Visio)
- [Integrating the DataMiner Assistant into an app](xref:AIAgent_App_Agent_Example_Assistant)

> [!IMPORTANT]
> The agent is experimental. You remain responsible for reviewing and testing all generated work before you use it in a production environment.

> [!TIP]
> If a [low-code app](xref:Application_framework) can meet your needs, that is often the easier option to build and maintain. Use the App agent when you need a layout, interaction, or user experience that is hard to achieve with the low-code tools.
