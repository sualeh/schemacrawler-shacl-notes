# URN Namespace Registration: `dbcatalog`

Draft of the RFC 8141 Appendix A template. **Not submitted.** Send to `urn@ietf.org` for review (RFC 8141, section 6.2), after publishing the specification at its public URL and checking the headings against Appendix A.

**Namespace Identifier:** `dbcatalog`

**Version:** 1

**Date:** 2026-12-21 (draft)

**Registrant:** Sualeh Fatehi <sualeh@hotmail.com>, SchemaCrawler, <https://www.schemacrawler.com/>

**Purpose:** Names for the objects that relational database metadata describes: catalogs, schemas, tables, columns, constraints, indexes, triggers, routines, sequences and synonyms. Intended for database documentation, data catalog, data lineage, governance and RDF/SHACL tools, so that different tools can refer to one object in one way. The object model follows ISO/IEC 9075 (SQL) where it has the concept. That standard and database products define names within SQL but no portable, tool-independent identifier syntax for them. The namespace is not tied to a product or vendor. The URNs name objects and do not locate them.

**Syntax:** `urn:dbcatalog:v1:<scope>:<type>:<path>`. The grammar, the encoding of names and the object types are in sections 3 to 5 of the specification. Equivalence is that of RFC 8141, section 3, with no further rules (section 7): the namespace-specific string is case-sensitive, except for hexadecimal digits in percent-encoding. r-, q- and f-components have no defined meaning.

**Assignment:** Delegated. Anyone may assign URNs within a scope that they are entitled to use: a DNS domain that they control, or a UUID that they generate. Within a scope, the path follows from the names in the database, so assignment needs no central register. The assigner must not reuse a scope for an unrelated database. URNs with the scope `_` are local, and are not claimed to be unique or persistent. The resource that a URN names is a named position in a logical database, not the lifetime or physical identity of an object, so renaming an object gives a new URN (section 8, which lists the limits).

**Security and Privacy:** URNs disclose database object names. Names are untrusted input to any program that decodes them, and can contain confusable or invisible characters. URNs carry no credentials and grant no access. See section 10.

**Interoperability:**

- ISO/IEC 9075 folds unquoted identifiers to upper case, but not every product does. URNs carry the case that the database holds.
- `index` and `synonym` are not concepts of ISO/IEC 9075.
- Comparison is case-sensitive, although many databases match names without regard to case. Producers use the case held in the database catalog.
- The forms `%5F`, `%2E` and `%2E%2E` for the names `_`, `.` and `..` must not be decoded by generic URI normalization (section 5.3).
- Database products differ in whether they have catalogs, schemas or both. Unavailable ones are written `_`.
- Metadata interfaces for one database can differ in what they report as the catalog or the specific name.

**Resolution:** Not intended. No resolution service is offered.

**Documentation:** Specification and examples. Public URL: <https://www.schemacrawler.com/dbcatalog-urn.html>

**Additional Information:** The registrant controls changes to the specification. It is licensed under the Eclipse Public License 2.0 (`EPL-2.0`).

**Revision Information:** None. This is the initial registration.
