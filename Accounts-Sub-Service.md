This guide covers the `AccountService`, which is used to manage GL Accounts and Account Groups in Acumatica.

## **1. Accessing the Service**

The `AccountService` is available as an attribute on your main `AcumaticaClient` instance.

# Assuming 'client' is an initialized `AcumaticaClient`

```python
account_service = client.accounts
```

## **2. Managing Account Groups**

### **`create_account_group(api_version, group_id, description)`**

Creates a new, empty account group.

```python
try:  
    new_group = client.accounts.create_account_group(  
        "24.200.001",  
        group_id="ASSET-L",  
        description="Long-Term Assets"  
    )  
    print(f"Successfully created group: {new_group['AccountGroupID']['value']}")  
except Exception as e:  
    print(f"Failed to create group: {e}")
```

### **`set_default_account_for_group(api_version, group_id, account_id)`**

Sets the default account for an existing account group.

```python
client.accounts.set_default_account_for_group(  
    "24.200.001",  
    group_id="ASSET-L",  
    account_id="170100" # Example: Land account  
)
```

## **3. Managing Accounts within Groups**

### **`add_account_to_group(api_version, accountCD, groupID)`**

Assigns an existing GL Account to an account group.

```python
# Add the 'Building' account to the 'Long-Term Assets' group  
client.accounts.add_account_to_group(  
    "24.200.001",  
    accountCD="170200",  
    groupID="ASSET-L"  
)
```

### **`remove_account_from_group(api_version, accountCD)`**

Removes a GL Account from its currently assigned group by setting its group to null.

```python
# Remove the 'Building' account from whatever group it is in  
client.accounts.remove_account_from_group(  
    "24.200.001",  
    accountCD="170200"  
)
```

## **4. Retrieving Accounts**

### **`get_accounts(api_version, options=None)`**

Retrieves a list of GL Accounts. This method fully supports `QueryOptions` for filtering, expanding, and selecting data.

**Example: Find all accounts within a specific group**

```python
from easy_acumatica.models.filter_builder import F  
from easy_acumatica.models.query_builder import QueryOptions

# Create a filter to find all accounts in the 'ASSET-L' group  
my_filter = (F.AccountGroup == 'ASSET-L')  
opts = QueryOptions(filter=my_filter, select=["AccountCD", "Description"])

# Get the list of accounts  
accounts_in_group = client.accounts.get_accounts("24.200.001", options=opts)

for account in accounts_in_group:  
    print(f"Account: {account['AccountCD']['value']}")  
```