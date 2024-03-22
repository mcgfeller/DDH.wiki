**Modes are specified for the read and write operations, and sharing consents can be restricted and enhanced by modes.**

# Modes

## REST operation modes

## Consent modes

## Restrictions on modes operation modes by consent modes

## Implementation by capabilities

## Specific Modes

### Merge

Merge mode allows a DApp to bypass the restriction that only objects for which there are intersecting consents may be read in one transaction or session. If merge mode is invoked objects with no overlapping consent may be read (DDH paper 8.2.4).

|Requested Mode|Consented Mode|Effect|
|-|-|-|
|merge|-|error, requested mode must be consented|
|merge|merge|object is read, but ignored for check|
|-|-|object is checked for overlapping consents|
|-|merge|object is checked for overlapping consents|



