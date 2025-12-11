# UID 設計策略說明

> **Author**: GeminiCLI Antigravity  
> **Date**: 2025-12-10

## 🎯 設計目標

為了兼顧**隱私性**與**效能**,本系統採用**雙 ID 策略**:

1. **內部 ID** (`id`): INT AUTO_INCREMENT - 用於資料庫內部關聯與 JOIN 效能優化
2. **外部 UID** (`uid`): CHAR(26) ULID - 用於 API 對外公開,保護隱私

---

## 📋 ULID 簡介

**ULID (Universally Unique Lexicographically Sortable Identifier)**

### 特性

- **長度**: 26 個字元 (vs UUID 36 個字元)
- **格式**: `01HGW5N8Y3KQJXR4M7VWXYZ123`
- **可排序**: 依時間排序 (前 10 碼為時間戳)
- **唯一性**: 128-bit 隨機性
- **URL 安全**: 使用 Crockford's Base32 編碼

### 範例

```
01HGW5N8Y3KQJXR4M7VWXYZ123
│├─────────┤├──────────────┤
│    時間戳      隨機部分
└─ 01HGW5N8Y3 (48-bit timestamp, millisecond precision)
   KQJXR4M7VWXYZ123 (80-bit randomness)
```

### 優勢

| 特性 | ULID | UUID v4 | INT |
|------|------|---------|-----|
| 長度 | 26 字元 | 36 字元 | 1-10 位數 |
| 可排序 | ✅ | ❌ | ✅ |
| 隱私性 | ✅ | ✅ | ❌ |
| URL 友善 | ✅ | ⚠️ (含 `-`) | ✅ |
| 效能 | ⚠️ | ⚠️ | ✅ |
| 分散式友善 | ✅ | ✅ | ❌ |

---

## 🏗️ 實作策略

### 資料表結構

所有主要資料表都包含兩個 ID:

```sql
CREATE TABLE example_table (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '內部 ID',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '外部唯一識別碼 (ULID)',
    -- 其他欄位...
    
    INDEX idx_uid (uid)
) ENGINE=InnoDB;
```

### 外鍵關聯

**資料庫層級**: 使用 `id` 進行外鍵關聯

```sql
CREATE TABLE order_items (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    uid CHAR(26) UNIQUE NOT NULL,
    order_id INT UNSIGNED NOT NULL,  -- 使用 INT id
    product_id INT UNSIGNED NOT NULL,  -- 使用 INT id
    
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);
```

### API 層級

**對外 API**: 使用 `uid` 作為資源識別

```http
GET /api/v1/products/01HGW5N8Y3KQJXR4M7VWXYZ123
GET /api/v1/orders/01HGW5PQRSTUVWXYZ1234567890
```

**內部查詢**: 先透過 `uid` 查詢取得 `id`,再進行 JOIN

```sql
-- 步驟 1: 透過 UID 取得內部 ID
SELECT id FROM orders WHERE uid = '01HGW5PQRSTUVWXYZ1234567890';

-- 步驟 2: 使用內部 ID 進行複雜查詢
SELECT o.*, oi.*, p.*
FROM orders o
JOIN order_items oi ON oi.order_id = o.id
JOIN products p ON p.id = oi.product_id
WHERE o.id = 12345;
```

---

## 💻 程式碼實作

### NestJS (推薦)

#### 安裝套件

```bash
npm install ulid
```

#### Entity 定義 (TypeORM)

```typescript
// src/products/entities/product.entity.ts
import { Entity, PrimaryGeneratedColumn, Column, Index, BeforeInsert } from 'typeorm';
import { ulid } from 'ulid';

@Entity('products')
export class Product {
  @PrimaryGeneratedColumn({ comment: '商品 ID (內部使用)' })
  id: number;

  @Column({ type: 'char', length: 26, unique: true, comment: '商品唯一識別碼 (ULID, 對外使用)' })
  @Index()
  uid: string;

  @Column({ name: 'category_id', comment: '分類 ID' })
  categoryId: number;

  @Column({ length: 200, comment: '商品名稱' })
  name: string;

  @Column({ type: 'decimal', precision: 10, scale: 2, name: 'base_price', comment: '基礎價格' })
  basePrice: number;

  // ... 其他欄位

  @BeforeInsert()
  generateUid() {
    if (!this.uid) {
      this.uid = ulid();
    }
  }
}
```

#### Service 層

