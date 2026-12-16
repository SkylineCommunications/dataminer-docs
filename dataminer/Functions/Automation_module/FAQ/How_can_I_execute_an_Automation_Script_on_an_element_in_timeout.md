---
uid: How_can_I_execute_an_Automation_Script_on_an_element_in_timeout
description: "Learn how to execute an automation script on an element in timeout via the DataMiner Cube General option or a skipElementChecks=true comment."
---

# How can I execute an automation script on an element in timeout?

Normally, when you run an automation script on an element in timeout, the script will fail.

However, there are two different ways to ensure a script will run successfully regardless of the state of the elements.

- In DataMiner Cube, in the *General* section of the automation script card, select *Do not fail when elements are not active or in timeout*. See [General script configuration](xref:General_script_configuration).

- Alternatively, add a comment action with value *skipElementChecks=true* as the first action in the script. This way, the script will be executed even if included elements are in a timeout state. See [Comment](xref:Comment).
