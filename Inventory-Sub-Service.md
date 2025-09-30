This guide covers the `InventoryService`, which is your primary tool for interacting with inventory-related records and actions through the contract-based API.

## **1. Understanding the Service's Purpose**

The `InventoryService` provides methods for managing inventory transactions, such as creating and releasing inventory issues. It also includes helpers for querying inventory levels and updating warehouse-specific item details.

## **2. Importing Helpers**

Before you start, import the necessary builders for creating payloads.

```python
from easy_acumatica.models.inventory_issue_builder import InventoryIssueBuilder
from easy_acumatica.models.item_warehouse_builder import ItemWarehouseBuilder
from easy_acumatica.models.inquiry_builder import InquiryBuilder
```

## **3. InventoryService Methods**

The following table summarizes the primary methods available in the `InventoryService`.

| Method | Description | Key Parameters |
| :--- | :--- | :--- |
| **`.create_inventory_issue()`** | Creates a new inventory issue record. | `api_version`, `builder` |
| **`.release_inventory_issue()`** | Releases an existing inventory issue. Polls for completion. | `api_version`, `reference_nbr` |
| **`.get_inventory_quantity_available()`** | Retrieves quantity information for an item. | `api_version`, `inventory_id`, `last_modified_date_time` |
| **`.get_inventory_summary()`** | Retrieves summary information for an item. | `api_version`, `inventory_id` |
| **`.update_item_warehouse_details()`** | Updates warehouse-specific settings for an item. | `api_version`, `builder` |

## **4. Creating and Releasing Inventory Issues**

A common workflow is to first create an inventory issue and then release it.

### **`create_inventory_issue(api_version, builder)`**

This method creates a new inventory issue record. You must provide an `InventoryIssueBuilder` instance containing the transaction details.

**Example: Create a new inventory issue**

```python
from easy_acumatica.models.inventory_issue_builder import InventoryIssueBuilder

# 1. Build the inventory issue payload
issue_payload = (
    InventoryIssueBuilder()
    .set("Description", "Issue for project materials")
    .add_detail(
        inventory_id="RAW-MAT-01",
        warehouse="MAIN",
        quantity=10,
        uom="EACH"
    )
)

# 2. Use the payload to create the record
try:
    new_issue = client.inventory.create_inventory_issue("24.200.001", issue_payload)
    issue_ref_nbr = new_issue['ReferenceNbr']['value']
    print(f"Successfully created inventory issue: {issue_ref_nbr}")
except Exception as e:
    print(f"Failed to create inventory issue: {e}")
```

### **`release_inventory_issue(api_version, reference_nbr, ...)`**

This method invokes the `ReleaseInventoryIssue` action on an existing inventory issue. This is a long-running action, so the method handles the polling necessary to wait for completion.

**Example: Release the previously created issue**

```python
# The reference number from the created issue
issue_ref_nbr = "004683" 

try:
    # This will block until the release is complete or it times out
    client.inventory.release_inventory_issue(
        "24.200.001",
        reference_nbr=issue_ref_nbr
    )
    print(f"Successfully released inventory issue: {issue_ref_nbr}")
except Exception as e:
    print(f"Failed to release inventory issue: {e}")
```

## **5. Inventory Inquiries**

The service includes helpers to query common inventory-related inquiry forms. These methods use the `InquiryBuilder` to construct the request.

### **`get_inventory_quantity_available(api_version, inventory_id, ...)`**

Retrieves quantity information for a specific item.

```python
try:
    # Fetch quantity data for a specific item
    quantity_data = client.inventory.get_inventory_quantity_available(
        "24.200.001",
        inventory_id="MYITEM",
        last_modified_date_time="2023-01-01T00:00:00"
    )
    for row in quantity_data:
        print(f"Warehouse: {row['Warehouse']['value']}, Qty Available: {row['QtyAvailable']['value']}")
except Exception as e:
    print(f"Failed to get quantity data: {e}")
```

### **`get_inventory_summary(api_version, inventory_id)`**

Retrieves summary information for a specific item across all warehouses.

```python
try:
    # Fetch summary data for a specific item
    summary_data = client.inventory.get_inventory_summary("24.200.001", "MYITEM")
    for row in summary_data:
        print(f"Warehouse: {row['Warehouse']['value']}, Qty On Hand: {row['QtyOnHand']['value']}")
except Exception as e:
    print(f"Failed to get summary data: {e}")
```

## **6. Updating Item Warehouse Details**

### **`update_item_warehouse_details(api_version, builder)`**

This method allows you to update settings for an item at a specific warehouse, such as replenishment settings or default GL accounts.

**Example: Update the default issue-from location for an item**

```python
from easy_acumatica.models.item_warehouse_builder import ItemWarehouseBuilder

# 1. Build the update payload
item_warehouse_payload = (
    ItemWarehouseBuilder()
    .inventory_id("MYITEM")
    .warehouse("MAIN")
    .set("DefaultIssueFrom", "RECEIVING") # Set the new default location
)

# 2. Use the payload to update the record
try:
    updated_details = client.inventory.update_item_warehouse_details(
        "24.200.001",
        builder=item_warehouse_payload
    )
    print(f"Successfully updated warehouse details for item: {updated_details['InventoryID']['value']}")
except Exception as e:
    print(f"Failed to update item warehouse details: {e}")
```