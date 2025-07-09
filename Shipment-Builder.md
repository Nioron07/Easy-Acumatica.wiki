This guide covers the `ShipmentBuilder`, which is your primary tool for creating the JSON payload needed to create or update `Shipment` records with the `ShipmentsService`.

## **1. Importing the ShipmentBuilder**

To get started, import the `ShipmentBuilder` from the models directory.

```python
from easy_acumatica.models.shipment_builder import ShipmentBuilder
```

## **2. Understanding the Builder's Purpose**

When you send data to Acumatica's contract-based API, each field must be wrapped in a specific JSON structure, such as `{"value": ...}`. The `ShipmentBuilder` handles this formatting for you automatically, allowing you to construct a valid shipment payload using a fluent, chainable interface.

## **3. ShipmentBuilder Methods**

The following table summarizes the primary methods available in the `ShipmentBuilder`.

| Method | Description | Parameters |
| :--- | :--- | :--- |
| **`.set()`** | Sets any top-level field on the shipment. | `field` (str), `value` (Any) |
| **`.type()`** | Shortcut for setting the `Type`. | `type` (str) |
| **`.customer_id()`** | Shortcut for setting the `CustomerID`. | `id` (str) |
| **`.warehouse_id()`** | Shortcut for setting the `WarehouseID`. | `id` (str) |
| **`.shipment_date()`** | Shortcut for setting the `ShipmentDate`. | `date` (str) |
| **`.add_detail()`**| Adds a detail line to the shipment. | `**kwargs` (e.g., `inventory_id="...", quantity=1`) |
| **`.add_package()`**| Adds a package to the shipment. | `**kwargs` (e.g., `box_id="...", weight=10.5`) |
| **`.to_body()`** | Constructs the final JSON payload. | (None) |

## **4. Building a Shipment Payload**

You can set top-level fields using the generic `.set()` method or one of the convenient shortcut methods.

### **Adding Detail and Package Lines**

The `.add_detail()` and `.add_package()` methods allow you to add items and packages to the shipment by passing keyword arguments for each column in the line.

**Example: Building a complete shipment**

```python
# 1. Create a builder instance
shipment_payload = (
    ShipmentBuilder()
    .type("Shipment")
    .customer_id("CUST001")
    .warehouse_id("MAIN")
    .shipment_date("2023-10-27T00:00:00")
    .add_detail(
        InventoryID="ITEM01",
        Quantity=5
    )
    .add_package(
        BoxID="MEDIUMBOX",
        Weight=15.2,
        DeclaredValue=250.00
    )
)
```

## **5. Generating the Final JSON Body**

Once you have set all the required fields, call the `.to_body()` method to generate the final dictionary. This dictionary is formatted correctly and is ready to be sent as the JSON body in your API request.

```python
# 1. Build the shipment
shipment_payload = (
    ShipmentBuilder()
    .type("Shipment")
    .customer_id("CUST001")
    .add_detail(InventoryID="ITEM01", Quantity=5)
    .add_package(BoxID="MEDIUMBOX", Weight=15.2)
)

# 2. Get the final dictionary
json_body = shipment_payload.to_body()

# The json_body will look like this:
# {
#     "Type": {"value": "Shipment"},
#     "CustomerID": {"value": "CUST001"},
#     "Details": [
#         {
#             "InventoryID": {"value": "ITEM01"},
#             "Quantity": {"value": 5}
#         }
#     ],
#     "Packages": [
#         {
#             "BoxID": {"value": "MEDIUMBOX"},
#             "Weight": {"value": 15.2}
#         }
#     ]
# }
```

## **6. Complete Example with ShipmentsService**

Here is a complete example of how to use the `ShipmentBuilder` to create a new shipment.

```python
from easy_acumatica.models.shipment_builder import ShipmentBuilder

# 1. Build the shipment payload
shipment_to_create = (
    ShipmentBuilder()
    .customer_id("CUST002")
    .warehouse_id("WEST")
    .set("ShipVia", "FEDEXG")
    .add_detail(InventoryID="ITEMA", Quantity=2)
    .add_detail(InventoryID="ITEMB", Quantity=1)
    .add_package(BoxID="SMALLBOX", Weight=5.0)
)

# 2. Use the payload with the ShipmentsService to create the record
try:
    new_shipment = client.shipments.create_shipment(
        "24.200.001",
        builder=shipment_to_create
    )
    print(f"Successfully created shipment: {new_shipment['ShipmentNbr']['value']}")
except Exception as e:
    print(f"Failed to create shipment: {e}")
```