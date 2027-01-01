# Examples

These are illustrations. [dbcatalog-v1-urn.md](dbcatalog-v1-urn.md) is normative. Section 4.1 of the specification says which part of a name is the catalog and which is the schema.

## By database style

| Style | Object | URN |
| --- | --- | --- |
| Schema only (such as Oracle, MySQL) | Table `BOOKS` in `LIBRARY` | `urn:dbcatalog:v0:example.com,2027-01-01/books:table:*/LIBRARY/BOOKS` |
| Catalog and schema (such as PostgreSQL, SQL Server) | Table `books` in `shop.dbo` | `urn:dbcatalog:v0:example.com,2027-01-01/books:table:shop/dbo/books` |
| Catalog only | Table `books` in `shop` | `urn:dbcatalog:v0:example.com,2027-01-01/books:table:shop/*/books` |
| Catalog only | Schema whose name is unavailable | `urn:dbcatalog:v0:example.com,2027-01-01/books:schema:shop/*` |
| Neither (such as SQLite) | Table `books` | `urn:dbcatalog:v0:*:table:*/*/books` |
| Neither (such as SQLite) | Schema whose name is unavailable | `urn:dbcatalog:v0:*:schema:*/*` |

## By object type

For a database with the scope `example.com,2027-01-01/books`, schema `PUBLIC` and no catalog. Each URN starts with `urn:dbcatalog:v0:example.com,2027-01-01/books:`.

| Object | Rest of the URN |
| --- | --- |
| Schema | `schema:*/PUBLIC` |
| Table or view | `table:*/PUBLIC/BOOKS` |
| Column | `column:*/PUBLIC/BOOKS/TITLE` |
| Primary key | `primary_key:*/PUBLIC/BOOKS/PK_BOOKS` |
| Column of the primary key | `primary_key:key_column:*/PUBLIC/BOOKS/PK_BOOKS/ID` |
| Foreign key | `foreign_key:*/PUBLIC/BOOKS/FK_PUBLISHER` |
| Index with an explicit name | `index:*/PUBLIC/BOOKS/PK_BOOKS` |
| Constraint or index with a system-generated name | No URN |
| Trigger | `trigger:*/PUBLIC/BOOKS/TRG_AUDIT` |
| Function with a declared specific name | `function:*/PUBLIC/TOTAL/TOTAL_FOR_YEAR` |
| Procedure whose specific name is unavailable, not overloaded | `procedure:*/PUBLIC/TOTAL/*` |
| Overloaded function whose specific name is unavailable | No URN |
| Sequence | `sequence:*/PUBLIC/BOOK_ID_SEQ` |

## Names with special characters

| Stored name | Segment |
| --- | --- |
| `Order Details` | `Order%20Details` |
| ` padded ` | `%20padded%20` |
| `a/b` | `a%2Fb` |
| `a:b` | `a%3Ab` |
| `a.b` | `a.b` |
| `100%?#` | `100%25%3F%23` |
| `ORDER$ITEMS` | `ORDER%24ITEMS` |
| `"quoted"` (quotes are part of the name) | `%22quoted%22` |
| `[x]` (brackets are part of the name) | `%5Bx%5D` |
| `注文` | `%E6%B3%A8%E6%96%87` |
| `_` | `_` |
| `*` | `%2A` |
| `.` | `%2E` |
| `..` | `%2E%2E` |
