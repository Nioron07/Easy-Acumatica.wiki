This guide covers the `ItemWarehouseBuilder`, which is your primary tool for creating the JSON payload needed to update `ItemWarehouse` records with the `InventoryService`.

## **1. Importing the ItemWarehouseBuilder**

To get started, import the `ItemWarehouseBuilder` from the models directory.

```python
from easy_acumatica.models.item_warehouse_builder import ItemWarehouseBuilder
```

## **2. Understanding the Builder's Purpose**

When you send data to Acumatica's contract-based API, each field must be wrapped in a specific JSON structure, such as `{"value": ...}`. The `ItemWarehouseBuilder` handles this formatting for you automatically, allowing you to construct a valid payload for updating an item's settings at a specific warehouse.

## **3. ItemWarehouseBuilder Methods**

The following table summarizes the primary methods available in the `ItemWarehouseBuilder`.

| Method | Description | Parameters |
| :--- | :--- | :--- |
| **`.set()`** | Sets any top-level field on the item-warehouse record. | `field` (str), `value` (Any) |
| **`.inventory_id()`** | **(Required)** Sets the `InventoryID` to identify the item. | `id` (str) |
| **`.warehouse_id()`** | **(Required)** Sets the `WarehouseID` to identify the warehouse. | `id` (str) |
| **`.override()`** | Sets an override flag for a setting (e.g., Replenishment). | `field` (str), `value` (bool) |
| **`.to_body()`** | Constructs the final JSON payload. | (None) |

## **4. Building an Item-Warehouse Payload**

To update an item's warehouse details, you must specify both the `InventoryID` and the `WarehouseID`.

### **Overriding Settings**

A common use case is to override default replenishment or other settings. The `.override()` method simplifies this by automatically prefixing the field name with "Override".

**Example: Building a payload to update replenishment settings**

```python
# Create a builder instance to update a specific item-warehouse record
item_warehouse_payload = (
    ItemWarehouseBuilder()
    .inventory_id("ITEM001")
    .warehouse_id("MAIN")
    .override("Replenishment", True) # Sets the 'OverrideReplenishment' field
    .set("ReplenishmentSource", "Purchase")
    .set("PreferredVendor", "VENDOR01")
)
```

## **5. Generating the Final JSON Body**

Once you have set all the required fields, call the `.to_body()` method to generate the final dictionary. This dictionary is formatted correctly and is ready to be sent as the JSON body in your API request.

```python
# 1. Build the payload
item_warehouse_payload = (
    ItemWarehouseBuilder()
    .inventory_id("ITEM001")
    .warehouse_id("MAIN")
    .override("Replenishment", True)
    .set("ReplenishmentSource", "Purchase")
)

# 2. Get the final dictionary
json_body = item_warehouse_payload.to_body()

# The json_body will look like this:
# {
#     "InventoryID": {"value": "ITEM001"},
#     "WarehouseID": {"value": "MAIN"},
#     "OverrideReplenishment": {"value": True},
#     "ReplenishmentSource": {"value": "Purchase"}
# }
```

## **6. Complete Example with InventoryService**

Here is a complete example of how to use the `ItemWarehouseBuilder` to update an item's warehouse-specific details.

```python
from easy_acumatica.models.item_warehouse_builder import ItemWarehouseBuilder

# 1. Build the item-warehouse payload
details_to_update = (
    ItemWarehouseBuilder()
    .inventory_id("ITEM001")
    .warehouse_id("MAIN")
    .set("IsAValuationMethod", "Standard")
    .set("StdCost", 15.50)
)

# 2. Use the payload with the InventoryService to update the record
try:
    updated_details = client.inventory.update_item_warehouse_details(
        "24.200.001",
        builder=details_to_update
    )
    print(f"Successfully updated warehouse details for item: {updated_details['InventoryID']['value']}")
except Exception as e:
    print(f"Failed to update item warehouse details: {e}")
```