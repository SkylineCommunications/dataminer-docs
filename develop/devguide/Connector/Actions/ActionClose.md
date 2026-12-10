---
uid: LogicActionClose
description: "Close a serial or smart-serial connection, or disconnect a specific client from a smart-serial TCP server."
---

# close

To use this action type, set [Action.On](xref:Protocol.Actions.Action.On) to `protocol`.

The `close` action closes the connection selected by [Type@nr](xref:Protocol.Actions.Action.Type-nr). On a smart-serial TCP server, add [Type@id](xref:Protocol.Actions.Action.Type-id) to close a specified client session on that connection.

> [!NOTE]
> The action does not close physical serial ports. For IP connections, only the connection-oriented TCP protocol is supported, not UDP.

## Attributes

### Type@nr

Optional. Selects the connection. Use `0` for the main connection (the default), `1` for the second connection, and so on.

### Type@id

Optional. On a smart-serial TCP server, specifies the ID of the parameter containing the client's remote endpoint (`IP:port`).

## Examples

Close the second connection:

```xml
<Action id="8">
   <On>protocol</On>
   <Type nr="1">close</Type>
</Action>
```

Disconnect a client from the second connection's smart-serial TCP server. Parameter 4102 contains the remote endpoint of the client to disconnect:

```xml
<Action id="8">
   <On>protocol</On>
   <Type nr="1" id="4102">close</Type>
</Action>
```
