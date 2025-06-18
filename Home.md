# Easy-Acumatica — Wiki Home

Easy-Acumatica is a **typed Python wrapper** for Acumatica ERP’s contract-based REST API.  
It removes the boilerplate of manual HTTP calls while keeping everything transparent and test-friendly.

---

## Why Easy-Acumatica?

|                     | Easy-Acumatica | Raw REST calls |
|---------------------|---------------|----------------|
| Session management  | yes | no |
| Chainable record/query builders | yes | no |
| Typed payloads      | yes | no |
| Centralised error handling | yes | no |
| pytest-ready (requests-mock) | yes | — |
| Zero dependencies beyond `requests` | yes | — |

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

### Minimal Magic  
* No code generation or metaprogramming. The public surface is regular, inspectable Python.
