---
name: nestjs-data
description: Databases in a NestJS application with the first-party @nestjs/drizzle and @nestjs/typeorm integrations - registering the database, injecting it into services, schemas or entities, migrations, transactions, writes that stay correct under concurrent requests, and deleting user data (soft delete with restore by default). Use when adding or changing persistence in a NestJS application.
license: MIT
---

# Persistence in a NestJS app

Nest integrates the common ORMs; pick one per app and keep queries in services or repositories, not controllers.

| | Package | Docs |
| --- | --- | --- |
| Drizzle (SQL-like, schema in TypeScript, no classes) | `@nestjs/drizzle` + `drizzle-orm@rc` (v1) | https://docs.nestjs.com/data/drizzle.md |
| TypeORM (entity classes, repositories) | `@nestjs/typeorm` + `typeorm` | https://docs.nestjs.com/data/typeorm.md |
| Prisma, MongoDB (Mongoose), Sequelize, MikroORM | | `/data/prisma`, `/data/mongodb`, ... |

If the project already uses one, keep it.

## Drizzle

```typescript
DrizzleModule.forRoot({ drizzle, connection }) // drizzle(): your driver's, e.g. from 'drizzle-orm/libsql'
```

then `@InjectDrizzle() private readonly db: LibSQLDatabase` (type from the driver's entry point) in any provider; no `forFeature()`. The client closes on `app.close()`/shutdown hooks. Tables are plain objects: `sqliteTable('notes', {...})`, types from `$inferSelect`/`$inferInsert`. Migrations: `drizzle-kit generate` then `drizzle-kit migrate`, or `migrate()` from the driver's `/migrator` at startup.

## TypeORM

`TypeOrmModule.forRoot({ type, database, autoLoadEntities: true, synchronize: false })` at the root, `TypeOrmModule.forFeature([Note])` in the feature module, `@InjectRepository(Note) private readonly notes: Repository<Note>`. `synchronize: true` is for throwaway development databases only: it can drop columns and data. Use migrations otherwise.

## Rules

- **Don't read, then `save()` a whole entity to update it.** TypeORM's `save()` inserts the row if it's gone, so a PATCH that loaded a note just before a concurrent DELETE puts it back. Update with `repo.update({ id, userId }, changes)` (or a query builder) and check `result.affected`; delete with `repo.softDelete({ id, userId })` (see the soft delete section below). With Drizzle, `db.update(notes).set(changes).where(and(eq(notes.id, id), eq(notes.userId, userId))).returning()` and treat no row as 404.
- **Scope by owner in the query**, not after loading: `where: { id, userId: user.id }`. A row that isn't the caller's is then simply not found.
- **Map constraint violations, don't pre-check.** Insert and catch the unique violation (Drizzle wraps the driver's error: walk `error.cause`; SQLite `SQLITE_CONSTRAINT_UNIQUE`, PostgreSQL `23505`) and answer 409; a lookup first lets two concurrent requests both pass.
- **Page with a cursor** (`WHERE id > :after ORDER BY id LIMIT :limit + 1`), not `OFFSET`: no `COUNT(*)`, stable under inserts.
- **Check-then-write in one statement or a transaction.** "Is the email taken? then insert" needs a unique index (catch the violation and answer 409); "count admins, then demote" needs a transaction (Drizzle `db.transaction(async (tx) => ...)`, TypeORM `dataSource.transaction(async (manager) => ...)`).
- **Cascades in the schema** (they run only on a hard delete; a soft delete keeps child rows): `onDelete: 'cascade'` on the foreign key (Drizzle `references(() => users.id, { onDelete: 'cascade' })`, TypeORM `@ManyToOne(() => User, { onDelete: 'CASCADE' })`), and for SQLite turn foreign keys on (`PRAGMA foreign_keys = ON`).
- **Data that must survive a restart** lives in a file or server database from the configured path or URL, never `:memory:`. Create the parent directory if needed.
- **Numbers that come back as strings.** PostgreSQL `bigint` (`int8`) and `numeric`/`decimal` arrive as strings through `pg`, because JavaScript numbers can't hold them exactly. Convert where you need arithmetic, choose the column mode on purpose (Drizzle `bigint({ mode: 'number' })` only when values stay below 2^53), and keep money as integer cents or `numeric` handled as strings.
- **Times in UTC.** Store timestamps in UTC (`timestamptz` in PostgreSQL; epoch milliseconds or ISO strings in SQLite, which has no date type) and convert at the edges.
- **Short transactions.** Never await an HTTP call, a queue or a user inside a transaction: it holds a pooled connection (and locks) the whole time, and a slow third party then exhausts the pool. Call out before or after, or use an outbox (`@nestjs/outbox`).
- **One Prisma client.** With Prisma, create one `PrismaService extends PrismaClient` provider, exported from one module, not a `new PrismaClient()` per service: each client has its own connection pool.
- **Async drivers yield between statements**: two requests can interleave between a read and a write. Synchronous drivers (`better-sqlite3`) don't, which hides races in tests that would appear on PostgreSQL.

