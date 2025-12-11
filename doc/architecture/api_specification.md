# API 規格文件 (API Specification)

> **Date**: 2025-12-11
> **Version**: 2.0
> **Architecture**: Hybrid (GraphQL for Frontend / REST for Backend)

本文檔定義 POS 系統的 API 介面規格。系統採用混合架構：前台 POS 與顧客 App 使用 **GraphQL** 以獲取靈活且高效的數據；後台管理系統與 ERP 模組使用 **RESTful API** 以進行標準化的資源管理。

---

## 🏗️ 架構概覽 (Architecture Overview)

| 區域 (Zone) | 使用者 (Client) | 協定 (Protocol) | 主要用途 (Purpose) |
| :--- | :--- | :--- | :--- |
| **Frontend** | POS 機, Kiosk, 手機會員 App | **GraphQL** | 高效資料獲取 (避免 Over-fetching)、靈活查詢 (Nested Queries)、即時性 (Subscription 可選) |
| **Backend** | 後台管理 Web, ERP 系統, 第三方串接 | **RESTful API** | 標準化 CRUD、資源快取、簡單易用的整合介面 |

---

## 🔮 1. Frontend API (GraphQL)

Endpoint: `POST /graphql`

### 1.1 Types 定義 (Schema)

```graphql
# 商品類型 (區分 餐飲/零售)
enum ProductType {
  FNB      # 餐飲
  RETAIL   # 零售
}

# 商品狀態
enum ProductStatus {
  ACTIVE
  INACTIVE
  OUT_OF_STOCK
}

# 商品
type Product {
  id: ID!               # ULID
  name: String!
  description: String
  type: ProductType!
  category: Category
  price: Float!
  status: ProductStatus!
  
  # 零售專用
  sku: String
  stockQuantity: Int    # 僅在 Retail 模式回傳，或僅顯示是否有庫存
  
  # 餐飲專用 (客製化選項)
  customizationGroups: [OptionGroup]
  
  # 多規格 (對應 ProductVariant)
  variants: [Variant]
}

type Variant {
  id: ID!
  name: String!         # 如: "大杯", "紅色"
  priceAdjustment: Float # 價差
  sku: String           # 零售 Variant SKU
}

type OptionGroup {
  id: ID!
  name: String!         # 如: "甜度"
  isRequired: Boolean!
  choices: [OptionChoice]
}

type OptionChoice {
  id: ID!
  name: String!         # 如: "半糖"
  extraPrice: Float     # 加價
}

# 訂單輸入
input OrderInput {
  type: String!      # DINE_IN, TAKEOUT
  items: [OrderItemInput!]!
  memberId: ID
}

input OrderItemInput {
  productId: ID!
  variantId: ID
  quantity: Int!
  customizations: [CustomizationInput] # 選擇的客製化 ID
}

input CustomizationInput {
    choiceId: ID!
}

type Order {
  id: ID!
  orderNumber: String!
  totalAmount: Float!
  status: String!
  createdAt: String!
}

type Member {
    id: ID!
    name: String!
    phone: String!
    points: Int!
}

type Promotion {
    id: ID!
    title: String!
    discountType: String!
}

type AuthPayload {
    token: String!
    member: Member
}
```

### 1.2 Queries (查詢)

```graphql
type Query {
  # 取得商品列表 (支援分類與搜尋)
  products(categoryId: ID, search: String): [Product]
  
  # 取得單一商品詳情
  product(id: ID!): Product
  
  # 會員查詢 (透過電話)
  member(phone: String!): Member
  
  # 取得目前促銷活動
  promotions: [Promotion]
}
```

### 1.3 Mutations (變更)

```graphql
type Mutation {
  # 建立新訂單 (結帳)
  createOrder(input: OrderInput!): Order
  
  # 會員登入/驗證
  loginMember(phone: String!): AuthPayload
}
```

---

## 🌐 2. Backend API (RESTful)

Base URL: `/api/v1`
Authentication: `Bearer <token>`

### 2.1 商品管理 (Products)

