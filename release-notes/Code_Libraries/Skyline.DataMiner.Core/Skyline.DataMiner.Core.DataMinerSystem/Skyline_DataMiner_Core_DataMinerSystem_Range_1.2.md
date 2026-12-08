---
uid: Skyline_DataMiner_Core_DataMinerSystem_Range_1.2
---

# Skyline DataMiner Core DataMinerSystem Range 1.2

> [!NOTE]
> Range 1.2.x.x is supported as from **DataMiner 10.4.0**.

### 1.2.1.5

#### New feature - Override IConnection.GetDms in unit tests

You can now override `GetDms()` on `IConnection` in unit tests, just as you can for `IEngine`, `Engine`, `SLProtocol`, and `SLNetConnection`. Set `ConnectionInterfaceExtensions.OverrideGetDms` to return a fake or mock `IDms` instead of one backed by the supplied connection.

> [!NOTE]
> The override is shared across calls in the same process. Do not run tests that use it in parallel, and restore the previous delegate after each test.

### 1.2.1.4

#### New feature - Creating views in bulk with IDms.CreateViews [ID 47064]

The DataMinerSystem library now provides the `IDms.CreateViews()` method to create one or more views in a single call. Each `ExtendedViewConfiguration` specifies the view name and parent view ID, and can optionally specify which elements and services to add to the view.

The method skips views whose names already exist and returns only the IDs of newly created views. The returned IDs may not be in the same order as the configurations. Use `ViewExists()` or `GetView()` with the view name to check for a specific view.

The existing `IDms.CreateView()` method has been marked obsolete because it can return an invalid ID when a view with the same name already exists. Use `CreateViews()` instead, even when creating a single view.

#### Fix - IDms.ServiceExists could throw an exception for a missing service [ID 47085]

When you called `IDms.ServiceExists()` with the name or ID of a service that did not exist, the method could throw an exception. Both overloads now return `false` in this case.

### 1.2.1.3

#### New feature - GetDmsAsUser method added for automation scripts [ID 46916]

The DataMinerSystem Automation library now provides a new `GetDmsAsUser()` extension method on `Engine` and `IEngine`. It returns an object implementing `IDms` and executes `DMSMessage` requests in the security context of the user running the automation script.

`GetDmsAsUser()` is now the recommended way to get a DMS object in automation scripts. `GetDms()` executes actions with System account permissions, so only use it when system permissions are explicitly required.

> [!NOTE]
> Only `DMSMessage` requests are handled in the user context. Other flows, such as subscriptions (monitors), are not executed in the user context.

### 1.2.1.2

#### Fix - New scheduler tasks defaulted to zero repetitions instead of unlimited repetitions [ID 46858]

When you created a scheduler task without specifying a repetition count, it defaulted to 0 instead of -1 (unlimited), so the task would not repeat. The default is now -1, ensuring that the task repeats indefinitely unless you configure a specific repetition count.

### 1.2.1.1

#### Fix - Daily scheduled task repetition intervals could be cleared when tasks were updated [ID 46561]

When you updated a daily scheduled task that uses XML storage, its repetition interval in minutes could be cleared. The library now retains this interval when it retrieves and updates the task.

### 1.2.1.0

#### New feature - Creating and updating elements with additional connection types [ID 46400]

The DataMinerSystem library now supports creating and updating elements with serial (single), smart-serial (single), WebSocket, GPIB, and SLA connections. Previously, only SNMP (v1/v2c and v3) and HTTP connections were supported.

When you create an element for a protocol that requires connection-specific configuration, you must provide a connection that matches the type declared by that protocol. Protocols with virtual connections can still use the default configuration.

For serial connections, only TCP and UDP are fully supported. For physical serial connections that use a COM port, the library only identifies the port as `ISerial`; it does not provide full configuration support.

OPC connections are identified as `IOpcConnection`, but you cannot read or configure OPC-specific settings because DataMiner no longer supports this connection type.

#### Breaking change - IUdp.IsSslTlsEnabled property removed [ID 46400]

The `IsSslTlsEnabled` property has been removed from `IUdp` because SSL/TLS is not supported for UDP connections. Any code that accesses this property will need to be updated.

#### Fix - Updating service property values changed their access type [ID 46488]

When you updated a service property value through the DataMinerSystem library, the property's access type was changed to read-write. This could cause DataMiner to reject the update with an "Invalid data" error. The library now preserves the property's existing access type when you update its value.

### 1.2.0.3

#### New feature - Editing elements and services included in a service [ID 46034]

