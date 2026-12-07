---
uid: AIAgent_App_Agent_How_It_Works
description: "Learn what to expect from apps built with the DataMiner App agent, including sign-in, data access, and actions."
---

# How DataMiner App agent apps work

After you [deploy and publish the app](xref:AIAgent_App_Agent_Deploying), users with access can open it from the DataMiner landing page. They sign in to DataMiner as usual. The app does not need separate credentials.

- **Viewing data:** The app uses [GQI queries](xref:About_GQI) to read DataMiner data. It loads results in pages and can display live updates as rows are added, changed, or removed. If the app shows unexpected results, compare them with the same query in a low-code app using the same account.
- **Taking action:** The app can run existing automation scripts, such as a script that cancels an order, using [ExecuteAutomationScriptWithOutput](xref:ExecuteAutomationScriptWithOutput). If a script needs input, the app can show its prompts without sending the user to a separate screen.
- **Using AI:** The agent can use AI to help find the right data while building the app. The finished app does not use AI unless you ask to [integrate a DataMiner Intelligence agent](xref:AIAgent_App_Agent_Example_Assistant).

The App agent's [automated tests](xref:AIAgent_App_Agent_Using#5-tests-and-build) can cover sign-in, data loading, actions, and errors. Before publishing, [test the draft with real data](xref:AIAgent_App_Agent_Deploying#step-3-test-and-publish-the-app).

For implementation details, see [Building a DataMiner app](xref:Develop_DataMiner_Apps).

