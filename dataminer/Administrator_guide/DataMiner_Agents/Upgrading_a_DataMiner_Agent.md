---
uid: Upgrading_a_DataMiner_Agent
description: "Find out about the different ways you can upgrade a DataMiner Agent after making sure the system is prepared and meets the requirements."
---

# Upgrading a DataMiner Agent

## Before you upgrade

> [!IMPORTANT]
>
> - Make sure your system meets the necessary [**system requirements**](xref:DataMiner_Compute_Requirements). Among others, upgrading to the **latest .NET version** is highly recommended.
> - To ensure a successful upgrade of your DMA, see [**Preparing to upgrade a DataMiner Agent**](xref:Preparing_to_upgrade_a_DataMiner_Agent).
> - In case you are not upgrading to the DataMiner version that immediately follows your current version, follow the instructions for [upgrading across major versions](xref:Preparing_to_upgrade_a_DataMiner_Agent#best-practices-when-upgrading-across-major-versions).
> - It is strongly recommended that you **use the same version of DataMiner on all Agents in a DMS**.

> [!NOTE]
>
> - You can [configure the default options](xref:Configuring_the_default_upgrade_options) for upgrades in System Center.
> - DMPs can be upgraded in System Center like regular DMAs, though additional options will be available in the upgrade window. If the DMP is not ready for an upgrade, or no connection can be established, by default after 10 seconds a warning will appear.

## Upgrade procedures

Depending on your DataMiner version, you can use one of two upgrade flows:

- **Classic upgrade**: The default flow, available in all DataMiner versions.

- **New upgrade**: Available from DataMiner 10.7.0/10.7.1 onwards. This DataMiner version includes [Orchestrator](xref:DataMinerCoreModules#orchestrator) 1.16.0, which is required for the new upgrades flow. Orchestrator coordinates the upgrade across the selected Agents in a number of [phases](xref:Upgrade_phases), and you can follow the progress per Agent. In System Center, you can also upgrade individual Agents or upgrade the Agents one at a time (rolling), for [supported version transitions](xref:New_upgrades_in_System_Center#partial-and-rolling-update-support). This flow is not available if your system contains a [DataMiner Probe](xref:Adding_a_DataMiner_Probe) or if you connect via a [remote access URL](xref:Accessing_DMS_remotely_with_Cube).

### Upgrading a DataMiner Agent in the Update Center

It is possible to upgrade or update a DMA via the Update Center within DataMiner Cube.

For detailed steps, go to [Upgrading a DataMiner Agent in the Update Center](xref:Upgrading_a_DataMiner_Agent_in_the_Update_Center).

Note that this is not recommended for an upgrade to a major DataMiner version that is several versions higher than the current version, for example, from 10.1 to 10.6. In that case, use the Taskbar Utility or System Center and refer to the instructions for [upgrading across major versions](xref:Preparing_to_upgrade_a_DataMiner_Agent#best-practices-when-upgrading-across-major-versions).

### Upgrading a DataMiner Agent using DataMiner Taskbar Utility

If you intend to upgrade your DMS directly from one of your DMAs, and you have downloaded the necessary upgrade package(s) from the [DataMiner Software](https://community.dataminer.services/downloads/) page, you can use DataMiner Taskbar Utility.

You can use both the [Classic upgrade](xref:Classic_upgrade_in_Taskbar_Utility) and [New upgrades](xref:New_upgrades_in_Taskbar_Utility). For an overview, see [Upgrading a DataMiner Agent using DataMiner Taskbar Utility](xref:Upgrading_a_DataMiner_Agent_using_DataMiner_Taskbar_Utility).

### Upgrading a DataMiner Agent in System Center

You can also start an upgrade from the Agents page in DataMiner Cube’s System Center. You will need to download the necessary upgrade package(s) from the [DataMiner Software](https://community.dataminer.services/downloads/) page to do so.

You can use both the [Classic upgrade](xref:Classic_upgrade_in_System_Center) and [New upgrades](xref:New_upgrades_in_System_Center). For an overview, see [Upgrading a DataMiner Agent in System Center](xref:Upgrading_a_DataMiner_Agent_in_System_Center).

## Upgrading across major versions

If you are not upgrading to the DataMiner version that immediately follows your current version, always follow this general guideline:

**Upgrade to the latest Cumulative Update (CU) of the next major DataMiner version(s) before upgrading to your preferred version**.

![Upgrading across major versions](~/dataminer/images/Upgrading_across_major_versions.png)

Follow the instructions under [Best practices when upgrading across major versions](xref:Preparing_to_upgrade_a_DataMiner_Agent#best-practices-when-upgrading-across-major-versions).

## Other types of upgrades

The DataMiner platform consists of many components (core processes, DataMiner Extension Modules (DxMs), web API, web apps, etc.). While the sections above are related to a standard DataMiner upgrade, which includes most of these components, some components can be upgraded separately.

A standard DataMiner upgrade updates the core processes, DataMiner Cube, the web API, web apps, and potentially also some DxMs (depending on the DataMiner version). As this is a big upgrade, this can take some time to execute, which entails downtime of the DataMiner System. If you only want to have the latest version of a specific component, it can therefore be useful to upgrade this separately.

The following other types of upgrades exist:

- **DataMiner web upgrades**: Web apps and web API can be updated independently with the [DataMiner web upgrades](xref:Upgrading_Downgrading_Webapps).

- **DxM upgrades**: [DataMiner Extension Modules (DxMs)](xref:DataMinerExtensionModules) can be updated independently in the [Admin app](https://admin.dataminer.services).

- **DataMiner Cube upgrades**: DataMiner Cube can automatically update to a more recent version (see [Managing client versions](xref:DMA_configuration_related_to_client_applications#managing-client-versions)).
