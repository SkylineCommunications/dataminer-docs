---
uid: LogicActionClearOnDisplay
description: "Use the 'clear on display' action to reset a standalone parameter's displayed value without changing its value in protocol memory."
---

# clear on display

Set `On` to `parameter`. This action clears the displayed value of a standalone parameter without changing its value in protocol memory. DataMiner Cube displays the cleared read value as "Not initialized".

This action does not clear table rows or cells.

To clear both the value in protocol memory and the displayed value, run the `clear` action first, followed by `clear on display`.

## Attributes

### On@id

Specifies which parameter's displayed value to clear. To target multiple parameters, separate their IDs with semicolons.

When a parameter trigger invokes the action, you can omit `On@id` to target the parameter that fired the trigger. In other cases, specify the target IDs explicitly.

## Examples

```xml
<Action id="1">
   <On id="1">parameter</On>
   <Type>clear on display</Type>
</Action>
```
