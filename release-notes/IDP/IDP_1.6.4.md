---
uid: IDP_1.6.4
description: "Learn about the fixes in IDP 1.6.4, including the relocation of RLM webpage files to the public folder for synchronization across all DataMiner Agents."
---

# IDP 1.6.4

## Changes

### Fixes

#### Moved RLM webpages files to public folder [ID 46834]

The content of the Webpages/RLM folder has been moved to the Webpages/Public/RLM folder so these files are synchronized across all DataMiner Agents of the system. The Visio files that reference the index.html of the RLM have been updated to refer to the new location.

Also, the install script of the IDP package will clean up the old Webpages/RLM files on the Agent where the installer is executed.
