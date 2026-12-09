---
uid: LogicActionAddToExecute
description: "Use the 'add to execute' action to place a group at the end of its protocol thread's execution queue."
---

# add to execute

This action can only be executed on a group.

This action adds each specified group to the end of its protocol thread's execution queue, behind groups already queued there, including any queued by a timer.

## Attributes

### On@id

Specifies one or more group IDs, separated by semicolons.

## Examples

```xml
<Action id="1">
   <On id="1">group</On>
   <Type>add to execute</Type>
</Action>
```

## Related actions

- [execute one](xref:LogicActionExecuteOne)
