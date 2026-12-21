# Pure.RelationalSchema.Storage.PostgreSQL

PostgreSQL storage for the **Pure** relational schema ecosystem. This package has been **split into separate packages**; `Pure.RelationalSchema.Storage.PostgreSQL` is now a meta-package that contains no code and references all of them, and this repository aggregates the sources of Abstractions, Creation, Querying, Insertion, Migration, Destruction and Existence as submodules. Updating, Upserting and Deletion are released from their own repositories and are not included under `modules/`.

[![.NET build](https://github.com/kudima03/Pure.RelationalSchema.Storage.PostgreSQL/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/kudima03/Pure.RelationalSchema.Storage.PostgreSQL/actions/workflows/build.yml)
[![NuGet](https://img.shields.io/nuget/v/Pure.RelationalSchema.Storage.PostgreSQL)](https://www.nuget.org/packages/Pure.RelationalSchema.Storage.PostgreSQL)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Packages

| Package | Repository | Contents |
|---------|------------|----------|
| [`Pure.RelationalSchema.Storage.PostgreSQL.Abstractions`](https://www.nuget.org/packages/Pure.RelationalSchema.Storage.PostgreSQL.Abstractions) | [source](https://github.com/kudima03/Pure.RelationalSchema.Storage.PostgreSQL.Abstractions) | `IPostgreSqlStoredSchemaDataSet` |
| [`Pure.RelationalSchema.Storage.PostgreSQL.Creation`](https://www.nuget.org/packages/Pure.RelationalSchema.Storage.PostgreSQL.Creation) | [source](https://github.com/kudima03/Pure.RelationalSchema.Storage.PostgreSQL.Creation) | `PostgreSqlCreatedSchema` (DDL) |
| [`Pure.RelationalSchema.Storage.PostgreSQL.Querying`](https://www.nuget.org/packages/Pure.RelationalSchema.Storage.PostgreSQL.Querying) | [source](https://github.com/kudima03/Pure.RelationalSchema.Storage.PostgreSQL.Querying) | `PostgreSqlStoredSchemaDataSet`, `PostgreSqlStoredTableDataSet` |
| [`Pure.RelationalSchema.Storage.PostgreSQL.Insertion`](https://www.nuget.org/packages/Pure.RelationalSchema.Storage.PostgreSQL.Insertion) | [source](https://github.com/kudima03/Pure.RelationalSchema.Storage.PostgreSQL.Insertion) | `PostgreSqlStoredSchemaDataSetWithInsertedRows` |
| [`Pure.RelationalSchema.Storage.PostgreSQL.Updating`](https://www.nuget.org/packages/Pure.RelationalSchema.Storage.PostgreSQL.Updating) | [source](https://github.com/kudima03/Pure.RelationalSchema.Storage.PostgreSQL.Updating) | `PostgreSqlStoredSchemaDataSetWithUpdatedRows` |
| [`Pure.RelationalSchema.Storage.PostgreSQL.Upserting`](https://www.nuget.org/packages/Pure.RelationalSchema.Storage.PostgreSQL.Upserting) | [source](https://github.com/kudima03/Pure.RelationalSchema.Storage.PostgreSQL.Upserting) | `PostgreSqlStoredSchemaDataSetWithUpsertedRows` |
| [`Pure.RelationalSchema.Storage.PostgreSQL.Deletion`](https://www.nuget.org/packages/Pure.RelationalSchema.Storage.PostgreSQL.Deletion) | [source](https://github.com/kudima03/Pure.RelationalSchema.Storage.PostgreSQL.Deletion) | `PostgreSqlStoredSchemaDataSetWithDeletedRows` |
| [`Pure.RelationalSchema.Storage.PostgreSQL.Migration`](https://www.nuget.org/packages/Pure.RelationalSchema.Storage.PostgreSQL.Migration) | [source](https://github.com/kudima03/Pure.RelationalSchema.Storage.PostgreSQL.Migration) | `PostgreSqlMigratedSchema`, `SchemaMigration`, `TableMapping`, `ColumnMapping` |
| [`Pure.RelationalSchema.Storage.PostgreSQL.Destruction`](https://www.nuget.org/packages/Pure.RelationalSchema.Storage.PostgreSQL.Destruction) | [source](https://github.com/kudima03/Pure.RelationalSchema.Storage.PostgreSQL.Destruction) | `PostgreSqlDroppedSchema` |
| [`Pure.RelationalSchema.Storage.PostgreSQL.Existence`](https://www.nuget.org/packages/Pure.RelationalSchema.Storage.PostgreSQL.Existence) | [source](https://github.com/kudima03/Pure.RelationalSchema.Storage.PostgreSQL.Existence) | `PostgreSqlStoredSchemaExistence` |

Installing `Pure.RelationalSchema.Storage.PostgreSQL` pulls in all ten. To take only what you need, reference the individual packages instead.

- Insertion and Querying depend on Abstractions; they do not depend on each other or on Creation.
- Migration depends on Creation (`0.1.0-preview.2.0.0` or later), which creates what is new in the target schema, and on [`Pure.RelationalSchema.Migration.Abstractions`](https://github.com/kudima03/Pure.RelationalSchema.Migration.Abstractions) (`ISchemaMigration`, `ITableMapping`, `IColumnMapping`).
- Updating, Upserting and Deletion decorate a dataset that implements `IPostgreSqlStoredSchemaDataSet` (from Abstractions), such as the one Querying provides.
- Destruction depends on none of the other packages. It finds the storage by the same schema hash that Creation uses.
- Existence depends on none of the other packages either. It looks up the storage by the same schema hash.

## Upgrading to 0.1.0-preview.12.0.0

The referenced packages moved to `Pure.RelationalSchema.HashCodes` 4.0.0 and to throwing `Equals`, so:

- **Storage is not carried over.** Every schema, table, column, index and foreign key gets a new PostgreSQL name, derived from the new hashes. Storage created by an earlier release is not found under the new names, and nothing renames or migrates it: recreate or re-project it after upgrading, and recompute persisted hashes. All the packages must use the same hash version, so upgrade them together.
- `Equals`, `GetHashCode` and `ToString` throw `NotSupportedException` on every public type. Compare the values you need instead, and use `x is null` rather than `x == null`. `ToString`, string interpolation, logging or the debugger no longer run the SQL of a created, migrated or dropped schema or of an inserting, updating, upserting or deleting table dataset.
- The indexer of a dataset throws `KeyNotFoundException` for a table that is not in it.
- Insertion, Updating, Upserting and Deletion run their groupings in the order given. Adjacent groupings of one table are merged into one statement; groupings of one table separated by another table stay separate statements, so a grouping can rely on an earlier grouping of another table, for example through a foreign key.
- Reordering the columns of an index changes the `TableHash` of its table. Migrating such a table without an explicit `TableMapping` drops its rows; map the table to keep them.

## Migrating from 0.1.0-preview.8.x

The last release that contained code is `0.1.0-preview.8.1.2`. Every public type moved to a new namespace, so after updating the package reference you must change your `using` directives:

| Old type | New namespace |
|----------|---------------|
| `IPostgreSqlStoredSchemaDataSet` | `Pure.RelationalSchema.Storage.PostgreSQL.Abstractions` |
| `PostgreSqlCreatedSchema` | `Pure.RelationalSchema.Storage.PostgreSQL.Creation` |
| `PostgreSqlStoredSchemaDataSet`, `PostgreSqlStoredTableDataSet` | `Pure.RelationalSchema.Storage.PostgreSQL.Querying` |
| `PostgreSqlStoredSchemaDataSetWithInsertedRows` | `Pure.RelationalSchema.Storage.PostgreSQL.Insertion` |

Replace `using Pure.RelationalSchema.Storage.PostgreSQL;` with the namespaces above.

**Behaviour change:** asynchronous enumeration in Querying (`await foreach` over a `PostgreSqlStoredTableDataSet`) no longer disposes the `IDbConnection` you passed in. Previously the connection was closed after the first async enumeration; you now own its lifetime.

## Usage

```csharp
using System.Data;
using Pure.RelationalSchema.Abstractions.Schema;
using Pure.RelationalSchema.Abstractions.Table;
using Pure.RelationalSchema.Storage.Abstractions;
using Pure.RelationalSchema.Storage.PostgreSQL.Abstractions;
using Pure.RelationalSchema.Storage.PostgreSQL.Creation;
using Pure.RelationalSchema.Storage.PostgreSQL.Insertion;
using Pure.RelationalSchema.Storage.PostgreSQL.Querying;

// schema is your ISchema; connection is an open IDbConnection
ISchema createdSchema = new PostgreSqlCreatedSchema(schema, connection);

IPostgreSqlStoredSchemaDataSet dataset =
    new PostgreSqlStoredSchemaDataSet(createdSchema, connection);

IStoredTableDataSet tableDataset = dataset[myTable];
await foreach (IRow row in tableDataset)
{
    // ...
}

// rowGroups: IEnumerable<IGrouping<ITable, IRow>>
IPostgreSqlStoredSchemaDataSet withInserted =
    new PostgreSqlStoredSchemaDataSetWithInsertedRows(dataset, rowGroups);
```

Migrating stored data to a changed schema, and dropping a schema's storage:

```csharp
using Pure.RelationalSchema.Abstractions.Schema;
using Pure.RelationalSchema.Migration.Abstractions.TableMapping;
using Pure.RelationalSchema.Storage.PostgreSQL.Destruction;
using Pure.RelationalSchema.Storage.PostgreSQL.Migration;
using IDbConnection = System.Data.IDbConnection;

// source is the stored ISchema, target its changed version.
// tableMappings: IEnumerable<ITableMapping>, needed only for changed tables and columns.
// Reading a member drops, renames, retypes and adds what changed, then creates what is new.
ISchema migratedSchema =
    new PostgreSqlMigratedSchema(source, target, tableMappings, connection);
_ = migratedSchema.Name;

// Drops the schema's storage with all its tables and data, on first member access.
_ = new PostgreSqlDroppedSchema(migratedSchema, connection).Name;
```

`System.Data` also declares `ITableMapping` and `IColumnMapping`, so alias what you need from it instead of importing the whole namespace in files that use the migration types.

Checking whether a schema's storage exists, for example to migrate only stored data:

```csharp
using Pure.Primitives.Abstractions.Bool;
using Pure.RelationalSchema.Storage.PostgreSQL.Existence;
using Pure.RelationalSchema.Storage.PostgreSQL.Migration;

// source, target, tableMappings and connection as above.
// Queries the PostgreSQL catalog again on every read of BoolValue.
IBool stored = new PostgreSqlStoredSchemaExistence(source, connection);
if (stored.BoolValue)
{
    _ = new PostgreSqlMigratedSchema(source, target, tableMappings, connection).Name;
}
```

## Working on the packages together

The package repositories are included as submodules under `modules/`, and `src/Pure.RelationalSchema.Storage.PostgreSQL.slnx` opens all of them in one solution. The submodules track the `main` branch of each repository (`branch = main` in `.gitmodules`) and Dependabot moves the pointers to its latest commit, so a submodule can be ahead of the last release. The meta-package itself references released NuGet versions, which may differ from the submodule commits: building the combined solution builds the current `main` sources, not necessarily the released packages.

```
git clone --recurse-submodules https://github.com/kudima03/Pure.RelationalSchema.Storage.PostgreSQL
cd Pure.RelationalSchema.Storage.PostgreSQL/src
dotnet build
```

Changes to a package are made in its own repository and released there. Dependabot bumps the submodule pointers and the meta-package's package references. Tests run in each package's repository CI.

## Target Frameworks

- .NET 8
- .NET 9
- .NET 10
- .NET 11
