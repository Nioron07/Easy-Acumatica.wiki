# RecordBuilder & _RecordBase

The `RecordBuilder` (and its internal mix-in `_RecordBase`) offers a fluent, generic way to construct JSON payloads for **any** Acumatica entity—customers, orders, stock items, etc.—without manual nesting or merging.

---

## 1. Importing the Builder

```python
from easy_acumatica.models.record_builder import RecordBuilder
````

## 2. Core Methods from `_RecordBase`

* **`.field(name, value)`** – set a simple data field: wraps as `{ "value": v }`.
* **`.system(name, value)`** – set system-level fields directly (e.g. `NoteID`).
* **`.custom(view, field, value=..., type_="CustomStringField")`** – add UDFs or custom fields under `custom` block.
* **`.link(name)`** – navigate into a linked entity block (e.g. `BillTo`): returns a child builder.
* **`.add_detail(name)`** – append a new line to a detail list (e.g. `OrderLines`): returns builder scoped to that line.
* **`.up()`** / **`.root()`** – traverse back to the parent or top-level builder.
* **`.build(deep=True)`** – produce a deep copy of the internal JSON payload.

## 3. Simple Field & System Examples

```python
# Create a generic builder
rb = RecordBuilder()

# Simple fields
rb.field("CustomerID", "CUST100")  
  .field("CustomerName", "Acme Corp")

# System field (e.g. for update)
rb.system("NoteID", "12345-abcde")

# Final payload
payload = rb.build()
# {
#   "CustomerID": {"value": "CUST100"},
#   "CustomerName": {"value": "Acme Corp"},
#   "NoteID": "12345-abcde"
# }
```

## 4. Linked Entities

To set values on nested screens (e.g. Bill To / Ship To), use `.link()`:

```python
rb = RecordBuilder()
# Enter the BillTo sub-object
rb.link("BillTo")  
  .field("LocationID", "MAIN")  
  .field("AddressLine1", "123 Elm St")
  .up()  # back to root
  .field("CustomerID", "CUST100")
```

## 5. Detail Lines

For entities with table details (e.g. Sales Orders), use `.add_detail()` to append lines:

```python
order = (
    RecordBuilder()
    .field("OrderType", "SO")
    .field("CustomerID", "CUST100")
)

# Add first order line
line1 = order.add_detail("OrderLines")
line1.field("InventoryID", "ABC123").field("Quantity", 5).up()

# Add second line
order.add_detail("OrderLines").field("InventoryID", "XYZ789").field("Quantity", 2)

payload = order.build()
```

## 6. Custom Fields & UDF

To set user-defined fields on specific views:

```python
rb = RecordBuilder()
rb
  .custom("SalesOrderEntry", "UsrPriority", value="High", type_="CustomStringField")
```

## 7. Navigation Helpers

* **`.up()`** – return to parent builder level.
* **`.root()`** – jump to the top-level builder from any depth.

## 8. Shortcut Constructors

`RecordBuilder.for_contact()` pre-sets the `Type` field:

```python
contact_rb = RecordBuilder.for_contact()
contact_rb.field("FirstName", "Jane").field("LastName", "Doe")
payload = contact_rb.build()
```

## 9. Complete Example: Sales Order Creation

```python
from easy_acumatica.models.record_builder import RecordBuilder

order = (
    RecordBuilder()
    .field("OrderType", "SO")
    .field("Branch", "MAIN")
    .field("CustomerID", "CUST100")
    .custom("SalesOrderEntry", "UsrRef", value="REF-001")
)

# Add two lines
order.add_detail("OrderLines").field("InventoryID", "ABC123").field("Quantity", 5).up()
order.add_detail("OrderLines").field("InventoryID", "XYZ789").field("Quantity", 2)

payload = order.build()

new_record = client.records.create_record(
            API_VERSION,
            "SalesOrder",
            payload, # .build() is called within the function
        )
```