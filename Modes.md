# Modes

Modes are specified for the read and write operations, and sharing consents can be restricted and enhanced by modes.

## REST operation modes



## Consent modes

## Restrictions on modes operation modes by consent modes

## Implementation by capabilities

## Specific Modes

### Combine

`combine` mode allows a DApp to bypass the restriction that only objects for which there are intersecting consents may be read in one transaction or session. If combinemode is invoked objects with no overlapping consent may be read (DDH paper 8.2.4).

|Requested Mode|Consented Mode|Effect|
|-|-|-|
|combine|-|error, requested mode must be consented|
|combine|combine|object is read, but ignored for check|
|-|-|object is checked for overlapping consents|
|-|combine|object is checked for overlapping consents|



