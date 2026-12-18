---
uid: Running_Automation_scripts
description: "Learn how to run automation scripts manually, with DataMiner Scheduler or Correlation, or via User-Defined APIs, and check the required user permissions."
---

# Running automation scripts

Once a script has been designed, it can be executed in several ways:

- Manually: A one-time execution from a Visual Overview or from the *Automation* module. See [Manually executing a script](xref:Manually_executing_a_script) and [Script execution options](xref:Script_execution_options).

- With DataMiner Scheduler: Scripts can be run automatically at certain predefined points in time. See [Scheduler](xref:About_the_Scheduler_module).

- With DataMiner Correlation: Scripts can be run automatically whenever user-defined events occur. See [Running an automation script from a correlation rule](xref:Running_an_Automation_script_from_a_Correlation_rule).

- You can make an API of your script using [User-Defined APIs](xref:UD_APIs). For more information, see [Using existing scripts](xref:UD_APIs_Using_existing_scripts).

> [!NOTE]
> From DataMiner 10.3.0 [CU13]/10.4.0 [CU1]/10.4.4 onwards, to execute an automation script, you need the user permission [Modules > Automation > Execute](xref:DataMiner_user_permissions#modules--automation--execute)<!--RN 38529-->. Prior to DataMiner 10.3.0 [CU13]/10.4.0 [CU1]/10.4.4, to execute an automation script, you need the user permissions [Modules > Automation > Execute](xref:DataMiner_user_permissions#modules--automation--execute) and [Modules > Automation > UI Available](xref:DataMiner_user_permissions#modules--automation--ui-available).
