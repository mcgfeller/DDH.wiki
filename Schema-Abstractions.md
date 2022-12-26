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

- get_references(self): Get all references by path
- get_qualifiers(self): Get qualifications of elements such as sensitivities
- expand_references: Walk through all references and expand them if they have the same format

### On Schema Elements / Paths
- add / replace an element

### On Schema and Data

- validate(self,data) \[write\]: Validate data against schema 
- apply_restrictions(self,data,access) \[read\]: Apply privacy restrictions, such as sensitive attribute removal and anonmization
