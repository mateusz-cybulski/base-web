# TypeORM on PostgreSQL: recipes

Entities in `src/<feature>/<name>.entity.ts`, as in `nestjs-feature`. All of this ran on typeorm 1.1.4, @nestjs/typeorm 12.0.3, pg 8.23, PostgreSQL 17, a `nest new` project (NestJS 12, ESM, Vitest), Node.js 22. Relative imports end in `.js` (ESM).

```bash
npm i @nestjs/typeorm typeorm pg
```

## src/database/data-source.ts

```typescript
import { DataSource, type DataSourceOptions } from 'typeorm';
import { Order, OrderItem } from '../orders/order.entity.js';
import { Product } from '../catalog/product.entity.js';
import { Coupon } from '../customers/coupon.entity.js';
import { Init1796912574267 } from './migrations/1796912574267-Init.js';
import { SnakeNamingStrategy } from './snake-naming.strategy.js';

export const createDataSourceOptions = (url = process.env.DATABASE_URL): DataSourceOptions => ({
  type: 'postgres',
  url,
  entities: [Product, Order, OrderItem, Coupon],
  migrations: [Init1796912574267],
  namingStrategy: new SnakeNamingStrategy(),
  synchronize: false,
  uuidExtension: 'pgcrypto',
  installExtensions: false,
});

export default new DataSource(createDataSourceOptions());
```

- The default export is for the CLI and `migrate.ts`; Nest calls `createDataSourceOptions()` itself.
- Checked: with globs instead of the class lists, Vitest fails to load the `.ts` migration; with a `const` options object instead of the function, a test that changed `DATABASE_URL` after the import still used the main database.

## src/database/snake-naming.strategy.ts

```typescript
import { DefaultNamingStrategy, type NamingStrategyInterface } from 'typeorm';

const toSnakeCase = (value: string) => value.replace(/([a-z0-9])([A-Z])/g, '$1_$2').toLowerCase();

export class SnakeNamingStrategy extends DefaultNamingStrategy implements NamingStrategyInterface {
  override tableName(targetName: string, userSpecifiedName: string | undefined): string {
    return userSpecifiedName ?? toSnakeCase(targetName);
  }
  override columnName(propertyName: string, customName: string | undefined, embeddedPrefixes: string[]): string {
    return toSnakeCase([...embeddedPrefixes, customName ?? propertyName].join('_'));
  }
  override relationName(propertyName: string): string {
    return toSnakeCase(propertyName);
  }
  override joinColumnName(relationName: string, referencedColumnName: string): string {
    return toSnakeCase(`${relationName}_${referencedColumnName}`);
  }
  override joinTableName(firstTableName: string, secondTableName: string, firstPropertyName: string): string {
    return toSnakeCase(`${firstTableName}_${firstPropertyName.replace(/\./g, '_')}_${secondTableName}`);
  }
  override joinTableColumnName(tableName: string, propertyName: string, columnName?: string): string {
    return toSnakeCase(`${tableName}_${columnName ?? propertyName}`);
  }
}
```

Checked: `allowSellingWhenOutOfStock` became `allow_selling_when_out_of_stock`, `OrderItem` became `order_item`.

## Entities

```typescript
import {
  Check, Column, CreateDateColumn, DeleteDateColumn, Entity, Index, JoinColumn, ManyToOne, OneToMany,
  PrimaryGeneratedColumn, UpdateDateColumn, VersionColumn,
} from 'typeorm';

export type PaymentStatus = 'pending' | 'paid' | 'expired';

@Entity()
export class Product {
  @PrimaryGeneratedColumn('uuid') id: string;
  @Column() name: string;
  @Column({ type: 'integer' }) inStock: number;
  @Column({ default: false }) allowSellingWhenOutOfStock: boolean;
  @Column({ type: 'integer', nullable: true }) priceGbpMinor: number | null;
}

@Entity()
@Check(`"payment_status" IN ('pending', 'paid', 'expired')`)
@Index(['expiresAt'], { where: `"payment_status" = 'pending'` })
export class Order {
  @PrimaryGeneratedColumn('uuid') id: string;
  @Column({ type: 'varchar', length: 16, default: 'pending' }) paymentStatus: PaymentStatus;
  @Column({ type: 'integer' }) totalMinor: number;
  @Column({ type: 'numeric', precision: 5, scale: 4 }) vatRate: string;
  @Column({ type: 'timestamptz' }) expiresAt: Date;
  @CreateDateColumn({ type: 'timestamptz' }) createdAt: Date;
  @UpdateDateColumn({ type: 'timestamptz' }) updatedAt: Date;
  @VersionColumn() version: number;
  @OneToMany(() => OrderItem, (item) => item.order) items: OrderItem[];
}

@Entity()
export class OrderItem {
  @PrimaryGeneratedColumn('uuid') id: string;
  @Column({ type: 'uuid' }) orderId: string;
  @ManyToOne(() => Order, (order) => order.items, { onDelete: 'CASCADE' })
  @JoinColumn({ name: 'order_id' })
  order: Order;
  @Column({ type: 'uuid' }) productId: string;
  @Column({ type: 'integer' }) quantity: number;
}

@Entity()
@Index(['customerId', 'code'], { unique: true, where: '"deleted_at" IS NULL' })
export class Coupon {
  @PrimaryGeneratedColumn('uuid') id: string;
  @Column({ type: 'uuid' }) customerId: string;
  @Column() code: string;
  @DeleteDateColumn({ type: 'timestamptz', nullable: true }) deletedAt: Date | null;
}
```

