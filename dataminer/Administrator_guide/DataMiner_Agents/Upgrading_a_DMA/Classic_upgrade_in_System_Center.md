---
uid: Classic_upgrade_in_System_Center
description: "Use the default classic upgrade flow in DataMiner Cube to select an upgrade package, choose the Agents to upgrade, and set a Failover policy."
---

# Classic upgrade in System Center

1. In DataMiner Cube, go to *Apps* > *System Center*.

1. In System Center, select the *Agents* page.

1. On the *Manage* tab, select the Agent you want to upgrade.

   > [!WARNING]
   > To make sure the system functions correctly, all DMAs in a cluster must run the same DataMiner version.

1. In the panel on the right, click the *Upgrade* button.

1. In the *Schedule* tab of the *Upgrade* window, under *Upgrade package*, select an upgrade package in one of the following two ways:

   - Select *Available packages* and then select one of the available packages in the list.

   - Select *New package* and click the ellipsis button ("...") to select the DataMiner upgrade package (extension *.dmupgrade*).

   > [!NOTE]
   >
   > - From DataMiner 10.3.0/10.3.3 onwards, you can [upgrade the DataMiner web apps](xref:Upgrading_Downgrading_Webapps) separately from the core software, by means of a package available on the [DataMiner Software](https://community.dataminer.services/downloads/) page. However, note that when you install a full upgrade package, this will replace any previous web apps upgrade.
   > - To stage the package and run its prerequisite checks without starting the upgrade, see [Upload upgrade packages before an upgrade](xref:Preparing_to_upgrade_a_DataMiner_Agent#upload-upgrade-packages-before-an-upgrade).
   > - After you have used a specific package to execute an upgrade, it is marked as completed, and you will not be able to execute another upgrade with this package. However, it does remain displayed in the list of packages to make sure you have an overview of the upgrade history.
   > - If your system does not meet the prerequisites for a specific upgrade version, the upgrade package will not be accepted as a valid package.

1. Under *Upgrade DataMiner Agents*, select which Agents to upgrade:

   - To upgrade the entire cluster, select *All Agents in cluster*.

   - To upgrade one or more individual Agents, select *Individual Agents* and expand the *DataMiner Agents* section to select the Agents or add them by entering an external IP.

   > [!NOTE]
   > If you start an upgrade of one or more individual Agents, make sure no additional upgrade operation is started until this first upgrade has been fully completed.

1. If you do not want to use the default upgrade options settings, expand the *Advanced upgrade options* section and select the necessary upgrade options. For more information on these, options, see [default upgrade options](xref:Configuring_the_default_upgrade_options).

1. If you do not want to use the default policy for Agents in a Failover setup, open the section *Advanced Failover options* and select the Failover policy, which determines in what order the DMAs are upgraded. The following options are available:

   - *Default policy* (selected by default)

   - *Upgrade main and backup Agent simultaneously* (highly recommended; always use this option in case of a major upgrade, unless it is already the default policy)

   - *Upgrade backup Agent first, switch over and upgrade main* (legacy, and not recommended as it may lead to issues caused by different software versions within the cluster)

   - *Upgrade backup Agent first, switch over, upgrade main, then switch back again* (legacy, and not recommended as it may lead to issues caused by different software versions within the cluster)

1. Click *Upgrade* to start the upgrade procedure.

## Upgrade logs

If a classic upgrade fails or does not complete, you can check the upgrade log to find out what went wrong. Each Agent that takes part in the upgrade has its own log, so check the log on the Agent where the problem occurred:

`C:\Skyline DataMiner\Upgrades\Packages\<upgrade>\progress.log`

If you cannot resolve the problem, contact [DataMiner Support](xref:Contacting_tech_support) and provide the log file.
