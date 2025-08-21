Pseudonymization is the ability to share data without revealing one's identity (like Anonymization) but with the ability to receive feedback on the shared data. It is very useful for requesting offers based on one's data without sharing the identity. It is, therefore, a core capability of the DDH.

### Granting anonymous or pseudonymous access

Principals that receive consents must never see full keys (including the principal) in plain text. A pseudo principal must be generated and stored at the time of the grant, both for anonymous _and_ pseudonymous reads. 

The consentees will be able to see the anonymized keys using the consents received API (`/<principal>/org/ddh/consents/received`). This is the only way to build the key to retrieve the object, except for owners. Owners may request anonymous and pseudonymous using their true principal, to see an anonymized version of their data.  

Both anonymous and pseudonymous maps expire after a certain time, which is longer for pseudonymous, so users have time to write back.




### Sharing Data

### Receiving Responses