## Deleting user data: soft delete by default

Unless the user explicitly asks for a hard delete, deleting something a user created (customers, orders, contacts) is a soft delete with restore. People delete by mistake, and a restore is cheaper than a support request. Hard delete stays available for data that must really go (privacy requests, clean-up). Skip soft delete only for data with no value once removed (sessions, caches, join rows that are rebuilt), and say why. Records with legal or financial weight (paid orders, payments, refunds, invoices) are not deleted at all: they change status.

1. Column: `deletedAt`, a nullable UTC timestamp, NULL for active rows. A timestamp, not a boolean, so the restore list can show when and sort newest first. Migration: a nullable column, no backfill.
   - TypeORM: `@DeleteDateColumn({ name: 'deleted_at', type: 'timestamptz', nullable: true }) deletedAt: Date | null;`. `find*`, `count` and select query builders then skip deleted rows by themselves; `withDeleted: true` (`.withDeleted()`) includes them. `repo.softDelete(where)` sets it and adds `deleted_at IS NULL` itself; `repo.restore(where)` clears it and adds `deleted_at IS NOT NULL` itself. `update()` (repository or query builder) does not filter and reaches deleted rows: add `deletedAt: IsNull()` to its `where`. Raw SQL and `manager.query()` don't filter either. Details checked on TypeORM 1.1.4: `typeorm-postgres`.
   - Drizzle: `deletedAt: timestamp('deleted_at', { withTimezone: true })` (SQLite: `integer('deleted_at', { mode: 'timestamp_ms' })`). Nothing filters automatically: add `isNull(table.deletedAt)` to every query, through one helper such as `const active = (...conditions) => and(isNull(notes.deletedAt), ...conditions)`. Soft delete is `db.update(notes).set({ deletedAt: new Date() }).where(active(eq(notes.id, id), eq(notes.userId, userId))).returning()`.
2. Every read and bulk operation skips deleted rows: lists, search, counts, exports, bulk updates. A deleted row behaves like a missing one, so `GET/PATCH/POST /:id/...` answer 404. Put the check in the one owner-scoped lookup in the service or repository (`findOwn(id, userId, { deleted: false | true | 'any' })`), not in each endpoint.
3. Endpoints:

| Endpoint | Does |
| --- | --- |
| `DELETE /<resource>/:id` | soft delete: sets `deletedAt = now()`, 204 |
| `DELETE /<resource>/:id?permanent=true` | hard delete (`repo.delete`), for an active or an already deleted row, 204 |
| `GET /<resource>?deleted=true` | only deleted rows, newest `deletedAt` first |
| `POST /<resource>/:id/restore` | clears `deletedAt` (TypeORM `repo.restore({ id, userId })`, which only matches deleted rows), returns the row; 404 if it is not deleted |

4. Check `affected` (TypeORM) or the returned rows (Drizzle): no row means 404, also when the row was already deleted.
5. Files in storage and child rows: a soft delete keeps them; only the hard delete removes them (after the commit).
6. Unique constraints that should allow re-creating a deleted row need a partial index: TypeORM `@Index(['email'], { unique: true, where: '"deleted_at" IS NULL' })`, Drizzle ``uniqueIndex().on(t.email).where(sql`${t.deletedAt} IS NULL`)``.
7. Tests: a soft-deleted row leaves the list and reappears after restore; it is 404 for read, update and its actions, and skipped by bulk operations; hard delete works on active and deleted rows; all of it is private to the owner.

Recipes, all run on the released packages: schemas and relations, migrations at startup or as a release step, a repository with owner-scoped queries, cursor paging and unique violations mapped to 409, transactions, testing: [references/data.md](references/data.md).
