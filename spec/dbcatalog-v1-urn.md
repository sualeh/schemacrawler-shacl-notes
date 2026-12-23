# The `dbcatalog` URN Namespace

**Status:** Revised draft for community review; `dbcatalog` is not claimed to be registered with IANA.
**Specification version:** `v1`, 2026-12-23
**Documentation:** [SchemaCrawler specification](https://www.schemacrawler.com/dbcatalog-urn.html) (publication of this revision pending)
**Proposed registrant and change controller:** Sualeh Fatehi, SchemaCrawler, <sualeh@hotmail.com>
**License:** Eclipse Public License 2.0 (`EPL-2.0`)

## 1. Purpose and scope

The proposed `dbcatalog` URN namespace identifies *named positions* in logical relational database metadata: catalogs, schemas, tables (including views), columns, constraints, indexes, triggers, routines, sequences, synonyms, and memberships of columns in keys or indexes. It is database-product- and metadata-tool-independent. It draws terminology from ISO/IEC 9075 without requiring SQL-standard conformance.

A URN identifies a position by a logical-database scope, an object kind, and a sequence of stored names. It is not a database connection string, access authorization, resolution endpoint, or guarantee of an object's lifetime identity. Dropping and recreating an object at the same position can reuse its URN. Renaming or moving it changes its URN.

Excluded in `v1`: routine parameters, user-defined types, domains, privileges, users and roles, packages, rows, and values.

Normative keywords MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are interpreted according to BCP 14 only when capitalized.

## 2. IANA URN namespace registration template (proposed)

- **Namespace Identifier:** `dbcatalog` (requested formal NID; subject to availability and review).
- **Version:** 1 (registration-template revision, distinct from the `v1` NSS syntax version).
- **Date:** 2026-12-23 (replace with actual submission date).
- **Registrant:** Sualeh Fatehi, SchemaCrawler; contact: <sualeh@hotmail.com>. **Before submission:** supply a registrant postal address or other complete contact details as requested by the registration template.
- **Purpose:** Persistent, location-independent naming of positions in relational database metadata, with the lifecycle and collision limitations in Sections 1 and 8.
- **Syntax:** Sections 3–5 define the namespace-specific string (NSS), its ABNF, and canonical serialization. Optional URN components are not assigned namespace-specific semantics.
- **Assignment:** Section 6 defines authorized scope assigners, stable scope allocation, and the rules producers apply to database metadata. Registration of this NID does not centrally allocate individual database scopes or object names.
- **Security and Privacy:** Section 10.
- **Interoperability:** Section 8 covers name collisions, inconsistent catalog reporting, missing identifiers, Unicode, and case-sensitive identity.
- **Resolution:** Section 11. No global resolution service is defined.
- **Documentation:** This specification at the public URL above, once published as a stable revision.
- **Additional Information:** `v1` is a namespace-internal syntax version, not the registration-template version. The namespace does not imply ISO/IEC 9075 conformance.
- **Revision Information:** Initial registration; not applicable.

**Submission note:** The RFC 8141 community-registration process calls for review of the completed template on the designated URN discussion list and designated-expert review. Verify the current list and instructions before sending.

## 3. Syntax

Canonical form:

```text
urn:dbcatalog:v1:<scope>:<type>:<path>
```

The following ABNF uses RFC 5234 core rules and RFC 7405 case-sensitive strings. It describes canonical NSSs. The `urn` scheme and `dbcatalog` NID are case-insensitive under RFC 8141; the canonical representation uses lowercase.

```abnf
dbcatalog-urn = %s"urn:dbcatalog:v1:" scope ":" object

scope          = "_" / uuid-scope / domain-scope
uuid-scope     = 8lchex "-" 4lchex "-" 4lchex "-" 4lchex "-" 12lchex
domain-scope   = dns-name "/" name
dns-name       = dns-label *("." dns-label)
dns-label      = lcalnum / (lcalnum *61(lcalnum / "-") lcalnum)
lcalnum        = lcalpha / DIGIT
lcalpha        = %x61-7A
lchex          = DIGIT / %x61-66

object         = %s"catalog:" name
               / %s"schema:" optional "/" optional
               / simple-type ":" schema-path "/" name
               / routine-type ":" schema-path "/" name "/" optional
               / table-child-type ":" schema-path "/" name "/" name
               / key-type %s":key_column:" schema-path "/" name "/" name "/" name

schema-path    = optional "/" optional
simple-type    = %s"table" / %s"sequence" / %s"synonym"
routine-type   = %s"procedure" / %s"function" / %s"routine"
table-child-type = %s"column" / %s"trigger" / key-type
key-type       = %s"primary_key" / %s"unique_key" / %s"foreign_key"
               / %s"check_constraint" / %s"table_constraint" / %s"index"
optional       = "_" / name
name           = 1*(unreserved / pct-encoded)
unreserved     = ALPHA / DIGIT / "-" / "." / "_" / "~"
pct-encoded    = "%" HEXDIG HEXDIG
```

**Semantic restrictions beyond ABNF:**

1. A `name` MUST NOT be the literal `_`, `.` or `..`; these three stored names use the exceptional encodings in Section 5.3.
2. A canonical `name` MUST NOT percent-encode unreserved bytes except for those three exceptional complete names. Hexadecimal digits in percent triplets MUST be uppercase.
3. DNS labels MUST be valid DNS/IDNA A-labels where applicable, 1–63 octets each, with a domain length and form valid for DNS; labels MUST NOT begin or end with `-`. ABNF alone does not fully validate DNS/IDNA or UUID semantics.
4. A UUID scope MUST be a valid RFC 9562 UUID in lowercase canonical text, not merely a string matching the ABNF.
5. The first two optional path segments are the catalog and schema, respectively. All required object-name segments MUST be present and non-placeholder.
6. A `schema` path may end in `_` for an unavailable schema name. A routine's final specific-name segment may be `_`.
7. Producers MUST NOT append r-, q-, or f-components. Their namespace-specific semantics are undefined; consumers MUST follow RFC 8141 when handling them, rather than treating them as part of the object path.

## 4. Object types and paths

`C` is the catalog and `S` the schema. `_` denotes an unavailable value in permitted positions.

| Type | Path | Meaning |
| --- | --- | --- |
| `catalog` | `catalog` | Named catalog |
| `schema` | `C/S` | Schema, including unnamed schema |
| `table` | `C/S/table` | Base table, view, materialized view, or other table-like object |
| `column` | `C/S/table/column` | Column of a table-like object |
| `primary_key` | `C/S/table/constraint` | Primary-key constraint |
| `unique_key` | `C/S/table/constraint` | Unique-key constraint |
| `foreign_key` | `C/S/table/constraint` | Foreign key on referencing table |
| `check_constraint` | `C/S/table/constraint` | CHECK constraint |
| `table_constraint` | `C/S/table/constraint` | Other or unknown table constraint |
| `index` | `C/S/table/index` | Named index |
| `trigger` | `C/S/table/trigger` | Named trigger |
| `<key type>:key_column` | `C/S/table/key/column` | Membership of named column in named key/index |
| `procedure`, `function`, `routine` | `C/S/routine/specific` | Routine with optional distinguishing specific name |
| `sequence` | `C/S/sequence` | Sequence |
| `synonym` | `C/S/synonym` | Synonym or alias |

Rules:

1. Every path MUST contain exactly the segments shown. A producer MUST NOT omit segments.
2. Table-like objects use `table` irrespective of their subtype; changing from table to view need not change the URN.
3. Procedure and function are distinct types. `routine` is used only when the metadata does not identify the kind.
4. The final routine segment is the stored *specific name* when provided and different from the routine name (including case); otherwise it is `_`. Overloads with no distinguishing specific names can collide.
5. A key-column URN uses the key's type and the *referencing* column for a foreign key. Membership order is metadata, not part of the identifier.
6. An object with no available own name MUST NOT receive a URN, except an unnamed schema. An expression in an index does not receive a key-column URN unless it is reported as a named column.
7. Foreign-key references, dependencies, and other relationships are edges between identified objects, not additional path segments.
8. `index` and `synonym` are database-product concepts rather than SQL/Foundation object kinds. Trigger and constraint placement under a table is a deliberate namespace convention, not a claim that the SQL standard defines their naming scopes this way.

## 5. Stored names and encoding

### 5.1 Name source

A producer MUST use the stored name reported by the database catalog, without SQL quoting delimiters added by an interface. Case, internal and meaningful leading/trailing whitespace, punctuation, and Unicode code-point sequence MUST be preserved. Producers MUST NOT fold case, normalize Unicode, or treat qualified names as a single segment. Interface-added padding and SQL quoting syntax are not part of the stored name. A name that cannot be represented as well-formed Unicode has no URN.

### 5.2 Canonical encoding

Encode the stored Unicode string as UTF-8. Emit ASCII unreserved bytes (`A-Z`, `a-z`, `0-9`, `-`, `.`, `_`, `~`) literally, and all other bytes as `%HH` with uppercase hexadecimal. A space is `%20`, never `+`; slash `%2F`, colon `%3A`, percent `%25`, dollar `%24`, hash `%23`. An unencoded non-ASCII character is invalid in canonical form.

### 5.3 Complete-name exceptions

When the *entire stored name* is `_`, `.`, or `..`, encode it as `%5F`, `%2E`, or `%2E%2E`, respectively. This distinguishes `_` from a placeholder and avoids path-step ambiguity. Embedded occurrences are ordinary: `_id`, `a.b`, and `...` retain unreserved characters. Consumers MUST NOT decode these encodings and then compare the resulting URI text as if it were the original identifier.

## 6. Scope assignment

Scope identifies a *logical database*, not a server, connection, credential, or instant in time.

- **Domain scope:** `<controlled-dns-domain>/<assigned-database-name>`, e.g., `example.com/books`. The assigner MUST control the domain at assignment time, MUST choose a stable database name within it, and MUST avoid assigning the same scope to unrelated databases. Internationalized domain labels use lowercase IDNA A-labels, without a trailing dot.
- **UUID scope:** A valid RFC 9562 UUID, generated once for the logical database and retained across changes of server or physical location. The UUID MUST NOT be regenerated merely because a metadata client reconnects.
- **Local scope:** `_` indicates that no stable scope is available. Such URNs are local to the containing metadata description and MUST NOT be asserted globally unique or equated across independent descriptions.

The assigner MUST NOT recycle a scope for an unrelated logical database, including after domain ownership changes. Deliberately corresponding test and production databases MAY share a scope if the assigner intends corresponding named positions to have the same identifiers. A scope MUST NOT contain credentials or connection strings.

**Operational recommendation:** For cross-tool exchange, prefer a domain or UUID scope; reserve `_` for explicitly local datasets. Record scope provenance alongside exported metadata.

## 7. URN equivalence and canonical serialization

URN-equivalence is defined by RFC 8141, Section 3. The `urn` scheme and `dbcatalog` NID compare case-insensitively; percent-triplet hexadecimal digit case is insignificant. Other characters, including `v1`, type labels, scope, and name characters, are case-sensitive. Percent-encoded bytes are not decoded for URN-equivalence.

Producers MUST emit the canonical lowercase prefix `urn:dbcatalog`, lowercase fixed tokens, and uppercase percent-triplet hexadecimal digits. Consumers MUST NOT apply database collation, Unicode normalization, or URI percent-decoding to equate different URNs. Canonical producer serialization is stricter than the equivalence rules applicable to received URNs.

## 8. Uniqueness, persistence, and interoperability limits

A URN identifies a named position rather than the physical identity or lifetime of an object. Renaming/moving changes the position; dropping/recreating at the same position reuses the identifier. Generated names can change after rebuilds. Distinct objects can collide when the metadata interface does not report enough distinguishing names, particularly overloaded routines and package routines. Key-column membership URNs do not encode ordinal position, repeated membership, or referenced-column identity. Different interfaces may disagree on whether a name belongs to the catalog or schema segment. A local `_` scope has no cross-description identity guarantee.

**Producer guidance:** If a collision is detected, do not silently claim the URNs uniquely distinguish the colliding objects. Report the ambiguity in surrounding metadata. Do not invent synthetic names that violate the stored-name rule.

## 9. Versioning

`v1` denotes this NSS syntax and object model. New types MAY be added through a published revision only if existing URNs retain their syntax and meaning. Any change to the syntax, encoding, or meaning of an existing type MUST use a new NSS version. Consumers MUST NOT infer semantics for unknown versions or types. The IANA registration-template `Version` field tracks revisions to the registration record separately.

## 10. Security and privacy

URNs disclose database object names, potentially revealing sensitive application structure. Names are untrusted input: decoding a URN does not make a name safe for SQL, HTML, commands, or filesystem paths. Confusable Unicode, invisible characters, and bidirectional controls can mislead displays; user interfaces SHOULD make them apparent. A URN grants no access, attests no provenance, and does not prove that an object exists.

## 11. Resolution

No global resolution service or resolver protocol is defined. A consumer MAY map a URN to metadata already available to it, using the applicable scope and stored names. Resolution may fail because the scope is unknown, the object was renamed or dropped, or the metadata interface cannot distinguish objects.

## 12. Examples (illustrative)

```text
urn:dbcatalog:example.com/books:table:_/PUBLIC/BOOKS
urn:dbcatalog:example.com/books:column:_/PUBLIC/BOOKS/TITLE
urn:dbcatalog:example.com/books:primary_key:_/PUBLIC/BOOKS/PK_BOOKS
urn:dbcatalog:example.com/books:primary_key:key_column:_/PUBLIC/BOOKS/PK_BOOKS/ID
urn:dbcatalog:example.com/books:schema:_/_
urn:dbcatalog:example.com/books:table:_/PUBLIC/%5F
urn:dbcatalog:example.com/books:table:_/PUBLIC/%2E
urn:dbcatalog:example.com/books:table:_/PUBLIC/Caf%C3%A9
urn:dbcatalog:example.com/books:function:_/PUBLIC/SEARCH/SEARCH_INT
urn:dbcatalog:example.com/books:function:_/PUBLIC/SEARCH/_
```

The example domain and names are illustrative, not assigned production identifiers. In the `table` examples, `%5F` and `%2E` are actual stored names `_` and `.`, not placeholders.

## 13. References

**Normative:** [RFC 8141](https://www.rfc-editor.org/rfc/rfc8141.html) (URNs); [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986.html) (URIs); [RFC 3629](https://www.rfc-editor.org/rfc/rfc3629.html) (UTF-8); [RFC 5234](https://www.rfc-editor.org/rfc/rfc5234.html) and [RFC 7405](https://www.rfc-editor.org/rfc/rfc7405.html) (ABNF); [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html) (UUIDs); [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174.html) (BCP 14).

**Informative:** ISO/IEC 9075-1:2023 (Framework); ISO/IEC 9075-2:2023 (Foundation); ISO/IEC 9075-11:2023 (Information and Definition Schemas).

---

# Review notes and decisions before submission

1. **Registration completeness (high):** Publish a stable document URL and complete registrant contact details. Use the actual submission date.
2. **ABNF errors (high, corrected):** The original grammar did not include `table` as an object type, put routine segments in the wrong pattern, and omitted the required table name from `key_column`'s effective path. Corrected above.
3. **UUID validity (medium, clarified):** Grammar checks spelling only; semantic validation against RFC 9562 remains necessary.
4. **Domain validation (medium, clarified):** The earlier `label` accepted leading/trailing hyphens. The new grammar restricts this, with DNS/IDNA validation additionally required.
5. **Placeholder vs stored name (high, clarified):** A literal `_` is a placeholder only in permitted positions. The actual stored name `_` is `%5F`.
6. **Local scope (design choice, still open):** Decide whether to retain `_` in a namespace intended for persistent, global identification. This draft retains it but explicitly limits cross-source identity claims. An alternative is to require a UUID/domain for exchanged URNs and use local identifiers outside the namespace.
7. **Ambiguous object names (design choice, still open):** Retaining collisions makes the scheme usable with incomplete metadata but prevents uniqueness for certain objects. Consider whether an additional stable disambiguator is needed in a future version.
8. **Table and view unification (design choice, retained):** This deliberately favors stable named positions over exact SQL object kind. Document this as a namespace convention.
9. **Scope ownership (medium):** A domain-based scope requires a durable allocation policy. Consider documenting the database-name allocation registry maintained by each domain controller.
10. **Normative components (medium, clarified):** Do not claim r/q/f components are syntactically impossible under RFC 8141. Instead, disallow their production and leave their namespace-specific semantics undefined.
11. **Interoperability (medium):** Add implementation tests for encoded delimiters, case, Unicode normalization, duplicate memberships, overloaded routines, and unavailable catalog/schema fields.
12. **Formal NID review (high):** Confirm that `dbcatalog` is available and that the community-registration route is appropriate before representing it as an approved namespace.

**Assessment:** Ready for technical/community review after the highlighted policy choices and registration details are settled; not yet a final submission.
