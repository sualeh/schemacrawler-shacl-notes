# Examples

These are illustrations. [dbcatalog-v1-urn.md](dbcatalog-v1-urn.md) is normative. Which part a database reports as the catalog or the schema depends on the database and the metadata interface.

## By database style

| Style | Object | URN |
| --- | --- | --- |
| Schema only (such as Oracle) | Table `BOOKS` in `LIBRARY` | `urn:dbcatalog:v1:example.com/books:table:_/LIBRARY/BOOKS` |
| Catalog and schema (such as PostgreSQL, SQL Server) | Table `books` in `shop.public` | `urn:dbcatalog:v1:example.com/books:table:shop/public/books` |
| Catalog only (such as MySQL) | Table `books` in `shop` | `urn:dbcatalog:v1:example.com/books:table:shop/_/books` |
| Catalog only (such as MySQL) | Schema with no name | `urn:dbcatalog:v1:example.com/books:schema:shop/_` |
| Neither (such as SQLite) | Table `books` | `urn:dbcatalog:v1:_:table:_/_/books` |
| Neither (such as SQLite) | Schema with no name | `urn:dbcatalog:v1:_:schema:_/_` |

## By object type

For a database with the scope `example.com/books`, schema `PUBLIC` and no catalog. Each URN starts with `urn:dbcatalog:v1:example.com/books:`.

| Object | Rest of the URN |
| --- | --- |
| Schema | `schema:_/PUBLIC` |
| Table or view | `table:_/PUBLIC/BOOKS` |
| Column | `column:_/PUBLIC/BOOKS/TITLE` |
| Primary key | `primary_key:_/PUBLIC/BOOKS/PK_BOOKS` |
| Column of the primary key | `primary_key:key_column:_/PUBLIC/BOOKS/PK_BOOKS/ID` |
| Foreign key | `foreign_key:_/PUBLIC/BOOKS/FK_PUBLISHER` |
| Index | `index:_/PUBLIC/BOOKS/PK_BOOKS` |
| Trigger | `trigger:_/PUBLIC/BOOKS/TRG_AUDIT` |
| Function with a specific name | `function:_/PUBLIC/TOTAL/TOTAL_16423` |
| Procedure without a specific name | `procedure:_/PUBLIC/TOTAL/_` |
| Sequence | `sequence:_/PUBLIC/BOOK_ID_SEQ` |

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
| `_` | `%5F` |
| `__` | `__` |
| `.` | `%2E` |
| `..` | `%2E%2E` |
