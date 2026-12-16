---
uid: VerifyEndOfSupportConnectors
description: "Learn about the VerifyEndOfSupportConnectors prerequisite check and how to resolve it before upgrading DataMiner to version 10.7.x."
---

# Verify End of Support Connectors

From DataMiner 10.7.0/10.7.1 onwards<!-- RN 47028 -->, the *VerifyEndOfSupportConnectors* prerequisite check is included in upgrade packages. It verifies whether the connector versions on the DataMiner Agent use any of the following features:

- The [dllName option](xref:Protocol.QActions.QAction-options#dllnamenamedll) in the *options* attribute of a QAction (End of Support)

- [Logger tables of type DirectConnection](xref:AdvancedLoggerTablesDefiningDirectConnectionTable) (End of Support)

- [JScript and VBScript QActions](xref:LogicQActions) (End of Life)

If connector versions that use any of these features are detected, the upgrade is blocked. For the End of Support features, you can bypass the check by setting the corresponding soft-launch option to *true*. For End of Life features, there is no soft-launch option.

## Fixing a failing prerequisite check

The check reports which connectors use which unsupported features. Follow the instructions below for each detected feature.

### The dllName option is used

To resolve this, do one of the following:

- Configure the affected elements to use a connector version that does not use the *dllName* option, and remove the detected connector versions that are no longer in use. If no such connector version is available, contact the connector developer. This is the recommended solution.

- Temporarily continue using these connectors by setting the [EndOfSupport.DllName soft-launch option](xref:Overview_of_Soft_Launch_Options#endofsupportdllname) to *true* in `C:\Skyline DataMiner\SoftLaunchOptions.xml`. See [Activating soft-launch options](xref:Activating_Soft_Launch_Options).

  > [!CAUTION]
  > The *dllName* option has reached End of Support. Only use this option temporarily.

### Logger tables of type DirectConnection are used

To resolve this, do one of the following:

- Configure the affected elements to use a connector version that does not use logger tables of type DirectConnection, and remove the detected connector versions that are no longer in use. If no such connector version is available, contact the connector developer. This is the recommended solution.

- Temporarily continue using these connectors by setting the [EndOfSupport.DirectConnection soft-launch option](xref:Overview_of_Soft_Launch_Options#endofsupportdirectconnection) to *true* in `C:\Skyline DataMiner\SoftLaunchOptions.xml`. See [Activating soft-launch options](xref:Activating_Soft_Launch_Options).

  > [!CAUTION]
  > Logger tables of type DirectConnection have reached End of Support. Only use this option temporarily.

### JScript or VBScript QActions are used

JScript and VBScript QActions have reached End of Life. There is **no soft-launch option** available for these features, so the upgrade cannot proceed until they are removed.

To resolve this, configure the affected elements to use a connector version that only uses C# QActions, and remove the detected connector versions that are no longer in use. If no such connector version is available, contact the connector developer.
