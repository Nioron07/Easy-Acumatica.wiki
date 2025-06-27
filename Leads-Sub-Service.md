This guide covers the `LeadsService`, which provides a straightforward way to create new Lead records through the contract-based API.

## 1. Importing Helpers

Before you start, import the `LeadBuilder` to construct the payload for a new lead.

```python  
from easy_acumatica.models.lead_builder import LeadBuilder
```

## **2. Creating a Lead**

The `LeadsService` is simple and focused, offering one primary method for lead creation.

### **`create_lead(api_version, builder)`**

Use this method to create a new lead record. You must provide a `LeadBuilder` object containing the new lead's details. The Acumatica endpoint for creating a lead is the same as for creating a general contact, but this service provides a clear, dedicated interface for this specific task.

**Example: Create a new lead**

The Lead endpoint is simple and often only requires basic contact information like first name, last name, and email.

```python
# Build the lead payload using the fluent builder  
lead_payload = (  
    LeadBuilder()  
    .first_name("Brent")  
    .last_name("Edds")  
    .email("brent.edds.test@example.com")  
)

# Use the service to create the lead  
try:  
    new_lead = client.leads.create_lead(  
        "24.200.001",  
        builder=lead_payload  
    )  
    # The response will contain the full lead/contact record  
    print(f"Successfully created lead with NoteID: {new_lead['NoteID']['value']}")  
    print(f"Contact ID: {new_lead['ContactID']['value']}")  
except Exception as e:  
    print(f"Failed to create lead: {e}")  
```