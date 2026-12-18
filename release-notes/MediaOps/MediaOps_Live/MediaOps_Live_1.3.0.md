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
