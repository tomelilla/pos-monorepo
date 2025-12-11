# POS 系統架構設計

> **Author**: GeminiCLI Antigravity  
> **Date**: 2025-12-10  
> **Version**: 1.0

本文檔定義 POS 系統的整體架構設計,包含前端、後端、資料層及外部服務整合。

## 📐 系統架構圖

![POS System Architecture](../assets/pos_system_architecture.png)

## 🏗️ 架構層級說明

### 1. 客戶端層 (Client Layer)

採用 **Monorepo 架構**,拆分為 3 個獨立前端專案 + 共用元件庫,使用 **pnpm workspace** 管理。

#### 1.1 前端專案架構

```
pos-frontend/ (Monorepo)
├── packages/
│   ├── pos-terminal/      # POS 終端 (收銀員介面)
│   ├── pos-customer/      # 客戶端 (手機 + Kiosk)
│   ├── pos-admin/         # 後台管理
│   └── shared/            # 共用元件庫
├── pnpm-workspace.yaml
└── package.json
```

---

#### 1.2 POS 終端 (pos-terminal)

**目標使用者**: 收銀員、服務人員

**核心功能**:
- 快速點餐介面 (觸控優化)
- 商品搜尋與分類瀏覽
- 購物車管理 (加入、修改、刪除)
- 客製化選項設定 (甜度、冰塊、溫度等)
- 掛單/取單功能
- 多種支付方式結帳
- 小票/發票列印

**技術特性**:
- Vue.js 3 + Quasar
- PWA 支援 (離線操作)
- 快捷鍵操作
- 即時同步

**部署**: 內網或本地 (`http://pos.local`)

---

#### 1.3 客戶端 (pos-customer)

**目標使用者**: 顧客 (手機點餐 + 自助點餐機 Kiosk)

**核心功能**:
- 商品瀏覽與搜尋
- 購物車管理
- 線上點餐與付款
- 訂單追蹤
- 會員登入/註冊
- 會員卡/優惠券
- 積點查詢

**技術特性**:
- Vue.js 3 + Quasar
- **響應式設計** (手機 + 平板 + Kiosk 共用)
- **多國語系** (i18n: 繁中、英文、日文等)
- PWA 支援
- 第三方支付整合

**部署**: 公網 (`https://order.example.com`)

---

#### 1.4 後台管理 (pos-admin)

**目標使用者**: 管理員、店長

**核心功能**:
- 商品管理 (CRUD)
- 套餐管理
- 訂單管理與報表
- 會員管理
- 庫存管理
- 系統設定 (使用者、發票、金流)
- 員工管理與權限控管
- 報表查詢與匯出

**技術特性**:
- Vue.js 3 + Quasar
- 完整的 CRUD 介面
- 圖表與報表 (Chart.js / ECharts)
- RBAC 權限控管
- 資料匯出 (Excel, PDF)

**部署**: 內網或 VPN (`https://admin.example.com`)

---

#### 1.5 共用元件庫 (shared)

**目錄結構**:
```
shared/
├── components/        # 共用 UI 元件
│   ├── buttons/
│   ├── forms/
│   ├── cards/
│   └── modals/
├── composables/       # 共用邏輯
│   ├── useAuth.ts
│   ├── useCart.ts
│   └── useProducts.ts
├── services/          # API 服務層
│   ├── api.ts
│   ├── auth.service.ts
│   └── products.service.ts
├── types/             # TypeScript 型別
│   ├── product.ts
│   ├── order.ts
│   └── member.ts
├── utils/             # 工具函數
│   ├── format.ts
│   └── validation.ts
└── constants/         # 常數定義
    └── index.ts
```

**優勢**:
- 統一設計風格
- 減少重複程式碼
- 集中維護
- 型別共享
- 版本一致性

---

#### 1.6 技術選型

| 項目 | 技術 | 說明 |
|------|------|------|
| 框架 | Vue.js 3 | Composition API |
| UI 框架 | Quasar | 跨平台元件庫 |
| 狀態管理 | Pinia | 輕量級狀態管理 |
| 路由 | Vue Router | 官方路由 |
| 多國語系 | Vue I18n | 國際化支援 (繁中、英文、日文) |
| Monorepo | pnpm workspace | 高效能套件管理 |
| 建置工具 | Vite | 快速開發體驗 |
| PWA | Workbox | 離線支援 |
| 圖表 | ECharts | 資料視覺化 |

---

### 2. API 閘道層 (API Gateway Layer)

