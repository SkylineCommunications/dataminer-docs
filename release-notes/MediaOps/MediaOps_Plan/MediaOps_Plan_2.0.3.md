---
uid: MediaOps_Plan_2.0.3
description: "Read the release notes for MediaOps Plan 2.0.3, including fixes for the recurring job panel and duplicate Scheduling categories during setup."
---

# MediaOps Plan 2.0.3 - Preview

> [!IMPORTANT]
> We are still working on this release. Release notes may still be modified, added, or moved to a later release. Check back soon for updates!

> [!NOTE]
> This version requires:
>
> - DataMiner 10.6.11/10.7.0 or higher.
> - [Standard Data Model Registration](https://catalog.dataminer.services/details/52173e49-9185-4772-9b60-c186ee365a81) 2.1.3 or higher.
> - [Categories](https://catalog.dataminer.services/details/c9666f3a-be26-42fd-83f2-6ee7fab4f11e) 1.3.0 or higher.

> [!TIP]
> Installing [MediaOps Live](https://catalog.dataminer.services/details/213031b9-af0b-488c-be20-934912b967c0) alongside MediaOps Plan allows you to orchestrate jobs and workflows and fully automate the setup and teardown processes. This requires MediaOps Live **1.2.0** or higher.

## Fixes

### Scheduling: Recurring job panel could remain empty after 'View Recurrence' was selected [ID 47279]

When the *View Recurrence* action was selected on a job in the Scheduling timeline, it could occur that the recurring job panel stayed empty.

### Setup script could fail when a Scheduling category already existed [ID 47286]

When you ran the *Resource Scheduling General Setup* script and a *Scheduling* job type category already existed, the script could fail or create a duplicate category. This could happen if the category had been created or customized manually.

The script now checks for an existing *Scheduling* category before creating one. If it finds one, it keeps the existing category and its customizations.

### Scheduling: Editing a job relationship displayed a missing input prompt [ID 47314]

When you edited an existing relationship of a job in the Scheduling app, a dialog asked you to provide a missing script input parameter.

To prevent this issue, the Scheduling app will now pass the lock ID when the relationship is edited.

### Scheduling: Replaced resources remained visible in job workflows [ID 47316]

When a resource was removed from a running job, it could remain visible in the Scheduling workflow even though it no longer appeared in the nodes list. The visual workflow now hides the replaced resource and its connections.
