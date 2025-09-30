This guide covers the `SalesOrderBuilder`, which is your primary tool for creating the JSON payload needed to create or update `SalesOrder` records with the `SalesOrdersService`.

## **1. Importing the SalesOrderBuilder**

To get started, import the `SalesOrderBuilder` from the models directory.

```python
from easy_acumatica.models.sales_order_builder import SalesOrderBuilder
```

## **2. Understanding the Builder's Purpose**

When you send data to Acumatica's contract-based API, each field must be wrapped in a specific JSON structure, such as `{"value": ...}`. The `SalesOrderBuilder` handles this formatting for you automatically, allowing you to construct a valid sales order payload using a fluent, chainable interface.

## **3. SalesOrderBuilder Methods**

The following table summarizes the primary methods available in the `SalesOrderBuilder`.

| Method | Description | Parameters |
| :--- | :--- | :--- |
| **`.set()`** | Sets any top-level field on the sales order. | `field` (str), `value` (Any) |
| **`.customer_id()`** | Shortcut for setting the `CustomerID`. | `id` (str) |
| **`.order_type()`** | Shortcut for setting the `OrderType`. | `type` (str) |
| **`.order_nbr()`** | Shortcut for setting the `OrderNbr`. **(Required for updates)** | `nbr` (str) |
| **`.hold()`** | Shortcut for setting the `Hold` status. | `hold` (bool) |
| **`.add_detail()`**| Adds a detail line to the sales order. | `**kwargs` (e.g., `inventory_id="...", quantity=1`) |
| **`.add_payment()`**| Adds a payment to the sales order. | `**kwargs` (e.g., `payment_method="...", amount=100.0`) |
| **`.add_tax_detail()`**| Adds a tax detail line to the sales order. | `**kwargs` (e.g., `tax_id="...", taxable_amount=100.0`) |
| **`.to_body()`** | Constructs the final JSON payload. | (None) |

## **4. Building a Sales Order Payload**

You can set top-level fields using the generic `.set()` method or one of the convenient shortcut methods.

### **Adding Detail, Payment, and Tax Lines**

The `.add_detail()`, `.add_payment()`, and `.add_tax_detail()` methods allow you to add complex line items to the sales order by passing keyword arguments.

**Example: Building a complete sales order**

```python
# 1. Create a builder instance
order_payload = (
    SalesOrderBuilder()
    .order_type("SO")
    .customer_id("CUST001")
    .hold(False)
    .add_detail(
        InventoryID="ITEM01",
        OrderQty=2,
        UnitPrice=50.00
    )
    .add_payment(
        PaymentMethod="CC",
        AppliedToOrder=100.00,
        Hold=False
    )
    .add_tax_detail(
        TaxID="STATE",
        TaxableAmount=100.00,
        TaxAmount=8.00
    )
)
```

## **5. Generating the Final JSON Body**

Once you have set all the required fields, call the `.to_body()` method to generate the final dictionary.

```python
# 1. Build the order
order_payload = (
    SalesOrderBuilder()
    .order_type("SO")
    .customer_id("CUST001")
    .add_detail(InventoryID="ITEM01", OrderQty=2)
)

# 2. Get the final dictionary
json_body = order_payload.to_body()

# The json_body will look like this:
# {
#     "OrderType": {"value": "SO"},
#     "CustomerID": {"value": "CUST001"},
#     "Details": [
#         {
#             "InventoryID": {"value": "ITEM01"},
#             "OrderQty": {"value": 2}
#         }
#     ]
# }
```

## **6. Complete Example with SalesOrdersService**

Here is a complete example of how to use the `SalesOrderBuilder` to create a new sales order.

```python
from easy_acumatica.models.sales_order_builder import SalesOrderBuilder

# 1. Build the sales order payload
order_to_create = (
    SalesOrderBuilder()
    .order_type("SO")
    .customer_id("CUST002")
    .set("RequestOn", "2023-11-15T00:00:00")
    .add_detail(InventoryID="ITEMA", OrderQty=10)
    .add_detail(InventoryID="ITEMB", OrderQty=5, UnitPrice=25.0)
)

# 2. Use the payload with the SalesOrdersService to create the record
try:
    new_order = client.sales_orders.create_sales_order(
        "24.200.001",
        builder=order_to_create
    )
    print(f"Successfully created sales order: {new_order['OrderNbr']['value']}")
except Exception as e:
    print(f"Failed to create sales order: {e}")
```