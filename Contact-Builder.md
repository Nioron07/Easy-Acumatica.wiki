# ContactBuilder & Attribute

This page provides an in-depth guide to constructing Contact payloads using the `ContactBuilder` and `Attribute` helpers in **easy-acumatica**. You’ll learn how to assemble complex JSON structures with a fluent API—with no need to memorize Acumatica’s exact field names or nesting.

---

## 1. Importing the Builders

```python
from easy_acumatica.models.contact_builder import ContactBuilder, Attribute
````

## 2. The `Attribute` Helper

Represents one element of a contact’s `Attributes` array. Use when adding or updating custom fields on the Contact screen.

```python
# Create a single attribute payload
attr = Attribute(
    attribute_id="INTEREST",
    value="Product Updates",
    description="Customer Interest",
    value_description="Wants email newsletters"
)
print(attr.to_dict())
# {
#   'AttributeID': {'value': 'INTEREST'},
#   'Value': {'value': 'Product Updates'},
#   'AttributeDescription': {'value': 'Customer Interest'},
#   'ValueDescription': {'value': 'Wants email newsletters'}
# }
```

* **attribute\_id**: code of the custom field.
* **value**: the value to set.
* Optional extras: `description`, `value_description`, `required`, `ref_note_id`.

## 3. The `ContactBuilder` Class

A chainable builder that assembles a complete JSON payload for create/update operations on *Contact* records. Call `.build()` to produce a `dict` ready for `requests.
put/post`.

### 3.1 Core Identity Fields

```python
builder = ContactBuilder()
builder.first_name("Jane").last_name("Doe").middle_name("A.")
```

### 3.2 Contact Details

```python
builder.email("jane.doe@example.com")  
       .phone1("+1 555-1234", phone_type="Business 1")  
       .phone2("+1 312-5678")  
       .fax("+1 800-9999")
```

### 3.3 Personal Information & Classification

```python
builder.gender("Female")  
       .marital_status("Single")  
       .date_of_birth("1985-04-12")  
       .job_title("Sales Engineer")  
       .title("Ms.")  
       .language_or_locale("en-US")
```

### 3.4 Ownership & Assignment

```python
builder.business_account("ABAKERY")  
       .contact_class("ENDCUST")  
       .workgroup("Sales")  
       .owner("jsmith")
```

### 3.5 Address Overrides

If you need a different address than the business account defaults:

```python
builder.override_account_address(True)  
       .country_id("US")
```

### 3.6 Marketing Flags

```python
builder.do_not_call()  
       .do_not_email(False)  
       .no_mass_mail()
```

### 3.7 Adding Custom Attributes

```python
builder.add_attribute(
    "INTEREST", "Webinars",
    description="Prefers webinar content",
    value_description="Monthly series",
)
```

Add multiple attributes; builder ensures no duplicates:

```python
builder.add_attribute("VIP", "True").add_attribute("REGION", "EMEA")
```

### 3.8 Putting It All Together

```python
contact_payload = (
    ContactBuilder()
    .first_name("Jane")
    .last_name("Doe")
    .email("jane.doe@example.com")
    .phone1("+1 555-1234")
    .contact_class("ENDCUST")
    .business_account("ABAKERY")
    .override_account_address(True)
    .country_id("US")
    .add_attribute("INTEREST", "Product Updates")
    .add_attribute("REGION", "NA")
    .build()
)

# JSON ready for the API:
# print(json.dumps(contact_payload, indent=2))
```

The resulting `contact_payload` merges all fields and attributes into a single `dict`:

```json
{
  "FirstName": {"value": "Jane"},
  "LastName": {"value": "Doe"},
  "Email": {"value": "jane.doe@example.com"},
  "Phone1": {"value": "+1 555-1234"},
  "Phone1Type": {"value": "Business 1"},
  "ContactClass": {"value": "ENDCUST"},
  "BusinessAccount": {"value": "ABAKERY"},
  "OverrideAccountAddress": {"value": true},
  "Address": {"Country": {"value": "US"}},
  "Attributes": [
    {
      "AttributeID": {"value": "INTEREST"},
      "Value": {"value": "Product Updates"}
    },
    {
      "AttributeID": {"value": "REGION"},
      "Value": {"value": "NA"}
    }
  ]
}
```