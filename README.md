# senzing-generic-entity-specification-RFC8927

An [RFC 8927][] [JSON Type Definition (JTD)][jtd] schema for the
[Senzing Entity Specification][entity-spec].

## Overview

[`senzing-record.jtd.json`](senzing-record.jtd.json) encodes the
Senzing Generic Entity Specification as a machine-readable JTD schema.
It can be used for:

- **Validation** — check that records conform to the Senzing attribute
  vocabulary before loading them into the engine.
- **Code generation** — JTD tooling (`jtd-codegen`) can produce typed
  structs/classes in Go, Java, Python, TypeScript, and other languages.
- **Documentation** — each feature type is defined with `metadata`
  annotations describing its purpose, importance, and usage guidance.

## Schema structure

### Root record

| Property | Required | Description |
| --- | --- | --- |
| `DATA_SOURCE` | Yes | Short, stable code naming the data source (e.g., `CUSTOMERS`) |
| `RECORD_ID` | No (strongly recommended) | Unique identifier within `DATA_SOURCE` |
| `FEATURES` | No | Array of feature objects |
| *(additional)* | No | Arbitrary scalar payload attributes (e.g., `STATUS`, `CREATE_DATE`) |

`additionalProperties` is `true` at the root level to allow payload
attributes that Senzing passes through but does not use for resolution.

### Feature objects

The `FEATURES` array contains objects where each object's attributes
belong to a single feature type (NAME, ADDRESS, PHONE, etc.).

The validating definition (`feature-element`) lists **all** known Senzing
attributes as `optionalProperties`. This catches misspelled attribute names
and enforces that values are strings, while allowing any valid
single-feature object to pass.

Individual feature-type definitions (e.g., `feature-name`,
`feature-address`) are included in `definitions` for documentation and
code generation. They describe which attributes belong together and which
are required within that feature type.

### JTD limitations

RFC 8927 has no "oneOf" or untagged-union construct. Because Senzing
feature objects are implicitly typed by their attributes (not by an
explicit discriminator field), the schema **cannot**:

- Enforce that a feature object contains attributes from only one
  feature type.
- Enforce required attributes within a specific feature type
  (e.g., that a PHONE object must have `PHONE_NUMBER`).
- Enforce mutual exclusivity (e.g., person name fields vs.
  `NAME_ORG` in the same object).

These constraints are documented in the per-feature `metadata` and
should be enforced by application-level validation if needed.

## Feature types

The schema defines the following feature types:

| Definition | Feature | Category | Importance |
| --- | --- | --- | --- |
| `feature-record-type` | RECORD_TYPE | classification | high |
| `feature-name` | NAME | pii | high |
| `feature-address` | ADDRESS | pii | high |
| `feature-phone` | PHONE | pii | medium |
| `feature-email` | EMAIL | pii | medium |
| `feature-dob` | DOB | pii | high |
| `feature-dod` | DOD | pii | low-medium |
| `feature-gender` | GENDER | demographic | low-medium |
| `feature-nationality` | NATIONALITY | demographic | low |
| `feature-citizenship` | CITIZENSHIP | demographic | low |
| `feature-place-of-birth` | POB | demographic | low |
| `feature-registration-date` | REGISTRATION_DATE | organizational | low-medium |
| `feature-registration-country` | REGISTRATION_COUNTRY | organizational | low |
| `feature-passport` | PASSPORT | identifier | high |
| `feature-drlic` | DRLIC | identifier | high |
| `feature-ssn` | SSN | identifier | high |
| `feature-national-id` | NATIONAL_ID | identifier | high |
| `feature-tax-id` | TAX_ID | identifier | high |
| `feature-other-id` | OTHER_ID | identifier | medium |
| `feature-account` | ACCOUNT | identifier | medium |
| `feature-duns` | DUNS_NUMBER | identifier | medium |
| `feature-npi` | NPI_NUMBER | identifier | medium |
| `feature-lei` | LEI_NUMBER | identifier | medium |
| `feature-website` | WEBSITE | digital | low |
| `feature-linkedin` | LINKEDIN | social | medium |
| `feature-facebook` | FACEBOOK | social | medium |
| `feature-twitter` | TWITTER | social | medium |
| `feature-skype` | SKYPE | social | medium |
| `feature-zoomroom` | ZOOMROOM | social | medium |
| `feature-instagram` | INSTAGRAM | social | medium |
| `feature-whatsapp` | WHATSAPP | social | medium |
| `feature-signal` | SIGNAL | social | medium |
| `feature-telegram` | TELEGRAM | social | medium |
| `feature-tango` | TANGO | social | medium |
| `feature-viber` | VIBER | social | medium |
| `feature-wechat` | WECHAT | social | medium |
| `feature-employer` | EMPLOYER | association | low-medium |
| `feature-group-association` | GROUP_ASSOCIATION | association | low-medium |
| `feature-group-assn-id` | GROUP_ASSN_ID | association | low-medium |
| `feature-trusted-id` | TRUSTED_ID | control | high |
| `feature-rel-anchor` | REL_ANCHOR | relationship | medium |
| `feature-rel-pointer` | REL_POINTER | relationship | medium |

