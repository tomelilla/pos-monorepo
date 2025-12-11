# GraphQL 開發指南

> **補充章節**: GraphQL API 開發

本章節說明如何在 NestJS 中使用 GraphQL,與 RESTful API 並存。

## 📋 GraphQL vs REST

| 特性 | GraphQL | REST |
|------|---------|------|
| **資料獲取** | 精確獲取所需資料 | 可能過度或不足獲取 |
| **端點數量** | 單一端點 | 多個端點 |
| **版本控制** | 無需版本控制 | 需要 v1, v2 等 |
| **學習曲線** | 較陡峭 | 較平緩 |
| **適用場景** | 複雜查詢、行動應用 | 簡單 CRUD、快取友善 |

**建議**: 
- POS 終端、後台管理 → **REST API** (簡單直接)
- 行動 App、報表系統 → **GraphQL** (彈性查詢)

---

## 🚀 NestJS GraphQL 設定

### Code First vs Schema First

| 方式 | 優點 | 缺點 |
|------|------|------|
| **Code First** | TypeScript 優先,型別安全 | 學習曲線較高 |
| **Schema First** | 標準 GraphQL,易於理解 | 需手動同步型別 |

**本專案採用**: **Code First** (與 TypeScript 整合更好)

---

## 💻 實作範例

### 1. 建立 GraphQL Module

```bash
nest g module graphql-api
nest g resolver products --no-spec
```

### 2. 定義 Object Type

```typescript
// src/graphql-api/models/product.model.ts
import { ObjectType, Field, ID, Float } from '@nestjs/graphql';

@ObjectType()
export class Product {
  @Field(() => ID)
  uid: string;

  @Field()
  name: string;

  @Field(() => Float)
  basePrice: number;

  @Field({ nullable: true })
  description?: string;

  @Field()
  isAvailable: boolean;

  @Field(() => [String], { nullable: true })
  tags?: string[];

  @Field()
  createdAt: Date;
}
```

### 3. 定義 Input Type

```typescript
// src/graphql-api/dto/create-product.input.ts
import { InputType, Field, Float } from '@nestjs/graphql';
import { z } from 'zod';

// Zod Schema (驗證用)
export const CreateProductSchema = z.object({
  categoryId: z.number().int().positive(),
  name: z.string().min(1).max(200),
  description: z.string().optional(),
  basePrice: z.number().min(0),
  isAvailable: z.boolean().default(true),
  tags: z.array(z.string()).optional(),
});

// GraphQL Input Type
@InputType()
export class CreateProductInput {
  @Field()
  categoryId: number;

  @Field()
  name: string;

  @Field({ nullable: true })
  description?: string;

  @Field(() => Float)
  basePrice: number;

  @Field({ defaultValue: true })
  isAvailable: boolean;

  @Field(() => [String], { nullable: true })
  tags?: string[];
}
```

### 4. 建立 Resolver

```typescript
// src/graphql-api/resolvers/products.resolver.ts
import { Resolver, Query, Mutation, Args } from '@nestjs/graphql';
import { Product } from '../models/product.model';
import { CreateProductInput } from '../dto/create-product.input';
import { ProductsService } from '@/products/products.service';
import { CreateProductSchema } from '../dto/create-product.input';

@Resolver(() => Product)
export class ProductsResolver {
  constructor(private readonly productsService: ProductsService) {}

  @Query(() => [Product], { name: 'products' })
  async getProducts() {
    return await this.productsService.findAll();
  }

  @Query(() => Product, { name: 'product' })
  async getProduct(@Args('uid') uid: string) {
    return await this.productsService.findByUid(uid);
  }

  @Mutation(() => Product)
  async createProduct(@Args('input') input: CreateProductInput) {
    // 使用 Zod 驗證
    const validated = CreateProductSchema.parse(input);
    return await this.productsService.create(validated);
  }

  @Mutation(() => Product)
  async updateProduct(
    @Args('uid') uid: string,
    @Args('input') input: CreateProductInput,
  ) {
    return await this.productsService.update(uid, input);
  }

  @Mutation(() => Boolean)
  async deleteProduct(@Args('uid') uid: string) {
    await this.productsService.delete(uid);
    return true;
  }
}
```

### 5. 分頁與篩選

