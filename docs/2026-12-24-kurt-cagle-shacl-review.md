# SchemaCrawler’s SHACL Output and the urn:dbcatalog: Namespace: A Review

Dec 24, 2026 · Kurt Cagle

Prepared for Sualeh Fatehi, maintainer of SchemaCrawler.

Your changes settle the first three points of my earlier review, and urn:dbcatalog: is a sound idea that deserves registration. Two details should be settled before the release, because both are written into every identifier that users will store. They are the names given to the shapes, and the _ placeholder in the URN. A provisional version number in the release would keep the rest open to change, and the other recommendations can then follow in the order below.

## Recommendations in order of priority

| |Recommendation|Reason|When|
|---:|---|---|---|
|1|Name each shape after its path, not after the database object|One URN now names both a column and its shape, so two shapes graphs can’t share a store|Before the release|
|2|Replace the `_` placeholder with a reserved character such as `*`|General URI software may turn `%5F` into `_`, which changes the object named|Before the release|
|3|Keep local names out of `urn:dbcatalog:`|A URN with the scope `_` names a different object in every database|Before registration|
|4|State the catalog part for each database product|One table can have several URNs, depending on the driver|Before registration|
|5|Write `v0` until the registration review ends|A change to `v1` after the release needs a `v2`|With the release|
|6|Correct the smaller mismatches between draft, code and examples|Each one is small, and cheaper to fix early|Before registration|
|7|Turn a short list of simple CHECK forms into constraints|They could validate today, with no full parser|Later|
|8|Let users choose the severity of links and keys|Partly loaded data always breaks these rules|Later, once 1 is done|



## What the changes achieved

The published example, `books-database.ttl`, changed in exactly the three ways that you described. The three changes were applied by script to the file as it stood before, and the result matched the current file in all 1,736 triples. No constraint was added, dropped or altered.

|Point|Result|Evidence in the example|
|---|---|---|
|1. Shape and predicate shared an IRI|Resolved for the predicate|55 of 55 property shapes were their own `sh:path`. Now none are.|
|2. `skos:exactMatch`|Resolved|All 68 triples are gone.|
|3. `catalog://`|Resolved|104 identifiers became 104 `urn:dbcatalog:` identifiers.|



