# Schema Abstractions

## Objects

- AbstractSchema
  - Concrete Schemas
- AbstractSchemaElement
  - Concrete SchemaElement
- Abstract SchemaReference [#6](../../issues/6) 
  - Concrete SchemaReference
- SchemaContainer

- DDHKey
  - RefKey - with version range

## Operations

### On whole Schema

- `prepare_get()`: Read preparations, returns schema with expanded references
- `prepare_put()`: Write preparations, with checks:
  - version check
    - References to this schema by others: 
      - Workflow asking upwards to update version
    - References by this schema to other schema: Check existance
  - shadowing check - cannot overwrite within an existing schema (where schema extends below element)
- `extract_annotations(self)`: Walk Schema and put annotations into attributes
  - references by path
  - qualifications of elements such as sensitivities
- `expand_references()`: Walk through all references and expand them if they have the same format

### On Schema Elements / Paths
- add / replace an element

### On Schema and Data

- `validate(self,data)` \[write\]: Validate data against schema 
- `apply_restrictions(self,data,access)` \[read\]: Apply privacy restrictions, such as sensitive attribute removal and anonymization
