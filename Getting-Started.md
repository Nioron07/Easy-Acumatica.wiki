
# Getting Started

This page walks through installation, client configuration, and a few basic calls so you can be productive in minutes.

---

## 1. Installation

Easy-Acumatica is published on PyPI and has only one runtime dependency (`requests`).

```bash
pip install easy-acumatica
````

---

## 2. Creating the Client

All services first run through the `AcumaticaClient` object. The process to create one is shown below:

```python
from easy_acumatica import AcumaticaClient

client = AcumaticaClient(
    base_url="https://example.acumatica.com",
    username="Example-User",
    password="123456",
    tenant="Example-Tenant",
    branch="test-branch",
    locale="en-US",         # optional
    verify_ssl=True           # optional, defaults to True
)
```

### Client Parameters

| Parameter    | Type   | Description                                                          |
| ------------ | ------ | -------------------------------------------------------------------- |
| `base_url`   | `str`  | Root URL of the Acumatica site, e.g. `https://example.acumatica.com` |
| `username`   | `str`  | Acumatica username                                                   |
| `password`   | `str`  | Acumatica password                                                   |
| `tenant`     | `str`  | Target tenant (company) code                                         |
| `branch`     | `str`  | Branch code within the tenant                                        |
| `locale`     | `str`  | *Optional.* UI locale (e.g. `en-US`); if omitted, server default is used |
| `verify_ssl` | `bool` | *Optional.* Whether to validate TLS certificates (default: `True`)   |

---

## 3. Quickstart Examples

Here are some simple examples using some of the included sub-services to get you started with the package.

### 3.1 Retrieving Contacts

Use the `ContactsService` to list or search contacts. You can pass OData filters via `Filter` and wrap them in `QueryOptions`.

```python
from easy_acumatica import AcumaticaClient
from easy_acumatica.models.filter_builder import Filter, QueryOptions

client = AcumaticaClient(...)

# 1) Retrieve all contacts
all_contacts = client.contacts.get_contacts("24.200.001")
print(len(all_contacts), "contacts found")

# 2) Retrieve contacts filtered by ContactID and select only specific fields
flt = Filter().eq("ContactID", 104000)
opts = QueryOptions(filter=flt, select=["ContactID", "DisplayName"])
contacts = client.contacts.get_contacts("24.200.001", options=opts)
for c in contacts:
    print(c["ContactID"]["value"], c["DisplayName"])
```

### 3.2 Creating a Contact

Build a new contact payload with `ContactBuilder` and push it to Acumatica.

```python
from easy_acumatica.models.contact_builder import ContactBuilder

new_contact = (
    ContactBuilder()
    .first_name("Jane")
    .last_name("Doe")
    .email("jane.doe@example.com")
    .contact_class("ENDCUST")
    .add_attribute("INTEREST", "Product Updates")
)
created = client.contacts.create_contact("24.200.001", new_contact)
print("Created Contact ID:", created["ContactID"]["value"])
```

### 3.3 Updating a Contact

You can update one or more contacts by passing a filter and a partial payload.

```python
# Update email address for a specific contact
from easy_acumatica.models.filter_builder import Filter

resp = client.contacts.update_contact(
    "24.200.001",
    Filter().eq("ContactID", created["ContactID"]["value"]),
    {"Email": {"value": "new.email@example.com"}}
)
print("Update response:", resp)
```

### 3.4 Deleting a Contact

Permanently remove a contact by its NoteID.

```python
note_id = created["NoteID"]["value"]
client.contacts.delete_contact("24.200.001", note_id)
print("Contact deleted")
```

### 3.5 Linking a Contact to a Customer

Associate an existing contact with a business account.

```python
linked = client.contacts.link_contact_to_customer(
    "24.200.001",
    contact_id=created["ContactID"]["value"],
    business_account="ABAKERY"
)
print("Linked contact to customer:", linked)
```

### 3.6 Using the Generic RecordsService

The `RecordsService` lets you create or update any top-level entity (Customer, StockItem, SalesOrder, etc.)

```python
from easy_acumatica.models.record_builder import RecordBuilder

# Create a new customer
cust = (
    RecordBuilder()
    .field("CustomerID", "TEST001")
    .field("CustomerName", "Test Customer")
    .field("CustomerClass", "DEFAULT")
)
created_cust = client.records.create_record("24.200.001", "Customer", cust)
print("Created Customer:", created_cust["CustomerID"]["value"])

# Update the same customer
cust_update = RecordBuilder().field("CustomerID", "TEST001").field("CustomerName", "Renamed Customer")
updated_cust = client.records.update_record("24.200.001", "Customer", cust_update)
print("Updated Customer:", updated_cust["CustomerName"]["value"])
```

---

## 4. Logging Out

The client will automatically log out when your script exits, but you can also call it explicitly:

```python
client.logout()
```