```typescript
// src/products/products.service.ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Product } from './entities/product.entity';
import { CreateProductDto } from './dto/create-product.dto';

@Injectable()
export class ProductsService {
  constructor(
    @InjectRepository(Product)
    private readonly productRepository: Repository<Product>,
  ) {}

  // 建立商品 (自動生成 ULID)
  async create(createProductDto: CreateProductDto): Promise<Product> {
    const product = this.productRepository.create(createProductDto);
    // uid 會在 @BeforeInsert() 時自動生成
    return await this.productRepository.save(product);
  }

  // 透過 UID 查詢 (對外 API 使用)
  async findByUid(uid: string): Promise<Product> {
    const product = await this.productRepository.findOne({ where: { uid } });
    if (!product) {
      throw new NotFoundException(`Product with UID ${uid} not found`);
    }
    return product;
  }

  // 透過 ID 查詢 (內部使用)
  async findById(id: number): Promise<Product> {
    return await this.productRepository.findOne({ where: { id } });
  }

  // 複雜查詢 (先透過 UID 取得 ID,再進行 JOIN)
  async findByUidWithRelations(uid: string): Promise<Product> {
    const product = await this.productRepository.findOne({
      where: { uid },
      relations: ['category', 'variants', 'customizations'],
    });
    if (!product) {
      throw new NotFoundException(`Product with UID ${uid} not found`);
    }
    return product;
  }
}
```

#### Controller 層

```typescript
// src/products/products.controller.ts
import { Controller, Get, Post, Body, Param } from '@nestjs/common';
import { ProductsService } from './products.service';
import { CreateProductDto } from './dto/create-product.dto';
import { UlidValidationPipe } from '../common/pipes/ulid-validation.pipe';

@Controller('products')
export class ProductsController {
  constructor(private readonly productsService: ProductsService) {}

  @Post()
  create(@Body() createProductDto: CreateProductDto) {
    return this.productsService.create(createProductDto);
  }

  // 使用 UID 作為路徑參數
  @Get(':uid')
  findOne(@Param('uid', UlidValidationPipe) uid: string) {
    return this.productsService.findByUid(uid);
  }
}
```

#### ULID 驗證 Pipe

```typescript
// src/common/pipes/ulid-validation.pipe.ts
import { PipeTransform, Injectable, BadRequestException } from '@nestjs/common';

@Injectable()
export class UlidValidationPipe implements PipeTransform {
  private readonly ULID_REGEX = /^[0-9A-HJKMNP-TV-Z]{26}$/;

  transform(value: string): string {
    if (!this.ULID_REGEX.test(value)) {
      throw new BadRequestException('Invalid ULID format');
    }
    return value;
  }
}
```

#### DTO 定義

```typescript
// src/products/dto/create-product.dto.ts
import { IsString, IsNumber, IsOptional, Min } from 'class-validator';

export class CreateProductDto {
  @IsNumber()
  categoryId: number;

  @IsString()
  name: string;

  @IsNumber()
  @Min(0)
  basePrice: number;

  // uid 不需要在 DTO 中,會自動生成
}
```

---

### Prisma ORM (替代方案)

如果使用 Prisma 而非 TypeORM:

#### Schema 定義

```prisma
// prisma/schema.prisma
model Product {
  id         Int      @id @default(autoincrement()) @map("id") /// 商品 ID (內部使用)
  uid        String   @unique @db.Char(26) @map("uid") /// 商品唯一識別碼 (ULID, 對外使用)
  categoryId Int      @map("category_id")
  name       String   @db.VarChar(200)
  basePrice  Decimal  @map("base_price") @db.Decimal(10, 2)
  
  category   Category @relation(fields: [categoryId], references: [id])
  
  @@index([uid])
  @@map("products")
}
```

#### Service 實作

```typescript
// src/products/products.service.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';
import { ulid } from 'ulid';

@Injectable()
export class ProductsService {
  constructor(private prisma: PrismaService) {}

  async create(data: CreateProductDto) {
    return this.prisma.product.create({
      data: {
        uid: ulid(), // 手動生成 ULID
        ...data,
      },
    });
  }

  async findByUid(uid: string) {
    return this.prisma.product.findUnique({
      where: { uid },
      include: {
        category: true,
        variants: true,
      },
    });
  }
}
```

### MySQL Trigger (自動生成)

如果希望在資料庫層級自動生成 UID,可使用 Trigger:

```sql
DELIMITER //

CREATE TRIGGER before_insert_products
BEFORE INSERT ON products
FOR EACH ROW
BEGIN
    IF NEW.uid IS NULL OR NEW.uid = '' THEN
        -- 注意: MySQL 無內建 ULID 函數,需使用 UDF 或應用層生成
        SET NEW.uid = CONCAT(
            LPAD(HEX(UNIX_TIMESTAMP(NOW(3)) * 1000), 12, '0'),
            UPPER(SUBSTRING(MD5(RAND()), 1, 14))
        );
    END IF;
END//

DELIMITER ;
```

