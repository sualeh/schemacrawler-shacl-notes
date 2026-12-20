# SchemaCrawler SHACL notes

Notes on generating SHACL shapes from a relational database with [SchemaCrawler](https://www.schemacrawler.com), and a request for review. The key design choice is that the shapes use the IRIs of the [W3C Direct Mapping](https://www.w3.org/TR/rdb-direct-mapping/), so data extracted by a Direct Mapping validates against them with no further mapping.

## Read this first

- [From Relational Schemas to SHACL Shapes: A Request for Review](docs/from-relational-schemas-to-shacl-shapes.md) is the white paper. It explains the approach, the Direct Mapping IRIs that the shapes use, what the shapes say, and what I am unsure about.

## Example data

- [`data/books-database.ttl`](data/books-database.ttl) is the Turtle output of the SchemaCrawler `rdf` command for SchemaCrawler's test `BOOKS` database. It is the expected file of the `schemacrawler-semantic` module tests, which run against an HSQLDB copy of the database (schema `PUBLIC.BOOKS`).
- [`data/books.db`](data/books.db) is the same test database as a SQLite file, built by the SchemaCrawler distribution (`TestSchemaCreatorMain`). Use it to try the command yourself. The SQLite copy is not identical to the HSQLDB copy, so a run against it produces different IRIs and types from the Turtle file above.

## Generate the shapes yourself

The [Generate SHACL from SQLite](.github/workflows/generate-shacl.yml) workflow pulls the latest SchemaCrawler Docker image, runs the `rdf` command on the SQLite test database bundled in the image (`/home/schcrwlr/sc.db`), and uploads the Turtle file as a build artifact. Run it from the Actions tab; there is no version selection. No host Java installation or local database file is needed.

To do the same on your machine with Docker (POSIX shell):

```sh
mkdir -p dist
docker pull schemacrawler/schemacrawler:latest
docker run --rm \
  --user "$(id -u):$(id -g)" \
  --volume "$PWD/dist:/home/schcrwlr/share" \
  schemacrawler/schemacrawler:latest \
  /opt/schemacrawler/bin/schemacrawler.sh \
  --url='jdbc:sqlite:file:/home/schcrwlr/sc.db?mode=ro' \
  --info-level=maximum \
  --command=rdf \
  --output-format=turtle \
  --output-file=/home/schcrwlr/share/books-sqlite.ttl
```

The database is opened read-only. The container runs with your user and group IDs so the generated file remains writable on the host.

## Feedback

Issues and pull requests are welcome, especially on the shapes, the IRI choices, and Direct Mapping workflows.
