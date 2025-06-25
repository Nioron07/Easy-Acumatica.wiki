This guide covers the `PaymentsService`, your primary tool for creating, retrieving, and managing AR Payments through the contract-based API.

## 1. Importing Helpers

Before you start, import the necessary helpers for building payment payloads and query options.

```python  
from easy_acumatica.models.payment_builder import PaymentBuilder  
from easy_acumatica.models.query_builder import QueryOptions
```

## **2. Creating Payments**

### **`create_payment(api_version, builder)`**

This is the main method for creating a new payment record. It is highly flexible and can be used for several scenarios by constructing the correct payload with the `PaymentBuilder`.

**Example 1: Create a Simple Payment**

This creates a standard payment that is not linked to an invoice or sales order. You must provide all necessary fields for validation, such as the customer ID and payment_ref.

```python
# Build the payload for a simple payment  
payment_payload = (  
    PaymentBuilder()  
    .type("Payment")  
    .customer_id("CUST01")  
    .payment_amount(100.00)  
    .payment_method("CHECK")  
    .payment_ref("Check-12345")  
    .cash_account("10200") # Your cash account 
    .hold(False)  
)

# Create the payment  
new_payment = client.payments.create_payment("24.200.001", payment_payload)  
print(f"Successfully created payment with Ref Nbr: {new_payment['ReferenceNbr']['value']}")
```

**Example 2: Create a Payment Applied to Documents**

Use the `add_document_to_apply` and `add_order_to_apply` methods to apply a single payment to existing invoices and sales orders.

```python
# Build a payment and apply it to an invoice and a sales order  
applied_payment_payload = (  
    PaymentBuilder()  
    .type("Payment")  
    .customer_id("CUST02")  
    .payment_method("WIRE")  
    .cash_account("10200")  
    # Add the documents to apply  
    .add_document_to_apply(doc_type="INV", reference_nbr="INV000123")  
    .add_order_to_apply(order_type="SO", order_nbr="SO00456")  
)

# Create the payment  
# Acumatica will often calculate the payment amount automatically based on the applied documents.  
applied_payment = client.payments.create_payment("24.200.001", applied_payment_payload)  
print(f"Successfully created applied payment with Ref Nbr: {applied_payment['ReferenceNbr']['value']}")
```

**Example 3: Create a Payment with an Imported Credit Card Transaction**

Use the `add_credit_card_transaction` method to create a payment record that includes transaction details from an external processing center.

```python
# Build a payment with external credit card details  
cc_payment_payload = (  
    PaymentBuilder()  
    .customer_id("CUST03")  
    .payment_amount(250.00)  
    .payment_method("VISA") # Must be a CC payment method  
    .add_credit_card_transaction(  
        tran_nbr="ext_tran_id_98765",  
        tran_type="Authorize and Capture",  
        auth_nbr="auth_code_xyz123",  
        needs_validation=False # Set to False if the transaction is already settled  
    )  
)

# Create the payment  
cc_payment = client.payments.create_payment("24.200.001", cc_payment_payload)  
print(f"Successfully created CC payment with Ref Nbr: {cc_payment['ReferenceNbr']['value']}")
```

## **3. Retrieving a Payment**

### **`get_payment(api_version, payment_type, reference_nbr, options=None)`**

Fetches a single payment record identified by its key fields (Type and ReferenceNbr).

**Example: Get a specific payment and its application history**

```python
# Use QueryOptions to select specific fields and expand the application history  
opts = QueryOptions(  
    select=["ReferenceNbr", "Status", "ApplicationHistory/DisplayDocType", "ApplicationHistory/DisplayRefNbr"],  
    expand=["ApplicationHistory"]  
)

# Fetch the payment  
payment = client.payments.get_payment(  
    api_version="24.200.001",  
    payment_type="Payment",  
    reference_nbr="000145",  
    options=opts  
)

print(f"Retrieved Payment: {payment['ReferenceNbr']['value']}, Status: {payment['Status']['value']}")

for entry in payment.get("ApplicationHistory", []):  
    print(f"  - Applied to: {entry['DisplayDocType']['value']} {entry['DisplayRefNbr']['value']}")
```

## **4. Releasing a Payment**

### **`release_payment(api_version, payment_type, reference_nbr)`**

This invokes the Release action on a payment. This is a critical step that posts the transaction to the General Ledger, updating account balances and changing the payment's status from Balanced to Open or Closed.

**Example: Release a payment**

```python
# Release a specific payment  
# This action is often asynchronous and the method handles polling for completion.  
print("Releasing payment 000145...")

client.payments.release_payment(  
    api_version="24.200.001",  
    payment_type="Payment",  
    reference_nbr="000145"  
)

print("Payment released successfully.")  
```