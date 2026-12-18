---
uid: github_reusable_workflows_master_workflow
keywords: GitHub, workflow, master
description: "Learn how the Master Workflow builds, tests, and publishes DataMiner packages, including automatic Catalog publication notifications."
---

# Master Workflow

The Master Workflow is a unified, centralized CI/CD pipeline for .NET solutions. It provides an end-to-end quality gate with first-class support for both NuGet packages and DataMiner SDK packages (.dmapp/.dmtest). The workflow dynamically adapts its behavior based on the project types discovered in your repository.

> [!NOTE]
> The following wrapper workflows delegate to the Master Workflow internally and are still available for backward compatibility:
>
> - [DataMiner App Packages Master Workflow](xref:github_reusable_workflows_dataminer_app_packages_master_workflow)
> - [NuGet Solution Master Workflow](xref:github_reusable_workflows_nuget_solution_master_workflow)
>
> For new repositories, we recommend calling the Master Workflow directly.

## Prerequisites

- Part of our quality control can involve static code analysis through [SonarCloud](https://www.sonarsource.com/products/sonarcloud/). This step is optional but recommended. To enable it, you will need a **SonarCloud organization** linked to your GitHub organization as described in the [SonarCloud help files](https://docs.sonarsource.com/sonarcloud/getting-started/github/), and you must provide the `sonarcloud-project-name` input. If you do not provide this input, the SonarCloud analysis is skipped and the quality gate is based on unit tests only. For repositories in the *SkylineCommunications* and *SkylineCommunicationsCore* organizations, the SonarCloud analysis is always skipped, even if you provide this input.

- Creating a GitHub release or tag will attempt to register your item as a private item in the Catalog. For this, the repository must have access to a *DATAMINER_TOKEN* stored as a GitHub secret. For more information, see [GitHub secrets and tokens](xref:GitHub_Secrets).

## Development and release cycles

This workflow can run for both development and release cycles:

- **Development cycle**: Any run triggered from a change to a branch. Only quality control actions (build, test, analysis) are performed. Artifacts are uploaded to the GitHub workflow run but not published externally. The version is automatically set to `0.0.<run_number>`.

- **Release cycle**: Any run triggered from adding a tag with format `A.B.C`, `A.B.C.D`, `A.B.C-text`, or `A.B.C.D-text`. During a release cycle, artifacts are created and published (NuGet packages to a registry, DataMiner packages to the Catalog). A pre-release version can be created by using a tag with a suffix (e.g., `1.0.1-alpha`).

## How to use

From within your own workflow .yml files, you can call the Master Workflow by adding a job that references its location on GitHub:

```yml
jobs:

  CI:
    uses: SkylineCommunications/_ReusableWorkflows/.github/workflows/Master Workflow.yml@main
```

For most reusable workflows, several arguments and secrets need to be provided. You can find out which arguments and secrets by opening the reusable workflow and looking at the "inputs:" and "secrets:" sections located at the top of the file.

For more information on secrets, see [GitHub secrets and tokens](xref:GitHub_Secrets).

For example:

```yml
name: Master Workflow

on:
  push:
    branches:
      - '**'
    tags:
      - "[0-9]+.[0-9]+.[0-9]+.[0-9]+"
      - "[0-9]+.[0-9]+.[0-9]+.[0-9]+-**"
      - "[0-9]+.[0-9]+.[0-9]+"
      - "[0-9]+.[0-9]+.[0-9]+-**"

  workflow_dispatch:

jobs:

  CI:
    uses: SkylineCommunications/_ReusableWorkflows/.github/workflows/Master Workflow.yml@main
    with:
      # sonarcloud-project-name is optional. Provide it to enable SonarCloud analysis.
      sonarcloud-project-name: ${{ vars.SONAR_NAME }}
      # configuration: Release
      # solution-filter-name: "MySpecificSolution.slnx"
      # override-catalog-identifiers: |
      #   PackageA.Install/CatalogInformation/manifest.yml=11111111-1111-1111-1111-111111111111
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
      DATAMINER_TOKEN: ${{ secrets.DATAMINER_TOKEN }}
      # NUGET_API_KEY: ${{ secrets.NUGET_API_KEY }}
```

## Inputs

| Input | Required | Type | Default | Description |
|---|---|---|---|---|
| `sonarcloud-project-name` | No | string | | The SonarCloud project identifier. Create a project at <https://sonarcloud.io/projects/create> and use the ID from the project URL. If omitted, the SonarCloud analysis is skipped. Ignored for repositories in the *SkylineCommunications* and *SkylineCommunicationsCore* organizations, where a warning indicates that you can remove the input. |
| `configuration` | No | string | `Release` | The build configuration (e.g., `Release` or `Debug`). |
| `solution-filter-name` | No | string | | A filter to find a specific solution file (`.sln` or `.slnx`). If not provided, the workflow auto-discovers the solution. |
| `runs-on` | No | string | `ubuntu-latest` | The runner environment for the CI job. See [GitHub runner images](https://github.com/actions/runner-images/). |
| `debug` | No | boolean | `false` | Enables debug output for the DataMiner SDK. |
| `override-catalog-identifiers` | No | string | | One or more lines mapping a manifest path to a Catalog identifier. See [Catalog identifier override](#catalog-identifier-override). |
| `nuget-push-source` | No | string | | The NuGet push destination URL. Defaults to the GitHub Packages registry of the repository owner. To push to nuget.org, use `https://api.nuget.org/v3/index.json`. For Azure Artifacts, see [Push NuGet packages](#push-nuget-packages). |
| `oidc-client-id` | No | string | | Azure OIDC client ID. Only needed for organizations other than SkylineCommunications. |
| `oidc-tenant-id` | No | string | | Azure OIDC tenant ID. Only needed for organizations other than SkylineCommunications. |
| `oidc-subscription-id` | No | string | | Azure OIDC subscription ID. Only needed for organizations other than SkylineCommunications. |

### Catalog identifier override

Use the `override-catalog-identifiers` input to map one or more manifest files to specific Catalog identifiers. Each line should follow the format `<relative path to manifest.yml>=<catalog identifier GUID>`.

For example:

```text
PackageA.Install/CatalogInformation/manifest.yml=11111111-1111-1111-1111-111111111111
PackageB.Install/CatalogInformation/manifest.yml=22222222-2222-2222-2222-222222222222
```

## Secrets

| Secret | Required | Description |
|---|---|---|
| `SONAR_TOKEN` | No | The API key for SonarCloud access. Not used for repositories in the *SkylineCommunications* and *SkylineCommunicationsCore* organizations, because the SonarCloud analysis is skipped there. For repositories outside these organizations, create a repository secret. See [GitHub secrets and tokens](xref:GitHub_Secrets). |
| `DATAMINER_TOKEN` | No | The API key generated in the [dataminer.services Admin app](https://admin.dataminer.services/). Required when publishing to the Catalog on a release tag. |
| `AZURE_TOKEN` | No | An Azure token. Only needed in specific scenarios outside the *SkylineCommunications* organization. |
| `OVERRIDE_CATALOG_DOWNLOAD_TOKEN` | No | Overrides the `DATAMINER_TOKEN` specifically for downloading Catalog items during the build. |
| `NUGET_API_KEY` | For Azure Artifacts | For Azure Artifacts, pass an Azure DevOps personal access token (PAT) that can publish to the feed. For other destinations, this secret is the push API key. If you omit it, the workflow uses the configured Key Vault key when OIDC is enabled or `GITHUB_TOKEN` otherwise. |

## Jobs

The workflow consists of six jobs that run sequentially:

```mermaid
flowchart LR
    A[Check OIDC] --> C[CI]
    B[Discover projects] --> C
    C --> D[Sign NuGet]
    C --> F[Upload to Catalog]
    D --> E[Push NuGet]
```

### Check OIDC

This job resolves Azure OIDC credentials. For the *SkylineCommunications* organization, default credentials are used automatically. For other organizations, you can provide the `oidc-client-id`, `oidc-tenant-id`, and `oidc-subscription-id` inputs. If no OIDC credentials are available, OIDC-dependent features (code signing, Azure Key Vault secret retrieval) are skipped.

### Discover project types

This job checks out the repository and determines which types of projects are present:

- Finds the `.sln` or `.slnx` solution file (filtered by `solution-filter-name` if provided).
- Detects DataMiner SDK projects by scanning `.csproj` files for the `DataMinerType` property.

### CI

This is the main quality gate job. Runs the build, tests, and static code analysis. See [CI job details](#ci-job-details) below.

### Sign NuGet packages

This job only runs during a release cycle (tag) and when NuGet packages were produced by the CI job. Signs `.nupkg` files using `dotnet sign` with Azure Key Vault credentials. If signing credentials are not available, the unsigned packages are passed through.

> [!NOTE]
> This job is skipped for Dependabot pull requests.

### Push NuGet packages

This job only runs during a release cycle (tag). It pushes the signed NuGet packages to the configured destination:

- **Default**: The [GitHub Packages registry](https://github.com/features/packages) of the repository owner.
- **Custom**: The URL specified in the `nuget-push-source` input (e.g., `https://api.nuget.org/v3/index.json` for nuget.org).

To publish to an Azure Artifacts feed:

1. Set `nuget-push-source` to the `https://pkgs.dev.azure.com/` URL shown under *Connect to feed* > *dotnet*.

   For a project-scoped feed, the URL includes the project name. For an organization-scoped feed, it does not.

1. Create a PAT in the organization that hosts the feed. Select the *Packaging (Read & write)* scope.

   The token owner must have the *Feed Publisher (Contributor)* role or higher on the feed.

1. Pass the PAT to the workflow as `NUGET_API_KEY`.

   For example, if you store it in a repository secret named `AZURE_ARTIFACTS_PUBLISH_PAT`, use this mapping:

   ```yml
   with:
     nuget-push-source: https://pkgs.dev.azure.com/example/project/_packaging/feed/nuget/v3/index.json
   secrets:
     NUGET_API_KEY: ${{ secrets.AZURE_ARTIFACTS_PUBLISH_PAT }}
   ```

The workflow uses the PAT to authenticate to the feed before uploading. You do not need to add a NuGet configuration file to your repository. For Azure Artifacts, there is no fallback to a Key Vault key or `GITHUB_TOKEN`.

### Upload to Catalog

This job only runs during a release cycle (tag) and when DataMiner packages (`.dmapp`/`.dmtest`) were produced by the CI job. It includes the following actions:

1. Signing the DataMiner packages using Azure Key Vault credentials.
1. Generating an SBOM (Software Bill of Materials) for each package.
1. Extracting release notes from the GitHub release (if available) or falling back to the commit message.
1. Publishing the packages to the [DataMiner Catalog](https://catalog.dataminer.services/).

For repositories in the *SkylineCommunications* or *SkylineCommunicationsCore* organization with OIDC enabled, the job then notifies DataMiner Dependabot about each published Catalog item. It reads the IDs from `manifest.yml` inside the restored `*.CatalogInformation.zip` package artifacts, including any `override-catalog-identifiers` mappings already applied during packaging. The workflow retrieves the webhook signing secret from the Skyline-managed Azure Key Vault, so you do not need to configure additional repository secrets. Repeated deliveries from the same workflow run are deduplicated. Notification failures appear as warnings in the workflow summary and do not fail a successful publication. Repositories outside these organizations do not send these notifications.

## Preserving already-signed assemblies

When OIDC-enabled Windows packaging builds WiX installers or DataMiner packages, it checks DLL and EXE build outputs before signing. Files with a valid embedded Authenticode signature from any signer trusted by Windows, including third-party publishers, are preserved unchanged. You do not need to configure an additional input.

Unsigned outputs are still signed once per unique file content, with the signed bytes copied back over identical duplicates. Catalog-only signatures do not qualify for skipping. Invalid signatures and verification errors stop the step instead of silently bypassing signing. The signing action reports preserved files through its `files-skipped` output and logs.

This reduces redundant Azure Key Vault requests but does not coordinate rate limits across workflow runs. MSI signing, NuGet package signing (including recursive signing inside packages), and DataMiner package signing are unchanged.

## CI job details

### Azure and secrets setup

If OIDC is available, the job logs in to Azure and retrieves secrets from Azure Key Vault. Repository-level secrets (provided via the workflow `secrets`) override Key Vault values when both are present.

For the *SkylineCommunications* organization, the job also configures private NuGet registries (Azure).

### Validation

Before proceeding with the build, the workflow validates several things:

- When the SonarCloud analysis runs, whether the `sonarcloud-project-name` corresponds to an existing SonarCloud project and whether `SONAR_TOKEN` is available.
- Whether `DATAMINER_TOKEN` is available when a release tag triggers the workflow and DataMiner packages need to be published.

### Build

Project discovery, CI builds and unit tests, and Windows and Ubuntu packaging install the SDK requested by `sdk.version` in the checkout's root `global.json` without changing that pin. If no version is specified, each job installs and pins stable .NET 10 with roll-forward disabled. This does not change project target frameworks.

The job compiles the Visual Studio solution after restoring all NuGet packages. The version is determined as follows:

- **Release cycle** (tag): The version is taken directly from the tag.
- **Development cycle** (branch): The version is set to `0.0.<run_number>`.

### Unit tests

The job searches for test projects in the solution and runs all unit tests found. The workflow supports two test runner modes:

- **VSTest** (default): The standard `dotnet test` runner with XPlat Code Coverage (cobertura and opencover formats).
- **Microsoft Testing Platform (MTP)**: Enabled when `global.json` contains `"test": { "runner": "Microsoft.Testing.Platform" }`. Uses built-in coverage and TRX reporting.

#### Test project discovery

Test projects are discovered automatically based on naming conventions. Be aware of the following rules:

- A project is **only included** if its path contains the word **tests** (case-insensitive). For example, `MyLibrary.Tests.csproj` and `MyLibraryUnitTests.csproj` are included, but `MyLibrary.Validation.csproj` is silently skipped.
- Projects containing **integrationtests** or **integration.tests** in their path are **excluded entirely**.
- Additionally, individual tests with `TestCategory` set to `IntegrationTest` or `IntegrationTests` are filtered out at runtime.

> [!IMPORTANT]
> If your test projects do not follow the naming convention above (i.e., they do not contain "tests" in their name), the workflow will not discover them, and your tests will not run. Rename your test projects accordingly, for example, `MyLibrary.Tests`, `MyFeatureTests`, or `MyLibrary.UnitTests`.

### Static code analysis

When a `sonarcloud-project-name` is provided, the job performs static code analysis using [SonarCloud](https://www.sonarsource.com/products/sonarcloud/). This checks for common errors and bugs in C# code, tracks code coverage, and enforces clean code guidelines. The results are evaluated against the SonarCloud quality gate.

> [!NOTE]
> SonarCloud analysis is optional. If no `sonarcloud-project-name` is provided, this step is skipped entirely. It is also skipped for Dependabot pull requests, pull requests from forks, and repositories in the *SkylineCommunications* and *SkylineCommunicationsCore* organizations. For repositories in these organizations, the workflow shows a warning when `sonarcloud-project-name` is still provided, so that you can remove it.

### Quality gate

The job combines the results of all previous steps into a single pass/fail result. The workflow fails if:

- Any unit test failed.
- The SonarCloud quality gate reported a failure. This is only evaluated when the SonarCloud analysis runs (see [Static code analysis](#static-code-analysis)).

### Artifact detection and upload

After a successful quality gate, the workflow detects and uploads any created artifacts:

- **NuGet packages** (`.nupkg`): Uploaded as a workflow artifact named *NugetPackages*.
- **DataMiner packages** (`.dmapp`/`.dmtest`): An SBOM is generated for each package, and they are uploaded as a workflow artifact.
