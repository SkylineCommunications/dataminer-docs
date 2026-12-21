---
uid: NT_SET_ROW
---

# NT_SET_ROW (225)

Sets the data of the specified row to the specified values.

> [!NOTE]
> Rather than calling `NotifyProtocol(225, ...)` directly, we recommend using [SLProtocol.SetRow](xref:Skyline.DataMiner.Scripting.SLProtocol.SetRow*).

## Parameters

Performing a set on the **local element**:

```csharp
object[] rowDetails = new object[] { 1000, "Row 5" };
object[] rowData = new object[] { null, 4, "Main" };
object result = protocol.NotifyProtocol(225, rowDetails, rowData);

if (result != null)
{
    object[] res = (object[])result;

    // ...
}
else
{
    // ...
}
```

- rowDetails (object[]): The details specifying the row:
  - rowDetails[0]: table ID.
  - rowDetails[1]: (string) primary key.
  - rowDetails[2]: (DateTime) timestamp (optional).
  - rowDetails[3]: (bool) enableCellActions: When set to true, protocol.Clear and protocol.Leave can be used as cell values, which will clear or preserve the cell content, respectively. (Optional, default: false.)
- rowData (object[]): The row data to set. In order to preserve the value of a cell, provide a null reference for that cell.

Performing a set on a **remote element**:

```csharp
int dmaId = protocol.DataMinerID;
int elementId = protocol.ElementID;
int tableId = 6000;
string primaryKey = "1";
object[] rowDetails = new object[] { dmaId, elementId, tableId, primaryKey };

object[] rowData = new object[] { null, "test" };
object[] result = (object[])protocol.NotifyDataMiner(225 /*NT_SET_ROW*/, rowDetails, rowData);
```

- rowDetails (object[]): The details specifying the row.
  - rowDetails[0]: (int) DataMiner Agent ID.
  - rowDetails[1]: (string) element ID.
  - rowDetails[2]: (int) table parameter ID.
  - rowDetails[3]: (string) primary key.
- rowData (object[]): The row data to set. In order to preserve the value of a cell, provide a null reference for that cell.

## Return Value

- (object): In case the call was executed, an object[] is returned. The length of this array equals the length of the rowData array.

## Remarks

- The SLProtocol interface defines a wrapper method "SetRow" for this call. See [SLProtocol.SetRow](xref:Skyline.DataMiner.Scripting.SLProtocol.SetRow(System.Int32,System.Int32,System.Object)) method.
- On a table with the *AutoAdd* option with a key that does not exist yet, NT_SET_ROW (225) will ignore protocol.Leave and protocol.Clear values. The "use clear and leave" flag must be set to true.<!-- RN 19707 -->

## Executing NT_SET_ROW from outside the element

When NT_SET_ROW is executed on an element from outside that element (e.g., from an automation script using `IDmsTable.SetRow`, from another element using `protocol.NotifyDataMiner`, or via an SLNet `SetDataMinerInfoMessage`), the QActions triggered by the row update (e.g., a QAction with `row="true"` on the table) are executed immediately as part of the set. They are **not** queued until the QAction currently running on the main protocol thread has finished. As a result, these QActions can run in parallel with other QActions of the element.

To avoid this:

- Instead of setting the row from outside the element, set a standalone parameter in the connector of which the value contains all information needed to perform the update (e.g., the primary key and the row data, serialized as JSON), and let the QAction triggered by that parameter perform the row update. This way, the update is processed by the connector itself, and the external code is no longer coupled to the table implementation of the connector.

- If the row has to be set directly, make sure the QActions that access the same table can handle concurrent execution: only update the rows or cells that changed (e.g., using `SetRow` or `SetParameterIndexByKey`) instead of writing back a full copy of the table using `FillArray`, and avoid read-modify-write sequences (e.g., `GetRow` → modify → `SetRow`) unless you implement your own synchronization.
