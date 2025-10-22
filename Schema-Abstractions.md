# Schema Abstractions

The Schema is the main device to structure data, but also to attach attributes (metadata) and operations ([[Traits and Transformers|Traits and Transformers]]) to a schema. For example, suppose a schema supports anonymization (and carries the required annotations on its elements). In that case, it can be assigned the Anonymization _Capability,_ which in turn is invoked to perform the anonymization.

Capabilities, and generally Traits, form a [microkernel architecture](https://www.oreilly.com/library/view/software-architecture-patterns/9781098134280/ch04.html) centered around the Schema. 

Schemas are always attached to a unique key. 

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

- `after_schema_read()`: Read preparations, returns schema with expanded references
- `before_schema_write()`: Write preparations, with checks:
  - version check
    - References to this schema by others: 
      - Workflow asking upwards to update version
    - References by this schema to other schema: Check existance
  - shadowing check - cannot overwrite within an existing schema (where schema extends below element)
- `extract_annotations(self)`: Walk Schema and put annotations into attributes
  - references by path
  - qualifications of elements such as sensitivities
- `expand_references()`: Walk through all references and expand them if they have the same format
- `get_item(key) -> AbstractSchemaElement`: get a single item at key
- `set_item(key, s: AbstractSchemaElement)`: set (add or replace) a single item at key

### On Schema Elements / Paths
- add / replace an element

### On Schema and Data

- `AbstractSchema.after_data_read(data)`: Check data and apply capabilities
- `AbstractSchema.before_data_write(data)`: Validate and apply selected capabilities

## Traits and Transformers

Schemas may have [[Traits and Transformers|Traits and Transformers]].  Capabilities may be selected from `permissions.AccessMode`. 

- `apply_capabilities(self,access, transaction,data)` \[read\]: Apply privacy restrictions, such as sensitive attribute removal and anonymization
- `validate(self,data)` \[write\]: Validate data against schema - this is not a capability, as it is always triggered on write (not depending on mode). 