Generated SQL (checked): `"id" uuid NOT NULL DEFAULT gen_random_uuid()`, `"vat_rate" numeric(5,4)`, `"expires_at" TIMESTAMP WITH TIME ZONE`, `CHECK ("payment_status" IN (...))`, `CREATE INDEX ... ON "order" ("expires_at") WHERE "payment_status" = 'pending'`, `CREATE UNIQUE INDEX ... ON "coupon" ("customer_id", "code") WHERE "deleted_at" IS NULL`.

## Migrations

```jsonc
// package.json scripts
"migration:generate": "nest build && typeorm -d dist/database/data-source.js migration:generate",
"migration:check": "nest build && typeorm -d dist/database/data-source.js migration:generate --check src/database/migrations/Check",
"migrate": "node dist/database/migrate.js",
"start:prod": "node dist/database/migrate.js && node dist/main.js"
```

`npm run migration:generate -- src/database/migrations/AddCoupons`, then import the class in `data-source.ts` and add it to `migrations`.

```typescript
// src/database/migrate.ts: runs before the app starts (or as a deploy step); safe when several start at once
import dataSource from './data-source.js';

const MIGRATION_LOCK_KEY = 727_001;

await dataSource.initialize();
const queryRunner = dataSource.createQueryRunner();
try {
  await queryRunner.query('SELECT pg_advisory_lock($1)', [MIGRATION_LOCK_KEY]);
  const applied = await dataSource.runMigrations({ transaction: 'each' });
  console.log(`Applied ${applied.length} migration(s)`);
} finally {
  await queryRunner.query('SELECT pg_advisory_unlock($1)', [MIGRATION_LOCK_KEY]);
  await queryRunner.release();
  await dataSource.destroy();
}
```

- Checked: four concurrent runs on a fresh database: one applied the migration, three applied none. Without the lock, two concurrent `typeorm migration:run` fail (`duplicate key value violates unique constraint "pg_class_relname_nsp_index"` creating the `migrations` table).
- The lock is held on one connection (`queryRunner`), and released on the same one.

Start-up command (pattern, not part of the check), in the Dockerfile of the API and of the worker:

```dockerfile
CMD ["sh", "-c", "node dist/database/migrate.js && exec node dist/main.js"]
# worker: "node dist/database/migrate.js && exec node dist/worker.js"
```

`exec` hands the process over to Node, so it receives the container's stop signal for a graceful shutdown. If the migration fails, the container exits and is restarted; the platform's health check keeps it out of traffic meanwhile.

As a deploy step instead: run `node dist/database/migrate.js` once from the same image (a one-off job in the pipeline) and start the app with plain `node dist/main.js`.

## Module wiring

```typescript
// app.module.ts
@Module({
  imports: [TypeOrmModule.forRootAsync({ useFactory: () => createDataSourceOptions() }), OrdersModule],
})
export class AppModule {}

// orders.module.ts
@Module({ imports: [TypeOrmModule.forFeature([Order])], controllers: [OrdersController], providers: [OrdersService] })
export class OrdersModule {}
```

## A service: transitions, stock, RETURNING

