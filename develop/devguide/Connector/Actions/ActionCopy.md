---
uid: LogicActionCopy
description: "Use the copy action to overwrite destination parameters with a source parameter's value. Learn when parameter change events are raised."
---

# copy

This action can be executed on parameters only.

The `copy` action overwrites one or more destination parameters with the source parameter’s value. When copying to a read parameter, parameter change triggers and QActions only execute when the value changes. For example, copying `A` to a read parameter that already contains `A` does not execute them.

> [!NOTE]
> Unlike `copy`, a `SetParameter` call from a QAction runs the read parameter’s change triggers and QActions even when the value does not change.

## Attributes

### On@id

Specifies the destination parameter IDs. Separate multiple IDs with semicolons.

### Type@id

Specifies the ID of the source parameter.

If omitted, the parameter that fired the trigger running the action is used as the source. This only works when the trigger is set on a parameter (`<On id="..">parameter</On>`). Otherwise, specify the source ID explicitly.

## Copying numbers to string parameters

The `copy` action copies the source parameter's raw value. If the source is a fixed parameter with raw type `unsigned number` and length 1, the text `1` in `<Value>` is stored as the ASCII code of the character "1". That code is 49 in decimal notation, so the copied value is `49`, not `1`. To copy the number `1` instead, set the raw type of the source parameter to `numeric text`.

## Copying binary data to string parameters

A string parameter can contain binary data, for example when a QAction writes it with `SetParameterBinary` or when it is filled with a response from the device. The `copy` action transfers the value as text, so a destination string parameter only receives the data up to the first null character (byte value 0). Reading the value with `GetParameter` and writing it with `SetParameter` in a QAction has the same limitation. To preserve all bytes, write them to the destination with `SetParameterBinary` instead.

## Examples

In the following example, the content of the parameter with ID 6 is copied to the parameter with ID 17:

```xml
<Action id="1">
  <On id="17">parameter</On>
  <Type id="6">copy</Type>
</Action>
```
