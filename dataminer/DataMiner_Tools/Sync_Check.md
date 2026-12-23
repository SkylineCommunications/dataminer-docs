---
uid: Sync_Check
description: "Use the Sync Check automation script to compare element and service files, interpret findings, and identify relevant DataMiner fixes."
---

# Sync Check

## About this tool

Use the Sync Check automation script to compare element and service files across a DataMiner System. It can help you investigate duplicate IDs, problems reusing a deleted service's name, and differences between Agents or Failover partners.

Download the script from the [DataMiner Catalog](https://catalog.dataminer.services/details/151f362f-673a-4674-b678-f1f494b1713a).

## Prerequisites

> [!NOTE]
> Sync Check is not intended for use on DataMiner Systems with [Swarming](xref:Swarming) enabled. It compares element and service files on disk and does not verify configuration stored in the database.

Use a Windows account with local Administrator rights on the remote DMAs. The script reads `C:\Skyline DataMiner` through the administrative share `\\<DMA-IP>\c$`. Make sure the file share is accessible at every DMA IP address in the cluster.

## Deploying the SLC-AS-SyncCheck package from the Catalog

1. Open the [*SLC-AS-SyncCheck* package](https://catalog.dataminer.services/details/151f362f-673a-4674-b678-f1f494b1713a) in the Catalog and click *Deploy*.
1. Select the DMA you want to troubleshoot and confirm the deployment.
1. After deployment, find the script in the *Skyline-TechSupport* folder in the Automation module.

## Running the SLC-AS-SyncCheck automation script

1. In the Automation module, select *SLC-AS-SyncCheck* and click *Execute*.
1. Enter the Windows username and password the script should use to access the file shares. The supported username formats are:

   - `alice` (local account)
   - `.\alice` (explicit local account)
   - `MYDOMAIN\alice` (Active Directory, NETBIOS down-level)
   - `alice@corp.example.com` (Active Directory, UPN)

1. Click *Execute now*.
1. Open the report in `C:\Skyline_Data\SyncCheckResults\` on the DMA that ran the script.

Each run generates a report named `SyncCheckResult_<yyyyMMdd>_<HHmm>.txt`. The timestamp uses the local time of the DMA that ran the script, and the findings are grouped by DMA.

## What is included in the sync check?

| Area | What the script checks |
| --- | --- |
| Elements | Missing elements between Failover partners, unreadable or invalid XML, folder names that differ from the element name, and duplicate IDs within a DMA's element folders. It compares the DMA ID, element ID, name, protocol, and protocol version. |
| Services | Missing services between Failover partners, unreadable or invalid XML, folder names that differ from the service name, and duplicate IDs within a DMA's service folders. It compares the DMA ID, service ID, and name. |
| Remote services | Missing DMA folders, missing or apparently orphaned service references, XML read or parse failures, and differences in folder names or compared service details. |

The report can list properties in its comparison summary. Do not rely on Sync Check to detect differences in properties alone or to verify that two XML files are identical.

## Output report

Start with *ERRORS* and *DEBUG LOGGING*. The debug section lists the DMAs the script found, the configured Main and Backup roles, and the connection identity used for each DMA.

Review the sections that apply to each DMA:

- *Elements INFO*
- *Service INFO*
- *ELEMENT FOLDER INFO*
- *Service FOLDER INFO*
- *Remote Service Folder Check*

### Error examples

- `No ERRORS`

  This is the expected message when there are no errors.

- `RetrieveInfoFromFolders Exception -> <ExceptionType>: <Message>`

  Sync Check could not finish checking a DMA's folders. This can occur with or without Failover. Check file-share access and review any file read or parse errors in the report. The message shows the exception type and message, not the full stack trace.

- `Inconsistent FolderName`

  The name in `Element.xml` or `Service.xml` differs from the folder name. If only the capitalization differs, the report shows `Capitalization FolderName` instead.

  For example, a service named `Studio Feed` stored in a folder named `Studio Feed Old` can produce:

  ```txt
  Inconsistent FolderName (Studio Feed): \\192.0.2.11\c$\Skyline DataMiner\RemoteServices\201\Studio Feed Old
  ```

- `Duplicate Entries`

  More than one folder on the same DMA uses the same DMA ID and element or service ID. For example:

  ```txt
  Duplicate Entries in Backup Service folder for ID 201/42:Studio Feed, Studio Feed Old
  ```

- `Orphaned remote-service references (source service no longer exists):`

  A remote-service folder has no matching folder in the source folders Sync Check read. Verify the hosting DMA and service ID before concluding that the source service no longer exists. `Missing services` indicates the reverse: Sync Check found a source service but did not find a matching remote-service folder.

### Other examples

In the *Elements INFO*, *Service INFO*, *ELEMENT FOLDER INFO*, *Service FOLDER INFO*, and *Remote Service Folder Check* sections, if everything is OK, a message such as `<IP_DMA1> And <IP_DMA2> Are In Sync!` or `The remote services for DMA <DMA_ID> are in Sync!` will be displayed.

For example:

```txt
#################################
####Elements INFO FOR DMA 123 'DMA_A'
#################################

INFO: Compared based on DMAID, ID, protocol, version and Name
SLNet And Folder Structure Are In Sync!
---------------------------------

#################################
####Service INFO FOR DMA 123 'DMA_A'
#################################

INFO: Compared based on DMAID, ID, protocol, version and Name
SLNet And Folder Structure Are In Sync!
---------------------------------

#################################
####ELEMENT FOLDER INFO FOR DMA 123 (FO Pair: 'DMA_A' <-> 'DMA_B')
#################################

INFO: Compared based on DMAID, ELID, Name, Protocol, Version and Properties
<IP_DMA1> And <IP_DMA2> Are In Sync!
---------------------------------

#################################
####Service FOLDER INFO FOR DMA 123 (FO Pair: 'DMA_A' <-> 'DMA_B')
#################################

INFO: Compared based on DMAID, ID, Name and Properties
<IP_DMA1> And <IP_DMA2> Are In Sync!
---------------------------------

#################################
####Remote Service Folder Check for DMA 123 (FO Pair: 'DMA_A' <-> 'DMA_B')
#################################

INFO: MAKE SURE MAIN AND BACKUP ARE IN SYNC FIRST!
The remote services for DMA 123 are in Sync!
---------------------------------
```

If something is missing on one of the DMAs, a message starting with `Missing` will be displayed, scoped to the relevant Agent's role. For example, if a service *Service_name_A* is missing on the backup DMA compared to the main DMA:

```txt
#################################
####Service FOLDER INFO FOR DMA 123 (FO Pair: 'DMA_A' <-> 'DMA_B')
#################################

INFO: Compared based on DMAID, ID, Name and Properties

------ Missing on 'DMA_B' => <IP_DMA1_Backup> (Backup) ------

Service_name_A
```

## When to consider upgrading

A Sync Check finding does not identify its cause by itself. Record the full DataMiner version on each affected DMA, including the CU if applicable. For each affected element or service, include the DMA ID and the element or service ID shown in the report.

Before matching a finding to a release note:

- Check that the script could read the affected DMAs and that their report sections are present.
- In a Failover setup, verify which DMA was online when the issue occurred. The report's Main and Backup labels are the configured roles. The cross-Agent remote-service check reads the configured Main's folders, so verify the finding on the hosting DMA if the partners disagree.
- Match elements and services by ID. Folder names that differ only in capitalization can appear as `Missing` or `Orphaned`. In the remote-service check, `Failed to parse` can also mean the compared service details differ, not that the XML is unreadable.

| Finding | What to verify | Published release notes |
| --- | --- | --- |
| An old service copy remains on another DMA after deletion or renaming. | Confirm the service was deleted or renamed on its hosting DMA and that the old copy remains on a different DMA. | RN 43109: [10.4.0 CU17][sc-43109-104], [10.5.0 CU5][sc-43109-105], [10.5.8][sc-43109-feature] |
| Remote-service information is missing or outdated after rapid changes. | Confirm the difference on the affected DMAs. Check whether it started after several create, update, or delete operations on the same service in quick succession. | RN 44132: [10.5.0 CU10][sc-44132-main], [10.6.1][sc-44132-feature] |
| A newly created service is `Missing in SLNet`, and its `Service.xml` remains after a delete attempt. | Confirm that the service failed to load and its files were left behind. The change adds logging and attempts cleanup. It does not fix the initial load failure or guarantee removal. | RN 42775: [10.4.0 CU16][sc-42775-104], [10.5.0 CU4][sc-42775-105], [10.5.7][sc-42775-feature] |
| Many elements disappear from an offline Failover DMA at once. | Confirm that the `Elements` folder lost its contents. Check the offline DMA's Recycle Bin and verify the DVE entry conditions in the [known issue](xref:KI_Contents_Elements_folder_deleted_from_offline_Agents_in_Failover_cluster). Follow that article for recovery. | RN 44005: [10.5.0 CU10][sc-44005-main], [10.6.1][sc-44005-feature] |
| An offline Failover DMA has missing or outdated files. | Confirm that synchronization from the online DMA did not occur and that the offline DMA's SLDMS log reports `Don't know version for remote agent [IP]`. Compare the files directly if you suspect outdated content. | RN 41527: [10.4.0 CU10][sc-41527-main], [10.5.1][sc-41527-feature] |
| An element shows `Capitalization FolderName`, and a later update fails. | Confirm that Swarming was disabled, that only the capitalization of the element name changed, and that the next update failed after the element was restarted. This fix does not apply to service folders or casing warnings alone. | RN 45119: [10.5.0 CU14][sc-45119-105], [10.6.0 CU2][sc-45119-106], [10.6.5][sc-45119-feature] |

The table shows where each fix is documented. A DataMiner version not listed here may already include the fix. If the symptoms match and your version does not contain the fix, choose a [supported DataMiner version](xref:Software_support_life_cycles) that includes it and follow the [upgrade guidance](xref:Upgrading_a_DataMiner_Agent).

Do not assume that upgrading will remove stale folders or restore missing files. Run Sync Check again once synchronization has settled, and do not delete or rename folders based on the report alone.

### Collecting logs

In DataMiner Cube, go to *System Center* > *Logging* > *DataMiner* and select the relevant module, such as SLDMS or SLDataMiner. You can also check `SLErrors.txt` for errors. If a message is missing from a log extract, that alone does not rule out the issue.

Keep the full Sync Check report and use [SLLogCollector](xref:SLLogCollector) to collect a support package from each affected DMA. For a Failover issue, collect a package from both partners and note which DMA was online at the time.

For service-related findings, also [collect the Loaded Services list](xref:SLNetClientTest_Inspecting_loaded_services) as close to the Sync Check run as possible. Keep the list with the Sync Check report and SLLogCollector packages, and identify the affected services by their DMA ID and service ID.

[sc-43109-104]: https://docs.dataminer.services/release-notes/General/General_Main_Release_10.4/General_Main_Release_10.4.0_CU17.html#problem-when-deleting-or-renaming-services-id-43109
[sc-43109-105]: https://docs.dataminer.services/release-notes/General/General_Main_Release_10.5/General_Main_Release_10.5.0_CU5.html#problem-when-deleting-or-renaming-services-id-43109
[sc-43109-feature]: https://docs.dataminer.services/release-notes/General/General_Feature_Release_10.5/General_Feature_Release_10.5.8.html#problem-when-deleting-or-renaming-services-id-43109
[sc-44132-main]: https://docs.dataminer.services/release-notes/General/General_Main_Release_10.5/General_Main_Release_10.5.0_CU10.html#problem-when-synchronizing-createupdatedelete-actions-performed-on-services-id-44132
[sc-44132-feature]: https://docs.dataminer.services/release-notes/General/General_Feature_Release_10.6/General_Feature_Release_10.6.1.html#problem-when-synchronizing-createupdatedelete-actions-performed-on-services-id-44132
[sc-42775-104]: https://docs.dataminer.services/release-notes/General/General_Main_Release_10.4/General_Main_Release_10.4.0_CU16.html#problem-when-deleting-a-newly-created-service-that-had-failed-to-load-id-42775
[sc-42775-105]: https://docs.dataminer.services/release-notes/General/General_Main_Release_10.5/General_Main_Release_10.5.0_CU4.html#problem-when-deleting-a-newly-created-service-that-had-failed-to-load-id-42775
[sc-42775-feature]: https://docs.dataminer.services/release-notes/General/General_Feature_Release_10.5/General_Feature_Release_10.5.7.html#problem-when-deleting-a-newly-created-service-that-had-failed-to-load-id-42775
[sc-44005-main]: https://docs.dataminer.services/release-notes/General/General_Main_Release_10.5/General_Main_Release_10.5.0_CU10.html#failover-cskyline-dataminerelements-folder-on-offline-agents-could-unexpectedly-be-cleared-id-44005
[sc-44005-feature]: https://docs.dataminer.services/release-notes/General/General_Feature_Release_10.6/General_Feature_Release_10.6.1.html#failover-cskyline-dataminerelements-folder-on-offline-agents-could-unexpectedly-be-cleared-id-44005
[sc-41527-main]: https://docs.dataminer.services/release-notes/General/General_Main_Release_10.4/General_Main_Release_10.4.0_CU10.html#failover-offline-agent-would-not-be-able-to-synchronize-with-the-online-agent-id-41527
[sc-41527-feature]: https://docs.dataminer.services/release-notes/General/General_Feature_Release_10.5/General_Feature_Release_10.5.1.html#failover-offline-agent-would-not-be-able-to-synchronize-with-the-online-agent-id-41527
[sc-45119-105]: https://docs.dataminer.services/release-notes/General/General_Main_Release_10.5/General_Main_Release_10.5.0_CU14.html#subsequent-element-updates-could-fail-after-the-casing-of-the-element-name-had-been-changed-id-45119
[sc-45119-106]: https://docs.dataminer.services/release-notes/General/General_Main_Release_10.6/General_Main_Release_10.6.0_CU2.html#subsequent-element-updates-could-fail-after-the-casing-of-the-element-name-had-been-changed-id-45119
[sc-45119-feature]: https://docs.dataminer.services/release-notes/General/General_Feature_Release_10.6/General_Feature_Release_10.6.5.html#subsequent-element-updates-could-fail-after-the-casing-of-the-element-name-had-been-changed-id-45119
