This article explains how the import was designed by the ElasticSuite team, how it actually works internally, and how to use it correctly.

ElasticSuite provides a CSV import feature to create, update, or replace thesaurus rules via **System -> Import -> ElasticSuite Thesaurus**.

****
## CSV structure

The CSV file **must always contain** the `thesaurus_id` column.

* The column **must exist**
* The value **may be empty or filled**, depending on the intended behavior.

Example:
```
thesaurus_id,reference_term,synonym_terms,type
,iphone,iphone 15|iphone pro,expansion
```
or
```
thesaurus_id,reference_term,synonym_terms,type
2,iphone,iphone 15|iphone pro,expansion
```

****
## Supported Import Behaviors

ElasticSuite supports the following Magento import behaviors:

### APPEND

* New thesaurus entries are added.
* Existing thesauri are updated only if a thesaurus_id is provided.
* Rows without a thesaurus_id are treated as new thesauri.
* Existing thesaurus data is never deleted in this mode.

**Typical use cases:**
* Adding new synonyms or expansions
* Updating a specific thesaurus
* Importing partial data

### REPLACE

* Existing thesauri referenced by thesaurus_id in the import file are deleted first.
* Imported rows then fully recreate those thesauri.
* Thesauri not referenced in the import file remain untouched.

**Typical use cases:***
* Full rebuild of specific thesauri
* Cleaning up corrupted or duplicated data
* Synchronizing thesaurus data from an external source

### DELETE