統一的 API 入口,處理認證、授權、速率限制等。

**主要功能**:
- **RESTful API**: 標準 CRUD 操作,適合 POS 終端、後台管理
- **GraphQL API** (選配): 彈性查詢,適合行動 App、報表系統
- **認證與授權**: JWT Token 驗證、RBAC 權限控管
- **速率限制**: 防止 API 濫用
- **請求驗證**: 使用 Zod 進行資料驗證
- **錯誤處理**: 統一錯誤回應格式
- **日誌記錄**: API 存取日誌

**技術選型**:
- NestJS API Gateway
- JWT + Passport
- Zod (資料驗證)
- Apollo Server (GraphQL,選配)
- **請求限流 (Rate Limiting)**: 防止 API 濫用
- **請求日誌 (Logging)**: 記錄所有 API 呼叫
- **錯誤處理**: 統一錯誤回應格式

---

### 3. 應用服務層 (Application Layer)

#### 3.1 核心業務服務 (Core Services)

##### 商品管理服務 (Product Management Service)
- 商品 CRUD 操作
- 商品分類管理
- 商品變體管理 (規格、價格)
- 客製化選項庫管理 (全域範本)
- 商品圖片上傳與管理

##### 訂單管理服務 (Order Management Service)
- 訂單建立與修改
- 訂單狀態追蹤 (待製作 → 製作中 → 已完成)
- 掛單/取單邏輯
- 拆單/併單處理
- 訂單歷史查詢

##### 會員管理服務 (Member Management Service)
- 會員註冊與資料管理
- 會員等級與權益設定
- 積點累積與兌換
- 會員消費記錄

##### 庫存管理服務 (Inventory Management Service)
- 庫存即時查詢
- 進貨/出貨記錄
- 盤點作業
- 安全庫存預警
- 配方表 (BOM) 管理
- 自動扣庫機制

#### 3.2 支援服務 (Support Services)

##### 支付服務 (Payment Service)
- 多種支付方式整合 (現金、信用卡、行動支付)
- 金流串接
- 交易記錄
- 退款處理

##### 報表服務 (Reporting Service)
- 銷售報表 (日/週/月)
- 商品銷售排行
- 會員消費分析
- 時段分析
- 營收對帳
- 報表匯出 (Excel, PDF)

##### 通知服務 (Notification Service)
- 訂單通知 (廚房、吧台)
- 庫存預警通知
- 系統通知
- 會員行銷訊息

##### 列印服務 (Print Service)
- 小票列印
- 發票列印
- 廚房工作單列印
- 飲料杯貼列印
- 報表列印

---

### 4. 資料層 (Data Layer)

#### 4.1 主要資料庫 (MySQL)
- **用途**: 持久化儲存所有業務資料
- **資料表設計**:
  - 商品相關: products, product_variants, categories
  - 訂單相關: orders, order_items, order_customizations
  - 會員相關: members, member_levels, member_points
  - 庫存相關: inventory, inventory_transactions, recipes
  - 系統相關: users, roles, permissions, settings
- **特性**: 
  - 交易支援 (ACID)
  - 定期備份
  - 主從複寫 (選配,用於讀寫分離)

#### 4.2 快取層 (Redis)
- **用途**: 
  - Session 儲存
  - 熱門商品快取
  - API 回應快取
  - 即時庫存快取
- **特性**: 高效能讀寫,減輕資料庫負擔

#### 4.3 檔案儲存 (File Storage)
- **用途**: 商品圖片、會員頭像、報表檔案
- **方案**: 
  - 本地儲存 (開發/小型部署)
  - 雲端儲存 (AWS S3, Google Cloud Storage) - 生產環境建議

---

### 5. 外部服務整合 (External Services)

#### 5.1 金流服務 (Payment Gateway)
- 信用卡收單 (藍新、綠界等)
- 行動支付 (LINE Pay, Apple Pay, Google Pay)
- 電子支付 (街口、悠遊付等)

#### 5.2 電子發票系統
- 發票開立與上傳
- 發票作廢/折讓
- 發票查詢

#### 5.3 雲端備份服務
- 資料庫自動備份
- 異地備援
- 災難復原機制

#### 5.4 外送平台整合 (選配)
- UberEats API 串接
- Foodpanda API 串接
- 訂單自動同步

---

## 🔄 資料流程

### 典型點餐流程

