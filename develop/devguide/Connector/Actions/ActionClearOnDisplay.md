---
uid: LogicActionClearOnDisplay
description: "Use the 'clear on display' action to reset a standalone parameter's displayed value without changing its value in connector (SLProtocol.exe) memory."
---

# clear on display

This action clears the displayed value of a standalone parameter without changing its value in protocol memory. DataMiner Cube displays the cleared read value as "Not initialized".

This action does not clear table rows or cells.

To clear both the value in protocol memory and the displayed value, run the `clear` action first, followed by `clear on display`.

## What 'on display' means

The displayed value is the value the SLProtocol process publishes to the SLElement process for DataMiner Cube and external reads. To publish a standalone read parameter, set [RTDisplay](xref:Protocol.Params.Param.Display.RTDisplay) to `true` in the parameter's `Display` element:

```xml
<Display>
   <RTDisplay>true</RTDisplay>
</Display>
```

Suppose that you have a parameter with ID 1 and a value of `42` and you execute the `clear on display` action. The result depends on how you read the parameter:

| Read path | Result |
| --- | --- |
| QAction: `protocol.GetParameter(1)` | Returns `42` from SLProtocol. |
| Automation: `engine.FindElement(dmaId, elementId).GetParameter(1)` | Returns `null` when `RunTimeFlags.AllowUndef` is set (the default for scripts created in DataMiner Cube). Without the flag, the read throws `DataMinerException`. |
| SLNet: Send `new GetParameterMessage(dmaId, elementId, 1)`. | The response's `Value.IsEmpty` is `true`. |

Cube displays the label "Not initialized" for the empty value. SLNet and Automation do not return that text.

## Attributes

The `On` element must contain `parameter`.

### On@id

Specifies which parameter's displayed value to clear. To target multiple parameters, separate their IDs with semicolons.

## Examples

```xml
<Action id="1">
   <On id="1">parameter</On>
   <Type>clear on display</Type>
</Action>
```
