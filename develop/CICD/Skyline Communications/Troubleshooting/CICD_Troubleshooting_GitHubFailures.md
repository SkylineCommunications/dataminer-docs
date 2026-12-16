---
uid: CICD_Troubleshooting_GitHubFailures
description: "Troubleshoot deployment and optional SonarCloud analysis failures in reusable GitHub workflows for DataMiner projects."
keywords: trigger initial analysis fail, template is not valid, quality gate fail, automatic analysis
---

# GitHub failures

> [!IMPORTANT]
> This section might include some information that is only applicable to Skyline employees and/or links that are only accessible to Skyline employees.

Though we try to simplify workflows as much as possible for everyone, some places are still prone to errors. Below is a list of common issues besides obvious ones like failing unit tests.

## Deploy Action

### Error: 'agent-destination-id' must be provided for the Deploy stage

As of version 3 of the Deploy Action, the action uses organization keys instead of system keys. This means that a new input needs to be specified to determine the system to which the package needs to be deployed.

For more information about the *agent-destination-id*, refer to the [Deploy Action readme](https://github.com/SkylineCommunications/Skyline-DataMiner-Deploy-Action?tab=readme-ov-file#destination-agent-id).

## SonarCloud analysis

The reusable GitHub workflows always skip SonarCloud analysis for repositories in the *SkylineCommunications* and *SkylineCommunicationsCore* GitHub organizations, even if you provide a project name. The errors below apply only when a workflow runs SonarCloud analysis.

### Trigger Initial Analysis

#### Error: The template is not valid. Newtonsoft.Json.JsonReaderException: Error reading JToken from JsonReader. Path '', line 0, position 0

This error can occur if the workflow cannot access `SONAR_TOKEN`. To configure the token, see [GitHub secrets and tokens](xref:GitHub_Secrets).

### Quality gate

#### Could not retrieve SonarCloud quality gate status

If you see this error, check the *Start Analysis*, *Stop Analysis*, and *SonarCloud Quality Gate check* steps for details.

##### Automatic Analysis is enabled

If the log says that you are running CI analysis while *Automatic Analysis* is enabled, ask a SonarCloud project administrator to disable *Automatic Analysis*, then rerun the workflow.

##### Quality gate not set for the project

Check that the project exists and that the project key in your workflow matches the key in SonarCloud. If no quality gate is set, ask a SonarCloud administrator to assign one, then rerun the workflow.
