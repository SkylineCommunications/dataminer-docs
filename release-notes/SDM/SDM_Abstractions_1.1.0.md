---
uid: SDM_Abstractions_1.1.0
description: "Learn about SDM Abstractions 1.1.0 partial read support for selecting and retrieving only the fields required by a read operation."
---

# SDM Abstractions 1.1.0

## New features

### Partial read support [ID 47260]

Developers can now use `IPartialQuery<T>` to select only the fields required by a read operation instead of retrieving complete objects.

The selected fields are returned in a strongly typed `IPartialObject<T>`, with access methods for regular fields and collection fields. Partial queries support filtering, ordering, limiting, middleware, paging, and in-memory execution.

Field selections are immutable once passed to a query. The implementation preserves type information during field selection and projects values without reflection.