```
1. [POS Terminal] 收銀員選擇商品並設定客製化選項
   ↓
2. [API Gateway] 驗證使用者權限,轉發請求
   ↓
3. [Order Service] 建立訂單,計算金額
   ↓
4. [Inventory Service] 檢查庫存,扣除原物料 (若啟用)
   ↓
5. [Payment Service] 處理付款
   ↓
6. [Print Service] 列印小票與廚房工作單
   ↓
7. [Notification Service] 通知廚房/吧台製作
   ↓
8. [MySQL] 儲存訂單與交易記錄
```

---

## 🛡️ 安全性設計

### 5.1 身份驗證
- JWT Token 機制
- Token 自動更新 (Refresh Token)
- 多因素驗證 (MFA) - 管理員帳號建議啟用

### 5.2 資料加密
- HTTPS 傳輸加密
- 敏感資料欄位加密 (如: 會員手機、信用卡資訊)
- 密碼使用 bcrypt 雜湊

### 5.3 權限控管
- 基於角色的存取控制 (RBAC)
- API 層級權限檢查
- 操作日誌記錄 (Audit Log)

---

## 📊 效能優化策略

### 6.1 快取策略
- Redis 快取熱門商品資料
- API 回應快取 (短期)
- 靜態資源 CDN 加速

### 6.2 資料庫優化
- 適當的索引設計
- 查詢優化
- 讀寫分離 (主從架構)
- 連線池管理

### 6.3 前端優化
- 程式碼分割 (Code Splitting)
- 懶加載 (Lazy Loading)
- 圖片壓縮與 WebP 格式
- Service Worker (離線支援)

---

## 🚀 部署架構

### 7.1 開發環境
- 本地開發伺服器
- Docker Compose 容器化部署
- 模擬外部服務 (Mock Services)

### 7.2 測試環境
- 獨立測試伺服器
- 測試資料庫
- 整合測試自動化

### 7.3 生產環境
- **小型部署**: 單一伺服器 (All-in-One)
- **中型部署**: 前後端分離,資料庫獨立
- **大型部署**: 微服務架構,負載平衡,多節點部署

### 7.4 建議技術棧

**採用方案: NestJS 全端**

- **Frontend**: Vue.js 3 + Quasar Framework
- **Backend**: NestJS (Node.js + TypeScript)
- **Database**: MySQL 8.0+ + Redis 7.0+
- **ORM**: TypeORM 或 Prisma
- **API**: RESTful API + GraphQL (選配)
- **優點**: 
  - TypeScript 全端,型別安全
  - 模組化架構,易於維護
  - 內建依賴注入 (DI)
  - 完整的生態系統 (GraphQL, WebSocket, Microservices)
  - 優秀的文件與社群支援
  - 與 Vue.js 前端技術棧一致

---

### 7.5 技術選型建議

| 需求 | 建議技術 | 說明 |
|------|---------|------|
| 前端框架 | Vue.js 3 + Quasar | 符合現有技術棧,元件豐富 |
| 後端框架 | NestJS | TypeScript 全端,模組化架構,企業級框架 |
| API 協定 | RESTful API + GraphQL | REST 為主,GraphQL 選配 |
| 資料庫 | MySQL 8.0+ | 成熟穩定,支援 JSON 欄位 |
| 快取 | Redis 7.0+ | 高效能,支援多種資料結構 |
| 身份驗證 | JWT + Passport | NestJS 官方推薦方案 |
| ORM | TypeORM 或 Prisma | TypeScript 原生支援,型別安全 |
| 資料驗證 | Zod | 型別安全,易於維護 |
| 檔案儲存 | 本地 → 雲端 | 初期本地,擴展後移至雲端 |

---

## 🔮 未來擴展性考量

### 8.1 微服務化
當系統規模擴大時,可將各服務拆分為獨立微服務:
- 每個服務獨立部署與擴展
- 使用訊息佇列 (RabbitMQ, Kafka) 進行服務間通訊
- API Gateway 統一入口

### 8.2 多店支援
- 多租戶架構設計 (Multi-tenancy)
- 總部與分店資料同步機制
- 跨店報表彙總

### 8.3 大數據分析
- 資料倉儲建置
- 商業智慧 (BI) 工具整合
- 機器學習預測 (銷售預測、庫存優化)

---

## 📚 相關文件

- [需求規格書](../requirements/pos_requirements.md)
- [資料庫設計](./database_design.md) (待建立)
- [API 規格文件](./api_specification.md) (待建立)
- [部署指南](./deployment_guide.md) (待建立)