```typescript
import { ConflictException, Injectable, NotFoundException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { LessThan, Repository } from 'typeorm';
import { Order } from './order.entity.js';
import { Product } from '../catalog/product.entity.js';

@Injectable()
export class OrdersService {
  constructor(
    @InjectRepository(Order) private readonly orders: Repository<Order>,
    @InjectRepository(Product) private readonly products: Repository<Product>,
  ) {}

  async find(id: string) {
    const order = await this.orders.findOneBy({ id });
    if (!order) throw new NotFoundException('Order not found');
    return { id: order.id, paymentStatus: order.paymentStatus, totalMinor: order.totalMinor };
  }

  async pay(id: string) {
    const result = await this.orders.update({ id, paymentStatus: 'pending' }, { paymentStatus: 'paid' });
    if (!result.affected) {
      await this.find(id); // 404 when it does not exist
      throw new ConflictException('Order is not awaiting payment');
    }
    return this.find(id);
  }

  reserveStock(productId: string, quantity: number) {
    return this.products.createQueryBuilder().update(Product)
      .set({ inStock: () => 'in_stock - :quantity' })
      .where('id = :id AND (in_stock >= :quantity OR allow_selling_when_out_of_stock)', { id: productId })
      .setParameter('quantity', quantity)
      .execute(); // affected 0: not enough stock
  }

  expireOverdue() {
    return this.orders.createQueryBuilder().update(Order)
      .set({ paymentStatus: 'expired' })
      .where({ paymentStatus: 'pending', expiresAt: LessThan(new Date()) })
      .returning(['id'])
      .execute(); // raw: [{ id }] for each expired order, in database column names
  }
}
```

- Checked: `pay` twice gives 200 then 409, an unknown id 404; reserving 2 of 2 then 1 more gives `affected` 1 then 0 and leaves 0 in stock; `expireOverdue` expires only the overdue order, with `raw: [{ id }]` and `generatedMaps: []`.
- Checked: with `allowSellingWhenOutOfStock` the stock goes below zero (0 - 3 = -3). If that is not wanted, say what is (a backorder count, a cap) before writing the rule; a `CHECK (in_stock >= 0)` would then reject these orders.
- On a soft-deletable entity add `deletedAt: IsNull()` to the `update` `where`: checked, `update()` otherwise changes deleted rows.
- Run the stock reservation and the order insert in one `dataSource.transaction(async (manager) => ...)` with `manager.getRepository(...)`, so a failed insert gives the stock back.

## e2e test: a database per test file

```typescript
// test/orders.e2e-spec.ts
import { Test } from '@nestjs/testing';
import type { INestApplication } from '@nestjs/common';
import request from 'supertest';
import { DataSource } from 'typeorm';
import { createDataSourceOptions } from '../src/database/data-source.js';
import { AppModule } from '../src/app.module.js';
import { Order } from '../src/orders/order.entity.js';

const adminUrl = process.env.DATABASE_URL!;
const databaseName = `test_${crypto.randomUUID().replaceAll('-', '')}`;
const testUrl = adminUrl.replace(/\/[^/]+$/, `/${databaseName}`);
let app: INestApplication;
let admin: DataSource;

beforeAll(async () => {
  admin = await new DataSource({ type: 'postgres', url: adminUrl }).initialize();
  await admin.query(`CREATE DATABASE "${databaseName}"`);
  process.env.DATABASE_URL = testUrl; // before compile(): forRootAsync reads it then
  const migrator = await new DataSource(createDataSourceOptions(testUrl)).initialize();
  await migrator.runMigrations();
  await migrator.destroy();
  const moduleRef = await Test.createTestingModule({ imports: [AppModule] }).compile();
  app = moduleRef.createNestApplication();
  await app.init();
});

afterAll(async () => {
  await app?.close();
  await admin.query(`DROP DATABASE IF EXISTS "${databaseName}" WITH (FORCE)`);
  await admin.destroy();
});

it('pays a pending order once, then answers 409', async () => {
  const orders = app.get(DataSource).getRepository(Order);
  const order = await orders.save(orders.create({ totalMinor: 1999, vatRate: '0.2000', expiresAt: new Date(Date.now() + 60_000) }));
  await request(app.getHttpServer()).post(`/orders/${order.id}/payments`).expect(200);
  await request(app.getHttpServer()).post(`/orders/${order.id}/payments`).expect(409);
  await request(app.getHttpServer()).get(`/orders/${crypto.randomUUID()}`).expect(404);
});
```

- `DATABASE_URL` points at a database the test user may `CREATE DATABASE` from (the local compose database); the test databases are dropped afterwards.
- Checked: the app ran against `test_<uuid>`, the main database stayed empty, and no `test_%` database was left behind.
