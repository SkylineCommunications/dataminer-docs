---
uid: Protocol.HTTP.Session.Connection.Request-pid
description: "Use the pid attribute in a DataMiner protocol to identify the parameter whose value replaces the HTTP request URL."
---

# pid attribute

Replaces the `url` attribute. The value from this parameter will be used as URL.

## Content Type

unsignedInt

## Parent

[Request](xref:Protocol.HTTP.Session.Connection.Request)

## Remarks

DataMiner reads the parameter value when the group executes the HTTP session, not when the group is added to the protocol queue. Queuing a group does not preserve a separate URL value for that group.

For example, if you set the URL parameter to `/a` and queue a group, then set it to `/b` and queue another group using the same session before either group executes, both requests use `/b` if the value remains unchanged. If the parameter changes between executions, the requests can use different values.

To send requests to distinct URLs, set the URL for the next request and trigger its group only after the previous request has completed. For example, a response QAction can set the next URL and trigger the next group. Ensure that no other logic changes the URL parameter before that group executes.
