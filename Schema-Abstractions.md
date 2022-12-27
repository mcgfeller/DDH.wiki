# Schema Abstractions

## Objects

- AbstractSchema
- Concrete Schemas
  - SchemaElement
- Abstract SchemaReference [#6](../../issues/6) 
  - Concrete SchemaReferece
- SchemaContainer

- DDHKey
  - RefKey - with version range

## Operations

### On whole Schema

- `get()`: Read with expanded references
- `put()`: Put, with shadowing checks
- `extract_annotations(self)`: Walk Schema and put annotations into attributes
  - references by path
  - qualifications of elements such as sensitivities
- `expand_references()`: Walk through all references and expand them if they have the same format

### On Schema Elements / Paths
- add / replace an element

### On Schema and Data

- `validate(self,data)` \[write\]: Validate data against schema 
- `apply_restrictions(self,data,access)` \[read\]: Apply privacy restrictions, such as sensitive attribute removal and anonymization
