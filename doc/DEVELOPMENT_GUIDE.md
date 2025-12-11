# POS 系統開發指南

> **Author**: GeminiCLI Antigravity  
> **Date**: 2025-12-10  
> **Version**: 1.0

本文檔提供 POS 系統的完整開發指南,包含環境設定、專案結構、開發流程及最佳實踐。

## 📋 目錄

- [環境需求](#環境需求)
- [專案初始化](#專案初始化)
- [專案結構](#專案結構)
- [開發流程](#開發流程)
- [程式碼規範](#程式碼規範)
- [測試指南](#測試指南)
- [部署流程](#部署流程)
- [常見問題](#常見問題)

---

## 🔧 環境需求

### 必要軟體

| 軟體 | 版本 | 說明 |
|------|------|------|
| Node.js | 18.x 或 20.x | 建議使用 LTS 版本 |
| npm | 9.x+ | 或使用 pnpm/yarn |
| MySQL | 8.0+ | 主要資料庫 |
| Redis | 7.0+ | 快取與 Session |
| Git | 2.x+ | 版本控制 |

### 開發工具 (推薦)

- **IDE**: Visual Studio Code
- **VSCode 擴充套件**:
  - ESLint
  - Prettier
  - Volar (Vue.js)
  - TypeScript Vue Plugin (Volar)
  - Prisma (如使用 Prisma)
  - Thunder Client (API 測試)

### 環境變數

建立 `.env` 檔案:

```env
# Application
NODE_ENV=development
PORT=3000

# Database
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=your_password
DB_DATABASE=pos_system

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# JWT
JWT_SECRET=your-super-secret-key-change-in-production
JWT_EXPIRES_IN=8h
JWT_REFRESH_SECRET=your-refresh-secret-key
JWT_REFRESH_EXPIRES_IN=30d

# File Upload
UPLOAD_DIR=./uploads
MAX_FILE_SIZE=5242880

# CORS
CORS_ORIGIN=http://localhost:8080
```

---

## 🚀 專案初始化

### 後端 (NestJS)

#### 1. 建立專案

```bash
# 安裝 NestJS CLI
npm install -g @nestjs/cli

# 建立專案
nest new pos-backend
cd pos-backend

# 安裝依賴
npm install @nestjs/typeorm typeorm mysql2
npm install @nestjs/passport passport passport-jwt
npm install @nestjs/jwt bcrypt
npm install zod nestjs-zod
npm install ulid
npm install @nestjs/config

# GraphQL 支援
npm install @nestjs/graphql @nestjs/apollo @apollo/server graphql

# 開發依賴
npm install -D @types/passport-jwt @types/bcrypt
```

#### 2. 設定 GraphQL (選配)

如果需要 GraphQL 支援,在 `app.module.ts` 加入:

```typescript
// src/app.module.ts
import { ApolloDriver, ApolloDriverConfig } from '@nestjs/apollo';
import { GraphQLModule } from '@nestjs/graphql';
import { join } from 'path';

@Module({
  imports: [
    // ... 其他 imports
    GraphQLModule.forRoot<ApolloDriverConfig>({
      driver: ApolloDriver,
      autoSchemaFile: join(process.cwd(), 'src/schema.gql'),
      sortSchema: true,
      playground: true,
      introspection: true,
    }),
  ],
})
export class AppModule {}
```

#### 2. 設定 TypeORM

```typescript
// src/app.module.ts
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { APP_PIPE } from '@nestjs/core';
import { ZodValidationPipe } from 'nestjs-zod';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
    }),
    TypeOrmModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        type: 'mysql',
        host: config.get('DB_HOST'),
        port: config.get('DB_PORT'),
        username: config.get('DB_USERNAME'),
        password: config.get('DB_PASSWORD'),
        database: config.get('DB_DATABASE'),
        entities: [__dirname + '/**/*.entity{.ts,.js}'],
        synchronize: config.get('NODE_ENV') === 'development',
        logging: config.get('NODE_ENV') === 'development',
      }),
    }),
  ],
  providers: [
    {
      provide: APP_PIPE,
      useClass: ZodValidationPipe,
    },
  ],
})
export class AppModule {}
```

#### 3. 建立模組

```bash
# 建立核心模組
nest g module auth
nest g module products
nest g module categories
nest g module orders
nest g module members
nest g module inventory
nest g module users

# 建立 Service
nest g service auth
nest g service products
nest g service categories

# 建立 Controller
nest g controller auth
nest g controller products
nest g controller categories
```

---

### 前端 (Vue.js + Quasar + Monorepo)

#### 1. 建立 Monorepo 結構

```bash
# 建立根目錄
mkdir pos-frontend
cd pos-frontend

# 初始化 pnpm workspace
npm install -g pnpm
pnpm init

# 建立 workspace 設定
cat > pnpm-workspace.yaml << EOF
packages:
  - 'packages/*'
EOF

# 建立專案目錄
mkdir -p packages/pos-terminal
mkdir -p packages/pos-customer
mkdir -p packages/pos-admin
mkdir -p packages/shared
```

#### 2. 建立各個專案

```bash
# POS 終端
cd packages/pos-terminal
pnpm create quasar
# 選擇: App with Quasar CLI, Quasar v2, TypeScript, Composition API

# 客戶端 (手機 + Kiosk)
cd ../pos-customer
pnpm create quasar
# 選擇: App with Quasar CLI, Quasar v2, TypeScript, Composition API

# 後台管理
cd ../pos-admin
pnpm create quasar
# 選擇: App with Quasar CLI, Quasar v2, TypeScript, Composition API

# 回到根目錄
cd ../..
```

#### 3. 設定共用元件庫

```bash
cd packages/shared
pnpm init

# 安裝依賴
pnpm add vue@^3 axios pinia
pnpm add -D typescript @types/node vite
```

建立 `packages/shared/package.json`:

```json
{
  "name": "@pos/shared",
  "version": "1.0.0",
  "type": "module",
  "main": "./src/index.ts",
  "types": "./src/index.ts",
  "exports": {
    ".": "./src/index.ts",
    "./components": "./src/components/index.ts",
    "./composables": "./src/composables/index.ts",
    "./services": "./src/services/index.ts",
    "./types": "./src/types/index.ts",
    "./utils": "./src/utils/index.ts"
  }
}
```

建立共用目錄結構:

```bash
cd packages/shared
mkdir -p src/{components,composables,services,types,utils,constants}

# 建立 index.ts
cat > src/index.ts << EOF
export * from './components';
export * from './composables';
export * from './services';
export * from './types';
export * from './utils';
export * from './constants';
EOF
```

#### 4. 在各專案中使用共用庫

在 `pos-terminal/package.json` 中加入:

```json
{
  "dependencies": {
    "@pos/shared": "workspace:*"
  }
}
```

然後執行:

```bash
cd packages/pos-terminal
pnpm install
```

#### 5. 根目錄統一管理

在根目錄的 `package.json` 加入 scripts:

```json
{
  "name": "pos-frontend",
  "private": true,
  "scripts": {
    "dev:terminal": "pnpm --filter pos-terminal dev",
    "dev:customer": "pnpm --filter pos-customer dev",
    "dev:admin": "pnpm --filter pos-admin dev",
    "dev:all": "pnpm --parallel --filter './packages/*' dev",
    "build:all": "pnpm --filter './packages/pos-*' build",
    "lint": "pnpm --parallel --filter './packages/*' lint",
    "type-check": "pnpm --parallel --filter './packages/*' type-check"
  }
}
```

#### 6. 安裝額外依賴

```bash
# 在各專案中安裝
cd packages/pos-terminal
pnpm add axios pinia vue-router
pnpm add echarts  # 如需圖表

cd ../pos-customer
pnpm add axios pinia vue-router

cd ../pos-admin
pnpm add axios pinia vue-router echarts
```

#### 7. 啟動開發

```bash
# 啟動單一專案
pnpm dev:terminal

# 同時啟動所有專案
pnpm dev:all
```


#### 2. 設定 API 服務

```typescript
// src/services/api.ts
import axios from 'axios';

const api = axios.create({
  baseURL: process.env.VUE_APP_API_URL || 'http://localhost:3000/api/v1',
  timeout: 10000,
});

// 請求攔截器
api.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('access_token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// 回應攔截器
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      // Token 過期,嘗試刷新
      // 實作 refresh token 邏輯
    }
    return Promise.reject(error);
  }
);

export default api;
```

---

## 📁 專案結構

### 後端結構 (NestJS)

```
pos-backend/
├── src/
│   ├── main.ts                      # 應用程式入口
│   ├── app.module.ts                # 根模組
│   │
│   ├── common/                      # 共用模組
│   │   ├── decorators/              # 自訂裝飾器
│   │   ├── filters/                 # 異常過濾器
│   │   ├── guards/                  # 守衛 (Auth, Roles)
│   │   ├── interceptors/            # 攔截器
│   │   ├── pipes/                   # 管道 (驗證)
│   │   └── utils/                   # 工具函數
│   │
│   ├── config/                      # 設定檔
│   │   ├── database.config.ts
│   │   ├── jwt.config.ts
│   │   └── redis.config.ts
│   │
│   ├── auth/                        # 認證模組
│   │   ├── auth.module.ts
│   │   ├── auth.service.ts
│   │   ├── auth.controller.ts
│   │   ├── strategies/              # Passport 策略
│   │   │   ├── jwt.strategy.ts
│   │   │   └── local.strategy.ts
│   │   └── dto/
│   │       ├── login.dto.ts
│   │       └── register.dto.ts
│   │
│   ├── products/                    # 商品模組
│   │   ├── products.module.ts
│   │   ├── products.service.ts
│   │   ├── products.controller.ts
│   │   ├── entities/
│   │   │   └── product.entity.ts
│   │   └── dto/
│   │       ├── create-product.dto.ts
│   │       └── update-product.dto.ts
│   │
│   ├── categories/                  # 分類模組
│   ├── orders/                      # 訂單模組
│   ├── members/                     # 會員模組
│   ├── inventory/                   # 庫存模組
│   └── users/                       # 使用者模組
│
├── test/                            # 測試檔案
├── .env                             # 環境變數
├── .env.example                     # 環境變數範例
├── .eslintrc.js                     # ESLint 設定
├── .prettierrc                      # Prettier 設定
├── nest-cli.json                    # NestJS CLI 設定
├── package.json
└── tsconfig.json                    # TypeScript 設定
```

---

### 前端結構 (Vue.js + Quasar)

```
pos-frontend/
├── src/
│   ├── App.vue                      # 根元件
│   ├── main.ts                      # 應用程式入口
│   │
│   ├── router/                      # 路由設定
│   │   └── index.ts
│   │
│   ├── stores/                      # Pinia 狀態管理
│   │   ├── auth.ts
│   │   ├── products.ts
│   │   └── cart.ts
│   │
│   ├── services/                    # API 服務
│   │   ├── api.ts                   # Axios 實例
│   │   ├── auth.service.ts
│   │   ├── products.service.ts
│   │   └── orders.service.ts
│   │
│   ├── components/                  # 共用元件
│   │   ├── common/                  # 通用元件
│   │   │   ├── AppHeader.vue
│   │   │   ├── AppSidebar.vue
│   │   │   └── LoadingSpinner.vue
│   │   ├── products/                # 商品相關元件
│   │   │   ├── ProductCard.vue
│   │   │   └── ProductList.vue
│   │   └── orders/                  # 訂單相關元件
│   │
│   ├── pages/                       # 頁面元件
│   │   ├── auth/
│   │   │   └── LoginPage.vue
│   │   ├── pos/
│   │   │   └── POSTerminal.vue
│   │   ├── admin/
│   │   │   ├── Dashboard.vue
│   │   │   ├── ProductManagement.vue
│   │   │   └── OrderManagement.vue
│   │   └── reports/
│   │
│   ├── layouts/                     # 版型
│   │   ├── MainLayout.vue
│   │   ├── POSLayout.vue
│   │   └── AuthLayout.vue
│   │
│   ├── composables/                 # Composition API 可複用邏輯
│   │   ├── useAuth.ts
│   │   ├── useProducts.ts
│   │   └── useCart.ts
│   │
│   ├── types/                       # TypeScript 型別定義
│   │   ├── product.ts
│   │   ├── order.ts
│   │   └── member.ts
│   │
│   └── utils/                       # 工具函數
│       ├── format.ts
│       └── validation.ts
│
├── public/                          # 靜態資源
├── .env                             # 環境變數
├── quasar.config.js                 # Quasar 設定
├── package.json
└── tsconfig.json
```

---

## 🔄 開發流程

### Git 工作流程

#### 分支策略

```
master (main)           # 生產環境
  ├── develop           # 開發環境
  │   ├── feature/xxx   # 功能分支
  │   ├── bugfix/xxx    # 錯誤修復
  │   └── hotfix/xxx    # 緊急修復
```

#### 分支命名規範

```bash
# 功能開發
feature/product-management
feature/order-system

# 錯誤修復
bugfix/fix-login-issue
bugfix/fix-cart-calculation

# 緊急修復
hotfix/security-patch
```

#### Commit 訊息規範

使用 **Conventional Commits** 格式:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type 類型**:
- `feat`: 新功能
- `fix`: 錯誤修復
- `docs`: 文件變更
- `style`: 程式碼格式 (不影響功能)
- `refactor`: 重構
- `perf`: 效能優化
- `test`: 測試
- `chore`: 建置或輔助工具變更

**範例**:

```bash
feat(products): 新增商品管理 CRUD API

- 實作商品列表查詢
- 實作商品建立功能
- 加入 ULID 自動生成

Closes #123
```

---

### 開發步驟

#### 1. 建立新功能

```bash
# 1. 從 develop 建立功能分支
git checkout develop
git pull origin develop
git checkout -b feature/product-management

# 2. 開發功能
# 後端: 建立 Entity, Service, Controller, DTO
# 前端: 建立 Component, Page, Service

# 3. 本地測試
npm run test
npm run lint

# 4. 提交變更
git add .
git commit -m "feat(products): 實作商品管理功能"

# 5. 推送到遠端
git push origin feature/product-management

# 6. 建立 Pull Request
# 在 GitHub/GitLab 建立 PR,請求合併到 develop
```

---

#### 2. 後端開發流程

**步驟 1: 建立 Entity**

```typescript
// src/products/entities/product.entity.ts
import { Entity, Column, PrimaryGeneratedColumn, BeforeInsert } from 'typeorm';
import { ulid } from 'ulid';

@Entity('products')
export class Product {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ type: 'char', length: 26, unique: true })
  uid: string;

  @Column({ length: 200 })
  name: string;

  @Column({ type: 'decimal', precision: 10, scale: 2 })
  basePrice: number;

  @BeforeInsert()
  generateUid() {
    if (!this.uid) {
      this.uid = ulid();
    }
  }
}
```

**步驟 2: 建立 DTO (使用 Zod)**

```typescript
// src/products/dto/create-product.dto.ts
import { createZodDto } from 'nestjs-zod';
import { z } from 'zod';

// 定義 Zod Schema
export const CreateProductSchema = z.object({
  categoryId: z.number().int().positive(),
  name: z.string().min(1).max(200),
  description: z.string().optional(),
  basePrice: z.number().min(0),
  image: z.string().url().optional(),
  isAvailable: z.boolean().default(true),
  tags: z.array(z.string()).optional(),
});

// 從 Schema 生成 DTO 類別
export class CreateProductDto extends createZodDto(CreateProductSchema) {}

// 從 Schema 推導 TypeScript 型別
export type CreateProductType = z.infer<typeof CreateProductSchema>;
```

**更新 DTO (Zod)**

```typescript
// src/products/dto/update-product.dto.ts
import { createZodDto } from 'nestjs-zod';
import { CreateProductSchema } from './create-product.dto';

// 使用 partial() 讓所有欄位變為可選
export const UpdateProductSchema = CreateProductSchema.partial();

export class UpdateProductDto extends createZodDto(UpdateProductSchema) {}
```

**查詢 DTO (Zod)**

```typescript
// src/products/dto/query-product.dto.ts
import { createZodDto } from 'nestjs-zod';
import { z } from 'zod';

export const QueryProductSchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
  categoryId: z.coerce.number().int().optional(),
  search: z.string().optional(),
  status: z.enum(['active', 'inactive', 'discontinued']).optional(),
});

export class QueryProductDto extends createZodDto(QueryProductSchema) {}
```

**步驟 3: 建立 Service**

```typescript
// src/products/products.service.ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Product } from './entities/product.entity';

@Injectable()
export class ProductsService {
  constructor(
    @InjectRepository(Product)
    private readonly productRepository: Repository<Product>,
  ) {}

  async create(dto: CreateProductDto): Promise<Product> {
    const product = this.productRepository.create(dto);
    return await this.productRepository.save(product);
  }

  async findByUid(uid: string): Promise<Product> {
    const product = await this.productRepository.findOne({ where: { uid } });
    if (!product) {
      throw new NotFoundException('Product not found');
    }
    return product;
  }
}
```

**步驟 4: 建立 Controller**

```typescript
// src/products/products.controller.ts
import { Controller, Get, Post, Body, Param } from '@nestjs/common';
import { ProductsService } from './products.service';
import { CreateProductDto } from './dto/create-product.dto';

@Controller('products')
export class ProductsController {
  constructor(private readonly productsService: ProductsService) {}

  @Post()
  create(@Body() dto: CreateProductDto) {
    return this.productsService.create(dto);
  }

  @Get(':uid')
  findOne(@Param('uid') uid: string) {
    return this.productsService.findByUid(uid);
  }
}
```

**步驟 5: 測試**

```bash
# 啟動開發伺服器
npm run start:dev

# 測試 API
curl -X POST http://localhost:3000/products \
  -H "Content-Type: application/json" \
  -d '{"name":"拿鐵咖啡","basePrice":120}'
```

---

#### 3. 前端開發流程

**步驟 1: 建立 Service**

```typescript
// src/services/products.service.ts
import api from './api';

export interface Product {
  uid: string;
  name: string;
  basePrice: number;
}

export const productsService = {
  async getAll(): Promise<Product[]> {
    const response = await api.get('/products');
    return response.data.data;
  },

  async getByUid(uid: string): Promise<Product> {
    const response = await api.get(`/products/${uid}`);
    return response.data.data;
  },

  async create(data: Partial<Product>): Promise<Product> {
    const response = await api.post('/products', data);
    return response.data.data;
  },
};
```

**步驟 2: 建立 Store (Pinia)**

```typescript
// src/stores/products.ts
import { defineStore } from 'pinia';
import { ref } from 'vue';
import { productsService, Product } from '@/services/products.service';

export const useProductsStore = defineStore('products', () => {
  const products = ref<Product[]>([]);
  const loading = ref(false);

  async function fetchProducts() {
    loading.value = true;
    try {
      products.value = await productsService.getAll();
    } finally {
      loading.value = false;
    }
  }

  async function createProduct(data: Partial<Product>) {
    const product = await productsService.create(data);
    products.value.push(product);
    return product;
  }

  return {
    products,
    loading,
    fetchProducts,
    createProduct,
  };
});
```

**步驟 3: 建立元件**

```vue
<!-- src/components/products/ProductList.vue -->
<template>
  <div class="product-list">
    <q-list>
      <q-item 
        v-for="product in products" 
        :key="product.uid"
        clickable
      >
        <q-item-section>
          <q-item-label>{{ product.name }}</q-item-label>
          <q-item-label caption>
            NT$ {{ product.basePrice }}
          </q-item-label>
        </q-item-section>
      </q-item>
    </q-list>
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue';
import { useProductsStore } from '@/stores/products';
import { storeToRefs } from 'pinia';

const store = useProductsStore();
const { products, loading } = storeToRefs(store);

onMounted(() => {
  store.fetchProducts();
});
</script>
```

---

## 📝 程式碼規範

### TypeScript 規範

#### 1. 型別定義

```typescript
// ✅ 好的做法
interface Product {
  uid: string;
  name: string;
  basePrice: number;
}

// ❌ 避免使用 any
const product: any = { ... };  // 不好

// ✅ 使用 unknown 或具體型別
const product: unknown = { ... };  // 較好
const product: Product = { ... };  // 最好
```

#### 2. 命名規範

```typescript
// 類別: PascalCase
class ProductService { }

// 介面: PascalCase
interface Product { }

// 變數/函數: camelCase
const productName = 'Latte';
function getProduct() { }

// 常數: UPPER_SNAKE_CASE
const MAX_PRICE = 1000;

// 私有屬性: 前綴 _
private _internalState: string;
```

---

### Vue.js 規範

#### 1. 元件命名

```vue
<!-- ✅ 多字元件名稱 -->
<ProductCard />
<OrderList />

<!-- ❌ 單字元件名稱 -->
<Product />
<Order />
```

#### 2. Props 定義

```typescript
// ✅ 完整的 Props 定義
const props = defineProps<{
  product: Product;
  editable?: boolean;
}>();

// ✅ 使用 withDefaults
const props = withDefaults(
  defineProps<{
    editable?: boolean;
  }>(),
  {
    editable: false,
  }
);
```

---

### ESLint 設定

```javascript
// .eslintrc.js
module.exports = {
  parser: '@typescript-eslint/parser',
  parserOptions: {
    project: 'tsconfig.json',
    sourceType: 'module',
  },
  plugins: ['@typescript-eslint/eslint-plugin'],
  extends: [
    'plugin:@typescript-eslint/recommended',
    'plugin:prettier/recommended',
  ],
  root: true,
  env: {
    node: true,
    jest: true,
  },
  rules: {
    '@typescript-eslint/interface-name-prefix': 'off',
    '@typescript-eslint/explicit-function-return-type': 'off',
    '@typescript-eslint/explicit-module-boundary-types': 'off',
    '@typescript-eslint/no-explicit-any': 'error',
  },
};
```

---

### Prettier 設定

```json
// .prettierrc
{
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2,
  "semi": true
}
```

---

### Zod 驗證規範

#### 為什麼使用 Zod?

相比 `class-validator`,Zod 提供:

✅ **型別安全**: 自動推導 TypeScript 型別  
✅ **更簡潔**: 不需要裝飾器,更少樣板代碼  
✅ **可組合**: 易於重用和組合 schema  
✅ **錯誤訊息**: 更友善的錯誤訊息  
✅ **執行時驗證**: 同時提供編譯時和執行時型別安全  

#### 基本用法

```typescript
import { z } from 'zod';
import { createZodDto } from 'nestjs-zod';

// 1. 定義 Schema
export const CreateUserSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8).max(100),
  name: z.string().min(1).max(100),
  age: z.number().int().min(18).optional(),
});

// 2. 生成 DTO 類別
export class CreateUserDto extends createZodDto(CreateUserSchema) {}

// 3. 推導 TypeScript 型別
export type CreateUser = z.infer<typeof CreateUserSchema>;
```

#### 常用驗證規則

```typescript
// 字串驗證
z.string()                    // 字串
  .min(1)                     // 最小長度
  .max(100)                   // 最大長度
  .email()                    // Email 格式
  .url()                      // URL 格式
  .uuid()                     // UUID 格式
  .regex(/^[A-Z0-9]{26}$/)    // 自訂正則 (如 ULID)
  .trim()                     // 去除空白
  .toLowerCase()              // 轉小寫

// 數字驗證
z.number()                    // 數字
  .int()                      // 整數
  .positive()                 // 正數
  .min(0)                     // 最小值
  .max(1000)                  // 最大值
  .multipleOf(10)             // 倍數

// 日期驗證
z.date()                      // 日期
  .min(new Date('2024-01-01')) // 最小日期
  .max(new Date('2025-12-31')) // 最大日期

// 布林驗證
z.boolean()                   // 布林值
z.coerce.boolean()            // 強制轉換為布林

// 陣列驗證
z.array(z.string())           // 字串陣列
  .min(1)                     // 最少元素
  .max(10)                    // 最多元素
  .nonempty()                 // 不可為空

// 列舉驗證
z.enum(['active', 'inactive', 'pending'])

// 物件驗證
z.object({
  name: z.string(),
  age: z.number(),
})

// 可選欄位
z.string().optional()         // string | undefined
z.string().nullable()         // string | null
z.string().nullish()          // string | null | undefined

// 預設值
z.string().default('default')
z.number().default(0)
```

#### 進階用法

**1. Schema 組合**

```typescript
// 基礎 Schema
const BaseProductSchema = z.object({
  name: z.string().min(1).max(200),
  basePrice: z.number().min(0),
});

// 擴展 Schema
const CreateProductSchema = BaseProductSchema.extend({
  categoryId: z.number().int().positive(),
  description: z.string().optional(),
});

// 部分更新 (所有欄位變可選)
const UpdateProductSchema = CreateProductSchema.partial();

// 挑選特定欄位
const ProductNameSchema = CreateProductSchema.pick({ name: true });

// 排除特定欄位
const ProductWithoutIdSchema = CreateProductSchema.omit({ categoryId: true });
```

**2. 自訂驗證**

```typescript
// 自訂驗證邏輯
const PasswordSchema = z.string()
  .min(8, '密碼至少 8 個字元')
  .refine((val) => /[A-Z]/.test(val), {
    message: '密碼必須包含至少一個大寫字母',
  })
  .refine((val) => /[0-9]/.test(val), {
    message: '密碼必須包含至少一個數字',
  });

// 跨欄位驗證
const RegisterSchema = z.object({
  password: z.string().min(8),
  confirmPassword: z.string(),
}).refine((data) => data.password === data.confirmPassword, {
  message: '密碼不一致',
  path: ['confirmPassword'],
});
```

**3. 條件驗證**

```typescript
// 根據條件驗證
const OrderSchema = z.object({
  orderType: z.enum(['dine_in', 'takeout', 'delivery']),
  tableNumber: z.string().optional(),
  deliveryAddress: z.string().optional(),
}).refine(
  (data) => {
    // 內用必須有桌號
    if (data.orderType === 'dine_in') {
      return !!data.tableNumber;
    }
    // 外送必須有地址
    if (data.orderType === 'delivery') {
      return !!data.deliveryAddress;
    }
    return true;
  },
  {
    message: '請提供必要資訊',
  }
);
```

**4. 轉換 (Transform)**

```typescript
// 查詢參數自動轉換
const QuerySchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
  // 字串 "1" 會自動轉換為數字 1
});

// 自訂轉換
const TrimmedStringSchema = z.string().transform((val) => val.trim());

// 日期字串轉 Date
const DateSchema = z.string().transform((val) => new Date(val));
```

**5. 聯合型別 (Union)**

```typescript
// 多種可能的型別
const PaymentMethodSchema = z.union([
  z.object({ type: z.literal('cash'), amount: z.number() }),
  z.object({ type: z.literal('card'), cardNumber: z.string() }),
  z.object({ type: z.literal('mobile'), provider: z.string() }),
]);

// 或使用 discriminatedUnion (效能更好)
const PaymentSchema = z.discriminatedUnion('type', [
  z.object({ type: z.literal('cash'), amount: z.number() }),
  z.object({ type: z.literal('card'), cardNumber: z.string() }),
]);
```

#### 錯誤處理

```typescript
// Controller 中的錯誤處理
@Post()
create(@Body() dto: CreateProductDto) {
  // ZodValidationPipe 會自動驗證
  // 驗證失敗會拋出 BadRequestException
  return this.productsService.create(dto);
}

// 手動驗證
const result = CreateProductSchema.safeParse(data);
if (!result.success) {
  console.log(result.error.errors);
  // [
  //   {
  //     code: 'too_small',
  //     minimum: 1,
  //     type: 'string',
  //     message: 'String must contain at least 1 character(s)',
  //     path: ['name']
  //   }
  // ]
}
```

#### 自訂錯誤訊息

```typescript
const CreateProductSchema = z.object({
  name: z.string({
    required_error: '商品名稱為必填',
    invalid_type_error: '商品名稱必須是字串',
  }).min(1, '商品名稱不可為空').max(200, '商品名稱最多 200 字元'),
  
  basePrice: z.number({
    required_error: '價格為必填',
  }).min(0, '價格不可為負數'),
});
```

#### 最佳實踐

✅ **Schema 與 DTO 分離**

```typescript
// schemas/product.schema.ts
export const CreateProductSchema = z.object({ ... });
export const UpdateProductSchema = CreateProductSchema.partial();

// dto/create-product.dto.ts
import { CreateProductSchema } from '../schemas/product.schema';
export class CreateProductDto extends createZodDto(CreateProductSchema) {}
```

✅ **重用 Schema**

```typescript
// 共用的驗證規則
const UlidSchema = z.string().regex(/^[0-9A-HJKMNP-TV-Z]{26}$/);
const EmailSchema = z.string().email();

// 在多個 Schema 中重用
const UserSchema = z.object({
  uid: UlidSchema,
  email: EmailSchema,
});
```

✅ **型別推導**

```typescript
// 從 Schema 推導型別,保持單一真實來源
export type CreateProduct = z.infer<typeof CreateProductSchema>;
export type UpdateProduct = z.infer<typeof UpdateProductSchema>;

// 在 Service 中使用
async create(data: CreateProduct): Promise<Product> {
  // data 的型別已經被推導
}
```

---

## 🧪 測試指南

### 後端測試 (Jest)

#### 單元測試

```typescript
// src/products/products.service.spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { ProductsService } from './products.service';
import { getRepositoryToken } from '@nestjs/typeorm';
import { Product } from './entities/product.entity';

describe('ProductsService', () => {
  let service: ProductsService;
  let mockRepository: any;

  beforeEach(async () => {
    mockRepository = {
      create: jest.fn(),
      save: jest.fn(),
      findOne: jest.fn(),
    };

    const module: TestingModule = await Test.createTestingModule({
      providers: [
        ProductsService,
        {
          provide: getRepositoryToken(Product),
          useValue: mockRepository,
        },
      ],
    }).compile();

    service = module.get<ProductsService>(ProductsService);
  });

  it('should create a product', async () => {
    const dto = { name: 'Test Product', basePrice: 100 };
    const product = { uid: 'test-uid', ...dto };

    mockRepository.create.mockReturnValue(product);
    mockRepository.save.mockResolvedValue(product);

    const result = await service.create(dto);

    expect(result).toEqual(product);
    expect(mockRepository.create).toHaveBeenCalledWith(dto);
    expect(mockRepository.save).toHaveBeenCalled();
  });
});
```

#### E2E 測試

```typescript
// test/products.e2e-spec.ts
import { Test } from '@nestjs/testing';
import { INestApplication } from '@nestjs/common';
import * as request from 'supertest';
import { AppModule } from '../src/app.module';

describe('Products (e2e)', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleFixture = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    await app.init();
  });

  it('/products (POST)', () => {
    return request(app.getHttpServer())
      .post('/products')
      .send({ name: 'Test Product', basePrice: 100 })
      .expect(201)
      .expect((res) => {
        expect(res.body.data).toHaveProperty('uid');
      });
  });

  afterAll(async () => {
    await app.close();
  });
});
```

---

### 前端測試 (Vitest)

```typescript
// src/components/products/ProductCard.spec.ts
import { describe, it, expect } from 'vitest';
import { mount } from '@vue/test-utils';
import ProductCard from './ProductCard.vue';

describe('ProductCard', () => {
  it('renders product name', () => {
    const wrapper = mount(ProductCard, {
      props: {
        product: {
          uid: 'test-uid',
          name: 'Test Product',
          basePrice: 100,
        },
      },
    });

    expect(wrapper.text()).toContain('Test Product');
  });
});
```

---

## 🚀 部署流程

### Docker 部署

#### Dockerfile (後端)

```dockerfile
# Dockerfile
FROM node:18-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./

EXPOSE 3000
CMD ["node", "dist/main"]
```

#### docker-compose.yml

```yaml
version: '3.8'

services:
  backend:
    build: ./pos-backend
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DB_HOST=mysql
      - REDIS_HOST=redis
    depends_on:
      - mysql
      - redis

  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
      MYSQL_DATABASE: pos_system
    volumes:
      - mysql_data:/var/lib/mysql

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data

volumes:
  mysql_data:
  redis_data:
```

---

## ❓ 常見問題

### Q1: ULID 如何在資料庫中查詢?

**A**: 使用 `uid` 欄位查詢,已建立索引,效能良好。

```typescript
// 透過 UID 查詢
const product = await this.repository.findOne({ 
  where: { uid: '01HGW5N8Y3KQJXR4M7VWXYZ123' } 
});
```

---

### Q2: 如何處理檔案上傳?

**A**: 使用 `@nestjs/platform-express` 的 `FileInterceptor`。

```typescript
@Post('upload')
@UseInterceptors(FileInterceptor('file'))
uploadFile(@UploadedFile() file: Express.Multer.File) {
  return { filename: file.filename };
}
```

---

### Q3: 如何實作分頁?

**A**: 使用 TypeORM 的 `skip` 和 `take`。

```typescript
async findAll(page: number = 1, limit: number = 20) {
  const [data, total] = await this.repository.findAndCount({
    skip: (page - 1) * limit,
    take: limit,
    order: { createdAt: 'DESC' },
  });

  return {
    data,
    pagination: {
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit),
    },
  };
}
```

---

## 📚 相關文件

- [系統架構設計](../architecture/system_architecture.md)
- [資料庫設計](../architecture/database_design.md)
- [API 規格文件](../architecture/api_specification.md)
- [UID 設計策略](../architecture/uid_strategy.md)
- [Sort Order 處理指南](../architecture/sort_order_guide.md)

---

## 🔗 外部資源

- [NestJS 官方文件](https://docs.nestjs.com/)
- [Vue.js 官方文件](https://vuejs.org/)
- [Quasar 官方文件](https://quasar.dev/)
- [TypeORM 官方文件](https://typeorm.io/)
- [Prisma 官方文件](https://www.prisma.io/docs/)
