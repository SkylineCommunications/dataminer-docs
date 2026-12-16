---
uid: Script
description: "Use the Script action to run another automation script as a subscript, link its dummies, parameters, and memory files, and set execution options."
---

# Script

Use this action to run another automation script from within the current script.

1. Select one of the available scripts in the dropdown box.

1. If required, link the dummies in the script you selected to the dummies in the current script, or to variables.

1. If required, enter a value for each of the parameters used in the script you selected, or link them to variables in the current script.

1. If required, link the memory files in the script you selected to the memory files in the current script.

1. Specify further options for the way the subscript will be run. For more information on these options, see [Script execution options](xref:Script_execution_options).

> [!NOTE]
> It is also possible to add this action within a C# block in a script. For more information, see [PrepareSubScript](xref:Skyline.DataMiner.Automation.Engine.PrepareSubScript(System.String)).
