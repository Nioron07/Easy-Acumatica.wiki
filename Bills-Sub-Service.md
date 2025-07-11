This guide covers the `BillsService`, which is your primary tool for creating and managing vendor bills through the contract-based API.

## **1. Importing Helpers**

Before you start, import the necessary builders and query helpers. The `BillsService` methods rely on these to construct payloads and define query parameters.

```python
from easy_acumatica.models.bill_builder import BillBuilder
from easy_acumatica.models.query_builder import QueryOptions
fropm easu_acumatica.models.filter_builder import F
```

## **2. Understanding the Service's Purpose**

The `BillsService` provides methods for managing the lifecycle of a vendor bill. The typical workflow involves several steps:
1.  **Create** a bill record.
2.  **Approve** the bill, making it eligible for payment.
3.  **Release Retainage** if the bill involves retainage.

## **3. BillsService Methods**

The following table summarizes the primary methods available in the `BillsService`.

| Method | Description | Key Parameters |
| :--- | :--- | :--- |
| **`.create_bill()`** | Creates a new bill record. | `api_version`, `builder`, `options` |
| **`.approve_bill()`** | Approves an existing bill. | `api_version`, `reference_nbr` |
| **`.release_retainage()`** | Releases retainage for a specific bill. | `api_version`, `reference_nbr`, `parameters` |

## **4. Creating and Managing a Bill**

The primary workflow is to first create a bill and then perform actions on it.

### **`create_bill(api_version, builder, options)`**

This method creates a new bill. You must provide a `BillBuilder` instance containing the bill's details, such as the vendor, reference number, and line items.

### **`approve_bill(api_version, reference_nbr)`**

This method invokes the `Approve` action on an existing bill, changing its status. You must provide the `ReferenceNbr` of the bill you wish to approve.

### **`release_retainage(api_version, reference_nbr, parameters)`**

This method invokes the `ReleaseRetainage` action. You must provide the `ReferenceNbr` and can optionally provide parameters like `RetainagePercent` or `RetainageAmount` in a dictionary.

**Example: Create, approve, and release retainage for a bill**

```python
from easy_acumatica.models.bill_builder import BillBuilder

# 1. Build the bill payload
bill_payload = (
    BillBuilder()
    .type("Bill")
    .vendor("VENDACME")
    .reference_nbr("VENDORINV-001")
    .description("Project materials with retainage")
    .add_detail(
        inventory_id="RAW-STEEL",
        quantity=10,
        unit_cost=100.00,
        retained_amount=100.00 # 10% retainage
    )
)

# 2. Use the payload to create the record
try:
    new_bill = client.bills.create_bill(
        "24.200.001",
        builder=bill_payload
    )
    bill_ref_nbr = new_bill['ReferenceNbr']['value']
    print(f"Successfully created Bill: {bill_ref_nbr}")

    # 3. Approve the newly created bill
    try:
        client.bills.approve_bill("24.200.001", reference_nbr=bill_ref_nbr)
        print(f"Successfully approved Bill: {bill_ref_nbr}")
    except Exception as approve_error:
        print(f"Failed to approve bill: {approve_error}")

    # 4. Release retainage for the bill
    try:
        # Parameters for releasing a specific amount of retainage
        retainage_params = {"RetainageAmount": 50.00}
        client.bills.release_retainage(
            "24.200.001",
            reference_nbr=bill_ref_nbr,
            parameters=retainage_params
        )
        print(f"Successfully initiated retainage release for Bill: {bill_ref_nbr}")
    except Exception as retainage_error:
        print(f"Failed to release retainage: {retainage_error}")

except Exception as create_error:
    print(f"Failed to create bill: {create_error}")
```