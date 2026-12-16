---
uid: Unit_Testing_Framework
description: "Choose a Unit Testing Framework package for testing DataMiner code with in-memory mocks and supporting models."
---

# Unit Testing Framework

> [!IMPORTANT]
> The linked repositories are currently private and can only be accessed with permission.

The Unit Testing Framework provides in-memory mocks for testing code that uses DataMiner APIs without a running DataMiner System. Choose the package that matches the interfaces used by your code:

- [Protocol](https://github.com/SkylineCommunications/Skyline.DataMiner.Utils.UnitTestingFramework.Protocol/blob/main/README.md) for connector code that uses `SLProtocol` or `SLProtocolExt`.
- [DataMinerSystem.Common](https://github.com/SkylineCommunications/Skyline.DataMiner.Utils.UnitTestingFramework.DataMinerSystem.Common/blob/master/README.md) for code that uses `IDms` and related DataMiner System interfaces.
- [SLNetTypes](https://github.com/SkylineCommunications/Skyline.DataMiner.Utils.UnitTestingFramework.SLNetTypes/blob/master/README.md) for code that sends SLNet messages, including DataMiner Object Models (DOM) interactions.

Add the package you need to your test project, together with a test framework and a reference to the project containing the code under test. Supporting dependencies, such as the [Shared package](https://github.com/SkylineCommunications/Skyline.DataMiner.Utils.UnitTestingFramework.Shared/blob/master/README.md) for protocol definitions and parameter and table models, are restored with the package. Package availability and supported APIs can differ between versions. The examples below use .NET Framework 4.8 and MSTest.

For more detailed technical information, refer to the linked repositories.

Create a fresh mock for each test and arrange only the data the test needs. The Unit Testing Framework simulates selected DataMiner interfaces and behavior, not the entire DataMiner runtime. Use integration tests to verify behavior on a running DataMiner System.

## Testing connector code

The `Skyline.DataMiner.Utils.UnitTestingFramework.Protocol` package provides `SLProtocolMock` for testing connector code. The mock loads *protocol.xml* and stores parameter and table data in memory. Pass its `Object` property to the code under test.

For example, the following production method calculates available capacity from two parameters. The generated `Parameter` identifiers correspond to parameter IDs 800, 801, and 802 in *protocol.xml*:

```csharp
using System;
using Skyline.DataMiner.Scripting;

public static class CapacityCalculator
{
    public static void UpdateAvailableCapacity(SLProtocol protocol)
    {
        double totalCapacity = Convert.ToDouble(protocol.GetParameter(Parameter.totalCapacity_800));
        double usedCapacity = Convert.ToDouble(protocol.GetParameter(Parameter.usedCapacity_801));

        protocol.SetParameter(
            Parameter.availableCapacity_802,
            Math.Max(0.0, totalCapacity - usedCapacity));
    }
}
```

The test below checks both normal use and the lower limit. Each test creates a fresh mock, arranges parameter values, calls the production method, and checks the resulting parameter:

```csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Skyline.DataMiner.Utils.UnitTestingFramework.Protocol;

[TestClass]
public class CapacityCalculatorTests
{
    [TestMethod]
    public void UpdateAvailableCapacity_UsageBelowTotal_StoresRemainingCapacity()
    {
        // Arrange
        var protocolMock = new SLProtocolMock();
        protocolMock.GetParameter(Parameter.totalCapacity_800).Update(100.0);
        protocolMock.GetParameter(Parameter.usedCapacity_801).Update(35.0);

        // Act
        CapacityCalculator.UpdateAvailableCapacity(protocolMock.Object);

        // Assert
        Assert.AreEqual(65.0, protocolMock.GetParameter(Parameter.availableCapacity_802).Value);
    }

    [TestMethod]
    public void UpdateAvailableCapacity_UsageExceedsTotal_StoresZero()
    {
        // Arrange
        var protocolMock = new SLProtocolMock();
        protocolMock.GetParameter(Parameter.totalCapacity_800).Update(100.0);
        protocolMock.GetParameter(Parameter.usedCapacity_801).Update(120.0);

        // Act
        CapacityCalculator.UpdateAvailableCapacity(protocolMock.Object);

        // Assert
        Assert.AreEqual(0.0, protocolMock.GetParameter(Parameter.availableCapacity_802).Value);
    }
}
```

For more information about locating *protocol.xml* and testing tables, see [Using isolation frameworks](xref:Using_isolation_frameworks).

## Testing DataMiner System interfaces

The `Skyline.DataMiner.Utils.UnitTestingFramework.DataMinerSystem.Common` package supports code that uses `IDms` and related interfaces for Agents, elements, parameters, tables, services, and views. Use `DmsMockBuilder` to arrange the objects needed by the test.

In this example, a maintenance service pauses active elements directly assigned to a view. It leaves stopped elements and elements in other views unchanged. The production method depends only on `IDms`:

```csharp
using System;
using Skyline.DataMiner.Core.DataMinerSystem.Common;

public static class MaintenanceService
{
    public static void PauseActiveElements(IDms dms, int viewId)
    {
        if (dms == null)
        {
            throw new ArgumentNullException(nameof(dms));
        }

        foreach (IDmsElement element in dms.GetView(viewId).Elements)
        {
            if (element.State == ElementState.Active)
            {
                element.Pause();
            }
        }
    }
}
```

The test arranges active and stopped elements in the maintenance view and an active element in another view, then checks their states after calling the service. Copy the connector's *protocol.xml* to the test project and configure it to be copied to the output directory. Replace the protocol name with the name defined in that file.

```csharp
using System;
using System.IO;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Skyline.DataMiner.Core.DataMinerSystem.Common;
using Skyline.DataMiner.Utils.UnitTestingFramework.DataMinerSystem.Common;
using Skyline.DataMiner.Utils.UnitTestingFramework.DataMinerSystem.Common.Mocks;

[TestClass]
public class MaintenanceServiceTests
{
    private const int AgentId = 1;
    private const int MaintenanceViewId = 55;
    private const int OtherViewId = 56;
    private const string ProtocolName = "UnitTestingFrameworkUseCases";

    [TestMethod]
    public void PauseActiveElements_MixedStatesAndViews_PausesOnlyActiveElementsInSelectedView()
    {
        // Arrange
        DmsMock dmsMock = new DmsMockBuilder()
            .WithProtocolFile(Path.Combine(AppContext.BaseDirectory, "protocol.xml"))
            .WithView(viewId: MaintenanceViewId, name: "Maintenance")
            .WithView(viewId: OtherViewId, name: "Operations")
            .WithDma(id: AgentId, configure: dma => dma
                .WithElement(id: 33, name: "Active in maintenance", protocolName: ProtocolName,
                    configure: element => element.UnderView(MaintenanceViewId))
                .WithElement(id: 34, name: "Stopped in maintenance", protocolName: ProtocolName,
                    configure: element => element.UnderView(MaintenanceViewId))
                .WithElement(id: 35, name: "Active outside maintenance", protocolName: ProtocolName,
                    configure: element => element.UnderView(OtherViewId)))
            .Build();

        dmsMock.GetElementMock("Stopped in maintenance").State = ElementState.Stopped;
        IDms dms = dmsMock.Object;

        // Act
        MaintenanceService.PauseActiveElements(dms, MaintenanceViewId);

        // Assert
        Assert.AreEqual(ElementState.Paused, dms.GetElement("Active in maintenance").State);
        Assert.AreEqual(ElementState.Stopped, dms.GetElement("Stopped in maintenance").State);
        Assert.AreEqual(ElementState.Active, dms.GetElement("Active outside maintenance").State);
    }
}
```

## Testing SLNet messages

The `Skyline.DataMiner.Utils.UnitTestingFramework.SLNetTypes` package provides `ConnectionMock` for code that sends SLNet messages. You can register handlers to supply the responses required by your test. Only supported or explicitly configured behavior is simulated.

## Testing DOM interactions

To test DOM interactions in automation scripts or GQI ad hoc data sources, use `ConnectionMock` with a cache built by `DomCacheBuilder`. The example below tests a small production service that registers assets by serial number. It returns an existing asset's ID without creating a duplicate or changing the stored display name.

The schema IDs represent a module and definitions provisioned in DataMiner. Use the corresponding IDs from your deployed DOM schema.

```csharp
using System;
using System.Linq;
using Skyline.DataMiner.Net.Apps.DataMinerObjectModel;
using Skyline.DataMiner.Net.Messages.SLDataGateway;
using Skyline.DataMiner.Net.Sections;
using Skyline.DataMiner.Utils.DOM.Builders;
using Skyline.DataMiner.Utils.UnitTestingFramework.SLNetTypes.Dom;

internal static class AssetSchema
{
    internal const string ModuleId = "assets";
    internal static readonly DomDefinitionId DefinitionId =
        new DomDefinitionId(new Guid("bdd40641-1d8d-4490-b2b7-801cbe20856f"));
    internal static readonly SectionDefinitionID SectionId =
        new SectionDefinitionID(new Guid("9ff2ef41-18c7-41b7-932f-b1a05679cf49"));
    internal static readonly FieldDescriptorID SerialNumberId =
        new FieldDescriptorID(new Guid("6bba136a-dcef-4456-9fd5-b360cde95d86"));
    internal static readonly FieldDescriptorID DisplayNameId =
        new FieldDescriptorID(new Guid("51919066-7d91-4932-a0df-e8c3e1a027de"));
}

internal sealed class AssetRegistry
{
    private readonly DomHelper domHelper;

    internal AssetRegistry(DomHelper domHelper)
    {
        this.domHelper = domHelper ?? throw new ArgumentNullException(nameof(domHelper));
    }

    internal Guid Register(string serialNumber, string displayName)
    {
        var filter = new ANDFilterElement<DomInstance>(
            DomInstanceExposers.DomDefinitionId.Equal(AssetSchema.DefinitionId.Id),
            DomInstanceExposers.FieldValues.DomInstanceField(AssetSchema.SerialNumberId)
                .Equal(serialNumber));

        DomInstance existing = domHelper.DomInstances.Read(filter).SingleOrDefault();
        if (existing != null)
        {
            return existing.ID.Id;
        }

        DomInstance asset = new DomInstanceBuilder()
            .WithID(Guid.NewGuid())
            .WithDefinition(AssetSchema.DefinitionId)
            .WithFieldValue(AssetSchema.SectionId, AssetSchema.SerialNumberId, serialNumber)
            .WithFieldValue(AssetSchema.SectionId, AssetSchema.DisplayNameId, displayName)
            .Build();

        return domHelper.DomInstances.Create(asset).ID.Id;
    }
}
```

The test uses `DomCacheBuilder` to arrange the module, section, fields, definition, and existing instance. The `DomHelper` sends its requests through the connection mock, so the test exercises the production service and checks the resulting cache state.

```csharp
using System;
using System.Linq;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Skyline.DataMiner.Net.Apps.DataMinerObjectModel;
using Skyline.DataMiner.Utils.DOM.Builders;
using Skyline.DataMiner.Utils.UnitTestingFramework.SLNetTypes;
using Skyline.DataMiner.Utils.UnitTestingFramework.SLNetTypes.Dom;

[assembly: DoNotParallelize]

[TestClass]
public class AssetRegistryTests
{
    [TestMethod]
    public void Register_ExistingSerialNumber_ReturnsExistingAssetWithoutChanges()
    {
        // Arrange
        Guid existingId = Guid.NewGuid();
        DomInstance existing = new DomInstanceBuilder()
            .WithID(existingId)
            .WithDefinition(AssetSchema.DefinitionId)
            .WithFieldValue(AssetSchema.SectionId, AssetSchema.SerialNumberId, "SN-1001")
            .WithFieldValue(AssetSchema.SectionId, AssetSchema.DisplayNameId, "Original camera")
            .Build();
        var connection = new ConnectionMock();
        DomCache cache = BuildCache(connection, existing);
        var helper = new DomHelper(connection.Object.HandleMessages, AssetSchema.ModuleId);
        var registry = new AssetRegistry(helper);

        // Act
        Guid registeredId = registry.Register("SN-1001", "Replacement name");

        // Assert
        Assert.AreEqual(existingId, registeredId);
        DomInstance stored = cache.ReadDomInstances(AssetSchema.ModuleId).Single();
        Assert.AreEqual(existingId, stored.ID.Id);
        Assert.AreEqual("Original camera",
            stored.Sections.Single().GetFieldValueById(AssetSchema.DisplayNameId).Value.Value);
    }

    private static DomCache BuildCache(ConnectionMock connection, DomInstance existing = null)
    {
        return new DomCacheBuilder()
            .WithModule(AssetSchema.ModuleId, module =>
            {
                module.WithSectionDefinition(() => new SectionDefinitionBuilder()
                    .WithID(AssetSchema.SectionId)
                    .WithName("Asset details")
                    .AddFieldDescriptor(field => field
                        .WithID(AssetSchema.SerialNumberId)
                        .WithName("Serial number")
                        .WithType(typeof(string)))
                    .AddFieldDescriptor(field => field
                        .WithID(AssetSchema.DisplayNameId)
                        .WithName("Display name")
                        .WithType(typeof(string)))
                    .Build());
                module.WithDomDefinition(() => new DomDefinitionBuilder()
                    .WithID(AssetSchema.DefinitionId)
                    .WithName("Asset")
                    .AddSectionDefinitionLink(AssetSchema.SectionId)
                    .Build());

                if (existing != null)
                {
                    module.WithDomInstance(() => existing);
                }
            })
            .AttachTo(connection)
            .Build();
    }
}
```

## Feedback

For feedback about the Unit Testing Framework, contact [The Pioneers](mailto:squad.deploy-the.pioneers@skyline.be).
