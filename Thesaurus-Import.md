The **Thesaurus Import** feature in ElasticSuite is a powerful but technical feature. It allows administrators and integrators to efficiently manage thesaurus entries using native Magento 2 ImportExport framework. The implementation follows Magento 2 best practices while ElasticSuite adds additional specific logic, validations, and error handling.

The import system provides a CSV-based mechanism to create, update, replace and delete thesaurus rules through **System -> Import -> ElasticSuite Thesaurus** menu in the Magento Back Office.

This article explains **how the import was designed by the ElasticSuite team**, how CSV files are interpreted, the role of the `thesaurus_id` column, and recommended best practices for successful imports.

## Import Flow Diagram

The following diagram illustrates how ElasticSuite processes thesaurus imports.

*High-level Flow*:
```
┌────────────────────┐
│ Start Import       │
└───────┬────────────┘
        ▼
┌────────────────────┐
│ Read CSV in Bunches│
└───────┬────────────┘
        ▼
┌────────────────────┐
│ Validate Each Row  │
└───────┬────────────┘
        │
        ├─ Invalid → Skip + Report Error
        │
        ▼
┌────────────────────────────┐
│ Normalize Stores & Terms   │
└───────┬────────────────────┘
        ▼
┌────────────────────────────┐
│ Group Rows by thesaurus_id │
└───────┬────────────────────┘
        ▼
┌────────────────────────────┐
│ Apply Import Behavior      │
│ (APPEND / REPLACE / DELETE)│
└───────┬────────────────────┘
        ▼
┌────────────────────────────┐
│ Persist Thesaurus Data     │
└───────┬────────────────────┘
        ▼
┌────────────────────────────┐
│ Import Complete            │
└────────────────────────────┘
```

## CSV structure

The import mechanism expects that the following columns to be present in the CSV file:

- `thesaurus_id`

- `name`

- `type`

- `terms_relations`

- `stores`

- `is_active`

#### Column Semantics:
|**Column name**|**Required**|**Notes**|
|--- |--- |--- |
**`thesaurus_id`** | Optional | When empty, the row is treated as a **create** operation. When provided, it is used to **update**, **replace** or **delete** an existing thesaurus depending on the selected behavior. 
**`name`** | Yes | The display name of the thesaurus.
**`type`** | Yes | Must be `synonym` or `expansion`.
**`terms_relations`** | Yes | Defines the thesaurus terms and their relations. Parsed and normalized internally by the import provider.
**`stores`** | Optional | A list of store identifiers. Processed and normalized during import.
**`is_active`** | Yes | Must be `0` or `1`.


### Legacy CSV Compatibility:

* CSV files **without `thesaurus_id`** column are fully supported.

  **However**, it is strongly recommended to include this column in CSV files (the column **must exist**, but the value **may be empty or filled**).

* Rows without `thesaurus_id` values are always treated as **new thesauri**.

* Mixed CSV files (rows with and without IDs) are supported in APPEND and REPLACE modes.


### Example CSV:
```
thesaurus_id,name,type,terms_relations,stores,is_active
,Thesaurus_Synonym,synonym,"woman,women;man,men",default,1
2,Thesaurus_Expansion,expansion,"sport:fitness,gym,running;bottom:skirt,pant,short",default,1
```


## Auto-increment Notes

The **`thesaurus_id` column** maps directly to the primary key of the thesaurus entity in the database.

**Important considerations:**
* The **`thesaurus_id`** column **is auto-incremented**.

* Import **never resets** auto-increment values.

* Deleting thesauri does **not reuse IDs**.

* In REPLACE mode, records are deleted and recreated, resulting in **new IDs**.

* Leaving **`thesaurus_id`** empty is the recommended and safest way to create new thesauri.

*Example:*
* Thesaurus IDs `1, 2, 3` were deleted.

* Auto-increment is now `5`.

* You **cannot recreate ID 2**, importing a CSV with `thesaurus_id = 2` will **never work**.


## Supported Import Behaviors

The Thesaurus Import mechanism by ElasticSuite supports the three standard Magento behaviors:

### APPEND (Add / Update)

**Purpose:** Create new thesauri and update existing ones without deleting data.

**Behavior:**
* Rows without a **`thesaurus_id`** are treated as **new thesauri**.

* Existing thesauri are updated only if a **`thesaurus_id` is provided**.

* Rows with non-existing **`thesaurus_id`** are silently skipped.

* No deletions are performed.

* Partial data import possible.

If no thesaurus is created or updated and no blocking row-level errors occur, a **global no-op warning** is shown:

> *Import completed but no thesaurus was created or updated. If your CSV file contains a "thesaurus_id" value, ensure that thesaurus with this ID exists. To create a new thesaurus, leave the "thesaurus_id" column empty.*

#### CSV Examples per Import Behavior:

1. **Create new thesaurus**
```
thesaurus_id,name,type,terms_relations,stores,is_active
,Thesaurus_Synonym,synonym,"woman,women",default,1
```

