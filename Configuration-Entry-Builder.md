This guide covers the `ConfigurationEntryBuilder`, which is your primary tool for creating the JSON payload needed to update `ConfigurationEntry` records with the `ManufacturingService`.

## **1. Importing the ConfigurationEntryBuilder**

To get started, import the `ConfigurationEntryBuilder` from the models directory.

```python
from easy_acumatica.models.configuration_entry_builder import ConfigurationEntryBuilder
```

## **2. Understanding the Builder's Purpose**

When you send data to Acumatica's contract-based API, each field must be wrapped in a specific JSON structure, such as `{"value": ...}`. The `ConfigurationEntryBuilder` handles this formatting for you automatically, allowing you to construct a valid payload using a fluent, chainable interface.

## **3. ConfigurationEntryBuilder Methods**

You can set fields using either the generic `.set()` method or one of the convenient shortcut methods. The following table summarizes all available methods.

| Method | Description | Parameters |
| :--- | :--- | :--- |
| **`.set()`** | Sets any top-level field on the configuration record. | `field` (str), `value` (Any) |
| **`.configuration_id()`** | **(Required for updates)** Sets the `ConfigurationID`. | `id` (str) |
| **`.prod_order_nbr()`** | Sets the related `ProdOrderNbr`. | `nbr` (str) |
| **`.prod_order_type()`** | Sets the related `ProdOrderType`. | `type` (str) |
| **`.config_results_id()`** | Sets the `ConfigResultsID`. | `id` (str) |
| **`.add_feature()`**| Adds a feature and its selected options to the payload. | `feature_line_nbr` (int), `config_results_id` (str), `options` (List[Dict]) |
| **`.to_body()`** | Constructs the final JSON payload. | (None) |

## **4. Adding Features and Options**

The most complex part of a configuration is defining its features and the selected options.

### **`add_feature(feature_line_nbr, config_results_id, options)`**

This method adds a complete feature object to the payload. The `options` parameter is a list of dictionaries, where each dictionary represents an option and its selection status. You must construct this list manually.

**Example: Adding a feature with selected options**

```python
# 1. Manually define the list of options for a feature.
#    The structure must match the API's requirements exactly.
color_options_list = [
    {"LineNbr": {"value": 1}, "Option": {"value": "RED"}, "Selected": {"value": False}},
    {"LineNbr": {"value": 2}, "Option": {"value": "BLUE"}, "Selected": {"value": True}},
    {"LineNbr": {"value": 3}, "Option": {"value": "GREEN"}, "Selected": {"value": False}},
]

# 2. Use the list with the add_feature method
config_payload = (
    ConfigurationEntryBuilder()
    .configuration_id("MYCONFIG001")
    .add_feature(
        feature_line_nbr=1,
        config_results_id="<some_results_id>",
        options=color_options_list
    )
)
```

## **5. Generating the Final JSON Body**

Once you have set all the required fields, call the `.to_body()` method to generate the final dictionary. This dictionary is formatted correctly and is ready to be sent as the JSON body in your API request.

```python
# 1. Define options
color_options_list = [
    {"LineNbr": {"value": 2}, "Option": {"value": "BLUE"}, "Selected": {"value": True}},
]

# 2. Build the configuration
config_payload = (
    ConfigurationEntryBuilder()
    .configuration_id("MYCONFIG001")
    .prod_order_type("RG")
    .prod_order_nbr("PO000123")
    .add_feature(1, "<some_results_id>", color_options_list)
)

# 3. Get the final dictionary
json_body = config_payload.to_body()

# The json_body will look like this:
# {
#     "ConfigurationID": {"value": "MYCONFIG001"},
#     "ProdOrderType": {"value": "RG"},
#     "ProdOrderNbr": {"value": "PO000123"},
#     "Features": [
#         {
#             "FeatureLineNbr": {"value": 1},
#             "ConfigResultsID": {"value": "<some_results_id>"},
#             "Options": [
#                 {
#                     "LineNbr": {"value": 2},
#                     "Option": {"value": "BLUE"},
#                     "Selected": {"value": true}
#                 }
#             ]
#         }
#     ]
# }
```

## **6. Complete Example with ManufacturingService**

Here is a complete example of how to use the `ConfigurationEntryBuilder` to update a configuration.

```python
from easy_acumatica.models.configuration_entry_builder import ConfigurationEntryBuilder

# 1. Define the options to update
options_to_set = [
    {"LineNbr": {"value": 1}, "Option": {"value": "RED"}, "Selected": {"value": False}},
    {"LineNbr": {"value": 2}, "Option": {"value": "BLUE"}, "Selected": {"value": True}},
]

# 2. Build the payload
config_to_update = (
    ConfigurationEntryBuilder()
    .configuration_id("MYCONFIG001")
    .prod_order_type("RG")
    .prod_order_nbr("PO000123")
    .add_feature(1, "<some_results_id>", options_to_set)
)

# 3. Use the payload with the ManufacturingService to update the record
try:
    updated_config = client.manufacturing.update_configuration_entry(
        "25.100.001",
        builder=config_to_update
    )
    print(f"Successfully updated configuration: {updated_config['ConfigurationID']['value']}")
except Exception as e:
    print(f"Failed to update configuration: {e}")
```