---
uid: Upgrading_a_DataMiner_Agent
description: "Compare the classic and new DataMiner upgrade flows, choose an upgrade procedure, and find out how to prepare your DataMiner System."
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
> - You can [configure the default options for classic upgrades](xref:Configuring_the_default_upgrade_options) in System Center.
> - DMPs can be upgraded in System Center like regular DMAs, though additional options will be available in the upgrade window. If the DMP is not ready for an upgrade, or no connection can be established, by default after 10 seconds a warning will appear.

## Upgrade procedures

**Choose the new upgrades flow whenever your DataMiner System supports it.** It is faster and more robust than the classic flow and keeps Agents online longer during the upgrade.

### When to choose the new upgrades flow

Use the new upgrades flow to:

- **Limit downtime.** The [upgrade phases](xref:Upgrade_phases) keep Agents online while components that do not require a stop or restart are updated.
- **Catch problems before the upgrade makes changes.** Orchestrator checks that the selected Agents are ready, coordinates the upgrade, and lets you follow progress per Agent.
- **Keep other Agents running during maintenance.** For [supported packages and version transitions](xref:New_upgrades_in_System_Center#partial-and-rolling-update-support), use System Center to upgrade only selected Agents or run a rolling update that takes one Agent offline at a time while the others keep running. A [rolling update script](xref:Using_a_rolling_update_script) can swarm elements or objects away from each Agent before it goes offline to limit the impact on monitoring. Rolling updates do not guarantee uninterrupted service.

To get started, turn on *New upgrades* in [System Center](xref:New_upgrades_in_System_Center) or [DataMiner Taskbar Utility](xref:New_upgrades_in_Taskbar_Utility). The switch is available from DataMiner 10.7.0/10.7.1 onwards and requires [Orchestrator](xref:DataMinerCoreModules#orchestrator) 1.16.0, which is included with these releases.

Classic upgrade is still the default when you open the upgrade window. Use it if the new flow is unavailable, for example on an older DataMiner version, in the Update Center, or on a DataMiner System that contains a [DataMiner Probe](xref:Adding_a_DataMiner_Probe).

### Upgrading a DataMiner Agent in System Center

Use System Center to start an upgrade from the *Agents* page in DataMiner Cube. First, download the upgrade package from the [DataMiner Software](https://community.dataminer.services/downloads/) page.

Follow [New upgrades in System Center](xref:New_upgrades_in_System_Center), or use the [classic procedure](xref:Classic_upgrade_in_System_Center) if the new flow is unavailable. For more information, see [Upgrading a DataMiner Agent in System Center](xref:Upgrading_a_DataMiner_Agent_in_System_Center).

### Upgrading a DataMiner Agent using DataMiner Taskbar Utility

If you intend to upgrade your DMS directly from one of your DMAs, and you have downloaded the necessary upgrade package(s) from the [DataMiner Software](https://community.dataminer.services/downloads/) page, you can use DataMiner Taskbar Utility.

Follow [New upgrades in DataMiner Taskbar Utility](xref:New_upgrades_in_Taskbar_Utility), or use the [classic procedure](xref:Classic_upgrade_in_Taskbar_Utility) if the new flow is unavailable. For more information, see [Upgrading a DataMiner Agent using DataMiner Taskbar Utility](xref:Upgrading_a_DataMiner_Agent_using_DataMiner_Taskbar_Utility).

### Upgrading a DataMiner Agent in the Update Center

The Update Center in DataMiner Cube supports only the classic upgrade flow. For detailed steps, see [Upgrading a DataMiner Agent in the Update Center](xref:Upgrading_a_DataMiner_Agent_in_the_Update_Center).

Avoid using the Update Center to upgrade across several major versions, for example, from 10.1 to 10.6. Instead, use System Center or DataMiner Taskbar Utility and follow the instructions for [upgrading across major versions](xref:Preparing_to_upgrade_a_DataMiner_Agent#best-practices-when-upgrading-across-major-versions).

## Upgrading across major versions

If you are not upgrading to the DataMiner version that immediately follows your current version, always follow this general guideline:

**Upgrade to the latest Cumulative Update (CU) of the next major DataMiner version(s) before upgrading to your preferred version**.

![Upgrading across major versions](~/dataminer/images/Upgrading_across_major_versions.png)

Follow the instructions under [Best practices when upgrading across major versions](xref:Preparing_to_upgrade_a_DataMiner_Agent#best-practices-when-upgrading-across-major-versions).

## Other types of upgrades

The DataMiner platform consists of many components (core processes, DataMiner Extension Modules (DxMs), web API, web apps, etc.). While the sections above are related to a standard DataMiner upgrade, which includes most of these components, some components can be upgraded separately.

A standard DataMiner upgrade updates the core processes, DataMiner Cube, the web API, web apps, and potentially also some DxMs (depending on the DataMiner version). Parts of the upgrade require Agents to go offline. If you only need the latest version of a specific component, you can upgrade it separately.

The following other types of upgrades exist:

- **DataMiner web upgrades**: Web apps and web API can be updated independently with the [DataMiner web upgrades](xref:Upgrading_Downgrading_Webapps).

- **DxM upgrades**: [DataMiner Extension Modules (DxMs)](xref:DataMinerExtensionModules) can be updated independently in the [Admin app](https://admin.dataminer.services).

- **DataMiner Cube upgrades**: DataMiner Cube can automatically update to a more recent version (see [Managing client versions](xref:DMA_configuration_related_to_client_applications#managing-client-versions)).
