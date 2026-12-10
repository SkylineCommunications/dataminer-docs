---
uid: Upgrading_a_DataMiner_Agent_using_DataMiner_Taskbar_Utility
description: "Find the DataMiner Taskbar Utility upgrade procedures available for your DataMiner version, and learn how to prepare your system and start an upgrade."
---

# Upgrading a DataMiner Agent using DataMiner Taskbar Utility

> [!TIP]
> See also: [DataMiner Taskbar Utility](xref:DataMiner_Taskbar_Utility)

Before you start, [prepare your DataMiner System for the upgrade](xref:Preparing_to_upgrade_a_DataMiner_Agent).

## Upgrade procedures

There are two ways to upgrade DataMiner Agents using DataMiner Taskbar Utility:

- The [classic upgrade flow](xref:Classic_upgrade_in_Taskbar_Utility) is the default procedure. Prior to DataMiner 10.7.0/10.7.1, it is the only procedure available in DataMiner Taskbar Utility.

- The [new upgrades flow](xref:New_upgrades_in_Taskbar_Utility) is available alongside the classic upgrade flow from DataMiner 10.7.0/10.7.1 onwards. It is not available if your system contains a [DataMiner Probe](xref:Adding_a_DataMiner_Probe). For more information on how a new upgrade progresses, see [Upgrade phases](xref:Upgrade_phases).

DataMiner Taskbar Utility opens each upgrade window with the *New upgrades* option disabled. To make use of the new upgrades flow instead, enable this option.

> [!TIP]
> To find out which flow to choose, see [When to choose the new upgrades flow](xref:Upgrading_a_DataMiner_Agent#when-to-choose-the-new-upgrades-flow).

## Before upgrading your DataMiner System

If you intend to upgrade your entire DataMiner System (i.e., all DMAs in the cluster), first log on to the DataMiner System with administrative privileges:

1. On one of the DMAs, right-click the DataMiner Taskbar Utility icon in the system tray and select *Options*.

1. Go to the *slnet* tab page, specify the user credentials and click *Test & Save Connection*.

## Starting the upgrade

To start an upgrade, right-click the DataMiner Taskbar Utility icon in the Windows taskbar and click *Upgrade*. The upgrade window will open.

You can also double-click an upgrade package that is saved in a temporary folder on one of the DataMiner Agents. In that case, the upgrade window will open with that package already selected. Continue with the procedure for the upgrade flow you want to use:

- [Classic upgrade flow](xref:Classic_upgrade_in_Taskbar_Utility)
- [New upgrade flow](xref:New_upgrades_in_Taskbar_Utility) (recommended)

> [!CAUTION]
> If an upgrade is started using DataMiner Taskbar Utility, a button allows you to abort the upgrade in progress. However, be very careful with this functionality, as aborting an upgrade can potentially cause a DMA to no longer start up.