Two later commits go further than your message of December 22. The `--database-scope` option gives the identifiers a real scope ([3728414](https://github.com/sualeh/schemacrawler/commit/3728414)). MySQL and PostgreSQL enumerated types now produce `sh:in` ([927ad0a](https://github.com/sualeh/schemacrawler/commit/927ad0a)), which answers part of my fourth point.

Several choices in the URN draft are right and should stay:

- It names a position in a logical database, and not a server, a connection or a tool.
- Views have the type `table`, so a table that becomes a view keeps its name.
- Case and Unicode form are kept as stored, so two different names never become one.
- An index and a primary key with the same name stay distinct.
- The limits are stated openly, generated constraint names included.

The draft is also clear enough to implement from its text alone. An independent encoder and validator, written only from the draft, agreed with all 50 valid test vectors, all 6 equivalence vectors and 14 of the 15 invalid ones. The last, `catalog:_`, is excluded by the prose and not by the grammar, as the draft itself says.


## 1. Give each shape its own name

A shape should have a name that belongs to it alone, and the column’s URN should name only the column.

The RDF rule behind this is short. An IRI is a global name for one thing, and every statement about it, in any file, is about that one thing. When two graphs are loaded together, their statements simply add up. Nothing works like a foreign key or a file boundary to keep them apart.

The current output uses one name for two things:

```turtle
<urn:dbcatalog:v1:_:column:PUBLIC/BOOKS/BOOKS/TITLE>
    a              sh:PropertyShape ;
    sh:path        <https://example.org/db/PUBLIC/BOOKS/BOOKS#TITLE> ;
    sh:minCount    1 ;
    sh:maxLength   255 ;
    sc:identifier  <urn:dbcatalog:v1:_:column:PUBLIC/BOOKS/BOOKS/TITLE> .
```

The URN draft says that this name denotes a position in a database. The shapes graph says that the same name denotes a rule about RDF data. All 55 property shapes in the example identify themselves in this way, and the key constraints do the same. Yet a column is one thing that can have many shapes: one per base IRI, one per snapshot, or one per severity.

### Why the advice not to merge isn’t enough

Your white paper already says that shapes graphs of different databases or base IRIs must not be merged. As advice, that is sound. Shape names still matter, for three reasons:

- Merging is the normal behaviour of RDF. Many triple stores can be set to query all their graphs as one, and nothing in the files stops them.

- The URN draft lets test and production share a scope. Someone who sets `--database-scope` will expect the names to be safe to combine.

- Your own open question about a catalog of many databases can then have a better answer than “not possible.”

The published example was loaded twice, at two base IRIs, and merged. The script is in the appendix.


|Shapes graph|Shapes with two `sh:path` values|pySHACL|Jena|
|---|---|---|---|
|One copy, as published|0 of 55|Accepted|Accepted|
|Two copies merged, as published|55 of 55|Refused|Refused|
|Two copies merged, with the names below|0 of 110|Accepted|Accepted|



### The change

Build each shape’s name from the Direct Mapping IRI that it describes, and let `sc:identifier` point to the database object:

```turtle
<https://example.org/db/PUBLIC/BOOKS/BOOKS#shape:TITLE>
    a              sh:PropertyShape ;
    sh:path        <https://example.org/db/PUBLIC/BOOKS/BOOKS#TITLE> ;
    sh:minCount    1 ;
    sh:maxLength   255 ;
    sc:identifier  <urn:dbcatalog:v1:example.com/books:column:PUBLIC/BOOKS/BOOKS/TITLE> .
```

|Shape|Recommended name|
|---|---|
|Column|BOOKS#shape:TITLE|
|Foreign key|BOOKAUTHORS#shape:ref-BOOKID|
|Primary or unique key|BOOKAUTHORS#unique:BOOKID;AUTHORID|
|Table|Unchanged, since the implicit class target needs it|
|CHECK constraint, trigger|Unchanged when there is a scope, since the URN names the object itself and not a shape|



You were right that my suggested suffix, `#BOOKID-shape`, would collide with a column of that name. A hyphen passes through a Direct Mapping name unchanged. A colon doesn’t: it is always written as `%3A`. No column can therefore produce the fragment `shape:TITLE`.

This has three further benefits:

- `SYS_FK_10127` is a generated name, so that shape gets a new IRI whenever the database is rebuilt. `BOOKAUTHORS#shape:ref-BOOKID` stays the same.
- A foreign key or key constraint without a name gets an IRI in place of a blank node.
- Your code already writes one uniqueness constraint per set of columns, so `#unique:` names can’t clash within a table.

In a further test with seeded errors, these names gave the same validation results as the current ones.

Two cautions remain. Snapshots of one database at the same base IRI still collide under any naming scheme, so each belongs in its own named graph. In the release notes, please say that `sh:sourceShape` changes in validation reports. `sh:resultPath` doesn’t change, so it is the safer value to filter on.

## 2. Replace the _ placeholder

The placeholder should be a character that general URI software never treats as equal to its encoded form. The underscore isn’t one.

In the draft, `_` means that a name is missing, and `%5F` means an object really named `_`. The draft’s comparison rule is correct. RFC 8141 forbids decoding percent-encoding when two URNs are compared, so these are different URNs, and section 5.3 warns consumers not to decode them.

The difficulty lies outside the draft’s reach. For URIs in general, RFC 3986 classes the underscore as unreserved and treats the encoded and plain forms as equivalent. Libraries that follow it may decode `%5F`, and few of them will ever have read a namespace specification.

|Software|`table:_/%5F/t` becomes|`table:_/PUBLIC/%2E%2E` becomes|
|---|---|---|
|Jena 6.4.0, `IRIx.normalize()`|`table:_/_/t`|`table:_/`|
|yarl 1.25.1 (Python)|`table:_/_/t`|`table:_/PUBLIC/..`|
|hyperlink 21.0.0 (Python)|`table:_/_/t`|`table:_/PUBLIC/..`|
|rfc3986 2.0.0 (Python), Node.js `URL`, `java.net.URI`|Unchanged|Unchanged|



Jena doesn’t normalise when it only loads a graph, so ordinary use is safe today. The risk is in any program that normalises IRIs before it stores or compares them.


### The change

Use `*` for a missing name. It is a reserved character, and RFC 3986 says that a reserved character and its encoded form are not equivalent. A missing schema is then `*`, and a schema really named `*` is `%2A`. In the grammar:

```text
optional = "*" / name
```

The special rule for `_` in section 5.3 then disappears. Jena and hyperlink both kept `*` and `%2A` apart. Yarl goes further than the RFC and decoded it. The plus sign survived all three, but web form decoding reads a plus sign as a space, so `*` is still the better choice.

Names of `.` and `..` have the same weakness, with no such simple cure. They are rare enough to stay as a documented limit.

## 3. Keep local names out of the namespace

When no scope is known, the output shouldn’t contain a `urn:dbcatalog:` name at all.

A URN namespace promises that a name is never assigned to more than one resource (RFC 8141, section 5). `urn:dbcatalog:v1:_:table:_/PUBLIC/BOOKS` names a different table in every database that has one. The draft says plainly that such names are local, and your submission checklist already asks whether to keep them. Expert reviewers are likely to raise it first. RDF has the same objection, because equal IRIs always mean the same thing there, and a consumer has no way to treat one as local.

### The change

Either of these resolves it. The first is simpler, and it keeps two runs on the same database identical.

1. **Without a scope, write no URN.** Name keys, CHECK constraints and triggers under the base IRI, as in `BOOKS#check:CK_PRICE`, and write `sc:identifier` as a plain string.

2. **Generate a UUID scope.** Print it on the first run, and ask the user to pass it back with `--database-scope`. It must be kept, or each run makes new names.

The scope is then required in the grammar:

```text
scope = uuid-scope / domain-scope
```


### Domain scopes

|Scope|Unique?|Recommendation|
|---|---|---|
|`example.com/books`|Yes, while the domain is held|Keep. Allow an optional year, since a rule against reuse can’t bind a domain’s next owner. The `tag:` URI scheme (RFC 4151) pairs a domain with a date for this reason.|
|UUID|Yes|Keep.|
|`books-server/books`|No|Remove. A name without a dot is only a local host name, and two companies can both use it. SchemaCrawler already rejects it.|



## 4. State the catalog part for each product

The draft should say, product by product, what goes in the catalog segment and what goes in the schema segment. At present the answer comes from the driver, as section 8 of the draft acknowledges, so two tools can give one table two names.

- **MySQL.** The Connector/J property `databaseTerm` decides whether a database is reported as a catalog or as a schema. One table is then either `shop/_/books` or `_/shop/books`.

- **PostgreSQL.** Appendix A of the draft shows `shop/public/books`. SchemaCrawler’s own expected test output for PostgreSQL lists `books.authors`, with no catalog, which suggests that the tool would write `_/books/authors`. If so, the draft and its first implementation already differ. This was read from the source and not run, so please check it.

- **PostgreSQL driver versions.** A user has reported that `getSchemas` returned no catalog in version 42.7.4 and the database name in 42.7.5.

There is a second effect. The draft lets test and production share a scope so that their objects have the same names. If the catalog segment holds `books_test` in one and `books_prod` in the other, the names differ anyway.


### The change

Add a normative table along these lines, and have producers follow it whatever the driver reports. The placeholder is written here as `*`.

|Product|Catalog segment|Schema segment|
|---|---|---|
|PostgreSQL|`*`, since a connection sees one database and the scope names it|Schema|
|MySQL, MariaDB|Database|`*`|
|SQL Server|Database|Schema|
|Oracle|`*`|Schema|
|SQLite|`*`|`*`|



These entries are a starting point, and you know the products better than I do. What matters is that there is one answer for each. For any database whose name goes in the path, the draft should also say that copies share names only if the database name is the same.

## 5. Publish as provisional until the review ends

The release should write `urn:dbcatalog:v0:`, and move to `v1` when the registration review is complete.

Section 9 of the draft says that any change to the syntax, the encoding or the meaning of a type needs a new version. That is a good rule. Once a release writes `v1`, though, even a small change asked for by a reviewer leads to `v2`. A `v0` label tells users that the names may still change, and it leaves you free to accept the reviewers’ advice.

The help text for the `rdf` command and for `--database-scope` should also say that the namespace isn’t yet registered, as the draft already does.

## 6. Smaller corrections

None of these should hold up a release.

**In the draft**

- **Fragments.** Section 7 compares whole strings, but RFC 8141 ignores `r-`, `q-` and `f-` components. Say that these are removed first. It matters for RDF, where `…/TITLE#shape` and `…/TITLE` are two different nodes and yet the same URN. For the same reason, shape names shouldn’t be built on the URN.
- **Canonical form.** RDF compares IRIs character by character, so `URN:DBCATALOG:…` and `urn:dbcatalog:…` are equal URNs and different RDF nodes. Say that only the canonical form may be written to a graph.
- **Fallback types.** A tool that can’t see a constraint’s kind writes `table_constraint`, and a better-informed tool writes `check_constraint`. The same happens with `routine`. One object then has two names, which section 8 should list as a limit.
- **Repeated key columns.** PostgreSQL accepts a foreign key such as `(a, a)` to `(x, y)`. Both columns share one key-column URN, so their pairing is lost. Section 8 covers this in part, and an example would help.
- **Licence.** The specification is under EPL-2.0, which is a software licence. A documentation licence may be easier for other tool authors to accept.

**In the code and the notes repository**

- **Hyphens.** `IdentitySupport` accepts a domain such as `-a-.com`, which the draft forbids.
- **White paper.** It doesn’t yet mention `--database-scope` or `sh:in` for enumerated types, and it still says that identifiers never show which database they belong to.
- **Broken link.** `spec/README.md` lists `CHANGELOG.md`, which is no longer there.

## 7. Turn simple CHECK forms into constraints

You are right that parsing every dialect reliably isn’t practical. It isn’t needed here either. A short list of recognised forms is enough, provided that everything else stays an annotation, as now.

|CHECK expression|SHACL|
|---|---|
|`PRICE > 0`|`sh:minExclusive 0`|
|`QUANTITY >= 1`|`sh:minInclusive 1`|
|`RATING BETWEEN 1 AND 5`|`sh:minInclusive 1 ; sh:maxInclusive 5`|
|`STATUS IN ('A', 'B')`|`sh:in ( "A" "B" )`|




The rule should be strict. After outer parentheses and quoting are removed, the whole expression must match one form on one column. A missed match costs nothing, since the annotation is still there. A wrong match would report errors that don’t exist, so the list should stay small.

Missing values already agree. A CHECK passes when the column is NULL, and these SHACL constraints apply only to values that are present.

The published example contains no CHECK constraint. Adding one would show readers how they are recorded.

## 8. Let users choose the severity of links and keys

Foreign key and uniqueness rules should stay violations by default, with an option to report them as warnings when data is only partly loaded. Datatype and NOT NULL rules should stay violations in every case.

Two details affect the design:

- **Uniqueness is simple.** Setting `sh:severity sh:Warning` on the table shape grades only the key constraints, because each property shape carries its own severity.

- **Foreign keys need two shapes.** Severity belongs to a whole shape. The link shape now holds both `sh:class`, which should become a warning, and `sh:minCount`, which shouldn’t.

```turtle
<https://example.org/db/PUBLIC/BOOKS/BOOKAUTHORS#shape:ref-BOOKID>
    a              sh:PropertyShape ;
    sh:path        <https://example.org/db/PUBLIC/BOOKS/BOOKAUTHORS#ref-BOOKID> ;
    sh:minCount    1 ;
    sh:maxCount    1 ;
    sh:nodeKind    sh:IRI .

<https://example.org/db/PUBLIC/BOOKS/BOOKAUTHORS#shape:ref-BOOKID/target>
    a              sh:PropertyShape ;
    sh:path        <https://example.org/db/PUBLIC/BOOKS/BOOKAUTHORS#ref-BOOKID> ;
    sh:class       <https://example.org/db/PUBLIC/BOOKS/BOOKS> ;
    sh:severity    sh:Warning .
```

This is why it depends on the first recommendation: one foreign key URN can’t name two shapes.


Users should also be told that a warning still makes `sh:conforms` false in SHACL 1.0. Both processors behaved that way. They need to read the severity of each result, or use a processor option such as `allow_warnings` in pySHACL.

## Ontop: the IRIs match, with three gaps

Your white paper says that no tool is verified to produce Direct Mapping IRIs. Ontop’s bootstrap mode does so for tables, columns and foreign keys, within one schema.

Ontop 5.5.0 was run on a small H2 database with 7 tables in 2 schemas, and its output was validated against shapes from SchemaCrawler 18.1.1. The database is in the appendix.

|Case|Result|
|---|---|
|Table, column and foreign key IRIs, including spaces, `%` and composite keys|Identical|
|Datatypes: integer, decimal, double, Boolean, date, timestamp, string|All conform|
|Two schemas in one database|Ontop drops the schema, so `PUBLIC.AUTHORS` and `SALES.AUTHORS` become one class|
|Foreign key from one schema to another|The link points into the wrong schema and fails `sh:class`|
|Table without a primary key|Each triple of a row gets its own blank node, so every NOT NULL column fails `sh:minCount`. One row with a NULL was lost.|



Once the one cross-schema link was corrected, 6 of the 7 tables conformed in full. The seventh has no primary key.

The white paper could give users this advice:

1. Set Ontop’s base IRI to the full schema path, as in `<base><schema>/`, or `<base><catalog>/<schema>/` where the database reports a catalog.
2. Handle one schema at a time. The bootstrapped mapping covers every schema that Ontop can see, so it has to be divided by schema.
3. Expect tables without a primary key to fail in materialised output.


The first point confirms the condition that your white paper gives under “Schemas.” For hand-written R2RML the shapes won’t match, because the author chooses the predicates. There a scoped column URN could connect the two, since both predicates would point to the same column. That is one of the best arguments for the namespace, and it holds only if the URN means the column and nothing else.

## Registration

The name is still free. IANA’s list of URN namespaces had no `dbcatalog` or similar name on December 24, 2026. The policy is Expert Review, so no RFC of your own is needed. The steps are to publish the specification at a stable address, send the completed template to the `urn@ietf.org` list for comment, and then respond to the designated experts.

The template is in good order. These are the questions to prepare for:

- How can a `_` scope be unique? Recommendation 3 answers this.

- Who may assign a scope, and what happens when a domain changes hands?

- Who controls changes if the one registrant is no longer available?

- Who else will use it? A second implementation, by another metadata tool, would be the strongest evidence that the namespace is neutral.

## SHACL 1.2

A SHACL 1.2 edition is worth building later, as a separate output, once processors support it. Neither processor used here implements the uniqueness feature yet. These features of the editor’s draft, as it stood on December 22, 2026, are the relevant ones:

|Feature|What it would replace|
|---|---|
|`sh:uniqueValuesFor`, which accepts a list of properties|The generated SPARQL for keys, composite keys included|
|Severity on a single constraint|The split link shape in recommendation 8|
|`sh:ShapeClass`|The pair `rdfs:Class` and `sh:NodeShape` on each table|




`sh:uniqueValuesFor` isn’t an exact replacement. As the draft reads, two rows that both hold `("US", NULL)` would be reported. Your SPARQL skips any row with a missing key value, which matches the usual SQL rule for UNIQUE. The new feature suits primary keys at once, and unique keys that allow NULL only with care.

## What was tested, and what was not

**Tested**

- The published example, `books-database.ttl`, at commit 39c3e92: compared with the earlier version, merged, renamed and validated.
- SchemaCrawler 18.1.1, the released version, on the H2 database in the appendix. It still writes the older names, so its output was converted by the same script that reproduced your published example exactly.
- Ontop 5.5.0, with `bootstrap` and `materialize`, on the same database.
- pySHACL 0.40.2 and Jena SHACL 6.4.0, on the current, merged, renamed and graded shapes.
- The URN draft’s test vectors, against an encoder and validator written from its text.

**Not tested**

- The unreleased SchemaCrawler code. It was read at commit d75d8bb, with SchemaCrawler-Core at 0db014e, but not built.
- MySQL and PostgreSQL. Those statements rest on documentation, a user’s report and your source code.
- Any CHECK pattern from recommendation 7, and any SHACL 1.2 processor.
- Ontop’s live SPARQL endpoint.

## Appendix: how to repeat the tests

#### Merging two shapes graphs

Run this beside `books-database.ttl`, with RDFLib 7.6.0 and pySHACL 0.40.2. The data graph is empty, so the script tests only whether a processor accepts the shapes.

```python
from rdflib import Graph, URIRef, RDF
from rdflib.namespace import SH
from pyshacl import validate

BASE, TEST = "https://example.org/db/", "https://test.example.org/db/"
text = open("books-database.ttl", encoding="utf-8").read()

def load(base):
    return Graph().parse(data=text.replace(BASE, base), format="turtle")

def renamed(g):
    """Name each shape after its path, and each key after its columns."""
    new = {s: URIRef(str(p).replace("#", "#shape:", 1))
           for s, p in g.subject_objects(SH.path)}
    for table, key in g.subject_objects(SH.sparql):
        q = str(g.value(key, SH.select)).split("?other a")[0]
        cols = [part.split(">")[0] for part in q.split("#")[1:]]
        new[key] = URIRef(f"{table}#unique:{';'.join(cols)}")
    out = Graph()
    for s, p, o in g:
        is_link = p in (SH.property, SH.sparql)
        out.add((new.get(s, s), p, new.get(o, o) if is_link else o))
    return out

def report(label, shapes):
    ps = set(shapes.subjects(RDF.type, SH.PropertyShape))
    double = sum(len(set(shapes.objects(s, SH.path))) > 1 for s in ps)
    try:
        result = f"conforms = {validate(Graph(), shacl_graph=shapes)[0]}"
    except Exception as e:
        result = f"refused, {type(e).__name__}"
    print(f"{label}: {double} of {len(ps)} shapes have two paths; {result}")

prod, test = load(BASE), load(TEST)
report("one graph, as published", prod)
report("two graphs merged, as published", prod + test)
report("two graphs merged, renamed", renamed(prod) + renamed(test))
```

Its output:

```
one graph, as published: 0 of 55 shapes have two paths; conforms = True
two graphs merged, as published: 55 of 55 shapes have two paths; refused, ShapeLoadError
two graphs merged, renamed: 0 of 110 shapes have two paths; conforms = True
```

### The placeholder

With yarl 1.25.1, this prints `urn:dbcatalog:v1:_:table:_/_/t`:

```python
from yarl import URL
print(URL("urn:dbcatalog:v1:_:table:_/%5F/t"))
```

### Ontop

The test database, for H2 2.3.232:

```sql
CREATE SCHEMA SALES;
CREATE TABLE PUBLIC.AUTHORS (
  ID INTEGER NOT NULL, NAME VARCHAR(40) NOT NULL, BORN DATE,
  CONSTRAINT PK_AUTHORS PRIMARY KEY (ID));
CREATE TABLE PUBLIC.BOOKS (
  ID INTEGER NOT NULL, TITLE VARCHAR(60) NOT NULL, ISBN VARCHAR(13),
  PRICE DECIMAL(8,2), RATING DOUBLE PRECISION, IN_PRINT BOOLEAN,
  ADDED TIMESTAMP,
  CONSTRAINT PK_BOOKS PRIMARY KEY (ID),
  CONSTRAINT UQ_ISBN UNIQUE (ISBN),
  CONSTRAINT CK_PRICE CHECK (PRICE > 0));
CREATE TABLE PUBLIC.BOOKAUTHORS (
  BOOKID INTEGER NOT NULL, AUTHORID INTEGER NOT NULL, "Share %" INTEGER,
  CONSTRAINT FK_BOOK FOREIGN KEY (BOOKID) REFERENCES PUBLIC.BOOKS(ID),
  CONSTRAINT FK_AUTHOR FOREIGN KEY (AUTHORID) REFERENCES PUBLIC.AUTHORS(ID));
CREATE TABLE PUBLIC."Celebrity Updates" (
  "Celebrity" INTEGER NOT NULL, NOTE VARCHAR(50),
  CONSTRAINT PK_CU PRIMARY KEY ("Celebrity"));
CREATE TABLE SALES.REGIONS (
  POSTALCODE VARCHAR(10) NOT NULL, COUNTRY VARCHAR(2) NOT NULL,
  CITY VARCHAR(50),
  CONSTRAINT PK_REGIONS PRIMARY KEY (POSTALCODE, COUNTRY));
CREATE TABLE SALES.ORDERS (
  ID INTEGER NOT NULL, POSTALCODE VARCHAR(10), COUNTRY VARCHAR(2),
  ISBN VARCHAR(13),
  CONSTRAINT PK_ORDERS PRIMARY KEY (ID),
  CONSTRAINT FK_REGION FOREIGN KEY (POSTALCODE, COUNTRY)
    REFERENCES SALES.REGIONS(POSTALCODE, COUNTRY),
  CONSTRAINT FK_ISBN FOREIGN KEY (ISBN) REFERENCES PUBLIC.BOOKS(ISBN));
CREATE TABLE SALES.AUTHORS (
  CODE VARCHAR(5) NOT NULL, CONSTRAINT PK_SA PRIMARY KEY (CODE));

INSERT INTO PUBLIC.AUTHORS VALUES
  (1, 'Ada', DATE '1970-01-02'), (2, 'Ben', NULL);
INSERT INTO PUBLIC.BOOKS VALUES
  (10, 'Shapes', '978000000001', 12.50, 4.5, TRUE,
   TIMESTAMP '2026-01-02 03:04:05'),
  (11, 'Graphs', NULL, 9.00, NULL, FALSE, NULL);

INSERT INTO PUBLIC.BOOKAUTHORS VALUES (10, 1, 60), (10, 2, 40), (11, 2, NULL);
INSERT INTO PUBLIC."Celebrity Updates" VALUES (1, 'x');
INSERT INTO SALES.REGIONS VALUES
  ('98501', 'US', 'Olympia'), ('75001', 'FR', 'Paris');
INSERT INTO SALES.ORDERS VALUES
  (1, '98501', 'US', '978000000001'), (2, NULL, NULL, NULL);
INSERT INTO SALES.AUTHORS VALUES ('ZZ');
```

The shapes came from SchemaCrawler with these options:

```sh
schemacrawler.sh --url=jdbc:h2:./db --user=sa --password= \
  --info-level=maximum --schemas='.*(PUBLIC|SALES)' \
  --command=rdf --output-format=turtle --output-file=shapes.ttl \
  --base-iri=https://example.org/db/
```

Ontop was run once for each schema. H2 reports the catalog `DB`, which is why it is in the base IRI:

```sh
ontop bootstrap -b https://example.org/db/DB/PUBLIC/ \
  -p ontop.properties -t public.owl -m public.obda
ontop materialize -m perschema.obda \
  -p ontop.properties -f turtle -o data
```

The file `ontop.properties` holds the JDBC URL, user, password and driver class. The file `perschema.obda` was made by hand from the two bootstrapped mappings, keeping only the entries for each run’s own schema.

## References

- Sualeh Fatehi, schemacrawler-shacl-notes: white paper, example and URN draft 4, at commit 39c3e92

- SchemaCrawler at commit d75d8bb, and SchemaCrawler-Core at commit 0db014e

- W3C, A Direct Mapping of Relational Data to RDF and RDF 1.1 Concepts and Abstract Syntax

- W3C, Shapes Constraint Language (SHACL) and the SHACL 1.2 Core editor’s draft

- IETF, RFC 8141 (URNs), RFC 3986 (URIs) and RFC 4151 (the tag: scheme)

- Ontop, version 5.5.0


