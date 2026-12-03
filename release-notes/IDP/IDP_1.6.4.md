---
uid: IDP_1.6.4
---

# IDP 1.6.4

## Changes

### Fixes

#### Moved RLM webpages files to public folder [ID 46834]

The content of the Webpages/RLM has been moved to Webpages/Public/RLM folder so these files are synchronized across all agents of the system.
The Visio files that reference the index.html of the RLM have been updated to refer to the new location.

Also, the install script of the IDP package will clean up the old Webpages/RLM files on the agent where the installer executes.