In DataMiner, a service can contain entire elements, parts of elements, or other services as *child items*, configured on the *parameters* page when [adding or editing a service](xref:Adding_a_service). Previously, the library only exposed the read-only `IncludedParameters`. From now on, you can now **add, remove, and edit** these child items through `IDmsService.ParameterSettings` and persist the changes by calling `Update()` on the service.

The new `IncludedElements` property returns the items as an `IReadOnlyList<ParamConfiguration>`, each being an `ElementParamConfiguration` (an included element) or a `ServiceParamConfiguration` (an included service). To be able to manage the list, `AddElement`, `AddService`, `Remove`, `RemoveByElementId`, `RemoveByServiceId`, `RemoveByAlias`, and `Clear` were added to `IServiceParamsSettings`.

> [!NOTE]
> When the same element or service is included more than once, assign a unique non-empty `Alias` to each instance.

Example usage:

```csharp
IDmsService service = dms.GetService("MyService");

// Include an element, limited to a single parameter.
service.ParameterSettings.AddElement(
    new DmsElementId(208, 613),
    new[] { new ElementParamFilterConfiguration(100, "*", true) });

// Include another service.
service.ParameterSettings.AddService(new DmsServiceId(208, 50));

// Edit an item that is already included.
if (service.ParameterSettings.IncludedElements[0] is ElementParamConfiguration element)
{
    element.Alias = "Uplink router";
    element.IncludedCapped = AlarmLevel.Major;
    element.AddParameter(new ElementParamFilterConfiguration(200, "*", true));
}

// Remove an included element.
service.ParameterSettings.RemoveByElementId(new DmsElementId(208, 999));

// Persist all changes, just like clicking Apply when editing the service.
service.Update();
```

### 1.2.0.2

#### Fix - Cyclic alarm template group caused an infinite loop [ID 45606]

When an alarm template group was retrieved that was cyclic, an infinite loop would occur. This issue has now been resolved. Instead of entering an infinite loop, the code will detect cyclic alarm template groups and throw a `DmsException`, providing clear feedback about the configuration issue.

#### Deprecation - ILocalElement and ILocalTable interfaces marked obsolete [ID 45608]

The `ILocalElement` and `ILocalTable` interfaces have been marked obsolete. Because `ILocalElement` inherited from `IDmsElement`, SLNet-based methods and SLProtocol-based methods were mixed on the same interface, giving the false impression that all methods were equally efficient. In practice, any method going through SLNet has a significantly larger performance impact than direct interaction via SLProtocol.

When interacting with a local element, the SLProtocol interface should be used directly instead. This can be done by calling a method on the `SLProtocol` or `SLProtocolExt` interface, or by using a method provided by the [Skyline.DataMiner.Utils.Protocol.Extension](https://www.nuget.org/packages/Skyline.DataMiner.Utils.Protocol.Extension) NuGet package.

#### Fix - Property IDmsElement.Connections was null or empty instead of containing the expected connections [ID 45627]

An issue has been resolved where `DmsElement.Connections` would be null or empty instead of containing the expected connections.

### 1.2.0.1

#### Breaking Change - Monitors now require includeCurrentValues parameter [ID 45095]

The `StartValueMonitor` methods on `IDmsStandaloneParameter`, `IDmsColumn` (cell), `IDmsColumn` (column), and `IDmsTable` now require an explicit `includeCurrentValues` boolean parameter.

Previously, behavior was inconsistent: some monitors (e.g., on a table cell) included current values by default, while others (e.g., on a complete table) did not. This parameter makes the behavior explicit and consistent across all value monitor types.

> [!IMPORTANT]
> This is a **breaking change**. Existing code calling `StartValueMonitor` without the `includeCurrentValues` argument will no longer compile and must be updated.

Pass `true` to receive the current parameter value immediately when the monitor starts, or `false` to only receive future changes.

> [!NOTE]
> When `includeCurrentValues` is set to `true` and the monitored table is a **partial table**, only the first page of the table will be included in the initial data. Changes to other pages will still trigger the `onChange` callback, but those pages will not be part of the initial snapshot.

Example usage for a table cell:

```csharp
IDmsElement element = dms.GetElement("MyElement");
var column = element.GetTable(1000).GetColumn<string>(1002);

void OnChange(CellValueChange<string> change)
{
    Log($"Cell changed to: {change.Value}");
}

column.StartValueMonitor("primaryKey", protocol, OnChange, includeCurrentValues: true);
```
