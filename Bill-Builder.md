This guide covers the `BillBuilder`, which is your primary tool for creating the JSON payload needed to create or update `Bill` records with the `BillsService`.

## **1. Importing the BillBuilder**

To get started, import the `BillBuilder` from the models directory.

```python
from easy_acumatica.models.bill_builder import BillBuilder
```

## **2. Understanding the Builder's Purpose**

When you send data to Acumatica's contract-based API, each field must be wrapped in a specific JSON structure, such as `{"value": ...}`. The `BillBuilder` handles this formatting for you automatically, allowing you to construct a valid payload for a new bill using a fluent, chainable interface. It supports adding details from purchase orders, purchase receipts, or as standalone lines.

## **3. BillBuilder Methods**

The following table summarizes the primary methods available in the `BillBuilder`.

| Method | Description | Key Parameters |
| :--- | :--- | :--- |
| **`.set()`** | Sets any top-level field on the bill. | `field` (str), `value` (Any) |
| **`.vendor()`** | **(Required)** Sets the `Vendor` ID. | `vendor_id` (str) |
| **`.vendor_ref()`** | **(Required)** Sets the `VendorRef` (the vendor's invoice number). | `ref` (str) |
| **`.type()`** | Sets the document type (e.g., 'Bill', 'Credit Adj.'). | `type` (str) |
| **`.add_detail()`** | Adds a generic detail line. | `**kwargs` |
| **`.add_detail_from_po()`** | Adds a detail line linked to a Purchase Order. | `po_order_nbr`, `**kwargs` |
| **`.add_detail_from_pr()`** | Adds a detail line linked to a Purchase Receipt. | `po_receipt_nbr`, `**kwargs` |
| **`.add_tax_detail()`** | Adds a tax detail line to the bill. | `**kwargs` |
| **`.set_custom_field()`** | Sets a custom field on the bill. | `view`, `field`, `value` |
| **`.to_body()`** | Constructs the final JSON payload for the request. | (None) |

## **4. Building a Bill Payload**

You can set top-level fields using the generic `.set()` method or one of the convenient shortcut methods. The most important part is adding detail lines, which can be done in several ways.

### **Adding Details from a Purchase Receipt**

The `.add_detail_from_pr()` method is the most common way to create a bill, as it links directly to the items you've received.

**Example: Creating a bill from a purchase receipt**

```python
# 1. Create a builder instance
bill_payload = (
    BillBuilder()
    .type("Bill")
    .vendor("VENDACME")
    .vendor_ref("INV-12345")
    .description("Bill for received goods")
    .add_detail_from_pr(po_receipt_nbr="PR000789")
)
```

### **Adding Standalone Details**

The `.add_detail()` method is used for bills that aren't linked to a PO or receipt, such as a utility bill.

**Example: Creating a bill for an expense**
```python
# 1. Create a builder instance for an expense
expense_payload = (
    BillBuilder()
    .vendor("UTILITIES")
    .vendor_ref("ACCT-555")
    .add_detail(
        expense_account="700100",
        tran_desc="Monthly electricity bill",
        qty=1,
        unit_cost=250.75
    )
)
```

## **5. Generating the Final JSON Body**

Once you have set all the required fields, call the `.to_body()` method to generate the final dictionary.

```python
# 1. Build the bill
bill_payload = (
    BillBuilder()
    .vendor("VENDACME")
    .vendor_ref("INV-12345")
    .add_detail(inventory_id="ITEM01", qty=10, unit_cost=5.00)
)

# 2. Get the final dictionary
json_body = bill_payload.to_body()

# The json_body will look like this:
# {
#     "Vendor": {"value": "VENDACME"},
#     "VendorRef": {"value": "INV-12345"},
#     "Details": [
#         {
#             "InventoryID": {"value": "ITEM01"},
#             "Qty": {"value": 10},
#             "UnitCost": {"value": 5.00}
#         }
#     ]
# }
```

## **6. Complete Example with BillsService**

Here is a complete example of how to use the `BillBuilder` to create a new bill from a purchase receipt.

```python
from easy_acumatica.models.bill_builder import BillBuilder

# 1. Build the bill payload
bill_to_create = (
    BillBuilder()
    .type("Bill")
    .vendor("VEND002")
    .vendor_ref("V-INV-987")
    .description("Bill for receipt PR000801")
    .add_detail_from_pr(po_receipt_nbr="PR000801")
)

# 2. Use the payload with the BillsService to create the record
try:
    new_bill = client.bills.create_bill(
        "24.200.001",
        builder=bill_to_create
    )
    print(f"Successfully created bill: {new_bill['ReferenceNbr']['value']}")
except Exception as e:
    print(f"Failed to create bill: {e}")
```