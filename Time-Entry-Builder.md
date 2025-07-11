This guide covers the `TimeEntryBuilder`, which is your primary tool for creating the JSON payload needed to create `TimeEntry` records.

## **1. Importing the Builder**

To get started, import the `TimeEntryBuilder` from the models directory.

```python
from easy_acumatica.models.time_entry_builder import TimeEntryBuilder
```

## **2. Understanding the Builder's Purpose**

When you send data to Acumatica's contract-based API, each field must be wrapped in a specific JSON structure, such as `{"value": ...}`. The `TimeEntryBuilder` handles this formatting for you automatically, allowing you to construct a valid payload for a new time entry using a fluent, chainable interface.

## **3. TimeEntryBuilder Methods**

The following table summarizes the methods available in the `TimeEntryBuilder`.

| Method | Description | Key Parameters |
| :--- | :--- | :--- |
| **`.set()`** | Sets any top-level field on the time entry. | `field` (str), `value` (Any) |
| **`.summary()`** | Sets the `Summary` of the time entry. | `summary_text` (str) |
| **`.date()`** | Sets the `Date` of the time entry (e.g., '2022-08-17T05:50:43'). | `date_str` (str) |
| **`.employee()`** | Sets the `Employee` ID. | `employee_id` (str) |
| **`.project_id()`** | Sets the `ProjectID`. | `project_id` (str) |
| **`.project_task_id()`** | Sets the `ProjectTaskID`. | `task_id` (str) |
| **`.earning_type()`** | Sets the `EarningType`. | `earning_type` (str) |
| **`.time_spent()`** | Sets the total `TimeSpent` in HH:MM format. | `time_spent` (str) |
| **`.billable_time()`** | Sets the `BillableTime` in HH:MM format. | `billable_time` (str) |
| **`.to_body()`** | Constructs the final JSON payload for the request. | (None) |

## **4. Building a Time Entry Payload**

You can use the builder's methods to construct the payload for the new time entry.

**Example: Creating a time entry**

```python
# 1. Create a builder instance
time_entry_payload = (
    TimeEntryBuilder()
    .summary("Initial project setup and configuration")
    .date("2022-08-17T09:00:00")
    .employee("EP00000026")
    .project_id("TOMYUM1")
    .project_task_id("PHASE1")
    .cost_code("00-000")
    .earning_type("RG")
    .time_spent("03:00")
    .billable_time("02:30")
)
```

## **5. Generating the Final JSON Body**

Once you have configured the builder, call the `.to_body()` method to generate the final dictionary.

```python
# 1. Build the time entry
time_entry_payload = (
    TimeEntryBuilder()
    .summary("Team meeting")
    .date("2022-08-17T14:00:00")
    .employee("EP00000026")
    .time_spent("00:30")
)

# 2. Get the final dictionary
json_body = time_entry_payload.to_body()

# The json_body will look like this:
# {
#   "Summary": {"value": "Team meeting"},
#   "Date": {"value": "2022-08-17T14:00:00"},
#   "Employee": {"value": "EP00000026"},
#   "TimeSpent": {"value": "00:30"}
# }
```

## **6. Complete Example with TimeEntriesService**

Here is a complete example of how to use the `TimeEntryBuilder` to create a new time entry record.

```python
from easy_acumatica.models.time_entry_builder import TimeEntryBuilder

# 1. Build the time entry payload
time_entry_to_create = (
    TimeEntryBuilder()
    .summary("Finalizing documentation for Phase 1")
    .date("2022-08-17T15:00:00")
    .employee("EP00000026")
    .project_id("TOMYUM1")
    .project_task_id("PHASE1")
    .earning_type("RG")
    .time_spent("01:00")
    .billable_time("01:00")
)

# 2. Use the payload with the TimeEntriesService to create the record
try:
    new_entry = client.time_entries.create_time_entry(
        "24.200.001",
        builder=time_entry_to_create
    )
    print(f"Successfully created time entry: {new_entry['TimeEntryID']['value']}")
except Exception as e:
    print(f"Failed to create time entry: {e}")