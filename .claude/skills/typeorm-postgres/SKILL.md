---
name: typeorm-postgres
description: TypeORM 1.x on PostgreSQL in a NestJS 12 (ESM) component of this repo - one data-source file shared by Nest and the TypeORM CLI, explicit entity and migration lists (no globs), snake_case naming, UUIDs without extensions, generating migrations and running them once under an advisory lock (never migrationsRun with several instances), column types (bigint and numeric come back as strings), conditional state transitions, atomic counters, RETURNING, claiming work with FOR UPDATE SKIP LOCKED, what soft delete does and does not filter, and e2e tests on a database per test file. Use when adding or changing entities, migrations, queries or database tests in a NestJS component with typeorm in package.json. Complements nestjs-data (general persistence rules).
license: MIT
compatibility: Checked on typeorm 1.1.4, @nestjs/typeorm 12.0.3, pg 8.23, PostgreSQL 17, NestJS 12.6, Vitest 4, Node.js 22.
---

# TypeORM on PostgreSQL in a NestJS app

`nestjs-data` holds the general rules (conditional updates instead of read-then-`save()`, owner-scoped queries, 409 on unique violations, short transactions, soft delete by default). This skill is what TypeORM 1.x on PostgreSQL adds to them. Every rule marked **Checked** was run against the versions above; the code is in [references/recipes.md](references/recipes.md).

## Setup

- **One `src/database/data-source.ts`** exports `createDataSourceOptions(url = process.env.DATABASE_URL)` and a default `new DataSource(createDataSourceOptions())`. Nest uses the function in `TypeOrmModule.forRootAsync({ useFactory: () => createDataSourceOptions() })`; the CLI and the migration runner use the default export. One place for entities, migrations and naming, so the CLI and the app never disagree.
- **Read the environment when the factory runs, not at import.** Options built at module load keep the `DATABASE_URL` from that moment. **Checked:** an e2e test that set `DATABASE_URL` to its own database after importing a `const dataSourceOptions` wrote to the main database, and passed.
- **List entities and migrations as classes**, not glob paths: `entities: [Product, Order]`, `migrations: [Init1796912574267]`. **Checked:** under Vitest a glob loads the `.ts` migration through Node's own loader, outside Vite's transform, and fails (`does not provide an export named 'MigrationInterface'`); class lists work in tests, in `dist`, and in the CLI. Add each new entity and generated migration to its list.
- **`synchronize: false` always**, schema changes only through migrations.
- **UUID primary keys without an extension:** `uuidExtension: 'pgcrypto'` and `installExtensions: false`. Generated defaults become `gen_random_uuid()`, built into PostgreSQL 13+. **Checked:** the default (`uuid-ossp`) makes TypeORM run `CREATE EXTENSION` on every connect, which needs privileges a managed database user often lacks.
- **snake_case in the database, camelCase in TypeScript** with the `SnakeNamingStrategy` in the recipes (TypeORM ships none). Names you write yourself in SQL fragments (`where` of an index, `@Check`, query builder conditions, raw SQL) are the database names: `"deleted_at"`, `in_stock`.

## Migrations

- **Generate from the compiled app**, then review the SQL: `nest build && typeorm -d dist/database/data-source.js migration:generate src/database/migrations/<Name>`. Add the class to `migrations`, build again. **Checked:** the CLI loads the ESM `dist` data source without ts-node.
- **In CI, `migration:generate --check <path>`** against a migrated database: exit 0 when entities and migrations agree, 1 when a migration is missing. **Checked.** (Plain `migration:generate` also exits 1 when there is nothing to generate.)
- **Read every generated migration** before committing it; it is what will run in production. **Checked:** renaming one property generates `RENAME COLUMN`, but renaming it and changing its type in the same step generates `RENAME`, then `DROP COLUMN` and `ADD`: the data is lost. Split such changes, or write the `ALTER ... TYPE ... USING` yourself. `up` must not assume data that may not exist.
- **Run migrations through `migrate.js` under an advisory lock (recipe), never `migrationsRun: true`.** **Checked:** two concurrent `typeorm migration:run` on a fresh database: one fails creating the `migrations` table (TypeORM 1.1.4 takes no lock); four concurrent `migrate.js` under `pg_advisory_lock`: one applied the migration, three applied none.
  - **Default: as the start-up command** of every process that uses the database (API, worker): `node dist/database/migrate.js && exec node dist/main.js`. The first instance to take the lock applies the migrations, the others wait and find nothing to do. This is how the platform runs migrations (see `platform`), with no extra service.
  - **A separate deploy step** (a job run by the pipeline before the new version starts) when migrations get long or risky: a failed migration then stops the deploy instead of every instance restarting in a loop, a long one cannot exceed the start-up timeout, and the app's database user can lose the right to change the schema. Same `migrate.js`, run once.
  - Either way, migrations stay backward compatible with the running version: during a rolling deploy old instances keep serving on the new schema.
- Each migration in its own transaction (`transaction: 'each'`), so a failure leaves the earlier ones applied and recorded.

## Columns

