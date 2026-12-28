# SchemaDrawer demo

The pet clinic of [spring-petclinic](https://github.com/spring-projects/spring-petclinic), its
schema kept in [Flyway](https://flywaydb.org) migrations for PostgreSQL 18, and the
[SchemaDrawer GitHub App](https://schemadrawer.com) commenting on every pull request
that changes them: what the pull request changes in the schema, by table and by kind of object and
coloured by how risky each change is, and the diagram of it, with what the pull request adds in
green and what it removes in red.

## The schema

| Migration | What it brings |
|---|---|
| `V1__petclinic.sql` | The clinic's tables: vets, specialties, types, owners, pets, visits. |
| `V2__add_owner_phone.sql`, `V3__add_visit_notes.sql` | A column each. |
| `V4__clinic_back_office.sql` | The back office: a schema for billing and one for the audit trail, types, sequences, views and materialized views, functions, procedures, triggers, generated columns, unique and check constraints. |

## The scenarios

Each directory under [`scenarios/`](scenarios) is a pull request waiting to be opened: the files it
adds, and in `PULL_REQUEST.md` its title and description. The scenarios are independent of each
other - each touches its own part of the schema - so they can be open side by side and be merged
in any order; `everything` is the first four in one.

| Scenario | The pull request | What the comment shows |
|---|---|---|
| `clinics` | Vets and visits belong to a clinic | 🟢 Additions only: a table, columns, foreign keys, indexes, a view, a function. |
| `spring-cleaning` | Spring cleaning: drop what the application no longer uses | 🔴 A schema, a table and columns dropped, a column's type changed, a column renamed - which reads as one dropped and one added. 🟠 Triggers, functions, a procedure, a sequence, an index and an extension dropped, and a view changed by the rename. |
| `data-rules` | Let the database enforce the rules of the data | 🟠 A primary key added and one changed, unique and check constraints and unique indexes added and dropped, an index and a foreign key dropped, columns made `NOT NULL`, made generated, made not generated, given a new expression. 🟢 A column made nullable, columns and a foreign key added. |
| `reports` | Reports and automation | 🟢 A schema, an extension, a type, a sequence, views, a materialized view, functions, a procedure, a column and an index added. 🟠 The same kinds changed, most of them dropped as well; a trigger added, one changed and one dropped. |
| `no-schema-change` | Greet the user | Nothing: the migrations are not touched, so nothing is drawn and no comment is posted. |
| `broken-migration` | A nickname for every pet | The migration fails on a misspelt table name: the check fails, and the comment carries Flyway's message. |
| `everything` | Release 5: clinics, a clean-up, the rules of the data, and reports | The first four at once: 74 changes of 47 kinds in 19 folded sections. |

To open one:

```bash
scripts/open-scenario.sh clinics
```

The script branches off `origin/main`, adds the scenario's files, pushes the branch and opens the
pull request with [`gh`](https://cli.github.com) - or, without it, prints the address to open it
at. By hand, the same is:

```bash
git fetch origin && git switch -c clinics origin/main
cp scenarios/clinics/migrations/* migrations/
git add migrations && git commit -m "Vets and visits belong to a clinic" && git push -u origin clinics
```

## The GitHub App

The SchemaDrawer app is installed on this repository, and
[`.github/schemadrawer.yml`](.github/schemadrawer.yml) tells it what to draw:

```yaml
sql-directory: migrations
migration-type: FLYWAY
database-type: POSTGRESQL
database-version: 18
```

On every pull request that changes a file under `migrations`, the app runs both versions - the
base branch's and the pull request's - draws them and what changed between them, lists the changes
with how risky each is, and posts it all as a comment on the pull request, one comment kept up to
date push after push, with a check run beside the commit. No workflow, no secret and no token are
needed; [`.github/workflows/build.yml`](.github/workflows/build.yml) only builds the application.

<!-- release check 2026-12-28 -->
