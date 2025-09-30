This guide covers the `WorkLocationBuilder`, which is your primary tool for creating the JSON payload needed to create or update `WorkLocation` records.

## **1. Importing the Builder**

To get started, import the `WorkLocationBuilder` from the models directory.

```python
from easy_acumatica.models.work_location_builder import WorkLocationBuilder
```

## **2. Understanding the Builder's Purpose**

When you send data to Acumatica's contract-based API, each field must be wrapped in a specific JSON structure, such as `{"value": ...}`. The `WorkLocationBuilder` handles this formatting for you automatically, allowing you to construct a valid payload for a new work location using a fluent, chainable interface. It also simplifies creating nested objects like `AddressInfo`.

## **3. WorkLocationBuilder Methods**

The following table summarizes the methods available in the `WorkLocationBuilder`.

| Method | Description | Key Parameters |
| :--- | :--- | :--- |
| **`.set()`** | Sets any top-level field on the work location. | `field` (str), `value` (Any) |
| **`.work_location_id()`**| **(Required)** Sets the `WorkLocationID`. | `location_id` (str) |
| **`.work_location_name()`**| Sets the `WorkLocationName`. | `name` (str) |
| **`.active()`** | Sets the `Active` status. | `is_active` (bool) |
| **`.address_info()`** | Sets fields within the nested `AddressInfo` object. | `address_line_1`, `city`, `state`, etc. |
| **`.to_body()`** | Constructs the final JSON payload for the request. | (None) |

## **4. Building a Work Location Payload**

You can use the builder's methods to construct the payload for the new work location, including its address.

**Example: Creating a work location with an address**

```python
# 1. Create a builder instance
location_payload = (
    WorkLocationBuilder()
    .work_location_id("MAIN-OFFICE")
    .work_location_name("Main Corporate Office")
    .active(True)
    .address_info(
        address_line_1="123 Corporate Way",
        city="Someville",
        state="CA",
        postal_code="90210",
        country="US"
    )
)
```

## **5. Generating the Final JSON Body**

Once you have configured the builder, call the `.to_body()` method to generate the final dictionary.

```python
# 1. Build the work location
location_payload = (
    WorkLocationBuilder()
    .work_location_id("MAIN-OFFICE")
    .address_info(city="Someville", state="CA")
)

# 2. Get the final dictionary
json_body = location_payload.to_body()

# The json_body will look like this:
# {
#   "WorkLocationID": {"value": "MAIN-OFFICE"},
#   "AddressInfo": {
#     "City": {"value": "Someville"},
#     "State": {"value": "CA"}
#   }
# }
```

## **6. Complete Example with WorkLocationsService**

Here is a complete example of how to use the `WorkLocationBuilder` to create a new work location record.

```python
from easy_acumatica.models.work_location_builder import WorkLocationBuilder

# 1. Build the work location payload
location_to_create = (
    WorkLocationBuilder()
    .work_location_id("EAST-WH")
    .work_location_name("East Coast Warehouse")
    .active(True)
    .address_info(
        address_line_1="456 Distribution Dr",
        city="Eastville",
        state="NY",
        postal_code="10001",
        country="US"
    )
)

# 2. Use the payload with the WorkLocationsService to create the record
try:
    new_location = client.work_locations.create_work_location(
        "24.200.001",
        builder=location_to_create
    )
    print(f"Successfully created work location: {new_location['WorkLocationID']['value']}")
except Exception as e:
    print(f"Failed to create work location: {e}")
```