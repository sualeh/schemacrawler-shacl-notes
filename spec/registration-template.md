Subject: URN namespace registration request: dbcatalog

Hello,

I am requesting review of a formal URN namespace registration for "dbcatalog", for names of objects in relational database metadata. The registration template from RFC 8141, Appendix A, follows. I would welcome your comments.

Thank you,  
Sualeh Fatehi

---

## Namespace Identifier

`dbcatalog`

## Version

1

## Date

2026-12-23

## Registrant

- **Name:** Sualeh Fatehi
- **Organization:** SchemaCrawler, <https://www.schemacrawler.com/>
- **Designated contact:** Sualeh Fatehi
- **Email:** <sualeh@hotmail.com>
- **Change controller:** Sualeh Fatehi, SchemaCrawler

## Purpose

The `dbcatalog` namespace provides persistent, location-independent URNs for *named positions* in the metadata of logical relational databases. Named positions include catalogs, schemas, tables and views, columns, named constraints, indexes, triggers, routines, sequences, synonyms, and named column memberships in keys and indexes. The namespace is independent of any particular database product, driver, or metadata tool.

The identified resource is a position described by a stable database scope, object kind, and stored names. It is **not** the physical instance or lifetime of the database object occupying that position. Recreating an object at the same position can result in the same URN; moving or renaming it results in a different URN. URNs do not convey access rights, connection information, or an assertion that the object presently exists. The namespace is influenced by ISO/IEC 9075 terminology but does not require SQL-standard conformance.

## Syntax

Canonical URNs have the form:

```text
urn:dbcatalog:v1:<scope>:<type>:<path>
```

The `<scope>` is a controlled DNS domain and database identifier, a UUID, or the local placeholder `_`. The `<type>` is one of the object-type tokens defined in Section 4, including compound `<key-type>:key_column` tokens. The `<path>` consists of a fixed number of slash-separated stored-name segments determined by object type. Section 3 gives the ABNF and semantic validation rules; Sections 4 and 5 specify object types, stored-name selection, UTF-8 percent encoding, reserved placeholder treatment, and canonical serialization.

The `urn` scheme and `dbcatalog` namespace identifier are case-insensitive for URN-equivalence. Namespace-specific fixed tokens and stored names are case-sensitive. Namespace-specific meanings for RFC 8141 r-components, q-components, and f-components are **not defined**. Producers do not emit these components. RFC 8141 governs their general processing.

## Assignment

The namespace uses **distributed assignment**. No central registration of individual database-object URNs is required or provided by the namespace administrator.

1. A party authorized to designate a logical database assigns its scope. A DNS-based scope uses a domain the assigner controls and a stable database identifier unique within that domain. Alternatively, the assigner creates and preserves an RFC 9562 UUID for the logical database. An assigner MUST NOT knowingly reassign a global scope to an unrelated logical database.
2. A producer reads the database's stored metadata names and constructs the object type and path according to Sections 3–5. It MUST preserve the stored name's case and Unicode sequence, apply the prescribed encoding, and MUST NOT invent a missing object's own name.
3. `_` as scope is permitted only for local descriptions. Equal local-scope URNs from separate descriptions do not establish common identity and MUST NOT be treated as globally unique identifiers.
4. The same global scope MAY be intentionally used for corresponding copies of one logical database, such as test and production, when the assigner intends the same named positions to share identifiers.
5. The namespace administrator maintains the public syntax and assignment rules, not a registry of all assigned scopes or objects. Each domain or UUID scope assigner is responsible for retaining its own scope assignment and avoiding reuse.

## Security and Privacy

URNs may expose database structure and sensitive object names. A scope MUST NOT contain credentials, usernames, or connection strings. Names and decoded strings are untrusted input and MUST be escaped appropriately before use in SQL, HTML, filesystem paths, or shell commands. Unicode confusables and bidirectional control characters can mislead displays; consumers SHOULD make these apparent. A URN neither authenticates a producer nor proves the existence, provenance, ownership, or accessibility of a named object. See Section 10.

## Interoperability

This namespace is intended for exchange among database metadata tools, but interoperability is limited by the information available from each database and metadata interface. Different interfaces may report different catalog/schema boundaries, stored-name case, or generated names. Distinct objects may produce the same URN when the interface does not expose distinguishing metadata, especially overloaded routines and package routines. An unnamed object generally has no URN, except for an unnamed schema. Key-column membership URNs omit ordinal position and cannot distinguish repeated occurrences of a column in one index or key. The forms `%5F`, `%2E` and `%2E%2E` for the names `_`, `.` and `..` must not be decoded by generic URI normalization. A local `_` scope does not establish identity across independent descriptions. Consumers MUST NOT apply database collation, Unicode normalization, or percent-decoding to equate different URNs. See Sections 5, 7, and 8.

## Resolution

No global resolution mechanism or network resolution service is specified or required. A consumer MAY resolve a URN against metadata it already possesses, using the assigned scope and stored-name path. Resolution may fail if the database is unavailable, an object has moved or been removed, or metadata is ambiguous. The URN is not itself a locator or database connection endpoint. See Section 11.

## Documentation

[The `dbcatalog` URN Namespace](https://www.schemacrawler.com/dbcatalog-urn.html)

Section numbers in this template refer to that specification.

## Additional Information

- **Namespace-specific syntax version:** `v1`. Changes to existing identifier syntax, encoding, or meanings require a new namespace-specific version. Compatible new object types may be introduced by published revision.
- **URN equivalence:** RFC 8141 Section 3, without additional equivalence rules. Section 7 specifies canonical producer serialization.
- **Standards relationship:** Object terminology draws on ISO/IEC 9075. The namespace is not an ISO standard and does not require ISO SQL conformance.

## Revision Information

Not applicable. This is the initial registration.