**建議**: 在應用層生成 ULID,而非資料庫層級。

---

## 🔄 資料遷移策略

如果從現有的 INT ID 系統遷移:

### 步驟 1: 新增 UID 欄位

```sql
ALTER TABLE products 
ADD COLUMN uid CHAR(26) NULL AFTER id,
ADD UNIQUE INDEX idx_uid (uid);
```

### 步驟 2: 為現有資料生成 UID

```javascript
// Node.js 範例
const { ulid } = require('ulid');

const products = await db.query('SELECT id FROM products WHERE uid IS NULL');

for (const product of products) {
  await db.query(
    'UPDATE products SET uid = ? WHERE id = ?',
    [ulid(), product.id]
  );
}
```

### 步驟 3: 設為 NOT NULL

```sql
ALTER TABLE products 
MODIFY COLUMN uid CHAR(26) NOT NULL;
```

### 步驟 4: API 逐步遷移

1. **階段 1**: API 同時支援 `id` 和 `uid`
2. **階段 2**: 新 API 只使用 `uid`,舊 API 標記為 deprecated
3. **階段 3**: 移除對 `id` 的支援

---

## 📊 效能考量

### 索引效能

- **UID 索引**: CHAR(26) 的索引略大於 INT,但仍可接受
- **JOIN 效能**: 使用 INT id 進行 JOIN,效能最佳

### 儲存空間

| 資料表 | 100 萬筆資料 | 額外空間 (UID) |
|--------|-------------|---------------|
| products | - | ~26 MB |
| orders | - | ~26 MB |
| members | - | ~26 MB |

**結論**: 額外空間成本可接受

### 查詢效能

```sql
-- 透過 UID 查詢 (有索引,效能良好)
SELECT * FROM products WHERE uid = '01HGW5N8Y3KQJXR4M7VWXYZ123';

-- 透過 ID JOIN (最佳效能)
SELECT o.*, oi.* 
FROM orders o 
JOIN order_items oi ON oi.order_id = o.id 
WHERE o.id = 12345;
```

---

## 🔐 安全性優勢

### 防止資訊洩漏

❌ **使用 INT ID**:
```
GET /api/v1/orders/1
GET /api/v1/orders/2
GET /api/v1/orders/3
→ 可推測訂單總數、成長速度
```

✅ **使用 ULID**:
```
GET /api/v1/orders/01HGW5N8Y3KQJXR4M7VWXYZ123
GET /api/v1/orders/01HGW5PQRSTUVWXYZ1234567890
→ 無法推測業務資訊
```

### 防止遍歷攻擊

- INT ID 容易被遍歷 (1, 2, 3...)
- ULID 無法預測,防止未授權存取

---

## 📝 最佳實踐

### 1. 一致性

所有對外 API 統一使用 UID:

```javascript
// ✅ 正確
GET /api/v1/products/01HGW5N8Y3KQJXR4M7VWXYZ123
GET /api/v1/orders/01HGW5PQRSTUVWXYZ1234567890

// ❌ 錯誤 (混用)
GET /api/v1/products/123
GET /api/v1/orders/01HGW5PQRSTUVWXYZ1234567890
```

### 2. 驗證

API 層級驗證 UID 格式:

```javascript
function isValidULID(uid) {
  return /^[0-9A-HJKMNP-TV-Z]{26}$/.test(uid);
}

// Express.js 範例
app.get('/api/v1/products/:uid', (req, res) => {
  if (!isValidULID(req.params.uid)) {
    return res.status(400).json({ error: 'Invalid UID format' });
  }
  // ...
});
```

### 3. 錯誤處理

UID 不存在時回傳 404:

```javascript
const product = await db.query(
  'SELECT * FROM products WHERE uid = ?',
  [uid]
);

if (!product) {
  return res.status(404).json({ error: 'Product not found' });
}
```

### 4. 文件說明

API 文件中明確說明使用 UID:

```markdown
## 取得商品詳情

GET /api/v1/products/{uid}

### 路徑參數

- `uid` (string, required): 商品唯一識別碼 (ULID 格式, 26 字元)

### 範例

GET /api/v1/products/01HGW5N8Y3KQJXR4M7VWXYZ123
```

---

## 🔗 相關資源

- [ULID 規格](https://github.com/ulid/spec)
- [Node.js ULID 套件](https://www.npmjs.com/package/ulid)

---

## 📚 相關文件

- [資料庫設計](database_design.md)
- [API 規格文件](api_specification.md)
