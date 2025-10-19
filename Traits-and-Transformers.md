Traits can be attached to any class. Transformers, capabilities, and privileges are subclasses of traits. 

In DDH, traits are mainly attached to Schemas. This allows modular execution of code for a given schema location and is triggered by various operations. 

# Class hierarchy
   
- Trait 
   - Transformer that transforms (or create or check) data
     - Capability of a schema, required by modes
       - Transformer on a schema
         - Validation
         - Load and Store        
    - Privilege that can be checked

- Collections:
  - Traits[Trait]
  - Transformers[Transformer]

# Transformer pipeline

Transformers are applied by `Transformers.apply(ta: TransformerArgs)`. The applicable transformers are selected by  `Transformers.select_for_apply()`, then brought into a sequence by `Transformers.sorted()`. Sorting is based on phase and the `.after` attribute, and uses a topological sort for the partial order.

If a trait fails, the pipeline is aborted and the traits in `DefaultTraits._AbortTransformer` is called. 

Traits are **compiled** before they are used (currently only called in `Transformers.apply()`). This is a flexible mechanism, which is currently used in `Trait.expand_traits()`, which adds traits returned by `Trait.additional_traits()`. Therefore, it is sufficient to declare `anonymization.Anonymize()` or `anonymization.Pseudonymize()` in a schema, and the auxiliary Capabilities are inserted automatically. 