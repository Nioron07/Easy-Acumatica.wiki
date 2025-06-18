# RecordsService

This page provides a guide to using the `RecordsService` sub-service in **easy-acumatica**. You’ll learn how to access it via the `AcumaticaClient`, explore its create and update methods, and see examples of creating and updating records for any top-level entity.

---

## 1. Accessing the Sub-Service

Instantiate your `AcumaticaClient` (which auto-logs in), then grab the `records` property:

```python
from easy_acumatica import AcumaticaClient

client = AcumaticaClient(
    base_url="https://demo.acumatica.com",
    username="admin",
    password="Pa$$w0rd",
    tenant="Company",
    branch="HQ"
)
service = client.records
```

No separate import is needed for `RecordsService`—it’s exposed on the client.

---

## 2. Available Methods

| Method          | Signature                                                                                                 | Description                                                                                           |
| --------------- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `create_record` | `(api_version: str, entity: str, record: Union[dict,RecordBuilder], options: QueryOptions = None) -> Any` | Create a new record (`PUT /entity/Default/{version}/{entity}`) with optional `$expand`/`$select` etc. |
| `update_record` | `(api_version: str, entity: str, record: Union[dict,RecordBuilder], options: QueryOptions = None) -> Any` | Update existing record(s) (`PUT .../{entity}` with If-Match) and optional OData params.               |

---

## 3. Core Parameters

- \`\` (str): OData endpoint version, e.g. `"24.200.001"`.
- \`\` (str): Top-level entity, e.g. `"Customer"`, `"SalesOrder"`, `"StockItem"`.
- \`\` (dict or `RecordBuilder`): Payload containing key fields plus data.
- \`\` (`QueryOptions`, optional): Allows `$filter`, `$expand`, `$select`, or `$custom` parameters.

---

## 4. Usage Examples

### 4.1 Creating a Customer Record

```python
from easy_acumatica.models.record_builder import RecordBuilder

# Build new customer payload
draft = (
    RecordBuilder()
        .field("CustomerID", "JOHNGOOD")
        .field("CustomerName", "John Good")
        .field("CustomerClass", "DEFAULT")
        .link("MainContact")
            .field("Email", "demo@gmail.com")
            .root()
)

# Create via RecordsService
created = service.create_record(
    api_version="24.200.001",
    entity     ="Customer",
    record     = draft,
    options    = None  # or QueryOptions(expand=["MainContact"])
)
print(created)
```

### 4.2 Updating an Existing Record

```python
# Update a stock item's description
draft = {"Description": {"value": "Updated Desc"}}
updated = service.update_record(
    api_version="24.200.001",
    entity     ="StockItem",
    record     = draft,
    options    = QueryOptions(filter=Filter().eq("InventoryID", "ITEM001"))
)
print(updated)
```

