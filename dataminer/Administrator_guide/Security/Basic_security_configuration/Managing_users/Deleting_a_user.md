---
uid: Deleting_a_user
description: "Learn how to quickly delete local and manually added domain users in DataMiner System Center, with clear confirmation steps and key domain-user guidance."
---

# Deleting a user

[Local users](xref:Types_of_users#local-users) and [manually added domain users](xref:Types_of_users#manually-added-domain-users) can be deleted on the *Users / Groups* page in System Center:

1. In the *Users / Groups* section of the System Center module, go to the *users* tab.

1. Right-click the user in the *Local* or *Domain* list and select *Delete*.

1. In the confirmation window, click *OK*.

> [!IMPORTANT]
> Deleting a user in DataMiner does not revoke their access to [dataminer.services features](xref:Giving_users_access_to_cloud_features), such as remote access to web apps. When a user leaves your organization, also [revoke their access on dataminer.services](xref:Giving_users_access_to_cloud_features#revoking-access-to-dataminerservices-features).

> [!NOTE]
> If you want to delete an [automatically added domain user](xref:Types_of_users#automatically-added-domain-users), you will need to remove that user from the domain group outside of DataMiner.
