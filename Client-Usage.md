This page provides a practical guide to using the `AcumaticaClient` wrapper in **easy-acumatica**. You’ll learn how to import, initialize, manage sessions, access sub‑services, and perform common API calls—all with concise examples.

---

## 1. Importing the Client

```python
from easy_acumatica import AcumaticaClient
```

No additional packages are needed—everything is bundled under the top‑level `easy_acumatica` module.

---

## 2. Creating an Instance

Instantiate `AcumaticaClient` with your connection parameters. Instantiation automatically logs in.

```python
client = AcumaticaClient(
    base_url = "https://demo.acumatica.com",
    username = "admin",
    password = "Pa$$w0rd",
    tenant = "Company",
    branch = "HQ",
    locale = "en-US",   # optional, defaults to server setting
    verify_ssl = True        # default True, set False to skip TLS checks
)
```

**Parameters:**

- `base_url` (str): Root URL of the Acumatica site (no trailing slash).
- `username` (str): Your Acumatica user name.
- `password` (str): Your Acumatica password.
- `tenant` (str): Target tenant (company) code.
- `branch` (str): Branch code within the tenant.
- `locale` (str, optional): UI locale; omit or pass `None` to use server default.
- `verify_ssl` (bool): Whether to validate SSL certificates.

---

## 3. Session Lifecycle

The client manages a single authenticated HTTP session via `requests.Session`.

### 3.1 Automatic Login

- On instantiation, `login()` is called under the hood.
- You can call `client.login()` manually if needed:
  ```python
  status = client.login()  # 200 for first login, 204 if already logged in
  ```

### 3.2 Logout and Cleanup

- Call `client.logout()` to end the session and clear cookies:

  ```python
  status = client.logout()  # 200 on first logout, 204 if no active session
  ```

- A logout is also registered to run automatically at interpreter exit via `atexit`.

---

## 4. Sub‑Services and Properties

Access Acumatica endpoints through typed sub‑services attached to the client:

```python
client.contacts  # ContactsService for fetching/updating contacts
client.records   # RecordsService for generic CRUD operations
```

| Property     | Type               | Description                               |
| ------------ | ------------------ | ----------------------------------------- |
| `session`    | `requests.Session` | Underlying HTTP session for all requests. |
| `contacts`   | `ContactsService`  | Methods for Contact entities.             |
| `records`    | `RecordsService`   | Generic record create/read/update/delete. |
| `codes`   | `CodesService`  | Allows for creation of payroll, benefit, and earning codes.|
| `customers`    | `CustomersService`   | Methods for Customer entities. |
| `files`    | `FilesService`   | Generic file create/read/update/delete. |

---

## 5. Usage Examples

### 5.1 Fetching Contacts

```python
# Retrieve a list of contacts (returns JSON-decoded dict)
contacts = client.contacts.get_contacts("24.200.001")
print(contacts)
```

### 5.2 Creating a Record

Combine `AcumaticaClient` with `RecordBuilder` to post new records:

```python
from easy_acumatica.models.record_builder import RecordBuilder

# Build payload for a new Customer
payload = (
    RecordBuilder()
        .field("CustomerID", "JOHNGOOD")
        .field("CustomerName", "John Good")
)

# Send create request
response = client.records.create_record(
    api_version = "24.200.001",
    endpoint = "Customer",
    builder = payload
)
print(response)
```

### 5.3 Explicit Logout

```python
client.logout()  # optional, automatic at exit otherwise
```