---
uid: Preparing_to_upgrade_a_DataMiner_Agent
description: "When preparing to upgrade a DataMiner Agent, first check for known issues and breaking changes, upload the package, and create a backup."
---

# Preparing to upgrade a DataMiner Agent

This section of the documentation contains detailed information on how to prepare to upgrade a DataMiner Agent. To ensure a successful upgrade of your DMA, we strongly recommend that you read through the content of this page.

## Best practices

### Check for known issues and breaking changes

From time to time, issues are detected that might impact a DataMiner System if a particular DataMiner version is installed. Before you upgrade, we therefore recommend that you first check the [Known issues page](xref:Known_issues) to identify if your system might be affected by such an issue.

Make sure you also check the [Breaking changes page](xref:Breaking_changes) to see if any breaking changes will affect your system when you upgrade.

### Upload upgrade packages before an upgrade

We highly recommend uploading the upgrade package a few days before the actual maintenance window and checking its [prerequisites](#prerequisite-checks). Uploading a package is low risk and does not require a restart of your system. The prerequisite checks will indicate whether all conditions and requirements to upgrade your DataMiner Agents are met, which vastly reduces the chance of problems during the actual upgrade.

#### Upload the package

1. In DataMiner Cube, go to *Apps* > *System Center* > *Agents*.

1. Click *Upgrade* in the lower-right corner.

1. Under *Upgrade package*, select *New package* and choose the upgrade package file.

1. Click *Upload only*.

   When the upload is finished, the following report will be displayed:

   ```txt
   Upload report
   Upload has been completed successfully.
   ```

   The package will now be available under *Available packages*.

#### Check what happens after the upload

The *Source* column under *Available packages* indicates which upgrade flow you used to upload the package. This determines whether the prerequisite checks have already run.

- *SLNet* (classic upgrade flow): The prerequisite checks are automatically executed after the upload, so you do not need to do anything else.

  Packages uploaded this way can only be used for upgrades with the classic upgrade flow. They cannot be used to start an upgrade with the new upgrades flow, even if you switch flows afterwards.

  > [!NOTE]
  > If you are using the classic upgrade flow, the *New upgrades* option in the upper-right corner of the *Upgrade* window is either disabled or not available.

- *Orchestrator* (new upgrades flow): The package is only distributed. No upgrade options are applied and the prerequisite checks are not run. To run them manually, follow the steps below.

  Packages uploaded this way can be used for upgrades with both the new upgrades flow and the classic upgrade flow.

#### Run the prerequisite checks manually

This is only necessary for packages with the source *Orchestrator*.

1. Under *Available packages*, select the uploaded package.

1. Click *Check prerequisites*.

   When the check is finished, the following report will be displayed if all prerequisites are met:

   ```txt
   Prerequisite report
   Prerequisite check is completed successfully.
   ```

> [!NOTE]
>
> - A successful prerequisite check does not guarantee that the selected upgrade is supported.
> - If you are using the new upgrades flow, the prerequisite checks are always run at the start of the upgrade, whether or not you ran them manually beforehand.

### Have a backup at the ready

We recommend making a backup of your DataMiner System before executing an upgrade, in case unexpected issues should occur.

Making a backup can be done with a VM snapshot or DataMiner.

#### VM snapshot

[Take a virtual machine (VM) snapshot](xref:MOP_Downgrading_a_DMS#for-a-downgrade-with-vm-snapshot-restore) of the upgraded machines shortly before the update. This will allow a speedy rollback of the DataMiner System.

> [!TIP]
> For more information on how to downgrade your DMS using a VM snapshot restore, see [Downgrade with VM snapshot restore](xref:MOP_Downgrading_a_DMS#downgrade-with-vm-snapshot-restore-preferred).

> [!NOTE]
> The timing for a VM snapshot restore depends on your specific setup.

#### DataMiner backup

Make a backup of your DataMiner Agent using DataMiner Taskbar Utility or DataMiner Cube, as explained in [Backing up a DataMiner Agent](xref:Backing_up_a_DataMiner_Agent). This will allow a speedy rollback of the DataMiner System by installing the upgrade package of the previous DataMiner version.

### Best practices when upgrading across major versions

If you are upgrading to another major version that does not immediately follow your current version, always follow this general guideline:

**Upgrade to the latest Cumulative Update (CU) of the next major DataMiner version(s) before upgrading to your preferred version**.

![Upgrading across major versions](~/dataminer/images/Upgrading_across_major_versions.png)

This does not apply for upgrades within the same major version. For example, to upgrade from 10.4.0 CU6 to 10.4.0 CU8, it is not necessary to install CU7 first.

Also, please take into account that the following **exceptions** apply:

- If you are on the Feature Release track and want to **switch to a DataMiner version on the Main Release track**, skip the Main Release version that matches your current feature release version. For example, if you have DataMiner 10.4.12 installed, you can upgrade directly to DataMiner 10.5.0, or you can upgrade from DataMiner 10.4.12 to any 10.5.x version and then to 10.6.0. See [DataMiner Main Release vs. Feature Release](xref:DataMiner_MR_vs_FR).
- Upgrading to **DataMiner 10.6.0/10.6.1** or higher requires a [**BrokerGateway migration**](xref:BrokerGateway_Migration), which can only be done from 10.5.0 [CU2]/10.5.5 onwards. This means that an upgrade to 10.5.0 [CU2]/10.5.5 or higher cannot be skipped while upgrading to 10.6.0/10.6.1 or higher.
- If you are upgrading **from a version prior to DataMiner 10.1.x** to 10.2.x or higher, **skip DataMiner 10.1** and proceed directly to the subsequent major version instead (i.e., DataMiner 10.2).
- If you are upgrading **from DataMiner 9.6.0/9.6.x or a DataMiner 10.0.0 Main Release** version prior to DataMiner 10.0.0 [CU19], upgrade to [**DataMiner 10.0.0 [CU19]**](https://community.dataminer.services/download/dataminer-main-release-10-0-0-0-11025-cu19/) as the next major version.

> [!TIP]
> See [Example upgrade path](#example-upgrade-path).

#### Upgrade prerequisites

If you are about to upgrade across major versions, before proceeding with the upgrade, **ensure the following requirements are met**:

- Depending on the target DataMiner version, make sure the corresponding **Microsoft .NET and ASP.NET Core** packages are installed. See [DataMiner Compute Requirements: Microsoft .NET](xref:DataMiner_Compute_Requirements#microsoft-net).

- Depending on the target DataMiner version, make sure the corresponding minimum version of the **Microsoft Visual C++ x86/x64 redistributables** is installed.

  If you do not install this before the upgrade, it will be installed as part of the DataMiner upgrade when necessary, but this may trigger an automatic **reboot** of the DMA to complete the installation.

  The latest version of the redistributables can be downloaded from the [Microsoft website](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-microsoft-visual-c-redistributable-version):

  - [vc_redist.x86.exe](https://aka.ms/vs/17/release/vc_redist.x86.exe)
  - [vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe)

  | DataMiner version | Microsoft VC++ |
  |--|--|
  | DataMiner 10.5.0 [CU11]/10.6.0 [CU1]/10.6.2 and higher<!-- RN 44249 --> | 14.44.35211.0 |
  | DataMiner 10.5.0 [CU0]/10.5.2 and higher<!-- RN 41173+41609 --> | 14.40.33816 |

- Make sure the IP network **ports 9090, 4222, 6222, and 8222** (NATS monitoring only) are opened, as explained in [Configuring the IP network ports](xref:Configuring_the_IP_network_ports).

  > [!TIP]
  > See also: [Checking the required open ports in a DMS](xref:MOP_Checking_the_required_open_ports_in_a_DMS)

- If you are upgrading from DataMiner 10.0.0/10.0.x to DataMiner 10.2.0/10.2.x, download [VerifyClusterPorts.dmupgrade from DataMiner Dojo](https://community.dataminer.services/download/verifyclusterports-dmupgrade/) and run it before installing DataMiner 10.2.0/10.2.x.

  > [!IMPORTANT]
  > If you do not run this package before executing the upgrade, the upgrade will fail. This is because DataMiner 10.3 assumes that NAS/NATS services are running, but they are not running in DataMiner 10.0.

#### Example upgrade path

To upgrade from DataMiner 9.6.0 to DataMiner 10.3.0:

1. Install Microsoft .NET 4.8, ASP.NET Core 5.0.11, and ASP.NET Core 6.0.13.

1. Open IP network ports 9090, 4222, 6222, and 8222 (NATS monitoring only).

1. Install DataMiner 10.0.0 [CU19].

1. Download VerifyClusterPorts.dmupgrade and run it.

1. Install DataMiner 10.2.0.

1. Install DataMiner 10.3.0.

## Prerequisite checks

When you upgrade DataMiner, several prerequisite checks are automatically run. These verify whether the conditions for upgrading to the selected version are met and whether the DataMiner Agent meets the requirements for running that version. If a check fails, the upgrade will be blocked.

> [!IMPORTANT]
> We recommend running the prerequisite checks well in advance of the actual upgrade activity, so that you have time to carry out any actions that are required as reported by the checks. To do so, upload the upgrade package ahead of time. See [Upload upgrade packages before an upgrade](#upload-upgrade-packages-before-an-upgrade).

The following prerequisite checks are currently available:

- [End of Support for SLHelper GQI](xref:EndOfSupport_SLHelperGQI): Verifies whether the DataMiner Agent still uses GQI via SLHelper, which is disabled by default from DataMiner 10.7.0/10.7.1 onwards. This prerequisite is available by default from DataMiner 10.7.0/10.7.1 onwards<!-- RN 46957 -->. It runs automatically when you upgrade from an earlier version.

- [Verify BrokerGateway Migration](xref:VerifyBrokerGatewayMigration): Verifies whether the DataMiner System has migrated from the SLNet-managed NATS solution to the BrokerGateway-managed NATS solution. From DataMiner 10.6.0/10.6.1 onwards<!--RN 43861 -->, this prerequisite is available by default and runs automatically when you upgrade.

- [Verify Cassandra End of Support](xref:VerifyCassandraEndOfSupport): Verifies whether the DataMiner Agent uses a database running Cassandra 3.x or earlier. From DataMiner 10.7.0/10.7.1 onwards<!-- RN 46984 -->, this prerequisite is available by default and runs automatically when you upgrade.

- [Verify Cloud DxM Version](xref:Verify_Cloud_DxM_Version): Verifies whether the minimum required version is installed for all DxMs in the system. From DataMiner 10.2.0 [CU6]/10.2.8 onwards, this prerequisite is available by default and runs automatically when you upgrade.

- [Verify Communication Gateway Version](xref:Verify_Communication_Gateway_Version): Verifies whether the installed CommunicationGateway DxM is version 5.3.5 or higher. From DataMiner 10.7.1/10.8.0 onwards<!-- RN 46798 -->, this prerequisite is available by default and runs automatically when you upgrade.

- Verify Cluster Ports: Verifies whether the ports used by DataMiner can be reached in between DataMiner Agents. If this check fails, you will need to install the [VerifyClusterPorts.dmupgrade](xref:VerifyClusterPortsdmupgrade) package. From DataMiner 10.2.0 [CU2]/10.2.5 onwards, this prerequisite is available by default and runs automatically when you upgrade.

- [Verify Crowd End of Support](xref:VerifyCrowdEndOfSupport): Verifies whether the DataMiner Agent uses Atlassian Crowd for authentication or user and group management. From DataMiner 10.7.0/10.7.1 onwards<!-- RN 46984 -->, this prerequisite is available by default and runs automatically when you upgrade.

- [Verify .NET Remoting End of Life](xref:VerifyDotNetRemotingEndOfLife): Verifies whether .NET Remoting is explicitly enabled for communication between DataMiner Agents or between DataMiner Cube and SLNet. From DataMiner 10.7.0/10.7.1 onwards<!-- RN 46984 -->, this prerequisite is available by default and runs automatically when you upgrade. If .NET Remoting is enabled, the upgrade is blocked.

- [Verify .NET Version](xref:Verify_ASP_Net_Version): Verifies whether the required Microsoft .NET versions are installed, necessary for guaranteeing DataMiner's access to all requisite security updates. From DataMiner 10.3.0 [CU12]/10.4.0/10.4.3 onwards<!--RN 37969-->, this prerequisite is available by default and runs automatically when you upgrade.

- [Verify End of Support Connectors](xref:VerifyEndOfSupportConnectors): Verifies whether the connector versions on the DataMiner Agent use the *dllName* QAction option, logger tables of type DirectConnection, or JScript or VBScript QActions. From DataMiner 10.7.0/10.7.1 onwards<!-- RN 47028 -->, this prerequisite is available by default and runs automatically when you upgrade.

- [Verify Elastic End of Support](xref:VerifyElasticEndOfSupport): Verifies whether the DataMiner Agent uses Elasticsearch as its indexing database. From DataMiner 10.7.0/10.7.1 onwards<!-- RN 46984 -->, this prerequisite is available by default and runs automatically when you upgrade.

- [Verify EMCO End of Life](xref:VerifyEMCOEndOfLife): Verifies whether the DataMiner Agent uses a two-site redundant indexing cluster (EMCO). From DataMiner 10.7.0/10.7.1 onwards<!-- RN 46984 -->, this prerequisite is available by default and runs automatically when you upgrade. If such a cluster is configured, the upgrade is blocked.

- [Verify Elastic Storage Type](xref:Verify_Elastic_Storage_Type): Verifies whether the system has successfully switched to an [indexing database](xref:Indexing_Database). From DataMiner 10.4.0/10.4.1 onwards, this prerequisite is available by default and runs automatically when you upgrade.

- [Verify gRPC Connection](xref:VerifyGRPCConnectiondmupgrade): Verifies whether all DataMiner Agents in the cluster can communicate via gRPC over HTTPS port 443 and none of the Agents currently have a non-default network configuration.

- [Verify NATS Cluster](xref:VerifyNatsCluster): Verifies whether the crucial NATS service used by DataMiner is running on all required DataMiner Agents. From DataMiner 10.5.0 [CU3]/10.5.6 onwards<!-- RN 42206 -->, this prerequisite is available by default and runs automatically when you upgrade. Prior to this, starting from DataMiner 10.2.0 [CU14]/10.2.7, the [Verify NATS is Running](xref:VerifyNatsIsRunning) check is used instead.

- [Verify No Amazon Keyspaces](xref:Verify_No_Amazon_Keyspaces): Verifies whether the DataMiner Agent is using the Amazon Keyspaces Service on AWS as a Cassandra-compatible database service, which is no longer supported as of DataMiner 10.3.0 [CU8]/10.3.11. From DataMiner 10.5.0/10.5.3 onwards<!--RN 41914-->, this prerequisite is available by default and runs automatically when you upgrade.

- [Verify No Annotations](xref:Verify_No_Annotations): Verifies whether the soft-launch option [LegacyAnnotations](xref:Overview_of_Soft_Launch_Options#legacyannotations) is enabled. As the legacy Annotations module is no longer supported from DataMiner 10.6.0/10.6.1 onwards, upgrading to those DataMiner versions or higher is not possible when this option is enabled.<!-- 44124 -->

- [Verify No Legacy Correlation](xref:VerifyNoLegacyCorrelation): Scans the DataMiner System for any legacy correlation rules. From DataMiner 10.5.1/10.6.0 onwards<!--RN 40834-->, this prerequisite is available by default and runs automatically when you upgrade.

- [Verify No Legacy Reports Dashboards](xref:Verify_No_Legacy_Reports_Dashboards): From DataMiner 10.4.0/10.4.1 onwards<!-- RN 37922 -->, this prerequisite is available by default and runs automatically when you upgrade. It scans for existing legacy reports and dashboards. From DataMiner 10.7.0/10.7.1 onwards<!-- RN 47135 -->, it checks whether the *LegacyReportsAndDashboards* soft-launch option is disabled instead.

- [Verify No Obsolete API Deployed](xref:Verify_No_Obsolete_API_Deployed): Verifies whether the obsolete *APIDeployment* [soft-launch option](xref:SoftLaunchOptions) is enabled and obsolete APIs are deployed. From DataMiner 10.4.0 onwards<!--RN 37825-->, this prerequisite is available by default and runs automatically when you upgrade.

- [Verify OS Version](xref:Verify_OS_Version): Verifies whether the DataMiner version in the upgrade package supports the version of the operating system that is installed on the DataMiner Agent. From DataMiner 10.5.12/10.6.0 onwards<!--RN 43356-->, this prerequisite is available by default and runs automatically when you upgrade.

- [Verify MySQL End of Support](xref:VerifyMySQLEndOfSupport): Verifies whether the DataMiner Agent uses MySQL as its main database. From DataMiner 10.7.0/10.7.1 onwards<!-- RN 46984 -->, this prerequisite is available by default and runs automatically when you upgrade.

- [Verify RADIUS End of Support](xref:VerifyRadiusEndOfSupport): Verifies whether the DataMiner Agent uses RADIUS authentication. From DataMiner 10.7.0/10.7.1 onwards<!-- RN 46984 -->, this prerequisite is available by default and runs automatically when you upgrade.

- [Service Automatic Properties](xref:Service_Automatic_Properties): Verifies whether the installed SRM framework version is up to date. From DataMiner 10.2.3/10.3.0 onwards, this prerequisite is available by default and runs automatically when you upgrade.

- [Validate Connectors](xref:Validate_Connectors): Scans the DataMiner System for any connectors that are known to be incompatible with the DataMiner version to which the DataMiner Agent is being upgraded. From DataMiner 10.3.4/10.4.0 onwards, this prerequisite is available by default and runs automatically when you upgrade.

> [!NOTE]
> Though this is not recommended, you can bypass these checks by manually removing the *Prerequisites* folder from *Update.zip* in the upgrade package. However, you should only do so if there is a clear reason to assume that the prerequisites do not work because of a bug in the software and they are consequently failing without a proper reason. If you bypass these checks in any other circumstances, and this results in a DataMiner issue, this is **not covered by support**.
