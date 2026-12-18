---
uid: CICD_Quality_Gate_Github
description: "Learn how the GitHub CI/CD quality gate validates Skyline repositories through compilation, automated unit tests, and static code analysis."
keywords: CICD, GitHub, Quality Gate, Quality
---

# CI/CD quality gate GitHub

With a CI/CD pipeline, deployment can be automatically blocked if it does not meet certain quality standards. These standards are configured per organization and are sometimes tweaked for specific departments or outputs. They supplement manual efforts in quality control, such as code reviews and manual testing procedures.

Within Skyline Communications' GitHub organization, we strive to reuse the same quality gate for all our coding artifacts (connectors, automation scripts, libraries, tooling, etc.).

## Valid compilation

If you provide a Visual Studio solution, we will first attempt to compile it on the GitHub runner agents. This often catches assembly mistakes, for example when a developer references code from a third-party assembly but forgets to add that assembly to their repository. If such mistakes were not caught, things might compile okay on the machine of the original developer but would not compile on other machines.

To accomplish this, we run:

```bash
dotnet build "./NameOfSolution.sln" -p:DefineConstants="DCFv1%3BDBInfo%3BALARM_SQUASHING"
```

Any compilation failure will trigger the quality gate and block a release.

## Automated tests

We will attempt to run any tests defined next to the source code. These could be written in MSTest, NUnit, or other frameworks. As long as they are recognized by .NET as tests, we will run them.

For GitHub, we currently only run unit tests. For integration tests, we are looking into using DaaS instances to run such code against.

You can define an integration test by specifying the test category for the test: **IntegrationTest**. These are filtered out when unit tests are run in the pipeline.

To accomplish this, we run:

```bash
dotnet test "./NameOfSolution.sln" --filter TestCategory!=IntegrationTest --logger "trx;logfilename=unitTestResults.trx" --collect "XPlat Code Coverage" -- DataCollectionRunSettings.DataCollectors.DataCollector.Configuration.Format=cobertura,opencover
```

Any test failure will trigger the quality gate and block a release.

## Static code analysis

The [reusable GitHub workflows](xref:github_reusable_workflows) always skip SonarCloud analysis for repositories in the *SkylineCommunications* and *SkylineCommunicationsCore* GitHub organizations. SonarCloud does not affect the quality gate for these repositories.

If your caller workflow still provides a SonarCloud project name, the reusable workflow shows a warning. You can remove the project name input and the associated SonarCloud secret mapping from the caller workflow.

The [Connector Master Workflow](xref:github_reusable_workflows_connector_master_workflow#connector-validator) still uses the DataMiner Connector Validator to check protocol XML and DataMiner-specific code.
