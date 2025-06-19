This page documents the `InquiriesService` sub-service in **easy-acumatica**, which provides two ways to run Acumatica Generic Inquiries:

---

## 1. Accessing the Sub-Service

After instantiating `AcumaticaClient`, use its `.inquiries` property:

```python
from easy_acumatica import AcumaticaClient

client = AcumaticaClient(...)
inq_svc = client.inquiries
```

No additional import required.

---

## 2. Methods

| Method                       | Signature                                                                        | Description                                                                                      |
| ---------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `get_data_from_inquiry_form` | `(api_version: str, inquiry: str, opts: InquiryOptions) -> List[Dict[str, Any]]` | Run a contract-based inquiry (`PUT /entity/Default/{ver}/{inquiry}`) with JSON body from `opts`. |
| `execute_generic_inquiry`    | `(inquiry_title: str, opts: QueryOptions=None) -> Any`                           | Run an OData GI (`GET /t/{tenant}/api/odata/gi/{title}`) with OData params from `opts`.          |

---

## 3. `get_data_from_inquiry_form`

1. **URL**: `/entity/Default/{api_version}/{inquiry}`
2. **HTTP Method**: `PUT`
3. **Query Params**: from `opts.to_query_params()` (e.g. `$expand=Results`)
4. **JSON Body**: from `opts.to_body()`
5. **Returns**: JSON array or object (usually the `Results` array)

### Example

```python
from easy_acumatica.models.inquiry_builder import InquiryOptions

opts = (
    InquiryOptions()
    .param("InventoryID", "SIMCARD")
    .param("WarehouseID", "YOGI")
    .expand("Results")
)
rows = inq_svc.get_data_from_inquiry_form(
    "24.200.001",
    "InventorySummaryInquiry",
    opts
)
for row in rows:
    print(row["InventoryID"], row["AvailableQty"])
```

---

## 4. `execute_generic_inquiry`

1. **URL**: `/t/{tenant}/api/odata/gi/{inquiry_title}`
2. **HTTP Method**: `GET`
3. **Query Params**: from `opts.to_params()`, or none if `opts` is `None`.
4. **Auth**: Basic (username/password) on the OData call.
5. **Returns**: Parsed JSON (often contains a `value` list).

### Example

```python
from easy_acumatica.models.filters import Filter, QueryOptions

qopts = QueryOptions(filter=Filter().eq("Status", "Active"), top=10)
data = inq_svc.execute_generic_inquiry("CustomerListInquiry", qopts)
for item in data.get("value", []):
    print(item["InventoryID"])
```

---

## 5. Error Handling

Both methods call `_raise_with_detail(resp)` after the request. On non-2xx status codes, this throws a `RuntimeError` (with details parsed from the response) and preserves the original HTTPError as `__cause__`.
