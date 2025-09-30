This guide covers the `PurchaseReceiptsService`, which is your primary tool for creating and releasing purchase receipt records through the contract-based API.

## **1. Importing Helpers**

Before you start, import the necessary builders and query helpers. The `PurchaseReceiptsService` methods rely on these to construct payloads and define query parameters.

```python
from easy_acumatica.models.purchase_receipt_builder import PurchaseReceiptBuilder
from easy_acumatica.models.query_builder import QueryOptions
```

## **2. Understanding the Service's Purpose**

The `PurchaseReceiptsService` provides methods for managing purchase receipts. The typical workflow involves two steps:
1.  **Create** a purchase receipt record, which documents the reception of goods from a vendor.
2.  **Release** the purchase receipt, which posts the financial transaction in Acumatica.

## **3. PurchaseReceiptsService Methods**

The following table summarizes the primary methods available in the `PurchaseReceiptsService`.

| Method | Description | Key Parameters |
| :--- | :--- | :--- |
| **`.create()`** | Creates a new purchase receipt record. | `api_version`, `builder`, `options` |
| **`.release_purchase_receipt()`** | Releases an existing purchase receipt to post the transaction. | `api_version`, `id` |

## **4. Creating and Releasing a Purchase Receipt**

The primary workflow is to first create a receipt and then release it.

### **`create(api_version, builder, options)`**

This method creates a new purchase receipt. You must provide a `PurchaseReceiptBuilder` instance containing the receipt's details, such as the vendor and the related purchase order lines.

### **`release_purchase_receipt(api_version, id)`**

This method invokes the `ReleasePurchaseReceipt` action on an existing record. You must provide the `id` (GUID) of the purchase receipt you wish to release.

**Example: Create and release a new purchase receipt**

```python
from easy_acumatica.models.purchase_receipt_builder import PurchaseReceiptBuilder

# 1. Build the purchase receipt payload
# This example links the receipt to an existing purchase order.
receipt_payload = (
    PurchaseReceiptBuilder()
    .receipt_type("Receipt")
    .vendor("VEND001")
    .add_detail(po_order_type="Normal", po_order_nbr="PO000123")
)

# 2. Use the payload to create the record
try:
    new_receipt = client.purchase_receipts.create(
        "24.200.001",
        builder=receipt_payload
    )
    receipt_id = new_receipt['id']
    receipt_nbr = new_receipt['ReceiptNbr']['value']
    print(f"Successfully created Purchase Receipt: {receipt_nbr} (ID: {receipt_id})")

    # 3. Immediately release the newly created receipt
    try:
        client.purchase_receipts.release_purchase_receipt(
            "24.200.001",
            id=receipt_id
        )
        print(f"Successfully released Purchase Receipt: {receipt_nbr}")
    except Exception as release_error:
        print(f"Failed to release purchase receipt: {release_error}")

except Exception as create_error:
    print(f"Failed to create purchase receipt: {create_error}")
```