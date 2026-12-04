---
uid: AIAgent_App_Agent
description: "Discover the DataMiner App agent, an AI agent that builds static web apps that run inside DataMiner, and find out what you need to get started."
---

# DataMiner App agent

The DataMiner App agent is an AI agent from the [AI Agent marketplace](xref:AIAgentMarketplace) that builds custom web applications that run inside DataMiner. You describe the app you need in plain language, and the agent sets up the project, finds the right DataMiner data, implements the user interface, tests it, and produces a build that you can upload to your DataMiner System.

> [!TIP]
> Using the DataMiner App agent in an IDE is a first step toward an embedded agent experience in the [DataMiner Assistant](xref:Intelligence_Assistant_app) chat, which will also allow you to create apps directly in DataMiner.

The agent is included in the `dataminer-apps` plugin. In your AI client, it is listed as *DataMiner App agent* (agent ID `dataminer-app-builder`).

The agent builds **static frontend applications** that consist of HTML, CSS, JavaScript, and other static assets:

- These are usually React apps, but you can use other client-side technologies, such as Vue, Svelte, or vanilla JavaScript, provided they do not rely on server-side rendering.
- The DataMiner web server hosts these apps, so no extra server, backend, proxy, or Node.js runtime is needed on the DataMiner Agent.
- The apps use the existing DataMiner authentication and the permissions of the signed-in user.
- The apps can retrieve data from the DataMiner System and perform actions by executing automation scripts, including interactive automation scripts. They can also query [custom ad hoc data sources](xref:GQI_Ad_hoc_data_sources), allowing access to additional data sources.
- By default, the apps use DataMiner styling so that they look and feel like other DataMiner apps, and this styling is customizable.
- Once uploaded and published, an app appears automatically on the [DataMiner landing page](xref:Accessing_the_web_apps#dataminer-landing-page) and includes the standard [DataMiner header bar](xref:Accessing_the_web_apps#web-app-header-bar), which lets users easily navigate between apps and sign out.
- The apps come with automated end-to-end tests.

Typical use cases are operator screens, overviews with a very specific layout or interaction, wizards, and apps that combine data from several sources in one view. [Low-code apps](xref:Application_framework) can still be used for simple apps and continue to be supported, but from DataMiner 10.7.0/10.7.1 onwards, the DataMiner App agent is the recommended way to create even the simplest apps.

The following detailed walkthroughs are available:

- [Getting started with the DataMiner App agent](xref:AIAgent_App_Agent_Getting_Started)
- [Building an app from scratch](xref:AIAgent_App_Agent_Example_From_Scratch)
- [Replacing an existing low-code app](xref:AIAgent_App_Agent_Example_Replace_LCA)
- [Replacing a visual overview](xref:AIAgent_App_Agent_Example_Replace_Visio)
- [Integrating a DataMiner Intelligence agent into an app](xref:AIAgent_App_Agent_Example_Assistant)

> [!IMPORTANT]
> The agent is experimental. You remain responsible for reviewing and testing all generated work before you use it in a production environment.
