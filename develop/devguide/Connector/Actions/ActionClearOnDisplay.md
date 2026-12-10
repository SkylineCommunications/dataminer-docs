---
uid: LogicActionClearOnDisplay
description: "Use the 'clear on display' action to reset a standalone parameter's displayed value without changing its value in protocol memory."
---

# clear on display

Set `On` to `parameter`. This action clears the displayed value of a standalone parameter without changing its value in protocol memory. DataMiner Cube displays the cleared read value as "Not initialized".

This action does not clear table rows or cells.

To clear both the value in protocol memory and the displayed value, run the `clear` action first, followed by `clear on display`.

## What "on display" means

The displayed value is the value the SLProtocol process publishes to the SLElement process for DataMiner Cube and external reads. To publish a standalone read parameter, set [RTDisplay](xref:Protocol.Params.Param.Display.RTDisplay) to `true` in the parameter's `Display` element:

```xml
<Display>
   <RTDisplay>true</RTDisplay>
</Display>
```

Suppose that parameter has ID 1 and a value of `42`. Run only `clear on display`. After SLElement receives the update and before the connector publishes another value, the read results differ:

| Read path | Result |
| --- | --- |
| QAction: `protocol.GetParameter(1)` | Returns `42` from SLProtocol. |
| SLNet: Send `new GetParameterMessage(dmaId, elementId, 1)`. | The response's `Value.IsEmpty` is `true`. |
| Automation: `engine.FindElement(dmaId, elementId).GetParameter(1)` | Throws `DataMinerException` by default. If the script calls `engine.SetFlag(RunTimeFlags.AllowUndef)` first, the read returns `null`. |

Cube displays the label "Not initialized" for the empty value. SLNet and Automation do not return that text.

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