```typescript
// src/graphql-api/dto/products-filter.input.ts
import { InputType, Field, Int } from '@nestjs/graphql';

@InputType()
export class ProductsFilterInput {
  @Field(() => Int, { nullable: true, defaultValue: 1 })
  page?: number;

  @Field(() => Int, { nullable: true, defaultValue: 20 })
  limit?: number;

  @Field({ nullable: true })
  categoryId?: number;

  @Field({ nullable: true })
  search?: string;

  @Field({ nullable: true })
  status?: string;
}

// src/graphql-api/models/products-response.model.ts
import { ObjectType, Field, Int } from '@nestjs/graphql';
import { Product } from './product.model';

@ObjectType()
export class ProductsResponse {
  @Field(() => [Product])
  data: Product[];

  @Field(() => Int)
  total: number;

  @Field(() => Int)
  page: number;

  @Field(() => Int)
  limit: number;

  @Field(() => Int)
  totalPages: number;
}

// Resolver 中使用
@Query(() => ProductsResponse, { name: 'products' })
async getProducts(@Args('filter', { nullable: true }) filter?: ProductsFilterInput) {
  return await this.productsService.findAllPaginated(filter);
}
```

### 6. Field Resolver (關聯查詢)

```typescript
@Resolver(() => Product)
export class ProductsResolver {
  // ... 其他 resolver

  @ResolveField(() => Category)
  async category(@Parent() product: Product) {
    return await this.categoriesService.findById(product.categoryId);
  }

  @ResolveField(() => [ProductVariant])
  async variants(@Parent() product: Product) {
    return await this.variantsService.findByProductId(product.id);
  }
}
```

---

## 🔐 GraphQL 認證

### 使用 Guard

```typescript
// src/common/guards/gql-auth.guard.ts
import { ExecutionContext, Injectable } from '@nestjs/common';
import { GqlExecutionContext } from '@nestjs/graphql';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class GqlAuthGuard extends AuthGuard('jwt') {
  getRequest(context: ExecutionContext) {
    const ctx = GqlExecutionContext.create(context);
    return ctx.getContext().req;
  }
}

// 在 Resolver 中使用
@Resolver(() => Product)
export class ProductsResolver {
  @Query(() => [Product])
  @UseGuards(GqlAuthGuard)
  async products() {
    return await this.productsService.findAll();
  }
}
```

### 取得當前使用者

```typescript
// src/common/decorators/current-user.decorator.ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common';
import { GqlExecutionContext } from '@nestjs/graphql';

export const CurrentUser = createParamDecorator(
  (data: unknown, context: ExecutionContext) => {
    const ctx = GqlExecutionContext.create(context);
    return ctx.getContext().req.user;
  },
);

// 使用
@Mutation(() => Product)
@UseGuards(GqlAuthGuard)
async createProduct(
  @Args('input') input: CreateProductInput,
  @CurrentUser() user: User,
) {
  return await this.productsService.create(input, user.id);
}
```

---

## 📊 GraphQL 查詢範例

### 基本查詢

```graphql
# 查詢所有商品
query {
  products {
    uid
    name
    basePrice
  }
}

# 查詢單一商品
query {
  product(uid: "01HGW5N8Y3KQJXR4M7VWXYZ123") {
    uid
    name
    basePrice
    description
    tags
  }
}
```

### 分頁查詢

```graphql
query {
  products(filter: { page: 1, limit: 20, categoryId: 1 }) {
    data {
      uid
      name
      basePrice
    }
    total
    page
    totalPages
  }
}
```

### 關聯查詢

```graphql
query {
  product(uid: "01HGW5N8Y3KQJXR4M7VWXYZ123") {
    uid
    name
    basePrice
    category {
      uid
      name
    }
    variants {
      uid
      name
      priceAdjustment
    }
  }
}
```

### Mutation 範例

```graphql
# 建立商品
mutation {
  createProduct(input: {
    categoryId: 1
    name: "拿鐵咖啡"
    basePrice: 120
    description: "香濃拿鐵"
    isAvailable: true
    tags: ["咖啡", "熱門"]
  }) {
    uid
    name
    basePrice
  }
}

# 更新商品
mutation {
  updateProduct(
    uid: "01HGW5N8Y3KQJXR4M7VWXYZ123"
    input: {
      name: "特調拿鐵"
      basePrice: 150
    }
  ) {
    uid
    name
    basePrice
  }
}

# 刪除商品
mutation {
  deleteProduct(uid: "01HGW5N8Y3KQJXR4M7VWXYZ123")
}
```