| Method | Endpoint | Description | Query Params / Body |
| :--- | :--- | :--- | :--- |
| `GET` | `/products` | 取得商品列表 | `?page=1&limit=20&type=retail` |
| `POST` | `/products` | 新增商品 | `{ name, price, type, sku, status... }` |
| `GET` | `/products/{id}` | 取得商品詳情 | - |
| `PUT` | `/products/{id}` | 更新商品 | `{ name, price, status... }` |
| `DELETE` | `/products/{id}` | 刪除商品 (Soft Delete) | - |
| `PATCH` | `/products/{id}/status` | 快速更新狀態 | `{ status: "out_of_stock" }` |

**Request Body Example (Create Retail Product):**
```json
{
  "name": "Ginger Cat Plush",
  "type": "retail",
  "category_id": 105,
  "price": 590,
  "sku": "TOY-CAT-001",
  "status": "active",
  "stock_quantity": 50
}
```

### 2.2 客製化選項庫管理 (Option Templates)

針對全域客製化選項範本（如：標準甜度、冰塊）的管理接口。

| Method | Endpoint | Description | Query Params / Body |
| :--- | :--- | :--- | :--- |
| `GET` | `/option-templates` | 取得選項範本列表 | `?type=sugar` |
| `POST` | `/option-templates` | 建立新範本 | `{ name, type, options_config }` |
| `GET` | `/option-templates/{id}` | 取得範本詳情 | - |
| `PUT` | `/option-templates/{id}` | 更新範本 | `{ name, options_config... }` |
| `DELETE` | `/option-templates/{id}` | 刪除範本 | - |

**Request Body Example (Create Template):**
```json
{
  "name": "標準甜度 (Standard Sugar)",
  "type": "sugar",
  "options_config": [
    { "name": "無糖", "price": 0, "is_default": false },
    { "name": "半糖", "price": 0, "is_default": true },
    { "name": "全糖", "price": 0, "is_default": false }
  ]
}
```

### 2.3 庫存/ERP 管理 (Inventory)

| Method | Endpoint | Description | 說明 |
| :--- | :--- | :--- | :--- |
| `GET` | `/materials` | 取得原物料列表 | 包含當前庫存與安全水位 |
| `POST` | `/materials` | 新增原物料 | `{ name, unit, cost, safety_stock... }` |
| `POST` | `/inventory/transactions` | 建立庫存異動 | **進貨/盤點/耗損** 皆透過此 API 寫入 |

**Request Body Example (Purchase In - 進貨):**
```json
{
  "transaction_type": "purchase",
  "items": [
    { "material_id": 5, "quantity": 10, "cost": 450 },  // 進貨 10kg 咖啡豆
    { "material_id": 8, "quantity": 20, "cost": 85 }    // 進貨 20瓶 牛奶
  ],
  "note": "PO-20251211-001 進貨單"
}
```

### 2.4 訂單與報表 (Orders & Reports)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/orders` | 查詢訂單列表 (含篩選) |
| `GET` | `/reports/sales/daily` | 取得日營收報表 |
| `GET` | `/reports/products/ranking` | 取得商品銷售排行 |

---

## 3. 錯誤處理 (Error Handling)

### GraphQL Errors
回傳標準 `errors` 陣列，包含 `message` 與 `extensions.code`。

```json
{
  "errors": [
    {
      "message": "Out of stock",
      "extensions": {
        "code": "PRODUCT_OUT_OF_STOCK",
        "productId": "01HGW5..."
      }
    }
  ]
}
```

### REST API Errors
使用標準 HTTP Status Codes。

- `400 Bad Request`: 參數錯誤
- `401 Unauthorized`: 未登入
- `403 Forbidden`: 權限不足
- `404 Not Found`: 資源不存在
- `422 Unprocessable Entity`: 驗證失敗 (如 SKU 重複)
- `500 Internal Server Error`: 伺服器錯誤

```json
{
  "error": {
    "code": "duplicate_sku",
    "message": "The SKU 'TOY-CAT-001' already exists."
  }
}
```
