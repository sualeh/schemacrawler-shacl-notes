# From Relational Schemas to SHACL Shapes

## Summary

SchemaCrawler is a free, open source tool that reads the metadata of any relational database. Its new `rdf` command turns that metadata into a SHACL shapes graph, with no LLM and no hand-written mapping. The central design decision is that **the shapes use the IRIs of the [W3C Direct Mapping of relational data to RDF](https://www.w3.org/TR/rdb-direct-mapping/)**, so RDF extracted from the database by a Direct Mapping can be validated by the shapes without any further mapping. The output is conservative: [SHACL](https://www.w3.org/TR/shacl/) Core, plus SHACL-SPARQL for uniqueness, so that a stock SHACL processor can run it.

## Background

The design draws on three posts by Kurt Cagle on The Ontologist: [SHACL and Shape-Based Thinking](https://ontologist.substack.com/p/shacl-and-shape-based-thinking) (December 2025), [From Database to Triple Store with SHACL](https://ontologist.substack.com/p/from-database-to-triple-store-with) (February 2026), and [What Does SHACL Do?](https://ontologist.substack.com/p/what-does-shacl-do) (March 2026).

- **Shapes describe a data model.** Cagle writes that "it is worth thinking about SHACL as a description of a data model, not just as a tool for validation". A relational schema is a data model that already exists, in another language. The shapes carry the names, identifiers, types and remarks of the schema, so that they are useful to graph tools and queries, and not only to a validator.
- **Shape-based thinking.** A table is a class of rows, and in the output it is also a node shape for those rows, with property shapes for the columns, and no OWL axioms.
- **SHACL as a schema abstraction layer.** In the database post, SHACL stands between a SQL DDL and RDF, and an LLM writes it from the DDL. SchemaCrawler produces something similar by a deterministic route, from the live catalog. The two could meet where the generated data is loaded: shapes that use predictable IRIs can help to check that data, including the foreign key links and uniqueness that a conversion script has to get right.

The posts also cover SHACL 1.2 node expressions and rules, which the output does not use. It targets the 2017 Recommendation, so that it runs on the processors in use today, which probably leaves a lot on the table. Whether a SHACL 1.2 edition would be worth building is an open question.

## What SchemaCrawler Does

SchemaCrawler discovers the structure of a database: schemas, tables, views, columns, keys, indexes, constraints, triggers, routines, and the relationships between them. It produces text, HTML, diagrams, JSON, Markdown documentation in the [Google Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/introducing-okf-v0-3) (through its Scribe command), lint reports, and a ranking of tables by importance. It works with any database that has a JDBC driver, and from a saved snapshot of a catalog. The RDF command is one more way of writing out the same catalog.

## Try It

Download from a link on [the SchemaCrawler website](https://www.schemacrawler.com), point it at any database, and use the `rdf` command:

```sh
schemacrawler.sh \
  --url=jdbc:sqlite:data/books.db \
  --info-level=maximum \
  --command=rdf \
  --output-file=books.ttl
```

The options that matter:

| Option | Meaning |
| --- | --- |
| `--info-level=standard` or higher | Needed for keys, unique indexes and foreign keys. `maximum` adds check constraints and triggers. |
| `--base-iri=<iri>` | The base of every table, column and link IRI. Set it to the base IRI of the Direct Mapping run that produces your data. The default is `https://example.org/db/`. |
| `--output-format=<format>` | `turtle` (the default), `ntriples`, `rdfxml`, `jsonld`, `rdfjson`, `trig` or `nquads`. |
| `--facets=<list>` | `concepts`, `shapes`, or both (the default). `shapes` is the SHACL graph, and `concepts` is a small glossary of the object types. |
| `--title=<text>` | A label for the database node. |
| `--database-scope=<scope>` | Says which database the `urn:dbcatalog:` identifiers belong to: a domain and database name, such as `example.com/books`, or a lower-case UUID. The default is `*`, which keeps them local, and gives a warning. |

SchemaCrawler can also read a saved catalog snapshot, and can narrow the schema with options such as `--schemas` and `--tables`, so the shapes cover only what you choose. The repository has a [GitHub Actions workflow](../.github/workflows/generate-shacl.yml) that runs the command on the SQLite test database bundled in the SchemaCrawler Docker image (the shape IRIs described here need version `18.2.0` or later), and a complete generated file for SchemaCrawler's test `BOOKS` database in [`data/books-database.ttl`](../data/books-database.ttl).

## Direct Mapping IRIs: The Part That Makes Shapes Useful

Shapes only check data that uses the same names, so they are only as useful as their IRIs. Writing shapes is the easy part. The hard part is making them name things the way the data will. The IRIs are those of the [W3C Direct Mapping](https://www.w3.org/TR/rdb-direct-mapping/), the one standard that defines IRIs for tables, columns and foreign keys from the schema alone, so no mapping has to be agreed between the shapes and the data. Views on that choice are welcome.

| Node | IRI |
| --- | --- |
| Table, which is the class of its rows | `<base><schema>/<table>` |
| Column, which is the predicate of its values | `<table>#<column>` |
| Foreign key, which is the predicate of its links | `<table>#ref-<column1>;<column2>` |

The claim is exact, and narrow. The IRIs of a schema are the ones that a Direct Mapping run produces when its base IRI is `<base><schema>/`. The Direct Mapping has no notion of schemas, so that segment is an extension that keeps schemas apart. The shapes describe classes and properties, not rows, and SchemaCrawler produces no data.

### Using Ontop

[Ontop](https://ontop-vkg.org/)'s bootstrap mode produces these IRIs for tables, columns and foreign keys, within one schema. Kurt Cagle tested this with Ontop 5.5.0, on a small H2 database, against shapes from SchemaCrawler. Table, column and foreign key IRIs were identical, including names with spaces and `%`, and composite keys. To use it:

1. Set Ontop's base IRI to the full schema path, `<base><schema>/`, or `<base><catalog>/<schema>/` where the database reports a catalog.
2. Handle one schema at a time. The bootstrapped mapping covers every schema that Ontop can see, so divide it by schema. Without this, Ontop drops the schema, so tables with the same name in two schemas become one class.
3. Expect tables without a primary key to fail in materialized output. Each triple of a row gets its own blank node, so every NOT NULL column is reported as missing.

A foreign key from one schema to another is a gap: Ontop points the link into the wrong schema, and it fails `sh:class`.

For its other names, the output uses the `urn:dbcatalog:` identifiers that SchemaCrawler gives database objects, as the [dbcatalog URN specification](../spec/dbcatalog-v1-urn.md) defines. The namespace is not yet registered, and the version `v0` is provisional until the registration review is complete. These identify the database objects, with `sc:identifier`, and name the nodes for check constraints, triggers and key columns. With the default scope `*`, they are local: two databases can give their objects the same identifiers. Set `--database-scope` to tell databases apart. Every other shape is named from the Direct Mapping IRI that it describes, so a shape is never the predicate that it describes:

| Object | Shape | `sh:path` or class |
| --- | --- | --- |
| Table | `<base><schema>/<table>` | The same IRI, since an implicit class target needs the shape to be the class |
| Column | `<table>#shape:<column>` | `<table>#<column>` |
| Foreign key | `<table>#shape:ref-<columns>` | `<table>#ref-<columns>` |
| Primary key, unique constraint or unique index | `<table>#unique:<columns>` | None; its SPARQL query names the column IRIs |

The column and link IRIs are never the subject of a triple, so constraints are not asserted about the predicates of the data. Foreign keys over the same columns share one predicate and so one shape, and a foreign key or key with no name still has a shape name. Each table, view and shape points to the identifier of its database object with `sc:identifier`, except where the database generated the object's name.

**One database, one base IRI.** A shapes graph describes one database, from one run, at one base IRI. Shape names, paths and queries contain the base IRI, so graphs with different base IRIs can be combined. Runs with the same base IRI, such as two snapshots of one database, give their shapes the same names, so each belongs in its own named graph. Nodes named by identifiers, which are the key columns, check constraints and triggers, are shared between combined graphs unless each run has its own `--database-scope`.

## What the Shapes Say

- **Tables** are `rdfs:Class` and `sh:NodeShape` at once, with an implicit class target.
- **Columns** are property shapes whose path is the column IRI, with `sh:datatype` from the SQL type, `sh:maxCount 1`, `sh:minCount 1` for NOT NULL and primary key columns, and `sh:maxLength` for character columns. A column of an enumerated type, as MySQL and PostgreSQL report them, also has `sh:in` with the allowed values.
- **Primary keys, unique constraints and unique indexes** are SHACL-SPARQL constraints that report two nodes sharing the same values for the whole key, which handles composite keys.
- **Foreign keys** are one link property shape each, with `sh:class` set to the referenced table. A link to a table with a primary key is an IRI, and to a table without one is a blank node, as in the Direct Mapping.
- **Check constraints and triggers** are described as nodes, and do not validate anything.
- **Everything SHACL cannot say** is an annotation in a small `sc:` vocabulary, such as auto-increment, the update and delete rules of a foreign key, and the product and version of the database. The database itself is a node that is both an `owl:Ontology` and a `dcat:Catalog`.
- **Suggested code names.** Shapes of tables, columns and foreign keys carry `sh:codeIdentifier` with their name, when the name is a valid identifier, so that tools that generate code or queries have a name to use. Names such as `Celebrity Updates` get none, and are not renamed. This is from the SHACL 1.2 Working Draft, and processors that do not know it ignore it.

A foreign key from a generated file, abridged. The database generated the name of this key, so it has no `sc:identifier`:

```turtle
<https://example.org/db/PUBLIC/BOOKS/BOOKAUTHORS#shape:ref-BOOKID>
    a                sh:PropertyShape;
    sh:path          <https://example.org/db/PUBLIC/BOOKS/BOOKAUTHORS#ref-BOOKID>;
    sh:maxCount      1;
    sh:nodeKind      sh:IRI;
    sh:minCount      1;
    sh:class         <https://example.org/db/PUBLIC/BOOKS/BOOKS>;
    sc:objectType    scc:foreign_key .
```

### Choices That Keep the Shapes Small

- **No inverse path shapes.** The Direct Mapping types every row, so shapes on the inverse path of a link would validate almost nothing. A node that has a link but no type is therefore not reported, which matters only for data that does not come from the Direct Mapping.
- **No `sh:message`.** A validation report already names the shape and the predicate, and every shape has an `sh:name`, so a message would only repeat what the report says, and would be one more string to keep in step with the shape.
- **No OWL axioms, and no R2RML.** The output describes data. It does not map to it.

### A Vocabulary of Object Types

Each description of a database object points to a concept with `sc:objectType`. The `concepts` facet is a small SKOS concept scheme of 13 object types, in the namespace `https://www.schemacrawler.com/ns/concept#` (prefix `scc`): `catalog`, `schema`, `table`, `view`, `column`, `key_column`, `index`, `table_constraint`, `primary_key`, `unique_key`, `check_constraint`, `foreign_key` and `trigger`. Each has a label, a definition and a place in a hierarchy, so that `primary_key`, `unique_key` and `check_constraint` sit under `table_constraint`. The `sc:` terms are in `https://www.schemacrawler.com/ns/model#`. The definitions are the least certain part, and corrections are welcome.

### A Header for Traceability

Turtle, N-Triples, N-Quads and TriG files begin with a comment block that says which SchemaCrawler run produced them. It is not part of the graph, so two runs on the same database describe the same graph.

## Validation

The shapes are meant to be run. The command checks that its own output is valid SHACL before it writes anything. The tests also validate hand-written Direct Mapping style data against the generated shapes. These are reported: a value of the wrong datatype, a value that is too long, a missing required value, a link to a row of the wrong class, and two rows that share a key. Conforming data produces no violations.

Two limits. Uniqueness is checked with SPARQL, so its cost grows with the number of rows, and a processor must support SHACL-SPARQL. And the checking holds only as far as the data uses the same IRIs, so it is not a guarantee.

## Relation to Earlier Work

The closest work is by Ratan Bahadur Thapa and Martin Giese, who rewrite SQL constraints into SHACL for Direct Mapping data ([A Source-to-Target Constraints Rewriting for Direct Mapping](https://www.mn.uio.no/ifi/english/people/aca/martingi/dm-shacl-long.pdf), ISWC 2021, extended version; and [Mapping Relational Database Constraints to SHACL](https://duo.uio.no/bitstream/handle/10852/94789/4/Tech_Mapping_Relational_Database_Constraints_to_SHACL250722.pdf), ISWC 2022, which extends the approach to R2RML). The shapes agree with theirs on the central structure, and differ on four points:

- **Uniqueness.** They use `dash:uniqueValueForClass`, which covers one column. SchemaCrawler uses SHACL-SPARQL, which is in the Recommendation and covers composite keys, but is slower.
- **Primary keys.** They assume every table has one. SchemaCrawler also covers tables without one, where the Direct Mapping gives each row a blank node.
- **Join tables.** Sequeda's direct mapping turns a join table into one property between two entities. SchemaCrawler follows the W3C Direct Mapping, which gives it a class and a row per row, so that its foreign keys can be validated. Cagle's database post also appears to keep join tables as entities.
- **Link IRIs and inverse paths.** Sequeda's reference property names both tables, and they add inverse path shapes. SchemaCrawler uses the W3C `#ref-` form, and has no inverse shapes.


## Open Questions

- **Tools that produce Direct Mapping IRIs.** [Ontop](#using-ontop) does so within one schema, for tables, columns and foreign keys, with the gaps listed above. The tests in SchemaCrawler use hand-written data that follows the standard. If you know of another tool that follows the Direct Mapping, or that does not, I would like to hear.
- **Severity.** Every constraint is a violation. Which rules deserve a warning is open.
- **Names.** System-generated key and foreign key names change when a database is recreated. Names that are not valid identifiers get no `sh:codeIdentifier`, and whether to rename them instead is open.
- **`sh:codeIdentifier`.** It comes from a Working Draft, and it is not clear whether its use for the names of tables and columns matches the intent of the authors.
- **Schemas.** The Direct Mapping has no schemas. The schema is added to the base IRI, so data matches only when it is produced for each schema with `<base><schema>/` as its base IRI.
- **Snapshots.** Two snapshots of one database at the same base IRI reuse shape names. Whether a named graph for each is enough in practice is open.
- **A column named `ref-X`** collides with the link predicate of a foreign key on column `X`, which is the same flaw as in the Direct Mapping. The two also share one shape name, so they become one shape, with two `sh:nodeKind` values where SHACL allows one. The `rdf` command still writes the file, but a processor can reject it: pySHACL 0.40.2 stops with an error on data that has rows of that table, so nothing in the run is validated.

## Request for Review

Any feedback is welcome, in whatever form suits: a few lines of reaction, an issue on the repository, or a longer review. Some places to start:

- **The shapes.** Run the `rdf` command on a database you know, or read the generated example. Where are the shapes wrong, awkward or missing something? The choices to leave out inverse path shapes and `sh:message`, to rely on the implicit class target, and to use SHACL-SPARQL for keys are all open to challenge, as are the definitions of the object types.
- **Direct Mapping data.** Which tools or workflows produce data with Direct Mapping IRIs, including the TARQL route in the [database post](https://ontologist.substack.com/p/from-database-to-triple-store-with) and its [shaclify](https://github.com/kurtcagle/shaclify) repository? The value of the shapes depends on this contract holding in practice.
- **Where it could go.** The `sc:` vocabulary and the shape conventions could be useful beyond SchemaCrawler. A vocabulary document, a test suite of schemas with expected shapes, or a SHACL 1.2 edition are possible directions, and others are welcome.

SchemaCrawler is at https://www.schemacrawler.com, and the RDF page is https://www.schemacrawler.com/rdf.html.