| Data | Column | Comes back as |
| --- | --- | --- |
| Money in minor units | `@Column({ type: 'integer' })`, or `bigint` beyond 2^31 | `number`; `bigint` comes back as **`string`** |
| Rates, decimals | `@Column({ type: 'numeric', precision, scale })` | **`string`** (`'0.2000'`); type the property `string` |
| Timestamps | `@Column({ type: 'timestamptz' })`, `@CreateDateColumn({ type: 'timestamptz' })` | `Date` |
| A status | `varchar` with a string union type and `@Check(\`"status" IN (...)\`)` | `string`; adding a value is an ordinary migration, unlike a PostgreSQL enum |
| A foreign key as a plain column | `@Column({ type: 'uuid' }) customerId: string` | **Checked:** a bare `@Column()` becomes `character varying`, not `uuid` |

**Checked:** `bigint` and `numeric` arrive as strings, `timestamptz` as `Date`. Never type a `numeric` or `bigint` property as `number`: the type is then false and `+` concatenates.

## Writes

- **State transitions are one conditional `UPDATE`:** `repo.update({ id, paymentStatus: 'pending' }, { paymentStatus: 'paid' })`, then `if (!result.affected)`: look the row up to answer 404 (missing) or 409 (wrong state). **Checked:** the second of two transitions from `pending` reports `affected: 0`. Concurrent requests, workers and instances need nothing more.
- **Atomic counters with a guard:** `createQueryBuilder().update(Product).set({ inStock: () => 'in_stock - :quantity' }).where('id = :id AND (in_stock >= :quantity OR allow_selling_when_out_of_stock)', ...)`; `affected: 0` means not enough stock. **Checked.** Never read the count, subtract in JavaScript and write it back.
- **`.returning([...])` on a query-builder update** gives the changed rows in one round trip: `result.raw` holds plain rows with **database column names** (`payment_status`), not entities, and `generatedMaps` is empty. **Checked.** Map them yourself, or update and then load.
- **`update()` bumps `@VersionColumn`.** **Checked:** version 1 became 2. Use it to see that a row changed; the conditional `WHERE` above is what prevents lost updates.
- **Transactions:** `dataSource.transaction(async (manager) => { const orders = manager.getRepository(Order); ... })`. Inside, use only `manager`; an injected repository runs outside the transaction.
- **Constraint violations:** `error instanceof QueryFailedError` and `error.driverError.code`: `23505` unique (409), `23503` foreign key, `23514` check. **Checked** for `23505`.

## Soft delete (with `@DeleteDateColumn`)

What TypeORM filters by itself and what it does not (**Checked**, by the SQL it sent):

| Call | Adds | So |
| --- | --- | --- |
| `find*`, `count`, select query builders | `deleted_at IS NULL` | deleted rows are invisible; `withDeleted: true` shows them |
| `softDelete(where)` | `deleted_at IS NULL` | `affected: 0` for a missing **or already deleted** row: answer 404 |
| `restore(where)` | `deleted_at IS NOT NULL` | `affected: 0` for a missing **or active** row: answer 404 |
| `update(where, ...)`, query-builder `update()` | nothing | **reaches deleted rows**: add `deletedAt: IsNull()` to `where` |
| `delete(where)` | nothing | hard delete of active and deleted rows alike, as intended |

A unique index that should let a deleted row be re-created: `@Index(['customerId', 'code'], { unique: true, where: '"deleted_at" IS NULL' })`. **Checked:** re-creating a deleted code succeeds, a second active one fails with `23505`.

## Reads

- **The entity type promises more than was loaded.** `findOne({ select: { id: true } })` returns `{ id }` typed as the whole entity; a relation not named in `relations` is `undefined` while typed `OrderItem[]`. **Checked.** Map rows to response DTOs in one place per resource (`nestjs-feature`), and load the relations a use case needs explicitly.
- Never `eager: true` on relations: every `find` then joins them, wanted or not.

## Claiming work in a worker: `FOR UPDATE SKIP LOCKED`

Several worker instances take different rows from the same table:

```typescript
await dataSource.transaction(async (manager) => {
  const due = await manager.getRepository(EmailNotification).createQueryBuilder('notification')
    .where('notification.status = :status AND notification.next_attempt_at <= now()', { status: 'pending' })
    .orderBy('notification.next_attempt_at')
    .limit(10)
    .setLock('pessimistic_write')
    .setOnLocked('skip_locked')
    .getMany();
  // process and update them with manager, in this transaction
});
```

**Checked:** two concurrent claims of up to 2 rows from 3 got disjoint rows (2 and 1). Outside a transaction it throws `PessimisticLockTransactionRequiredError`. Keep the work inside short; for slow work (an email provider call), mark the rows `processing` with a lease time in the transaction, commit, do the work, then write the outcome, and let rows with an expired lease be claimed again.

## Tests

- **A database per test file**, created from the admin connection in `beforeAll`, migrated with the real migrations, dropped in `afterAll` with `DROP DATABASE ... WITH (FORCE)`. Vitest runs files in parallel, so files never share data. **Checked**, recipe in the references.
- Boot the real `AppModule` against that database (`Test.createTestingModule({ imports: [AppModule] })`) with `DATABASE_URL` set before `compile()`; stub only outside services (email, payment provider).
- Test the concurrency rules against PostgreSQL, not SQLite: conditional transitions, stock guards, `SKIP LOCKED`.

Recipes: data source, naming strategy, migration runner, module wiring, a service with transitions, the e2e setup: [references/recipes.md](references/recipes.md).
