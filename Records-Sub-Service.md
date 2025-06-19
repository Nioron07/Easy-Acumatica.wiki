This page documents the `RecordsService` sub-service in **easy-acumatica**, which provides methods to create, update, and retrieve records (including archived ones) using the contract-based REST API.

---

## 1. Accessing the Sub-Service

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

No separate import needed — `records` is exposed on the client.

---

## 2. Available Methods

| Method                    | Signature                                                                                         | Description                                                                                                          |
| ------------------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `create_record`           | `(api_version: str, entity: str, record: dict⎮RecordBuilder, options: QueryOptions=None) -> Any`  | Create a new record; supports `$expand`, `$select`, `$custom`.                                                       |
| `update_record`           | `(api_version: str, entity: str, record: dict⎮RecordBuilder, options: QueryOptions=None) -> Any`  | Update existing records (uses `If-Match` header); supports OData params (`$filter`, `$expand`, …).                   |
| `get_record_by_key_field` | `(api_version: str, entity: str, key: str, value: str, options: QueryOptions=None) -> dict`       | Retrieve a single record by its key field; no `$filter` allowed (use `get_records_by_filter` for filters).           |
| `get_records_by_filter`   | `(api_version: str, entity: str, options: QueryOptions, show_archived: bool=False) -> list[dict]` | Query multiple records by `$filter`; requires `options.filter`, and sets `PX-ApiArchive: SHOW` when `show_archived`. |
| `get_record_by_id`        | `(api_version: str, entity: str, id: str, options: QueryOptions=None) -> dict`                    | Retrieve a single record by its `ID`; no `$filter` allowed.                                                          |

---

## 3. Core Parameters

* **api\_version** (`str`): Contract version, e.g. `"24.200.001"`.
* **entity** (`str`): Top-level entity name, e.g. `"Customer"`.
* **record** (`dict` or `RecordBuilder`): Payload for create/update.
* **options** (`QueryOptions`, optional): `$filter`, `$expand`, `$select`, `$custom`.
* **show\_archived** (`bool`, optional): When `True`, include archived records in filtered queries.

---

## 4. Usage Examples

### 4.1 Creating a Customer

```python
from easy_acumatica.models.record_builder import RecordBuilder

draft = (
    RecordBuilder()
    .field("CustomerID", "JOHNGOOD")
    .field("CustomerName", "John Good")
)
res = service.create_record("24.200.001", "Customer", draft)
print(res)
```

### 4.2 Updating a StockItem

```python
from easy_acumatica.models.filter_builder import QueryOptions, Filter

draft = {"Description": {"value": "New Desc"}}
filter = Filter().eq("InventoryID", "ITEM001")
res = service.update_record(
    "24.200.001", "StockItem", draft,
    options=QueryOptions(filter=filter)
)
print(res)
```

### 4.3 Querying with Filter (including Archived)

```python
from easy_acumatica.models.filter_builder import QueryOptions, Filter

flt = Filter().eq("Status", "Open")
opts = QueryOptions(filter=flt, select=["OrderNbr","Status"], top=5)
results = service.get_records_by_filter(
    "24.200.001", "SalesOrder", opts,
    show_archived=True
)
for r in results:
    print(r['OrderNbr'], r['Status'])
```

### 4.4 Retrieving by ID

```python
rec = service.get_record_by_id("24.200.001", "Customer", "000123")
print(rec)
```
