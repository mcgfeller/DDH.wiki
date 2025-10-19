Pseudonymization is the ability to share data without revealing one's identity (like Anonymization) but with the ability to receive feedback on the shared data. It is very useful for requesting offers based on one's data without sharing the identity. It is, therefore, a core capability of the DDH.

### Schema annotation

The schema needs to declare it supports anonymization bz declaring the transformer capabilities for anonymization:

```python
   caps = trait.Transformers(anonymization.Anonymize(), anonymization.Pseudonymize())
   sa = schemas.SchemaAttributes(version=self.version, transformers=caps)
```
`anonymization.Pseudonymize()` will automatically include `anonymization.AnonLookup()` and `anonymization.DePseudonymize()`; `anonymization.Anonymize()` will include`anonymization.AnonLookup()`, so these don't need to be added explicitly. 

With this, the schema confirms that all fields have been annotated with sensitivities: explicit id, quasi id, sensitive attribute (please refer to the paper for details). This is an example of a field declaration:

```python
    sensitive_attribute: str = py_schema.SchemaField(sensitivity=schemas.Sensitivity.sa)
```

Declared fields are anonymized and deanonymized in case of de-pseudonymization. 

### Granting anonymous or pseudonymous access

Principals that receive consents must never see full keys (including the principal) in plain text. A pseudo principal must be generated and stored at the time of the grant, both for anonymous _and_ pseudonymous reads. 

The consentees will be able to see the anonymized keys using the consents received API (`/<principal>/org/ddh/consents/received`). This is the only way to build the key to retrieve the object, except for owners. Owners may request anonymous and pseudonymous using their true principal, to see an anonymized version of their data.  

Both anonymous and pseudonymous maps expire after a certain time, which is longer for pseudonymous, so users have time to write back.


### Getting anonymized data

Anonymized and pseudonymized data is retrieved by normal get requests, including the mode `anonymous` or `pseudonymous`. The DDH key owner must be the anonymous owner as returned by the consents received call. 

### Writing Responses

The reason for a pseudonymized request is to follow up with a response. Data can be written normally, and all anonymized fields will be replaced by their original value.