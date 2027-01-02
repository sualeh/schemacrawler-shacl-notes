To: urn@ietf.org
Cc: Kurt Cagle <kurt.cagle@gmail.com>
Subject: URN namespace registration request: dbcatalog

Dear URN Designated Experts and members of the URN discussion list,

We are requesting a review of a formal URN namespace registration for "dbcatalog", for names of objects in relational database metadata. The registration template from RFC 8141, Appendix A, follows. We would welcome your comments.

Thank you,

Sualeh Fatehi and Kurt Cagle

---

## Namespace Identifier

`dbcatalog`

## Version

1

## Date

2027-01-01

## Registrant

- **Name:** Sualeh Fatehi
- **Organization:** SchemaCrawler, <https://www.schemacrawler.com/>
- **Designated contact:** Sualeh Fatehi
- **Email:** <sualeh@hotmail.com>
- **Change controller:** Sualeh Fatehi, SchemaCrawler

## Purpose

The `dbcatalog` namespace provides persistent, location-independent URNs for *named positions* in the metadata of logical relational databases. Named positions include catalogs, schemas, tables and views, columns, named constraints, indexes, triggers, routines, sequences, synonyms, and named column memberships in keys and indexes. Producers SHOULD NOT create URNs for objects whose names are known to be system-generated, that is, assigned by the database engine when none is declared and liable to differ when the database is rebuilt, including automatically named constraints and indexes. The namespace is independent of any particular database product, driver, or metadata tool.

The identified resource is a position described by a stable database scope, object kind, and stored names. It is **not** the physical instance or lifetime of the database object occupying that position. Recreating an object at the same position can result in the same URN; moving or renaming it results in a different URN. URNs do not convey access rights, connection information, or an assertion that the object presently exists. The namespace is influenced by ISO/IEC 9075 terminology but does not require SQL-standard conformance.

The namespace relates to existing identifier schemes as follows:

- **`urn:uuid`** (RFC 9562) can name a database but not the objects in it. A UUID is opaque, so it says nothing about a schema, table or column, and two tools cannot derive the same UUID for an object from its stored names without a further convention. This namespace uses a UUID as one form of scope, and adds the object type and path.
- **`tag:` URIs** (RFC 4151) use a similar domain and date, but define no database object model. The part after the date is chosen freely by whoever mints the tag, so there are no common object types, path segments or encoding rules, and two tools can name the same column differently.
- **JDBC URLs** locate a connection. Their syntax varies from driver to driver, and they usually name a host and port, so they change when a database moves or is copied. They can also carry a user name or password, and they have no syntax for the objects in a database.
- **W3C Direct Mapping IRIs** depend on a base IRI. They are made for the RDF data of a database, and name tables, rows, columns and foreign key references, but not routines, triggers, indexes or other constraints. The same column has a different IRI for each base IRI.
- **DataHub's `urn:li:dataset` names** are specific to that product. They are built from DataHub's own notions of data platform, dataset name and environment, so a tool that does not share that model cannot derive them from the database's metadata alone.

## Syntax

Canonical URNs have the form:

```text
urn:dbcatalog:v0:<scope>:<type>:<path>
```

The `<scope>` of a URN is either a DNS domain, a date on which the assigner controlled it, and a database identifier, as in `example.com,2027-01-01/books`, or a UUID. The placeholder `*` may be written in place of a scope, but it marks a local identifier, which is not a URN (Section 6). The `<type>` is one of the object-type tokens defined in Section 4, including compound `<key-type>:key_column` tokens. The `<path>` consists of a fixed number of slash-separated stored-name segments determined by object type. Section 3 gives the ABNF and semantic validation rules; Sections 4 and 5 specify object types, stored-name selection, UTF-8 percent encoding, reserved placeholder treatment, and canonical serialization.

The `urn` scheme and `dbcatalog` namespace identifier are case-insensitive for URN-equivalence. Namespace-specific fixed tokens and stored names are case-sensitive. Namespace-specific meanings for RFC 8141 r-components, q-components, and f-components are **not defined**. Producers do not emit these components. RFC 8141 governs their general processing.

## Assignment

Assignment in the registered namespace starts with `v1`. `v0` identifiers, which are used while the review is under way, are provisional and are not assigned in the registered namespace.

The namespace uses **distributed assignment**. No central registration of individual database-object URNs is required or provided by the namespace administrator.

