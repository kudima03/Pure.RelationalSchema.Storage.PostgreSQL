# Changelog

All notable changes to Pure.RelationalSchema.Storage.PostgreSQL are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [0.1.0-preview.12.0.0] — 2026-12-21

### Added

- The meta-package now also references the Updating, Upserting and Deletion packages (#299). They are released from their own repositories and are not aggregated as submodules:

  | Package | Version | Contents |
  |---------|---------|----------|
  | `Pure.RelationalSchema.Storage.PostgreSQL.Updating` | `0.1.0-preview.1.0.0` | `PostgreSqlStoredSchemaDataSetWithUpdatedRows` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Upserting` | `0.1.0-preview.1.0.0` | `PostgreSqlStoredSchemaDataSetWithUpsertedRows` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Deletion` | `0.1.0-preview.2.0.0` | `PostgreSqlStoredSchemaDataSetWithDeletedRows` |

### Changed

- **Breaking:** updated every referenced package to its latest release (#297). All of them except Abstractions are major releases; see each package's changelog for details.

  | Package | Version |
  |---------|---------|
  | `Pure.RelationalSchema.Storage.PostgreSQL.Abstractions` | `0.1.0-preview.0.2.0` → `0.1.0-preview.0.2.1` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Creation` | `0.1.0-preview.1.0.0` → `0.1.0-preview.2.0.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Querying` | `0.1.0-preview.0.11.0` → `0.1.0-preview.1.0.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Insertion` | `0.1.0-preview.1.1.0` → `0.1.0-preview.2.0.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Migration` | `0.1.0-preview.1.0.0` → `0.1.0-preview.2.0.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Destruction` | `0.1.0-preview.0.2.0` → `0.1.0-preview.1.0.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Existence` | `0.1.0-preview.0.2.0` → `0.1.0-preview.1.0.0` |

  They bring these behaviour changes:
  - **Breaking:** `Pure.RelationalSchema.HashCodes` 4.0.0 computes different hashes, so the PostgreSQL name of every schema, table, column, index and foreign key changes. Storage created by an earlier release is not found under the new names, and it is not migrated or renamed: recreate or re-project it after upgrading, and recompute persisted hashes.
  - **Breaking:** `Equals` throws `NotSupportedException` on every public type of the packages, as `GetHashCode` and `ToString` do, as in Pure.Primitives. This also affects `==` and `!=` between two different instances, `x == null` on a non-null variable (use `x is null` instead) and APIs that call `Equals` internally, such as `List<T>.Contains`.
  - **Breaking:** the indexer of a dataset throws `KeyNotFoundException` for a table that is not in it, where it threw `NotSupportedException`.
  - **Breaking:** reordering the columns of an index changes the `TableHash` of its table, so migrating such a table without an explicit `TableMapping` drops its rows; map the table to keep them.
  - Calling `ToString` on a created, migrated or dropped schema, or on a table dataset of an inserting, updating, upserting or deleting dataset (also through string interpolation, logging or the debugger), no longer runs its SQL: it throws `NotSupportedException`.
  - Groupings given to Insertion, Updating, Upserting and Deletion run in the given order. Adjacent groupings of one table are merged into one statement; groupings of one table separated by another table stay separate, so a grouping can rely on an earlier grouping of another table (foreign keys). A table given in more than one grouping no longer breaks the result.
  - Migration no longer fails with `2BP01 cannot drop table ... because other objects depend on it` when a table replaced through an explicit `TableMapping` is referenced by a foreign key.
  - Creation creates two indexes over the same columns in a different order; before, the second one was skipped.

- The submodules under `modules/` point to the released tags of the versions above.

## [0.1.0-preview.11.0.0] — 2026-11-11

### Added

- .NET 11 support: the meta-package now also targets `net11.0`, and the README lists .NET 11 among the supported target frameworks.

### Changed

- Updated all referenced packages to their .NET 11 releases. Creation and Migration are major (preview.1.0.0) releases, so this release is a major bump of the meta-package.

  | Package | Version |
  |---------|---------|
  | `Pure.RelationalSchema.Storage.PostgreSQL.Abstractions` | `0.1.0-preview.0.1.0` → `0.1.0-preview.0.2.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Creation` | `0.1.0-preview.0.4.0` → `0.1.0-preview.1.0.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Querying` | `0.1.0-preview.0.9.1` → `0.1.0-preview.0.11.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Insertion` | `0.1.0-preview.1.0.0` → `0.1.0-preview.1.1.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Migration` | `0.1.0-preview.0.1.0` → `0.1.0-preview.1.0.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Destruction` | `0.1.0-preview.0.1.0` → `0.1.0-preview.0.2.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Existence` | `0.1.0-preview.0.1.0` → `0.1.0-preview.0.2.0` |

## [0.1.0-preview.10.1.0] — 2026-11-05

### Added

- The meta-package now also references the Existence package, and its sources are aggregated as a submodule:

  | Package | Version | Contents |
  |---------|---------|----------|
  | `Pure.RelationalSchema.Storage.PostgreSQL.Existence` | `0.1.0-preview.0.1.0` | `PostgreSqlStoredSchemaExistence`: tells whether a schema's storage exists, checked on every read |

### Changed

- Updated `Pure.RelationalSchema.Storage.PostgreSQL.Querying` to `0.1.0-preview.0.9.1`, a patch release with a dependency update.

  | Package | Version |
  |---------|---------|
  | `Pure.RelationalSchema.Storage.PostgreSQL.Abstractions` | `0.1.0-preview.0.1.0` (unchanged) |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Creation` | `0.1.0-preview.0.4.0` (unchanged) |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Querying` | `0.1.0-preview.0.9.0` → `0.1.0-preview.0.9.1` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Insertion` | `0.1.0-preview.1.0.0` (unchanged) |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Migration` | `0.1.0-preview.0.1.0` (unchanged) |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Destruction` | `0.1.0-preview.0.1.0` (unchanged) |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Existence` | `0.1.0-preview.0.1.0` (new) |

## [0.1.0-preview.10.0.0] — 2026-10-31

### Changed

- **Breaking:** updated `Pure.RelationalSchema.Storage.PostgreSQL.Insertion` to `0.1.0-preview.1.0.0`. Rows are no longer de-duplicated before they are inserted, and rows that are already stored are no longer skipped, so inserting the same rows again stores them again unless a unique index rejects them. Declare a unique index (`IIndex.IsUnique`) where rows must be unique. This also fixes the `NotSupportedException` thrown when inserting into a dataset read through Querying `0.1.0-preview.0.6.0` or later.
- Updated `Pure.RelationalSchema.Storage.PostgreSQL.Querying` to `0.1.0-preview.0.9.0`: more queries translate to a single SQL statement (`ExceptBy`, `IntersectBy`, `UnionBy`, `MinBy`, `MaxBy`, aggregates, parsed and date/time cells), and `DateTime`, `DateOnly`, `TimeOnly` and `TimeSpan` results can be read.

  | Package | Version |
  |---------|---------|
  | `Pure.RelationalSchema.Storage.PostgreSQL.Abstractions` | `0.1.0-preview.0.1.0` (unchanged) |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Creation` | `0.1.0-preview.0.4.0` (unchanged) |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Querying` | `0.1.0-preview.0.6.0` → `0.1.0-preview.0.9.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Insertion` | `0.1.0-preview.0.4.0` → `0.1.0-preview.1.0.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Migration` | `0.1.0-preview.0.1.0` (unchanged) |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Destruction` | `0.1.0-preview.0.1.0` (unchanged) |

## [0.1.0-preview.9.2.0] — 2026-10-26

### Added

- The meta-package now also references the Migration and Destruction packages, and their sources are aggregated as submodules:

  | Package | Version | Contents |
  |---------|---------|----------|
  | `Pure.RelationalSchema.Storage.PostgreSQL.Migration` | `0.1.0-preview.0.1.0` | `PostgreSqlMigratedSchema`: migrates the stored data of a schema to a changed version of it |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Destruction` | `0.1.0-preview.0.1.0` | `PostgreSqlDroppedSchema`: drops a schema's storage with all its tables and data |

### Changed

- Updated the referenced packages:

  | Package | Version |
  |---------|---------|
  | `Pure.RelationalSchema.Storage.PostgreSQL.Abstractions` | `0.1.0-preview.0.1.0` (unchanged) |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Creation` | `0.1.0-preview.0.3.1` → `0.1.0-preview.0.4.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Querying` | `0.1.0-preview.0.4.0` → `0.1.0-preview.0.6.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Insertion` | `0.1.0-preview.0.3.0` → `0.1.0-preview.0.4.0` |

## [0.1.0-preview.9.1.0] — 2026-10-23

### Changed

- Updated the referenced packages:

  | Package | Version |
  |---------|---------|
  | `Pure.RelationalSchema.Storage.PostgreSQL.Abstractions` | `0.1.0-preview.0.1.0` (unchanged) |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Creation` | `0.1.0-preview.0.1.0` → `0.1.0-preview.0.3.1` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Querying` | `0.1.0-preview.0.2.0` → `0.1.0-preview.0.4.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Insertion` | `0.1.0-preview.0.1.1` → `0.1.0-preview.0.3.0` |

## [0.1.0-preview.9.0.0] — 2026-10-16

### Changed

- **Breaking:** the package no longer contains code. It is now a meta-package that references the four packages the code was split into, and this repository aggregates their sources as submodules. Every public type moved to a new namespace; update your `using` directives (see the README).

  | Package | First version |
  |---------|---------------|
  | `Pure.RelationalSchema.Storage.PostgreSQL.Abstractions` | `0.1.0-preview.0.1.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Creation` | `0.1.0-preview.0.1.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Querying` | `0.1.0-preview.0.1.0` |
  | `Pure.RelationalSchema.Storage.PostgreSQL.Insertion` | `0.1.0-preview.0.1.0` |

- Asynchronous enumeration in Querying no longer disposes the caller's connection.

### Removed

- Package validation against `0.1.0-preview.8.1.2`, the test project, the tool manifest and the devcontainer.

## [0.1.0-preview.8.1.2] — 2026-08-04

- Maintenance release: dependency and build updates.

## [0.1.0-preview.8.1.1] — 2026-06-25

- Maintenance release: dependency and build updates.

## [0.1.0-preview.8.1.0] — 2026-06-08

- Maintenance release: dependency and build updates.

## [0.1.0-preview.8.0.0] — 2026-06-07

- Maintenance release: dependency and build updates.

## [0.1.0-preview.7.0.1] — 2026-05-07

- Maintenance release: dependency and build updates.

## [0.1.0-preview.7.0.0] — 2026-03-14

### Fixed

- Index names generated during schema creation now include a table-specific
  prefix (each segment truncated to fit PostgreSQL's identifier length
  limit), preventing name collisions between indexes on different tables.

## [0.1.0-preview.6.1.0] — 2026-03-11

### Added

- Column type mapping support for `double`, `float`, and `uuid` column
  types.

## [0.1.0-preview.6.0.0] — 2026-03-11

### Added

- The package now multi-targets `net8.0`, `net9.0`, and `net10.0`
  (previously `net9.0` only).

### Changed

- **Breaking:** Table creation no longer auto-generates an implicit
  primary key column, and `INSERT` statements no longer auto-compute a
  hash value for it. `PrimaryKeyStatement` and
  `PrimaryColumnCreationStatement` have been removed.

## [0.1.0-preview.5.2.1] — 2025-11-19

### Fixed

- Corrected the order of operations during row enumeration so that column
  metadata is captured before the query executes.

## [0.1.0-preview.5.2.0] — 2025-11-19

### Fixed

- The column list is now read once per query instead of being
  re-enumerated for every row, avoiding inconsistent results if the
  underlying column sequence yielded different values across
  enumerations.

## [0.1.0-preview.5.1.0] — 2025-11-18

### Changed

- Reverted the eager row-materialization fix introduced in
  `0.1.0-preview.5.0.1`, restoring lazy evaluation of per-table inserted
  rows.

## [0.1.0-preview.5.0.1] — 2025-11-17

### Fixed

- Table row data during schema-level insertion was lazily re-evaluated
  multiple times, which could produce incorrect results; rows are now
  materialized eagerly.

## [0.1.0-preview.5.0.0] — 2025-11-04

- Maintenance release: dependency and build updates.

## [0.1.0-preview.4.0.2] — 2025-10-28

### Fixed

- Query results are now fully read before the underlying data reader is
  released, preventing issues when the result enumerable is iterated
  more than once.

## [0.1.0-preview.4.0.1] — 2025-10-24

### Fixed

- Byte array (`bytea`) column values are now correctly decoded as text
  instead of being mis-formatted.

## [0.1.0-preview.4.0.0] — 2025-10-17

### Fixed

- Rows already present in a table dataset are no longer re-inserted when
  inserting the same data again; previously only duplicates within the
  new batch were skipped.
- Values read from PostgreSQL are now parsed using the invariant culture,
  fixing incorrect formatting on systems with non-English locale
  settings.

## [0.1.0-preview.3.0.0] — 2025-10-16

### Changed

- **Breaking:** `PostgreSqlStoredSchemaDataSet.TablesDatasets` property
  removed; `PostgreSqlStoredSchemaDataSet` now directly implements
  `IReadOnlyDictionary<ITable, IStoredTableDataSet>` (indexer, `Keys`,
  `Values`, `Count`, enumeration) instead of exposing it as a separate
  property.

## [0.1.0-preview.2.1.2] — 2025-10-12

### Fixed

- Corrected table ordering in
  `PostgreSqlStoredSchemaDataSetWithInsertedRows` so tables are
  enumerated in insertion order rather than the underlying dataset's
  iteration order.

## [0.1.0-preview.2.1.1] — 2025-10-12

### Fixed

- Table insertion order is now preserved by using an ordered dictionary
  internally in `PostgreSqlStoredSchemaDataSetWithInsertedRows`.

## [0.1.0-preview.2.1.0] — 2025-10-12

- Maintenance release: dependency and build updates.

## [0.1.0-preview.2.0.0] — 2025-10-10

### Added

- `PostgreSqlStoredSchemaDataSetWithInsertedRows` for tracking inserted
  rows across all of a schema's tables.

### Changed

- **Breaking:** `IPostgreSqlStoredTableDataSet` renamed to
  `IPostgreSqlStoredSchemaDataSet`.

## [0.1.0-preview.1.1.0] — 2025-09-29

### Added

- Boolean column type support.

## [0.1.0-preview.1.0.0] — 2025-09-29

### Added

- Primary key column creation as part of generated table DDL.
- `DeterminedHashColumnType` column type support.

### Changed

- Inserting rows now skips duplicates within the same batch.

### Fixed

- Corrected a wrong PostgreSQL type name in the column type mapping.

## [0.1.0-preview.0.4.0] — 2025-09-22

- Maintenance release: dependency and build updates.

## [0.1.0-preview.0.3.0] — 2025-09-11

### Added

- `PostgreSqlStoredSchemaDataSet` and `PostgreSqlCreatedSchema`,
  providing full relational schema creation (tables, foreign keys,
  indexes) with `IF NOT EXISTS` idempotence.
- `InsertStatement` and `PostgreSqlStoredTableDataSetWithInsertedRows`
  for inserting rows into a table.
- `SelectAllStatement` backing row retrieval.
- `IPostgreSqlStoredTableDataSet` interface exposing `SchemaName` and
  `Connection`.

### Fixed

- Rows were read using each column's raw name instead of its
  hash-derived physical name, causing wrong column mapping in both
  synchronous and asynchronous enumeration.
- `ArgumentException` thrown when accessing an inserted-rows dataset
  before insertion now carries a descriptive message.

## [0.1.0-preview.0.2.0] — 2025-08-21

- Maintenance release: dependency and build updates.

## [0.1.0-preview.0.1.0] — 2025-08-13

### Added

- Initial release: `PostgreSqlStoredTableDataSet`, an
  `IStoredTableDataSet` implementation backed by PostgreSQL (via
  `IDbConnection`), providing LINQ query support (`IQueryable<IRow>`)
  and asynchronous row enumeration (`IAsyncEnumerable<IRow>`).
