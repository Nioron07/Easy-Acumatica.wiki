This guide covers the `EmployeePayrollSettingsBuilder`, which is your primary tool for creating the JSON payload needed to update `EmployeePayrollSettings` records with the `EmployeesService`.

## **1. Importing the EmployeePayrollSettingsBuilder**

To get started, import the `EmployeePayrollSettingsBuilder` from the models directory.

```python
from easy_acumatica.models.employee_payroll_settings_builder import EmployeePayrollSettingsBuilder
```

## **2. Understanding the Builder's Purpose**

When you send data to Acumatica's contract-based API, each field must be wrapped in a specific JSON structure, such as `{"value": ...}`. The `EmployeePayrollSettingsBuilder` handles this formatting for you automatically, allowing you to construct a valid payload for updating an employee's payroll settings using a fluent, chainable interface. It simplifies managing nested objects like `WorkLocations` and lists like `EmploymentRecords`.

## **3. EmployeePayrollSettingsBuilder Methods**

The following table summarizes the primary methods available in the `EmployeePayrollSettingsBuilder`.

| Method | Description | Parameters |
| :--- | :--- | :--- |
| **`.set()`** | Sets any top-level field on the payroll settings. | `field` (str), `value` (Any) |
| **`.employee_id()`** | **(Required)** Sets the `EmployeeID` to identify the record. | `id` (str) |
| **`.class_id()`** | Shortcut for setting the `ClassID`. | `id` (str) |
| **`.payment_method()`** | Shortcut for setting the `PaymentMethod`. | `method` (str) |
| **`.cash_account()`** | Shortcut for setting the `CashAccount`. | `account` (str) |
| **`.work_locations()`**| Configures the `WorkLocations` object for the employee. | `use_class_defaults` (bool), `details` (List[Dict]) |
| **`.add_employment_record()`**| Adds an employment history record to the `EmploymentRecords` list. | `**kwargs` |
| **`.to_body()`** | Constructs the final JSON payload for the request. | (None) |

## **4. Building a Payroll Settings Payload**

You must start by identifying the employee using `.employee_id()`. Then, you can chain other methods to specify the updates.

### **Configuring Work Locations and Employment History**

The `.work_locations()` method requires a pre-formatted list of detail objects. The `.add_employment_record()` method allows you to add historical employment records using keyword arguments.

**Example: Building a complete payroll settings update**

```python
# 1. Create a builder instance
payroll_settings_payload = (
    EmployeePayrollSettingsBuilder()
    .employee_id("EP00000025")
    .class_id("SALARIED")
    .payment_method("DirectDeposit")
    .work_locations(
        use_class_defaults=False,
        details=[
            {"LocationID": {"value": "MAIN"}, "IsDefault": {"value": True}},
            {"LocationID": {"value": "REMOTE"}, "IsDefault": {"value": False}},
        ]
    )
    .add_employment_record(
        position="Senior Developer",
        startDate="2023-01-15T00:00:00"
    )
)
```

## **5. Generating the Final JSON Body**

Once you have configured the builder, call the `.to_body()` method to generate the final dictionary ready for the API request.

```python
# 1. Build the settings payload
payroll_settings_payload = (
    EmployeePayrollSettingsBuilder()
    .employee_id("EP00000025")
    .class_id("SALARIED")
    .add_employment_record(position="Developer")
)

# 2. Get the final dictionary
json_body = payroll_settings_payload.to_body()

# The json_body will look like this:
# {
#     "EmployeeID": {"value": "EP00000025"},
#     "ClassID": {"value": "SALARIED"},
#     "EmploymentRecords": [
#         {
#             "Position": {"value": "Developer"}
#         }
#     ]
# }
```

## **6. Complete Example with EmployeesService**

Here is a complete example of how to use the `EmployeePayrollSettingsBuilder` to update an employee's payroll settings.

```python
from easy_acumatica.models.employee_payroll_settings_builder import EmployeePayrollSettingsBuilder

# 1. Build the payroll settings payload
settings_to_update = (
    EmployeePayrollSettingsBuilder()
    .employee_id("EP00000042")
    .class_id("HOURLY")
    .payment_method("Check")
    .add_employment_record(
        position="Intern",
        startDate="2024-06-01T00:00:00",
        endDate="2024-08-31T00:00:00"
    )
)

# 2. Use the payload with the EmployeesService to update the record
try:
    updated_settings = client.employees.update_employee_payroll_settings(
        "24.200.001",
        builder=settings_to_update
    )
    print(f"Successfully updated payroll settings for employee: {updated_settings['EmployeeID']['value']}")
except Exception as e:
    print(f"Failed to update payroll settings: {e}")
```