1. A party authorized to designate a logical database assigns its scope. A DNS-based scope uses a domain, a UTC date in the form `YYYY-MM-DD`, and a database identifier unique within that domain and date. The assigner MUST have controlled the domain at 00:00 UTC on that date, so scopes stay distinct when a domain changes hands. The date MUST NOT be in the future when the scope is assigned. An assigner MAY assign a new scope with a later date to identify a version of the schema; URNs in the earlier scope remain valid. Alternatively, the assigner creates and preserves an RFC 9562 UUID for the logical database. An assigner MUST NOT reassign a global scope to an unrelated logical database.
2. A producer reads the database's stored metadata names and constructs the object type and path according to Sections 3–5. It MUST preserve the stored name's case and Unicode sequence, apply the prescribed encoding, and MUST NOT invent a missing object's own name. It MUST NOT create a URN for a routine whose specific name is unavailable if another routine of that kind has the same name in the schema.
3. `*` as scope is reserved for tools that need to use local scopes. An identifier with this scope is not a URN, and the namespace never assigns one. Equal local identifiers from separate descriptions do not establish common identity and MUST NOT be treated as globally unique identifiers.
4. The same global scope MAY be intentionally used for corresponding copies of one logical database, such as test and production, when the assigner intends the same named positions to share identifiers.
5. The namespace administrator maintains the public syntax and assignment rules, not a registry of all assigned scopes or objects. Each domain or UUID scope assigner is responsible for retaining its own scope assignment and avoiding reuse.

## Security and Privacy

URNs may expose database structure and sensitive object names. A scope MUST NOT contain credentials, usernames, or connection strings. Names and decoded strings are untrusted input and MUST be escaped appropriately before use in SQL, HTML, filesystem paths, or shell commands. Unicode confusables and bidirectional control characters can mislead displays; consumers SHOULD make these apparent. A URN neither authenticates a producer nor proves the existence, provenance, ownership, or accessibility of a named object. See Section 10.

## Interoperability

This namespace is intended for exchange among database metadata tools, but interoperability is limited by the information available from each database and metadata interface. Different interfaces may report different stored-name case, or whether names were generated. They may also report different catalog/schema boundaries; Section 4.1 fixes these for the databases that it lists. Producers SHOULD NOT create URNs for objects whose names are known to be system-generated. A fixed name that the engine always assigns, such as `PRIMARY` for a MySQL primary key, is not system-generated. Overloaded routines and package routines have no URN when the interface does not expose a stable specific name that tells them apart, so overloaded PostgreSQL functions and procedures have none. An object whose own name is unavailable generally has no URN; a schema is the main exception. Key-column membership URNs omit ordinal position and cannot distinguish repeated occurrences of a column in one index or key. The forms `%2E` and `%2E%2E` for the names `.` and `..` must not be decoded by generic URI normalization. A local `*` scope does not establish identity across independent descriptions. Consumers MUST NOT apply database collation, Unicode normalization, or percent-decoding to equate different URNs. See Sections 5, 7, and 8.

## Resolution

No global resolution mechanism or network resolution service is specified or required. A consumer MAY resolve a URN against metadata it already possesses, using the assigned scope and stored-name path. Resolution may fail if the database cannot be reached, an object has moved or been removed, or metadata is ambiguous. The URN is not itself a locator or database connection endpoint. See Section 11.

## Documentation

[The `dbcatalog` URN Namespace](https://www.schemacrawler.com/dbcatalog-urn.html), by Sualeh Fatehi and Kurt Cagle

Section numbers in this template refer to that specification.

## Additional Information

- **Namespace-specific syntax version:** `v0`, which is provisional while the review is under way and becomes `v1` when it is complete. `v0` identifiers are not assigned in the registered namespace. From `v1` on, changes to existing identifier syntax, encoding, or meanings require a new namespace-specific version. Compatible new object types may be introduced by published revision.
- **URN equivalence:** RFC 8141 Section 3, without additional equivalence rules. Section 7 specifies canonical producer serialization.
- **Standards relationship:** Object terminology draws on ISO/IEC 9075. The namespace is not an ISO standard and does not require ISO SQL conformance.
- **Continuity:** If the registrant can no longer maintain the namespace, Kurt Cagle, Semantical LLC (<kurt.cagle@gmail.com>), takes over as its maintainer and change controller. Existing URNs remain valid.

## Revision Information

Not applicable. This is the initial registration.
