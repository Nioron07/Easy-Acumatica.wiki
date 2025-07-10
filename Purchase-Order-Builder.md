This guide covers the `PurchaseOrderBuilder`, which is your primary tool for creating the JSON payload needed to create `PurchaseOrder` records with the `PurchaseOrdersService`.

## **1. Importing the PurchaseOrderBuilder**

To get started, import the `PurchaseOrderBuilder` from the models directory.

```python
from easy_acumatica.models.purchase_order_builder import PurchaseOrderBuilder
```

## **2. Understanding the Builder's Purpose**

When you send data to Acumatica's contract-based API, each field must be wrapped in a specific JSON structure, such as `{"value": ...}`. The `PurchaseOrderBuilder` handles this formatting for you automatically, allowing you to construct a valid payload for a new purchase order using a fluent, chainable interface.

## **3. PurchaseOrderBuilder Methods**

The following table summarizes the primary methods available in the `PurchaseOrderBuilder`.

| Method | Description | Parameters |
| :--- | :--- | :--- |
| **`.set()`** | Sets any top-level field on the purchase order. | `field` (str), `value` (Any) |
| **`.vendor_id()`** | **(Required)** Sets the `VendorID`. | `id` (str) |
| **`.location()`** | Shortcut for setting the `Location`. | `location` (str) |
| **`.hold()`** | Shortcut for setting the `Hold` status. | `hold` (bool) |
| **`.add_detail()`**| Adds a detail line to the purchase order. | `**kwargs` |
| **`.to_body()`** | Constructs the final JSON payload for the request. | (None) |

## **4. Building a Purchase Order Payload**

You can set top-level fields using the generic `.set()` method or one of the convenient shortcut methods.

### **Adding Detail Lines**

The `.add_detail()` method allows you to add line items to the purchase order using keyword arguments. You can chain this method to add multiple lines.

**Example: Building a complete purchase order**

```python
# 1. Create a builder instance
po_payload = (
    PurchaseOrderBuilder()
    .set("OrderType", "Normal")
    .vendor_id("VEND001")
    .location("MAIN")
    .hold(False)
    .set("Description", "Office supply restock")
    .add_detail(inventory_id="PENS", order_qty=100, unit_cost=0.50)
    .add_detail(inventory_id="NOTEBOOKS", order_qty=50, unit_cost=1.25)
)
```

## **5. Generating the Final JSON Body**

Once you have set all the required fields, call the `.to_body()` method to generate the final dictionary.

```python
# 1. Build the purchase order
po_payload = (
    PurchaseOrderBuilder()
    .set("OrderType", "Normal")
    .vendor_id("VEND001")
    .add_detail(inventory_id="PENS", order_qty=10)
)

# 2. Get the final dictionary
json_body = po_payload.to_body()

# The json_body will look like this:
# {
#     "OrderType": {"value": "Normal"},
#     "VendorID": {"value": "VEND001"},
#     "Details": [
#         {
#             "InventoryID": {"value": "PENS"},
#             "OrderQty": {"value": 10}
#         }
#     ]
# }
```

## **6. Complete Example with PurchaseOrdersService**

Here is a complete example of how to use the `PurchaseOrderBuilder` to create a new purchase order.

```python
from easy_acumatica.models.purchase_order_builder import PurchaseOrderBuilder

# 1. Build the purchase order payload
po_to_create = (
    PurchaseOrderBuilder()
    .set("OrderType", "Normal")
    .vendor_id("VEND002")
    .set("Description", "New equipment purchase")
    .add_detail(
        inventory_id="LAPTOP-PRO",
        order_qty=5,
        unit_cost=1200.00
    )
)

# 2. Use the payload with the PurchaseOrdersService to create the record
try:
    new_po = client.purchase_orders.create_purchase_order(
        "24.200.001",
        builder=po_to_create
    )
    print(f"Successfully created purchase order: {new_po['OrderNbr']['value']}")
except Exception as e:
    print(f"Failed to create purchase order: {e}")
```