---
uid: DataMiner_MR_vs_FR
description: "Compare the DataMiner Main Release and Feature Release tracks, and find out which version to upgrade to when switching between them."
---

# DataMiner Main Release vs. Feature Release

The DataMiner **Main Release** is the version that has **one major upgrade per year**. In addition to this, **Cumulative Updates (CU)** become available on a regular basis. These contain all the latest fixes up to that point in time, so you **only need to install the latest CU** in order to have all the improvements. In general, no new features are added to this version, except for specific isolated cases that do not affect existing functionality.

For a production environment that does not require specific new features that are only available in the Feature Release, we recommend installing the Main Release. We also recommend installing the Cumulative Updates on a regular basis.

The DataMiner **Feature Release** is the track of the DataMiner software introducing new features on a regular basis. This version of DataMiner is fully supported in a production environment, but **typically only used when a specific feature of this version is needed**. This version track has time-limited support for cumulative updates, as it is required to follow the track of the consecutive upgrades in order to get all the improvements. In other words, following this fast track implies following those upgrades in order to have an updated system.

## Switching between release tracks

### From Feature Release to Main Release

You can only switch to a Main Release with a **higher base version number** than your current Feature Release. For example, if you are running DataMiner 10.6.11, the earliest Main Release you can upgrade to is 10.7.0, including its cumulative updates. You cannot switch to 10.6.0, even if one of its cumulative updates was released after 10.6.11.

### From Main Release to Feature Release

You can switch to a Feature Release with the same major and minor version numbers as your Main Release. Choose a Feature Release published **on or after the release date of your installed Main Release version**, including its CU if applicable. This helps prevent losing critical bug fixes or reintroducing security vulnerabilities.

For example, the March 2027 release schedule lists DataMiner 10.7.0 [CU1] and Feature Release 10.7.4 on the same date. If you are running 10.7.0 [CU1], choose 10.7.4 or later, not 10.7.3. Use the [Core DataMiner updates calendar](xref:Release_overview#core-dataminer-updates-calendar) to compare release dates.

For instructions on changing the selected track in DataMiner Cube, see [Upgrading a DataMiner Agent in the Update Center](xref:Upgrading_a_DataMiner_Agent_in_the_Update_Center).