*Result:*
```
Created: 1, Updated: 0, Deleted: 0
```

2. **Update existing thesaurus**

*Notes:* Let's assume that thesaurus with `thesaurus_id = 1` exists.
```
thesaurus_id,name,type,terms_relations,stores,is_active
1,Thesaurus_Synonym,synonym,"woman,women;man,men",default,1
```

*Result:*
```
Created: 0, Updated: 1, Deleted: 0
```

3. **No-op APPEND (IDs do not exist)**
```
thesaurus_id,name,type,terms_relations,stores,is_active
999,Invalid,synonym,"woman,women;man,men",default,1
```

*Result:*
```
Created: 0, Updated: 0, Deleted: 0

Import completed but no thesaurus was created or updated. If your CSV file contains a "thesaurus_id" value, ensure that thesaurus with this ID exists. 
To create a new thesaurus, leave the "thesaurus_id" column empty.
```

### REPLACE

**Purpose:** Fully recreate existing thesauri.

**Behavior:**
* Only rows referencing **existing thesauri** are processed.

* Existing thesauri referenced by **`thesaurus_id`** are deleted first.

* Imported rows then fully recreate those thesauri with data from the CSV.

* Rows referencing **non-existing IDs are ignored**.

If no valid thesaurus exists to replace, a row-level error is raised:

> *Thesaurus with provided ID does not exist. If your CSV file contains a "thesaurus_id" value, ensure that thesaurus with this ID exists.*

In this case, no global warning is displayed.


#### CSV Examples per Import Behavior:

1. **Replace existing thesaurus**

*Notes:* Let's assume that thesaurus with `thesaurus_id = 1` exists.
```
thesaurus_id,name,type,terms_relations,stores,is_active
1,Thesaurus_Synonym,synonym,"man,men",default,1
```

*Flow:*
1. Thesaurus with `thesaurus_id = 1` is deleted
2. Recreated with new data

*Result:*
```
Created: 1, Updated: 0, Deleted: 1
```

2. **Invalid IDs**
```
thesaurus_id,name,type,terms_relations,stores,is_active
999,Invalid_Synonym,synonym,"woman,women;man,men",default,1
```

*Result:*
```
Thesaurus with provided ID does not exist. If your CSV file contains a "thesaurus_id" value, ensure that thesaurus with this ID exists.
```
*Notes:* No global warning — row-level error explains failure.

### DELETE

**Purpose:** Remove existing thesauri.

**Behavior:**

* Existing thesauri referenced by **`thesaurus_id`** are removed.

* Each row must reference an existing thesaurus.

* Rows without a valid **`thesaurus_id`** are ignored.

* No new thesauri are created in this mode.

If no valid thesaurus can be deleted, a row-level error is raised explaining the no-op situation.

#### CSV Examples per Import Behavior:

1. **Delete existing thesaurus**

*Notes:* Let's assume that thesaurus with `thesaurus_id = 1` exists.
```
thesaurus_id,name,type,terms_relations,stores,is_active
1,Thesaurus_Synonym,synonym,"man,men",default,1
```

*Result:*
```
Created: 0, Updated: 0, Deleted: 1
```

2. **Invalid IDs**
```
thesaurus_id,name,type,terms_relations,stores,is_active
999,Invalid,synonym,"woman,women;man,men",default,1
```

*Result:*
```
Thesaurus with provided ID does not exist. If your CSV file contains a "thesaurus_id" value, ensure that thesaurus with this ID exists.
```
*Notes:* No global warning — row-level error explains failure.


## Duplicate Term Handling

ElasticSuite applies **type-specific duplicate detection**:

**Synonym Thesaurus**

* Duplicate synonym terms are validated **across all thesauri**.

* Legacy behavior is preserved for backward compatibility.

**Expansion Thesaurus**

* Duplicate reference terms (LHS) are checked **within the same thesaurus**.

* Target terms (RHS) are not globally restricted.

This ensures predictable search behavior and avoids ambiguous rewrites.


## Recommended Best Practices

* Prefer **APPEND** for day-to-day updates and incremental changes

* Use **REPLACE** only when you intend to fully rebuild existing thesauri

* Use **DELETE** exclusively for cleanup operations

* Leave **`thesaurus_id`** empty when creating new thesauri

* Ensure the **`thesaurus_id`** exists in the database in APPEND, REPLACE and DELETE modes

* Understand that rules will be **fully replaced** in REPLACE mode

* Always export existing thesauri first before **REPLACE**

* Validate CSV files in a staging environment before production import to verify counters and warnings.

**What NOT to do**

* Import fixed IDs into a fresh environment

* Expect missing IDs to be auto-created


## TL;DR

Most user confusion does **not** come from bugs — it comes from **implicit behavior that is not visible in the UI** and not uderstading the **role of the** `thesaurus_id` **column**. The import system is **working as designed** — but the design intent was not always clear to users.

This article closes that gap. Once users understand this model, confusion drops dramatically.
