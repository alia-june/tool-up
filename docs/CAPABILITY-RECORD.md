# Capability records

Format version: 1.0.0. This is a catalog-specific record format. It does not redefine the referenced machine interface or its JSON constructs.

## Catalog fields

- `format_version`: version of this record contract.
- `owner`, `repository`: account and catalog identity.
- `emphasis`, `description`, `coverage`: focus and explicit inventory limits.
- `category_definitions`: extensible map of category keys to meanings.
- `entries`: capability records.

## Entry fields

| Field | Meaning |
|---|---|
| id | Stable account-qualified identifier. |
| name | Source-supported display name. |
| owner | Account responsible for the cataloged source. |
| categories | One or more keys from category_definitions. |
| purpose | Source-supported description of what the capability does. |
| when_to_use | Task situations supported by the source. |
| source | Repository, pinned revision, source URL, and evidence URLs supporting the record. |
| usage_entry_point | Authoritative starting URL; null if unknown. |
| prerequisites | Source-supported requirements; null if unknown, [] only if verified none. |
| related_capabilities | Known relationships as URLs or catalog IDs; [] means none recorded, not proof of no dependencies. |
| status | source_stated, availability, and runtime_validation; preserve distinctions between documents, implementations, plans, and services. |
| verification | date (YYYY-MM-DD), revision, and a plain description of the checks actually performed. |

Unknown scalar values use JSON null and an explanatory note in the surrounding description or status. Do not interpret unknown as available or unrestricted. Verification dates describe observations, not enduring freshness guarantees.

## Categories and growth

Category definitions live in catalog.json and are repeated in CATALOG.md. Labels can overlap. An adapter may also be a plugin; a flow may use tools and skills. Categories describe a capability's kind, while purpose and when_to_use explain task fit. Use other with an explicit description when existing kinds do not fit. Add a named category through a scoped, approved catalog change when useful.

## Maintenance rules

Read governing sources and any designated mining or standardization report before proposing extraction or transformation rules. Author entries manually from inspected evidence in the approved scope. Preserve provenance and source-stated limits. Update both catalog formats together and check their facts agree. A material schema, source, output, or batch-size change requires renewed scoped approval under AGENTS.md.
