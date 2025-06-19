This page dives deep into using `Filter` and `QueryOptions` from **easy-acumatica** to build flexible, type-safe OData-v3 queries without manual string manipulation.

---

## 1. Importing the Helpers

```python
from easy_acumatica.models.filter_builder import Filter, QueryOptions
```

## 2. The `Filter` Class

`Filter` provides a fluent API for constructing individual or compound OData `$filter` expressions. Each method returns a **new** `Filter` instance (immutable design).

### 2.1 Simple Predicates

* **Equality**

  ```python
  f1 = Filter().eq("Quantity", 10)
  assert f1.build() == "Quantity eq 10"
  ```
* **Greater Than / Less Than**

  ```python
  f2 = Filter().gt("Price", 99.99)
  f3 = Filter().lt("Price", 150)
  ```
* **String Contains** (uses `substringof` under the hood)

  ```python
  f4 = Filter().contains("CustomerName", "Acme")
  # => "substringof('Acme',CustomerName)"
  ```

> **Note:** Strings are automatically quoted and escaped.
> E.g.,
>
> ```python
> Filter().eq("Name", "O'Connor")
> # => "Name eq 'O''Connor'"
> ```

### 2.2 Custom‑Field References

You can refer to Acumatica custom‑fields (Usr… fields) via the static `cf(...)` helper:

```python
cf_expr = Filter.cf("Decimal", "Document", "CuryBalanceWOTotal")
# => "cf.Decimal(f='Document.CuryBalanceWOTotal')"

// use in a predicate:
f_amount = Filter().eq(cf_expr, "0M")
# => "cf.Decimal(f='Document.CuryBalanceWOTotal') eq '0M'"
```

### 2.3 Combining Filters

* **Logical AND**

  ```python
  f_and = Filter().eq("Status", "Open").and_(Filter().gt("Amount", 1000))
  # => "Status eq 'Open' and Amount gt 1000"
  ```
* **Logical OR**

  ```python
  f_or = Filter().contains("Notes", "urgent").or_(Filter().lt("DueDate", "2025-01-01"))
  ```
* **Nested Composition**

  ```python
  complex = (
      Filter()
      .eq("Type", "Invoice")
      .and_(
          Filter()
          .contains("CustomerID", "123")
          .or_(Filter().gt("Total", 500))
      )
  )
  # => "Type eq 'Invoice' and (substringof('123',CustomerID) or Total gt 500)"
  ```

---

## 3. The `QueryOptions` Class

`QueryOptions` bundles common OData parameters:
`$filter`, `$expand`, `$select`, `$top`, `$skip` **and** `$custom`.
Call `.to_params()` to get a `dict` suitable for `requests.get(..., params=...)`.

### 3.1 Basic Usage

```python
flt = Filter().eq("Category", "Hardware").and_(Filter().lt("Stock", 20))
opts = QueryOptions(
    filter=flt,
    select=["ItemID", "Name", "Stock"],
    top=10
)
print(opts.to_params())
# {
#   '$filter': "Category eq 'Hardware' and Stock lt 20",
#   '$select': 'ItemID,Name,Stock',
#   '$top': '10'
# }
```

### 3.2 Using `$expand`

Retrieve related entities in one call:

```python
opts2 = QueryOptions(
    filter=flt,
    expand=["Supplier", "WarehouseLocation"],
    select=["ItemID", "Supplier/SupplierName"]
)
# => params['$expand'] == 'Supplier,WarehouseLocation'
```

### 3.3 Skip & Pagination

```python
page1 = QueryOptions(filter=flt, top=20, skip=0)
page2 = QueryOptions(filter=flt, top=20, skip=20)
```

### 3.4 Custom Fields (`$custom`)

Request custom‑fields or user‑defined selectors:

```python
opts_c = QueryOptions(
    filter=flt,
    select=["ContactID", "DisplayName"],
    custom=["ItemSettings.UsrRepairItemType","OtherView.UsrFlag"]
)
print(opts_c.to_params())
# {
#   '$filter': "Category eq 'Hardware' and Stock lt 20",
#   '$select': 'ContactID,DisplayName',
#   '$custom': 'ItemSettings.UsrRepairItemType,OtherView.UsrFlag'
# }
```

---

## 4. Raw String Filters

If you need advanced OData syntax, supply a raw string:

```python
opts_raw = QueryOptions(
    filter="substringof('special',Description) eq true and Price gt 100",
    select=["Description", "Price"]
)
```

---

## 5. Advanced Examples

### 5.1 Combining Multiple Conditions

```python
# paid invoices > $1,000 for CUST100 with 'urgent' notes
f_paid = Filter().eq("IsPaid", True)
f_amt = Filter().gt("TotalAmt", 1000)
f_cust = Filter().eq("CustomerID", "CUST100")
f_notes = Filter().contains("Notes", "urgent")

combined = f_paid.and_(f_amt).and_(f_cust).and_(f_notes)
params = QueryOptions(filter=combined, select=["InvoiceNbr","TotalAmt"]).to_params()
```

### 5.2 Mixing Expand and Filters

```python
# get shipped orders with line items
f_status = Filter().eq("OrderStatus", "Shipped")
opts = QueryOptions(
    filter = f_status,
    expand = ["OrderLines"],
    select = ["OrderNbr","OrderLinesQty","OrderLinesAmount"]
)
```