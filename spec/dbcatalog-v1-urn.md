# The `dbcatalog` URN Namespace

**Status:** Draft for IANA community review. Not registered.  
**Specification:** `v1`, draft 3, 2026-12-23  
**Namespace identifier:** `dbcatalog` (availability confirmed by applicant; registration pending)  
**Public specification URL:** [SchemaCrawler](https://www.schemacrawler.com/dbcatalog-urn.html) (updated text to be published)  
**Registrant and change controller:** Sualeh Fatehi, SchemaCrawler, <sualeh@hotmail.com>  
**License:** Eclipse Public License 2.0 (`EPL-2.0`)

## 1. Scope and conformance

This specification defines location-independent URNs for *named positions* in relational database metadata, independent of database product or metadata tool. It draws on ISO/IEC 9075 but does not require conformance to that standard. An identifier names a position, not a physical object lifetime, connection endpoint, or authorization. Excluded in `v1` are routine parameters, user-defined types, domains, privileges, users and roles, packages, rows, and values.

MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are interpreted as in BCP 14 when capitalized. A **producer** constructs URNs from stored metadata; a **consumer** interprets or compares them. An **unavailable** value is unknown, unspecified, unsupported, empty or whitespace-only. A **placeholder** is the single unencoded underscore `_`, used only where permitted.

## 2. IANA URN namespace registration template (proposed)

The following is a substantially completed **initial formal namespace registration** using the field names in RFC 8141, Appendix A. It is proposed registration text, not a claim of IANA acceptance.

### Namespace Identifier

`dbcatalog` (requested formal Namespace Identifier). **Availability confirmed by the applicant.** Registration remains subject to the applicable IANA review and approval process.

### Version

`1` (initial version of the IANA registration record). This is distinct from the `v1` prefix in the namespace-specific string.

### Date

**To be entered at submission:** `YYYY-MM-DD`. The draft was prepared on 2026-12-23; that is not necessarily the submission date.

### Registrant

- **Name:** Sualeh Fatehi
- **Organization/project:** SchemaCrawler
- **Designated contact:** Sualeh Fatehi
- **Email:** <sualeh@hotmail.com>
- **Registrant address:** **TO COMPLETE** (postal or organizational address, as applicable).
- **Change controller:** Sualeh Fatehi, SchemaCrawler, pending any subsequent published transfer of stewardship.

This application does not assert eligibility for the recognized-standards-body fast-track process.

### Purpose

The `dbcatalog` namespace provides persistent, location-independent URNs for *named positions* in the metadata of logical relational databases. Named positions include catalogs, schemas, tables and views, columns, named constraints, indexes, triggers, routines, sequences, synonyms, and named column memberships in keys and indexes. The namespace is independent of any particular database product, driver, or metadata tool.

The identified resource is a position described by a stable database scope, object kind, and stored names. It is **not** the physical instance or lifetime of the database object occupying that position. Recreating an object at the same position can result in the same URN; moving or renaming it results in a different URN. URNs do not convey access rights, connection information, or an assertion that the object presently exists. The namespace is influenced by ISO/IEC 9075 terminology but does not require SQL-standard conformance.

### Syntax

Canonical URNs have the form:

```text
urn:dbcatalog:v1:<scope>:<type>:<path>
```

The `<scope>` is a controlled DNS domain and database identifier, a UUID, or the local placeholder `_`. The `<type>` is one of the object-type tokens defined in Section 4, including compound `<key-type>:key_column` tokens. The `<path>` consists of a fixed number of slash-separated stored-name segments determined by object type. Section 3 gives the ABNF and semantic validation rules; Sections 4 and 5 specify object types, stored-name selection, UTF-8 percent encoding, reserved placeholder treatment, and canonical serialization.

The `urn` scheme and `dbcatalog` namespace identifier are case-insensitive for URN-equivalence. Namespace-specific fixed tokens and stored names are case-sensitive. Namespace-specific meanings for RFC 8141 r-components, q-components, and f-components are **not defined**. Producers do not emit these components. RFC 8141 governs their general processing.

### Assignment

The namespace uses **distributed assignment**. No central registration of individual database-object URNs is required or provided by the namespace administrator.

1. A party authorized to designate a logical database assigns its scope. A DNS-based scope uses a domain the assigner controls and a stable database identifier unique within that domain. Alternatively, the assigner creates and preserves an RFC 9562 UUID for the logical database. An assigner MUST NOT knowingly reassign a global scope to an unrelated logical database.
2. A producer reads the database's stored metadata names and constructs the object type and path according to Sections 3–5. It MUST preserve the stored name's case and Unicode sequence, apply the prescribed encoding, and MUST NOT invent a missing object's own name.
3. `_` as scope is permitted only for local descriptions. Equal local-scope URNs from separate descriptions do not establish common identity and MUST NOT be treated as globally unique identifiers.
4. The same global scope MAY be intentionally used for corresponding copies of one logical database, such as test and production, when the assigner intends the same named positions to share identifiers.
5. The namespace administrator maintains the public syntax and assignment rules, not a registry of all assigned scopes or objects. Each domain or UUID scope assigner is responsible for retaining its own scope assignment and avoiding reuse.

### Security and Privacy

URNs may expose database structure and sensitive object names. A scope MUST NOT contain credentials, usernames, or connection strings. Names and decoded strings are untrusted input and MUST be escaped appropriately before use in SQL, HTML, filesystem paths, or shell commands. Unicode confusables and bidirectional control characters can mislead displays; consumers SHOULD make these apparent. A URN neither authenticates a producer nor proves the existence, provenance, ownership, or accessibility of a named object. See Section 10.

### Interoperability

This namespace is intended for exchange among database metadata tools, but interoperability is limited by the information available from each database and metadata interface. Different interfaces may report different catalog/schema boundaries, stored-name case, or generated names. Distinct objects may produce the same URN when the interface does not expose distinguishing metadata, especially overloaded routines and package routines. An unnamed object generally has no URN, except for an unnamed schema. Key-column membership URNs omit ordinal position and cannot distinguish repeated occurrences of a column in one index or key. A local `_` scope does not establish identity across independent descriptions. Consumers MUST NOT apply database collation, Unicode normalization, or percent-decoding to equate different URNs. See Sections 5, 7, and 8.

### Resolution

No global resolution mechanism or network resolution service is specified or required. A consumer MAY resolve a URN against metadata it already possesses, using the assigned scope and stored-name path. Resolution may fail if the database is unavailable, an object has moved or been removed, or metadata is ambiguous. The URN is not itself a locator or database connection endpoint. See Section 11.

### Documentation

**Proposed stable specification:** [The `dbcatalog` URN Namespace](https://www.schemacrawler.com/dbcatalog-urn.html).

**Before submission:** publish this revision at that address (or provide another stable, publicly accessible specification URL), and ensure the published document matches the submitted registration text.

### Additional Information

- **Namespace-specific syntax version:** `v1`; changes to existing identifier syntax, encoding, or meanings require a new namespace-specific version. Compatible new object types may be introduced by published revision.
- **URN equivalence:** RFC 8141 Section 3, without additional equivalence rules; Section 7 specifies canonical producer serialization.
- **Namespace stewardship:** Sualeh Fatehi / SchemaCrawler, with the contact above as the proposed initial change controller.
- **Standards relationship:** Object terminology draws on ISO/IEC 9075; the namespace is not an ISO standard and does not require ISO SQL conformance.
- **Registration status:** Initial application. The applicant reports having confirmed that `dbcatalog` is available; IANA registration and approval have not yet occurred.

### Revision Information

Not applicable. This is the proposed **initial registration**, version 1. Subsequent revisions to the registration record should identify changes from prior versions.


## 3. Syntax

Canonical form:

```text
urn:dbcatalog:v1:<scope>:<type>:<path>
```

ABNF uses RFC 5234 core rules and RFC 7405 case-sensitive literals. The grammar describes canonical producer output; additional semantic restrictions follow.

```abnf
dbcatalog-urn = %s"urn:dbcatalog:v1:" scope ":" object
scope = "_" / uuid-scope / domain-scope
uuid-scope = 8lchex "-" 4lchex "-" 4lchex "-" 4lchex "-" 12lchex
domain-scope = dns-name "/" name
dns-name = dns-label *("." dns-label)
dns-label = lcalnum / (lcalnum *61(lcalnum / "-") lcalnum)
lcalnum = lcalpha / DIGIT
lcalpha = %x61-7A
lchex = DIGIT / %x61-66

object = %s"catalog:" name
       / %s"schema:" optional "/" optional
       / simple-type ":" schema-path "/" name
       / routine-type ":" schema-path "/" name "/" optional
       / table-child-type ":" schema-path "/" name "/" name
       / key-type %s":key_column:" schema-path "/" name "/" name "/" name
schema-path = optional "/" optional
simple-type = %s"table" / %s"sequence" / %s"synonym"
routine-type = %s"procedure" / %s"function" / %s"routine"
table-child-type = %s"column" / %s"trigger" / key-type
key-type = %s"primary_key" / %s"unique_key" / %s"foreign_key"
         / %s"check_constraint" / %s"table_constraint" / %s"index"
optional = "_" / name
name = 1*(unreserved / pct-encoded)
unreserved = ALPHA / DIGIT / "-" / "." / "_" / "~"
pct-encoded = "%" HEXDIG HEXDIG
```

The grammar alone does not validate DNS/IDNA, RFC 9562 UUID semantics, or canonical name encoding. DNS labels must be valid lowercase DNS/IDNA A-labels, without leading/trailing hyphens or trailing domain dot. UUIDs must be valid RFC 9562 UUIDs in lowercase canonical representation. A canonical `name` must not be literally `_`, `.` or `..`; their special encodings are specified in Section 5. Percent triplets use uppercase hex. Producers MUST NOT append r-, q-, or f-components; their namespace-specific semantics are undefined.

## 4. Object types and paths

`C` is catalog; `S` is schema. Unavailable catalog or schema values are `_`.

| Type | Path | Resource named |
| --- | --- | --- |
| `catalog` | `catalog` | Named catalog |
| `schema` | `C/S` | Schema, including unnamed schema |
| `table` | `C/S/table` | Base table, view or other table-like object |
| `column` | `C/S/table/column` | Column |
| `primary_key` | `C/S/table/constraint` | Primary-key constraint |
| `unique_key` | `C/S/table/constraint` | Unique-key constraint |
| `foreign_key` | `C/S/table/constraint` | Foreign key on referencing table |
| `check_constraint` | `C/S/table/constraint` | CHECK constraint |
| `table_constraint` | `C/S/table/constraint` | Other or unknown constraint |
| `index` | `C/S/table/index` | Index |
| `trigger` | `C/S/table/trigger` | Trigger |
| `<key type>:key_column` | `C/S/table/key/column` | Membership of a named column in a key/index |
| `procedure`, `function`, `routine` | `C/S/routine/specific` | SQL-invoked routine |
| `sequence` | `C/S/sequence` | Sequence |
| `synonym` | `C/S/synonym` | Synonym or alias |

Rules:

1. A producer MUST include the exact number of path segments shown.
2. Views and materialized views use `table` so that changes in table-like subtype need not change the identifier.
3. Procedure and function have distinct types; `routine` applies only when kind is unknown.
4. The final routine segment is the stored *specific name*, or `_` when unavailable or identical (including case) to the routine name. Overloads without distinguishing specific names can collide.
5. The key-column type uses the parent key's type; for foreign keys it names the referencing column. Ordinal position is not encoded.
6. An object with an unavailable own name has no URN, except an unnamed schema, which may use `_` as its schema-name segment. An index expression without a named column has no key-column URN.
7. Foreign-key references and dependencies are relationships between objects, not additional path components.
8. `index` and `synonym` are common product-specific concepts rather than SQL/Foundation object kinds. Placing triggers and constraints under a table is a namespace convention, not a claim about SQL-standard naming scopes.

## 5. Stored names and encoding

### 5.1 Stored name

A producer MUST use the stored name as reported by the database catalog, without SQL quoting delimiters added by an interface. It MUST preserve case, meaningful whitespace, punctuation and Unicode code-point sequence, MUST NOT fold case or normalize Unicode, and MUST NOT combine qualified names into one segment. Interface-added padding and SQL quoting syntax are excluded; characters actually belonging to a stored name are retained. A name that cannot be represented as well-formed Unicode has no URN.

### 5.2 Encoding

Encode the stored Unicode characters as UTF-8 bytes. Emit ASCII unreserved bytes (`A-Z`, `a-z`, `0-9`, `-`, `.`, `_`, `~`) unchanged; encode every other byte as `%HH` with uppercase hexadecimal. Thus space is `%20` (not `+`), slash `%2F`, colon `%3A`, percent `%25`, dollar `%24`, and hash `%23`. Canonical URNs are ASCII only.

### 5.3 Exceptional complete names

When the *entire* stored name is `_`, `.`, or `..`, encode it as `%5F`, `%2E`, or `%2E%2E`, respectively. This distinguishes a real `_` name from the unavailable placeholder and avoids path-step confusion. Longer names such as `_id`, `a.b`, and `...` follow ordinary encoding. Consumers MUST NOT decode percent triplets before URN-equivalence comparison.

## 6. Scope

A scope names a logical database, not a server, connection, credential, or instant. It has one of three forms:

- **Domain:** `example.com/books`. The assigner controls the DNS domain at assignment and chooses a stable database identifier, encoded as a `name`. Internationalized domain labels use lowercase IDNA A-labels.
- **UUID:** A valid lowercase RFC 9562 UUID, generated once and preserved for the logical database.
- **Local:** `_`, only for a local metadata description. Equal local URNs from independent descriptions MUST NOT be assumed to identify the same resource.

An assigner MUST NOT reuse a global scope for an unrelated logical database, even after domain ownership changes. Deliberately corresponding copies such as test and production MAY share a scope if their named positions are intended to coincide. Scopes MUST NOT contain passwords, usernames, or connection strings. Assigners SHOULD document scope provenance for exchange.

## 7. Equivalence

URN-equivalence follows RFC 8141 Section 3, without additional rules. Scheme `urn` and NID `dbcatalog` are case-insensitive; hex-digit case in percent triplets is insignificant. Everything else, including `v1`, scope, type and names, is case-sensitive. Percent-encoding is not decoded for comparison. Producers MUST emit lowercase `urn:dbcatalog` and uppercase percent-triplet hex. Consumers MUST NOT apply database collation or Unicode normalization to equate URNs.

## 8. Uniqueness, persistence and interoperability

A URN identifies a *named position*: renaming or moving changes the URN, while dropping and recreating at the same position can reuse it. Generated names may change on rebuild. Distinct objects may collide when available metadata cannot distinguish them, particularly overloaded or packaged routines. Key-column membership does not encode ordinal position, repeated occurrences, or referenced-column identity. Metadata interfaces may disagree about catalog/schema placement or stored names. Local scopes provide no cross-description identity guarantee. Producers SHOULD report known collisions in accompanying metadata and MUST NOT invent object names to conceal them.

## 9. Versioning

`v1` is the namespace-specific syntax and object-model version, distinct from the IANA registration-record version. Compatible new types MAY be added by published revision if existing URNs retain their syntax and meaning. Changes to encoding, syntax, or the meaning of an existing type MUST use a new namespace-specific version. Consumers MUST NOT guess the meaning of unknown versions or types.

## 10. Security and privacy

URNs may expose sensitive schema names. Decoded names are untrusted input and require context-appropriate escaping for SQL, HTML, paths, and commands. Confusable characters and invisible or bidirectional Unicode controls can mislead displays; user interfaces SHOULD make these apparent. URNs grant no access and prove neither source authenticity nor object existence.

## 11. Resolution

No global resolution service is defined. Consumers MAY resolve URNs against metadata already available to them. Resolution may fail when the database or object is unavailable, names have changed, or metadata is ambiguous.

## 12. Examples

```text
urn:dbcatalog:v1:example.com/books:table:_/PUBLIC/BOOKS
urn:dbcatalog:v1:example.com/books:column:_/PUBLIC/BOOKS/TITLE
urn:dbcatalog:v1:example.com/books:primary_key:_/PUBLIC/BOOKS/PK_BOOKS
urn:dbcatalog:v1:example.com/books:primary_key:key_column:_/PUBLIC/BOOKS/PK_BOOKS/ID
urn:dbcatalog:v1:example.com/books:schema:_/_
urn:dbcatalog:v1:example.com/books:table:_/PUBLIC/%5F
urn:dbcatalog:v1:example.com/books:table:_/PUBLIC/%2E
urn:dbcatalog:v1:example.com/books:table:_/PUBLIC/Caf%C3%A9
urn:dbcatalog:v1:example.com/books:function:_/PUBLIC/SEARCH/SEARCH_INT
urn:dbcatalog:v1:example.com/books:function:_/PUBLIC/SEARCH/_
```

These are illustrative identifiers, not assignments to production objects. `%5F` and `%2E` are actual stored names `_` and `.`, not placeholders.

## 13. References

**Normative:** [RFC 8141](https://www.rfc-editor.org/rfc/rfc8141.html); [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986.html); [RFC 3629](https://www.rfc-editor.org/rfc/rfc3629.html); [RFC 5234](https://www.rfc-editor.org/rfc/rfc5234.html); [RFC 7405](https://www.rfc-editor.org/rfc/rfc7405.html); [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html); [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html); [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174.html).

**Informative:** ISO/IEC 9075-1:2023; ISO/IEC 9075-2:2023; ISO/IEC 9075-11:2023.

## 14. Submission checklist

- [x] Applicant confirms `dbcatalog` namespace identifier is available. This is an applicant confirmation, not proof of registration.
- [x] Initial RFC 8141 Appendix A registration template completed to the extent information is available.
- [ ] Supply registrant address.
- [ ] Enter actual registration-request date.
- [ ] Publish and verify this specification at the public documentation URL.
- [ ] Submit for community and designated-expert review; address any review feedback.

**Design considerations for review:** Whether to retain local `_` scopes in a globally persistent URN namespace; how to document or handle collisions where metadata cannot distinguish two objects; whether DNS-based scope assigners need a more explicit allocation policy.
