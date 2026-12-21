---
uid: NT_ADD_ROW
---

# NT_ADD_ROW (149)

Adds a row to a table.

> [!NOTE]
> Rather than calling `NotifyProtocol(149, ...)` directly, we recommend using [SLProtocol.AddRow](xref:Skyline.DataMiner.Scripting.SLProtocol.AddRow(System.Int32,System.Object[])).

## Parameters

Adding a row to the **local element**:

```csharp
int tableID = 1000;
string primaryKey = "Row 1";

int rowPosition = (int)protocol.NotifyProtocol(149 /*NT_ADD_ROW*/, tableID, primaryKey);
```

- tableID (int): ID of the table parameter.
- primaryKey (string): Primary key of the row that needs to be added.

Adding a row to a **remote element**:

```csharp
uint dmaId = (uint)protocol.DataMinerID;
uint elementId = (uint)protocol.ElementID;
uint tableId = 6000;
uint[] ids = new uint[] { dmaId, elementId, tableId };
object[] rowData = new object[] { "Row 2", 100 };

int result = (int)protocol.NotifyDataMiner(149, ids, rowData);
```

- ids (uint[])
  - ids[0]: DataMiner Agent ID
  - ids[1]: Element ID
  - ids[2]: Parameter ID
- rowData (object[]): The row data.

## Return Value

- (int): The 1-based internal position of the row in the table.

## Remarks

- When no value is provided for a cell with NT_ADD_ROW (149), the cell will be set to *Not initialized*.<!-- RN 19707 -->
- To add a row with a specific timestamp:

  ```csharp
  int tableID = 1000;
  object rowData = new object[] { "Key 200", "S", "20.20" };
  DateTime timeStamp = DateTime.Now - TimeSpan.FromDays(2);
  
  protocol.NotifyProtocol(149 /* NT_ADD_ROW */, tableId, new object[] { rowData, timeStamp });
  ```

## Executing NT_ADD_ROW from outside the element

When NT_ADD_ROW is executed on an element from outside that element (e.g., from an automation script using `IDmsTable.AddRow`, from another element using `protocol.NotifyDataMiner`, or via an SLNet `SetDataMinerInfoMessage`), the QActions triggered by the row addition (e.g., a QAction with `row="true"` on the table) are executed immediately as part of the call. They are **not** queued until the QAction currently running on the main protocol thread has finished. As a result, these QActions can run in parallel with other QActions of the element.

To avoid this:

- Instead of adding the row from outside the element, set a standalone parameter in the connector of which the value contains all information needed to add the row (e.g., the primary key and the row data, serialized as JSON), and let the QAction triggered by that parameter add the row. This way, the row addition is processed by the connector itself, and the external code is no longer coupled to the table implementation of the connector.

- If the row has to be added directly, make sure the QActions that access the same table can handle concurrent execution: only update the rows or cells that changed instead of writing back a full copy of the table using `FillArray`, and avoid read-modify-write sequences unless you implement your own synchronization.

## See also

- [AddRow(Int32, Object[])](xref:Skyline.DataMiner.Scripting.SLProtocol.AddRow(System.Int32,System.Object[]))
