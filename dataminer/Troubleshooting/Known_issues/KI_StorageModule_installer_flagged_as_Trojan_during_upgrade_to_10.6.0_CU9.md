---
uid: KI_StorageModule_installer_flagged_as_Trojan_during_upgrade_to_10.6.0_CU9
---

# StorageModule installer flagged as Trojan during upgrade to 10.6.0 [CU9]

## Affected versions

DataMiner 10.6.0 [CU9] (StorageModule 10.6.2543.19495)

## Cause

Microsoft Defender incorrectly flags the custom installation actions in `Skyline.DataMiner.Core.StorageModule.Installer.CA.dll` as a Trojan. This is a false positive. The same DLL is included in the DataMiner 10.6.0 [CU10] StorageModule (10.6.2543.21154), which is not flagged. The reason for the detection is unknown. Other antivirus products may also flag the installer.

## Fix

The issue does not occur with the StorageModule included in DataMiner 10.6.0 [CU10]. <!-- Task DCP315303 -->

## Workaround

On each affected agent, install the StorageModule from DataMiner 10.6.0 [CU10] (10.6.2543.21154), or upgrade the system to DataMiner 10.6.0 [CU10]. Do not copy the CU9 MSI from another agent, as antivirus software will flag the copied file too.

## Issue description

After an upgrade to DataMiner 10.6.0 [CU9], the StorageModule executable may remain on its previous version on one or more agents. Failover agents may also be affected. In *progress.log*, you may see:

```txt
Updated 'Tools\ModuleInstallers\DataMiner StorageModule 10.6.2543.19495.msi'
No DataMiner StorageModule installer was found!
```

The MSI is missing from `Tools\ModuleInstallers`, and antivirus software may raise a Trojan alert for the StorageModule installer.
