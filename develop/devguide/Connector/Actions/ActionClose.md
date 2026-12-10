---
uid: LogicActionClose
description: "Close a serial or smart-serial network port, or disconnect a specific client from a smart-serial TCP server."
---

# close

Set `On` to `protocol`.

The `close` action closes the port selected by `Type@nr`. On a smart-serial TCP server, set `Type@id` to close only the matching client session on that port.

> [!NOTE]
> The action does not close physical serial ports. For serial network connections, it requires a connection-oriented transport such as TCP, not UDP.

## Attributes

### Type@nr

(Optional.) Selects the connection for either operation. Use `0` for the main connection (the default), `1` for the first additional connection, and so on.

### Type@id

(Optional.) On a smart-serial TCP server, specifies the ID of the parameter containing the client's remote endpoint (`IP:port`). The value must match the endpoint reported by the server.

## Examples

Close the first additional connection:

```xml
<Action id="8">
   <On>protocol</On>
   <Type nr="1">close</Type>
</Action>
```

Disconnect a client from a smart-serial TCP server on the first additional connection:

```xml
<Action id="8">
   <On>protocol</On>
   <Type nr="1" id="4102">close</Type>
</Action>
```
