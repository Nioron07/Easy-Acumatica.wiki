This guide covers the `EmployeesService`, your primary tool for creating and retrieving Employee records through the contract-based API.

## 1. Importing Helpers

Before you start, import the necessary helpers for building employee payloads and queries.

```python  
from easy_acumatica.models.employee_builder import EmployeeBuilder  
from easy_acumatica.models.query_builder import QueryOptions  
from easy_acumatica.models.filter_builder import F
```

## **2. Retrieving Employees**

### **`get_employees(api_version, options=None)`**

This is the main method for fetching a list of employee records. It can be used to get all employees or a filtered, specific list by using `QueryOptions`.

**Example: Get a specific employee by their ID**

```python
# Create a filter to find the employee with a specific ID  
employee_filter = (F.EmployeeID == 'EP00000001')

# Use QueryOptions to expand all related settings objects  
opts = QueryOptions(  
    filter=employee_filter,  
    expand=["ContactInfo", "EmployeeSettings", "FinancialSettings"]  
)

# Fetch the employee data  
employees = client.employees.get_employees("24.200.001", options=opts)

if employees:  
    employee = employees[0] # The filter should return only one  
    print(f"Found Employee: {employee['EmployeeName']['value']}")  
    print(f"  - Department: {employee['EmployeeSettings']['DepartmentID']['value']}")
```

## **3. Creating an Employee**

### **`create_employee(api_version, builder, options=None)`**

Use this method to create a new employee record. You must provide an `EmployeeBuilder` object containing the new employee's details. The builder helps construct the required nested JSON structure.

**Example: Create a new active employee**

```python
# Build the employee payload using the fluent builder  
employee_payload = (  
    EmployeeBuilder()  
    .status("Active")  
    .contact_info(  
        first_name="Jane",  
        last_name="Doe",  
        email="jane.doe@example.com"  
    )  
    .employee_settings(  
        branch_id="HEADOFFICE",  
        department_id="AFTERSALES",  
        employee_class="EMPHOURLY"  
    )  
    .financial_settings(  
        payment_method="CHECK",  
        terms="7D",  
        ap_account="20000",  
        ap_subaccount="000000",  
        expense_account="63000",  
        expense_subaccount="000000"  
    )  
)

# Use QueryOptions to get the full record back in the response  
response_opts = QueryOptions(expand=["ContactInfo", "FinancialSettings", "EmployeeSettings"])

# Create the employee  
try:  
    new_employee = client.employees.create_employee(  
        "24.200.001",  
        builder=employee_payload,  
        options=response_opts  
    )  
    print(f"Successfully created employee with ID: {new_employee['EmployeeID']['value']}")  
except Exception as e:  
    print(f"Failed to create employee: {e}")  
```