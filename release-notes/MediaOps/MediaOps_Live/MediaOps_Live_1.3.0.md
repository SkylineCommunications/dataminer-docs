---
uid: MediaOps_Live_1.3.0
description: Highlights the features and enhancements in MediaOps Live 1.3.0, including phased orchestration events and event monitoring.
---

# MediaOps Live 1.3.0 - Preview

> [!IMPORTANT]
> We are still working on this release. Release notes may still be modified, added, or moved to a later release. Check back soon for updates!

## Enhancements

### Phased orchestration events [ID 47319]

MediaOps Live now supports phased orchestration events, allowing orchestration work to be split into steps and its progress to be monitored. The *MediaOps_Live_Example_PhasedOrchestration* example script demonstrates how to use phases in orchestration.

In addition, a new user-defined API lets you retrieve orchestration event details and retry failed events, and a new data source provides real-time information about event phases. The existing orchestration events data source now also provides phase progress information.

### Improved recovery from missed orchestration events [ID 47530]

After an outage or processing delay, orchestration events could be missed or remain in progress, while jobs in MediaOps Plan could remain in an outdated state. This made it difficult for operators to understand what had happened and determine what needed attention.

MediaOps Live now regularly checks for missed or interrupted orchestration and marks affected events as failed with an explanation. It reports these failures to the related MediaOps Plan jobs and retries delivery if MediaOps Plan is temporarily unavailable. Delivery problems are also visible to operators. Missed or interrupted orchestration is not automatically rerun, allowing operators to review the outcome and retry where appropriate.

In addition, MediaOps Plan regularly checks eligible jobs against their reservation schedules and updates outdated job states without replaying orchestration. Operators can also trigger this check manually.

Together, these changes make missed work more visible, provide a clearer picture of event and job statuses, and reduce the risk of unintentionally repeating orchestration.
