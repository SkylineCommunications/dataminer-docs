---
uid: Categories_1.4.0
description: "Read the release notes for Categories 1.4.0, including dedicated runner support for automation scripts and updated DataMiner version requirements."
---

# Categories 1.4.0

## Changes

### Enhancements

#### Automation scripts run in a dedicated script runner [ID 47335]

Automation scripts in Categories now run together in a dedicated script runner, keeping their dependencies separate from those of other solutions. During installation, the package invalidates existing runners after installing the scripts so that setup uses the newly installed versions.

> [!IMPORTANT]
> The minimum supported DataMiner version has increased to 10.6.9 on the Feature Release track and 10.7.0 on the Main Release track. If your system runs an earlier version, upgrade DataMiner before installing this Categories package.
