This guide covers the `LeadBuilder`, a simple tool for creating the JSON payload needed to create new Lead records with the `LeadsService`.

## 1. Importing the `LeadBuilder`

To get started, import the `LeadBuilder` from the models directory.

```python  
from easy_acumatica.models.lead_builder import LeadBuilder
```

## **2. Understanding the Builder's Purpose**

When you send data to Acumatica's contract-based API, each field must be wrapped in a specific JSON structure: `{"value": ...}`. The `LeadBuilder` handles this formatting for you automatically, so you can focus on the data itself.

The builder provides a fluent, chainable interface for setting the fields of a lead record.

## **3. Building a Lead Payload**

You can set fields using either the generic `.set()` method or one of the convenient shortcut methods.

### **Shortcut Methods**

For the most common lead fields, you can use one of the built-in shortcut methods:

* **`.first_name(name)`**  
* **`.last_name(name)`**  
* **`.email(email)`**

**Example: Using shortcut methods**

```python
lead_payload = (  
    LeadBuilder()  
    .first_name("Brent")  
    .last_name("Edds")  
    .email("brent.edds.test@example.com")  
)
```

### **`.set(field_name, value)`**

This is the general-purpose method for setting any other field on the lead record that may not have a dedicated shortcut.

```python
# Create a builder instance  
lead_payload = LeadBuilder()

# Use the .set() method to add other fields like CompanyName  
lead_payload.set("CompanyName", "Avante Solutions")
```

## **4. Generating the Final JSON Body**

Once you have set all the required fields, call the `.to_body()` method to generate the final dictionary. This dictionary is formatted correctly and is ready to be sent as the JSON body in your API request.

```python
# Build the lead  
lead_payload = (  
    LeadBuilder()  
    .first_name("Brent")  
    .last_name("Edds")  
    .email("brent.edds.test@example.com")  
    .set("CompanyName", "Avante Solutions")  
)

# Get the final dictionary  
json_body = lead_payload.to_body()

# The json_body will look like this:  
# {  
#     "FirstName": {"value": "Brent"},  
#     "LastName": {"value": "Edds"},  
#     "Email": {"value": "brent.edds.test@example.com"},  
#     "CompanyName": {"value": "Avante Solutions"}  
# }
```

## **5. Complete Example with `LeadsService`**

Here is a complete example of how to use the `LeadBuilder` with the `LeadsService` to create a new lead.

```python
from easy_acumatica.models.lead_builder import LeadBuilder

# 1. Build the lead payload  
lead_to_create = (  
    LeadBuilder()  
    .first_name("Maria")  
    .last_name("Sanchez")  
    .email("maria.s@example.com")  
    .set("CompanyName", "Global Innovations")  
)

# 2. Use the payload with the LeadsService to create the record  
try:  
    new_lead = client.leads.create_lead(  
        "24.200.001",  
        builder=lead_to_create  
    )  
    print(f"Successfully created lead with Contact ID: {new_lead['ContactID']['value']}")  
except Exception as e:  
    print(f"Failed to create lead: {e}")  
```