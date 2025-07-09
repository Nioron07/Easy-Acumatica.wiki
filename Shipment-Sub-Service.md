This page covers the `ShipmentsService`, which is your primary tool for interacting with `Shipment` records and their related actions.

## **1. Understanding the Service's Purpose**

The `ShipmentsService` allows you to manage the shipment lifecycle. You can use it to retrieve, create, and update shipments, as well as execute specific actions like confirming a shipment or preparing an invoice from it.

## **2. Importing Helpers**

Before you start, import the necessary builders for creating shipment payloads and queries.

```python
from easy_acumatica.models.shipment_builder import ShipmentBuilder
from easy_acumatica.models.query_builder import QueryOptions
from easy_acumatica.models.filter_builder import F
```

## **3. ShipmentsService Methods**

The following table summarizes the primary methods available in the `ShipmentsService`.

| Method | Description | Key Parameters |
| :--- | :--- | :--- |
| **`.get_shipments()`** | Retrieves a list of shipments. | `api_version`, `options` |
| **`.create_shipment()`** | Creates a new shipment. | `api_version`, `builder` |
| **`.update_shipment()`** | Updates an existing shipment. | `api_version`, `builder` |
| **`.confirm_shipment()`** | Executes the 'ConfirmShipment' action. | `api_version`, `shipment_nbr` |
| **`.prepare_invoice()`** | Executes the 'PrepareInvoice' action. | `api_version`, `shipment_nbr` |

## **4. Retrieving, Creating, and Updating Shipments**

### **`get_shipments(api_version, options)`**

This method retrieves a list of shipments. Use `QueryOptions` to filter, select, and expand the results.

**Example: Get all 'Confirmed' shipments**

```python
from easy_acumatica.models.query_builder import QueryOptions
from easy_acumatica.models.filter_builder import F

# 1. Create a filter for confirmed shipments
opts = QueryOptions(
    filter=F.Status == "Confirmed",
    select="ShipmentNbr,CustomerID,WarehouseID,ShipmentDate",
    expand="Customer"
)

# 2. Fetch the shipments
confirmed_shipments = client.shipments.get_shipments("24.200.001", options=opts)
for shipment in confirmed_shipments:
    print(f"Shipment: {shipment['ShipmentNbr']['value']}, Customer: {shipment['CustomerID']['value']}")
```

### **`create_shipment(api_version, builder, ...)`**

Creates a new shipment using a `ShipmentBuilder` instance. This is typically used for creating shipments that are not generated directly from a sales order.

**Example: Create a new shipment**

```python
from easy_acumatica.models.shipment_builder import ShipmentBuilder

# 1. Build the shipment payload
shipment_payload = (
    ShipmentBuilder()
    .customer_id("ABCCORP")
    .warehouse_id("MAIN")
    .add_detail(inventory_id="ITEM01", quantity=10)
    .add_order(order_type="SO", order_nbr="SO005555")
)

# 2. Create the shipment
new_shipment = client.shipments.create_shipment("24.200.001", builder=shipment_payload)
print(f"Created Shipment: {new_shipment['ShipmentNbr']['value']}")
```

### **`update_shipment(api_version, builder, ...)`**

Updates an existing shipment. You must include the `ShipmentNbr` in the builder to identify the record.

**Example: Add a package to an existing shipment**

```python
# 1. Build the update payload
update_payload = (
    ShipmentBuilder()
    .shipment_nbr("SH001234") # The shipment to update
    .add_package(box_id="LARGEBOX", weight=25.5, declared_value=500.0)
)

# 2. Update the shipment
updated_shipment = client.shipments.update_shipment("24.200.001", builder=update_payload)
```

## **5. Executing Actions**

The service provides helpers to execute common actions on shipments.

### **`confirm_shipment(api_version, shipment_nbr)`**

Triggers the `ConfirmShipment` action for a specific shipment.

```python
client.shipments.confirm_shipment(
    "24.200.001",
    shipment_nbr="SH001234"
)
print("Shipment confirmed successfully.")
```

### **`prepare_invoice(api_version, shipment_nbr)`**

Executes the `PrepareInvoice` action, which generates an invoice from the shipment.

```python
client.shipments.prepare_invoice(
    "24.200.001",
    shipment_nbr="SH001234"
)
print("Invoice preparation process initiated.")
```