---

## 🎨 前端整合 (Vue.js)

### 安裝 Apollo Client

```bash
npm install @apollo/client graphql
npm install @vue/apollo-composable
```

### 設定 Apollo Client

```typescript
// src/plugins/apollo.ts
import { ApolloClient, InMemoryCache, createHttpLink } from '@apollo/client/core';
import { setContext } from '@apollo/client/link/context';

const httpLink = createHttpLink({
  uri: 'http://localhost:3000/graphql',
});

const authLink = setContext((_, { headers }) => {
  const token = localStorage.getItem('access_token');
  return {
    headers: {
      ...headers,
      authorization: token ? `Bearer ${token}` : '',
    },
  };
});

export const apolloClient = new ApolloClient({
  link: authLink.concat(httpLink),
  cache: new InMemoryCache(),
});
```

### 使用 Composable

```vue
<script setup lang="ts">
import { useQuery, useMutation } from '@vue/apollo-composable';
import gql from 'graphql-tag';

// 查詢
const GET_PRODUCTS = gql`
  query GetProducts {
    products {
      uid
      name
      basePrice
    }
  }
`;

const { result, loading, error } = useQuery(GET_PRODUCTS);

// Mutation
const CREATE_PRODUCT = gql`
  mutation CreateProduct($input: CreateProductInput!) {
    createProduct(input: $input) {
      uid
      name
      basePrice
    }
  }
`;

const { mutate: createProduct } = useMutation(CREATE_PRODUCT);

async function handleCreate() {
  await createProduct({
    input: {
      categoryId: 1,
      name: '新商品',
      basePrice: 100,
    },
  });
}
</script>

<template>
  <div>
    <div v-if="loading">載入中...</div>
    <div v-else-if="error">錯誤: {{ error.message }}</div>
    <div v-else>
      <div v-for="product in result?.products" :key="product.uid">
        {{ product.name }} - NT$ {{ product.basePrice }}
      </div>
    </div>
  </div>
</template>
```

---

## 🔧 最佳實踐

### 1. DataLoader (解決 N+1 問題)

```typescript
// src/common/dataloaders/category.dataloader.ts
import DataLoader from 'dataloader';
import { Injectable } from '@nestjs/common';
import { CategoriesService } from '@/categories/categories.service';

@Injectable()
export class CategoryDataLoader {
  constructor(private categoriesService: CategoriesService) {}

  createLoader() {
    return new DataLoader(async (ids: number[]) => {
      const categories = await this.categoriesService.findByIds(ids);
      return ids.map(id => categories.find(c => c.id === id));
    });
  }
}

// 在 Resolver 中使用
@ResolveField(() => Category)
async category(
  @Parent() product: Product,
  @Context('categoryLoader') categoryLoader: DataLoader<number, Category>,
) {
  return await categoryLoader.load(product.categoryId);
}
```

### 2. 複雜度限制

```typescript
// app.module.ts
GraphQLModule.forRoot<ApolloDriverConfig>({
  driver: ApolloDriver,
  autoSchemaFile: true,
  validationRules: [
    depthLimit(5),  // 限制查詢深度
    createComplexityLimitRule(1000),  // 限制複雜度
  ],
}),
```

### 3. 錯誤處理

```typescript
@Mutation(() => Product)
async createProduct(@Args('input') input: CreateProductInput) {
  try {
    const validated = CreateProductSchema.parse(input);
    return await this.productsService.create(validated);
  } catch (error) {
    if (error instanceof z.ZodError) {
      throw new UserInputError('驗證失敗', {
        validationErrors: error.errors,
      });
    }
    throw error;
  }
}
```

---

## 📚 相關資源

- [NestJS GraphQL 官方文件](https://docs.nestjs.com/graphql/quick-start)
- [Apollo Server 文件](https://www.apollographql.com/docs/apollo-server/)
- [GraphQL 官方文件](https://graphql.org/)
- [Vue Apollo 文件](https://v4.apollo.vuejs.org/)
