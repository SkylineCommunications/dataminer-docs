---
uid: MediaOps_Plan_2.0.4
description: "Read MediaOps Plan 2.0.4 release notes, including a fix to ensure that workflow nodes now follow their resource pool configuration."
---

# MediaOps Plan 2.0.4 - Preview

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

### Workflow nodes did not follow their resource pool configuration [ID 47400]

When a node was added to a workflow, a copy of its resource pool configuration was stored directly on the node. As a result, later changes to the resource pool were not applied to jobs created from that workflow, and the node could not be made to follow the pool configuration again.

This issue has been fixed, restoring the behavior from MediaOps Plan 1.6.x:

- **Adding nodes**: A node added to a workflow no longer stores its own configuration, so it uses the settings of its pool.
- **Workflow node configuration dialog**: A node without a configuration shows the values of its pool. Selecting *Reset* and then *Update* removes the node's configuration so it follows the pool again. Selecting *Reset* and then changing a value stores an override. *Reset* is available whenever the node has a pool.
- **Swapping pools**: Selecting *Revert* leaves the node without a configuration. For nodes without a configuration, you are no longer prompted to keep or revert the configuration.
- **Jobs**: A job node always has its own configuration. When a job is created from a workflow, nodes without a configuration take over the pool configuration. *Reset* on a job node still takes over all pool settings.
- **Resource selection**: Pool settings are used only for nodes without a configuration of their own.

A node's configuration is now complete as stored: parameters removed from the pool are not added back, and an emptied node shows nothing.

Note that existing workflow nodes with stored configuration that were created or edited in MediaOps Plan 2.0.x will continue to override the pool until you reset them. A stored but empty configuration will appear empty in the dialog instead of showing the pool values.

### Upcoming job validation skipped jobs ending after the configured window [ID 47457]

When the `Scheduling_Validate Upcoming` script ran, it only validated jobs that both started and ended within the configured time window (for example, 120 minutes). Jobs that started within the window but ended afterward were skipped, which means that unavailable resources were not reported before those jobs started.

This issue has been fixed. The script now validates every job that starts between the current time and the end of the window, regardless of when the job ends. Jobs that have already started or that start after the window remain excluded.
