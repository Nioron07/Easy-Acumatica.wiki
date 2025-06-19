Easy-Acumatica is a **typed Python wrapper** for Acumatica ERP’s contract-based REST API.  
It removes the boilerplate of manual HTTP calls while keeping everything transparent and test-friendly.

---

## Key Features

### Robust API Client  
* Automatic login/logout with tenant, branch and locale support.  
* Single `requests.Session` reused across all calls.

### Modular Services  
* **Sub-services** for specific entities (e.g. `ContactsService`).  
* **RecordsService** provides generic CRUD for any top-level entity.

### Fluent Builders  
* `RecordBuilder` assembles complex JSON payloads (linked, detail, custom blocks).  
* Entity-specific builders (`ContactBuilder`, etc.) add domain-specific shortcuts.  
* `Filter` and `QueryOptions` supply a typed DSL for OData queries.

### Uniform Error Handling  
* `_raise_with_detail()` converts Acumatica validation payloads into readable `RuntimeError`s while preserving the original `HTTPError`.

### Test-First Design  
* All HTTP traffic goes through `requests`, so `requests-mock` slots in without adapters.  
* Reference pytest modules demonstrate expected patterns.
