This page provides a guide to using the `RecordsService` sub-service in **easy-acumatica**. You’ll learn how to access it via the `AcumaticaClient`, explore its create, update, and retrieval methods, and see examples for any top-level entity.

---

## 1. Accessing the Sub-Service

Instantiate your `AcumaticaClient` (auto-logs in) and grab the `.records` property:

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

*No separate import needed — `records` is exposed on the client.*

---

## 2. Available Methods

| Method                    | Signature                                                                                        | Description                                                                                                  |
| ------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `create_record`           | `(api_version: str, entity: str, record: dict⎮RecordBuilder, options: QueryOptions=None) -> Any` | Create a new record via `PUT /entity/Default/{version}/{entity}`; supports `$expand`/`$select`/`$custom`.    |
| `update_record`           | `(api_version: str, entity: str, record: dict⎮RecordBuilder, options: QueryOptions=None) -> Any` | Update existing record(s) (`PUT …/{entity}` with `If-Match`); optional OData params (`$filter`, `$expand`…). |
| `get_record_by_key_field` | `(api_version, entity, key: str, value: str, options: QueryOptions=None) -> dict`                | Retrieve one record by its first key field; no `$filter` allowed (use `get_records_by_filter`).              |
| `get_records_by_filter`   | `(api_version, entity, options: QueryOptions) -> list[dict]`                                     | Query multiple records by `$filter`; requires `options.filter`.                                              |
| `get_record_by_id`        | `(api_version, entity, id: str, options: QueryOptions=None) -> dict`                             | Retrieve one record by its `ID` field; no `$filter` allowed.                                                 |

---

## 3. Core Parameters

* **api\_version** (`str`): Contract endpoint version, e.g. `"24.200.001"`.
* **entity** (`str`): Top-level entity name, e.g. `"Customer"`.
* **record** (`dict` or `RecordBuilder`): Payload containing key fields or full data.
* **options** (`QueryOptions`, optional): `$filter`, `$expand`, `$select`, `$custom`, etc.

---

## 4. Usage Examples

### 4.1 Creating a Customer Record

```python
from easy_acumatica.models.record_builder import RecordBuilder

# Build payload
draft = (
    RecordBuilder()
    .field("CustomerID", "JOHNGOOD")
    .field("CustomerName", "John Good")
    .field("CustomerClass", "DEFAULT")
    .link("MainContact")
        .field("Email", "demo@gmail.com")
        .root()
)

# Create record
created = service.create_record(
    api_version = "24.200.001",
    entity = "Customer",
    record = draft,
    options = None  # or QueryOptions(expand=["MainContact"])
)
print(created)
```

### 4.2 Updating an Existing Record

```python
from easy_acumatica.models.filter_builder import QueryOptions, Filter

# Patch payload
draft = {"Description": {"value": "Updated Desc"}}
updated = service.update_record(
    api_version = "24.200.001",
    entity = "StockItem",
    record = draft,
    options = QueryOptions(filter=Filter().eq("InventoryID", "ITEM001"))
)
print(updated)
```

### 4.3 Retrieving by Key Field

```python
rec = service.get_record_by_key_field(
    "24.200.001", "SalesOrder", "OrderType", "SO"
)
print(rec)
```

### 4.4 Querying Multiple Records

```python
from easy_acumatica.models.filter_builder import QueryOptions, Filter

flt = Filter().eq("Status", "Open")
opts = QueryOptions(filter=flt, select=["OrderNbr","Status"], top=5)
results = service.get_records_by_filter("24.200.001", "SalesOrder", opts)
for r in results:
    print(r['OrderNbr'], r['Status'])
```

### 4.5 Retrieving by ID

```python
single = service.get_record_by_id(
    "24.200.001", "Customer", "000123"
)
print(single)
```