## Example records

### Person

```json
{
  "DATA_SOURCE": "CUSTOMERS",
  "RECORD_ID": "1001",
  "FEATURES": [
    { "RECORD_TYPE": "PERSON" },
    { "NAME_TYPE": "PRIMARY", "NAME_LAST": "Smith", "NAME_FIRST": "Robert" },
    { "DATE_OF_BIRTH": "1978-12-11" },
    { "ADDR_TYPE": "HOME", "ADDR_LINE1": "123 Main Street", "ADDR_CITY": "Las Vegas", "ADDR_STATE": "NV", "ADDR_POSTAL_CODE": "89132" },
    { "PHONE_TYPE": "MOBILE", "PHONE_NUMBER": "702-919-1300" },
    { "DRIVERS_LICENSE_NUMBER": "112233", "DRIVERS_LICENSE_STATE": "NV" },
    { "EMAIL_ADDRESS": "bsmith@work.com" }
  ],
  "STATUS": "Active"
}
```

### Organization

```json
{
  "DATA_SOURCE": "CUSTOMERS",
  "RECORD_ID": "ORG1001",
  "FEATURES": [
    { "RECORD_TYPE": "ORGANIZATION" },
    { "NAME_ORG": "Acme Corporation" },
    { "ADDR_TYPE": "BUSINESS", "ADDR_FULL": "500 Industrial Way, Austin, TX 78701, US" },
    { "PHONE_NUMBER": "+1-512-555-2000" },
    { "TAX_ID_TYPE": "EIN", "TAX_ID_NUMBER": "12-3456789", "TAX_ID_COUNTRY": "US" },
    { "LEI_NUMBER": "5493001KJTIIGC8Y1R12" },
    { "WEBSITE_ADDRESS": "acme.example.com" }
  ],
  "NAICS_CODE": "541511"
}
```

## Validation

### Python

```bash
pip install jtd
```

```python
import json
import jtd

with open("senzing-record.jtd.json") as f:
    schema = jtd.Schema.from_dict(json.load(f))

record = {
    "DATA_SOURCE": "TEST",
    "RECORD_ID": "1",
    "FEATURES": [
        {"NAME_FIRST": "Jane", "NAME_LAST": "Doe"}
    ]
}

errors = jtd.validate(schema=schema, instance=record)
print("Valid" if not errors else errors)
```

### Command line (jtd-validate)

```bash
echo '{"DATA_SOURCE":"TEST","FEATURES":[{"NAME_FIRST":"Jane"}]}' \
  | jtd-validate senzing-record.jtd.json
```

## References

- [Senzing Entity Specification][entity-spec]
- [RFC 8927 — JSON Type Definition][rfc8927]
- [JTD website][jtd]

[entity-spec]: https://www.senzing.com/docs/entity_specification/
[rfc8927]: https://www.rfc-editor.org/rfc/rfc8927
[jtd]: https://jsontypedef.com/
[RFC 8927]: https://www.rfc-editor.org/rfc/rfc8927
