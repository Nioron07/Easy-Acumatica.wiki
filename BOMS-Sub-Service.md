This guide covers the `BomsService`, which is your primary tool for creating and retrieving Bill of Material (BOM) records through the contract-based API.

## **1. Importing Helpers**

Before you start, import the necessary builders and query helpers. The `BomsService` methods rely on these to construct payloads and define query parameters.

```python
from easy_acumatica.models.bom_builder import BOMBuilder
from easy_acumatica.models.query_builder import QueryOptions
from easy_acumatica.filters import F
```

## **2. Understanding the Service's Purpose**

The `BomsService` provides methods for creating new Bills of Material and retrieving existing ones. The service interacts with the `BillOfMaterial` endpoint in the manufacturing module.

## **3. BomsService Methods**

The following table summarizes the primary methods available in the `BomsService`.

| Method | Description | Key Parameters |
| :--- | :--- | :--- |
| **`.create_bom()`** | Creates a new Bill of Material record. | `api_version`, `builder`, `options` |
| **`.get_boms()`** | Retrieves a list of BOMs or a single, specific BOM. | `api_version`, `bom_id`, `revision`, `options` |

## **4. Creating and Retrieving BOMs**

The primary workflow involves creating new BOMs or querying for existing ones.

### **`create_bom(api_version, builder, options)`**

This method creates a new BOM. You must provide a `BOMBuilder` instance containing the BOM's details, such as the inventory item it's for and its components.

**Example: Create a new BOM**

```python
from easy_acumatica.models.bom_builder import BOMBuilder

# 1. Build the BOM payload
bom_payload = (
    BOMBuilder()
    .bom_id("FINISHED-GOOD-01")
    .revision("A")
    .description("Initial production BOM")
    .add_material(
        component_id="RAW-PART-A",
        quantity=2,
        uom="EA"
    )
    .add_material(
        component_id="RAW-PART-B",
        quantity=1,
        uom="EA"
    )
)

# 2. Use the payload to create the record
try:
    new_bom = client.boms.create_bom("24.200.001", builder=bom_payload)
    print(f"Successfully created BOM: {new_bom['BOMID']['value']} Rev: {new_bom['Revision']['value']}")
except Exception as e:
    print(f"Failed to create BOM: {e}")
```

### **`get_boms(api_version, bom_id, revision, options)`**

This method can retrieve either a list of all BOMs or a single BOM if both `bom_id` and `revision` are provided.

**Example 1: Get a list of all active BOMs**

```python
# 1. Define query options
query = QueryOptions(
    filter=F.Active == True,
    select="BOMID,Revision,Description"
)

# 2. Retrieve the BOMs
try:
    all_boms = client.boms.get_boms("24.200.001", options=query)
    for bom in all_boms:
        print(f"BOM: {bom['BOMID']['value']}, Rev: {bom['Revision']['value']}")
except Exception as e:
    print(f"Failed to get BOMs: {e}")
```

**Example 2: Get a single, specific BOM with its materials expanded**
```python
# 1. Define query options to expand materials
query = QueryOptions(expand=["Materials"])

# 2. Retrieve the specific BOM
try:
    specific_bom = client.boms.get_boms(
        "24.200.001",
        bom_id="FINISHED-GOOD-01",
        revision="A",
        options=query
    )
    print(f"Retrieved BOM: {specific_bom['BOMID']['value']}")
    for material in specific_bom['Materials']:
        print(f"  - Component: {material['ComponentID']['value']}")
except Exception as e:
    print(f"Failed to get specific BOM: {e}")
```
