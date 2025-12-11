# POS System

> **⚠️ AI Assistant Notice**: Before proceeding, please read **[.agent/rules/ai_collaboration_rules.md](.agent/rules/ai_collaboration_rules.md)** for operational boundaries and safety protocols.

> **Author**: GeminiCLI Antigravity  
> **🗺️ Documentation Map**: 請參閱 **[doc/MAP.md](doc/MAP.md)** 以快速掌握專案文件全貌與閱讀優先級。  
> **📋 Development Workflow**: 所有新功能開發請遵循 **[開發流程準則](doc/DEVELOPMENT_WORKFLOW.md)** (需求規格 → 技術設計 → 原型)

本專案為 POS (Point of Sale) 系統,旨在提供商品管理、套餐設定、會員管理及後台設定等功能。

## 🚀 Demo 快速預覽 (Interactive Prototypes)

目前已完成三個核心模組的互動式原型，可直接用瀏覽器開啟：

- **[POS 收銀前台 (POS Terminal)](demo/pos-system.html)**
  - 支援觸控操作、商品分類、購物車、折扣計算、發票設定。
  - **新功能**: 商品狀態顯示 (售完/下架)。
- **[後台管理系統 (Admin Dashboard)](demo/backend-admin.html)**
  - 商品管理 (CRUD)、多規格設定、多國語系。
  - **新功能**: 庫存/原物料管理 (ERP)、零售適配 (SKU/成品庫存)。
  - **新功能**: 客製化選項管理 (Global Customization Library) - 獨立管理甜度/冰塊模板。
  - **已修復**: 登入流程驗證、Modal 破版與圓角問題。
- **[顧客點餐 App (Customer App)](demo/customer-app.html)**
  - 支援手機介面、掃碼點餐、購物車與結帳流程。
  - **新功能**: 發票載具輸入。

## 📊 最新專案狀態 (Project Status)

- ✅ **核心需求**: 完成餐飲 (F&B) 與零售 (Retail) 雙模式的需求定義。
- ✅ **部署策略**: 完成 **[部署模式比較](doc/requirements/pos_deployment_modes.md)**，明確定義「軟體通用功能」與「硬體限定功能」的邊界。
- ✅ **資料庫設計**: 完成涵蓋 ERP、多商戶、會員的完整 Schema (v1.0)。
- ✅ **API 規格**: 完成 **Hybrid 架構** 設計 (POS 端 GraphQL + 後台 RESTful)。
- ✅ **原型開發**:
    - [x] POS 前台收銀系統
    - [x] 後台管理系統 (含登入驗證、商品編輯、客製化選項庫)
    - [x] 顧客點餐 App
- 📝 **待辦事項 (Next Steps)**:
    - [ ] 實作選項庫管理 Modal 的新增/修改功能 (目前僅顯示列表)。
    - [ ] KDS (廚房顯示系統) 原型開發。
    - [ ] 整合報表系統的圖表顯示 Demo。

## 技術棧

- **Frontend**: Vue.js 3 + Quasar Framework (Monorepo + pnpm workspace)
  - pos-terminal: POS 終端
  - pos-customer: 客戶端 (手機 + Kiosk)
  - pos-admin: 後台管理
  - shared: 共用元件庫
- **Backend**: NestJS (Node.js + TypeScript)
- **Database**: MySQL 8.0+ + Redis 7.0+
- **ORM**: TypeORM / Prisma
- **API**: 
  - **Frontend (POS/App)**: GraphQL (Apollo) - for efficient data fetching
  - **Backend (Admin/ERP)**: RESTful API - for resource management
- **Validation**: Zod

## 系統文件

### 需求規格

- **[需求文件總覽](doc/requirements/)** - 需求文件目錄索引
  - **[核心需求規格書](doc/requirements/pos_requirements.md)** - 業主確認的核心功能需求 (商品、套餐、會員、設定管理)
  - **[POS 部署模式比較](doc/requirements/pos_deployment_modes.md)** - 分析傳統 POS、iPad POS 與手機模式的成本與功能差異，並區分 **[通用軟體功能] vs [硬體限定功能]**。
  - **[報表系統規格書](doc/requirements/reporting_system_spec.md)** - 完整的報表系統設計 (營收、商品、訂單、會員、庫存、支付分析)
  - **[建議補充功能](doc/requirements/suggested_features.md)** - 待確認的進階功能清單 (訂單、廚房、庫存、報表等 11 大模組)
  - **[業主原始需求](業主需求.md)** - 原始需求筆記存檔

### 架構設計

- **[系統架構設計](doc/architecture/system_architecture.md)** - 完整的系統架構說明
  - 五層架構設計 (客戶端、API 閘道、應用服務、資料層、外部服務)
  - 外部服務整合方案
  - 安全性與效能優化策略
  - 技術選型: NestJS + TypeORM/Prisma
- **[資料庫設計](doc/architecture/database_design.md)** - 完整的資料庫結構
  - ER 圖與資料表關聯
  - **27 個資料表**詳細設計
  - **雙 ID 策略** (內部 ID + 外部 ULID)
  - 索引策略與效能優化
  - 資料完整性約束
  - 初始化腳本
- **[多商戶與總店分店架構](doc/architecture/MULTI_TENANT_GUIDE.md)** - Multi-tenant 設計
  - 商戶表 (tenants) 與門市表 (stores)
  - Row-Level Security 資料隔離
  - 總店-分店權限設計
  - 訂閱方案與功能限制
  - NestJS 實作範例
  - 跨門市報表統計
- **[API 規格文件](doc/architecture/api_specification.md)** - **Hybrid API 架構 (v2.0)**
  - **Frontend**: GraphQL Schema (Product, Order, Member)
  - **Backend**: RESTful API Endpoints (Admin, Inventory, Reports)
  - 認證機制與錯誤處理標準

## 開發指南

- **[開發流程準則](doc/DEVELOPMENT_WORKFLOW.md)** - ⭐ 必讀!標準開發流程規範
  - 三階段開發流程 (需求規格文件 → 技術設計文件 → 原型 Demo)
  - 整合式文件結構 (需求定義 + 功能規劃合併為單一文件)
  - 各階段產出標準與品質檢查清單
  - 文件組織結構與命名規範
  - AI 協作模式下的流程調整
  - 效益評估與持續改進
- **[開發指南](doc/DEVELOPMENT_GUIDE.md)** - 完整的開發文件
  - 環境需求與專案初始化
  - 專案結構說明 (後端 NestJS + 前端 Vue.js)
  - Git 工作流程與 Commit 規範
  - 後端/前端開發步驟詳解
  - 程式碼規範 (TypeScript, ESLint, Prettier)
  - **Zod 驗證規範** (取代 class-validator)
  - 測試指南 (單元測試, E2E 測試)
  - Docker 部署流程
  - 常見問題解答
- **[GraphQL 開發指南](doc/GRAPHQL_GUIDE.md)** - GraphQL API 開發 (選配)
  - GraphQL vs REST 比較
  - NestJS GraphQL 設定 (Code First)
  - Resolver、Object Type、Input Type 範例
  - 分頁、篩選、關聯查詢
  - 認證與授權
  - 前端整合 (Vue Apollo)
  - DataLoader、複雜度限制等最佳實踐
- **[多國語系指南](doc/I18N_GUIDE.md)** - 客戶端多國語系實作
  - Vue I18n 設定與使用
  - 語言檔案結構 (繁中、英文、日文)
  - 語言切換器元件
  - 日期與數字格式化
  - 動態載入語言包
  - 共用元件庫 i18n 整合
  - 後端 API 整合
- **[商品多國語系與 AI 翻譯](doc/PRODUCT_I18N_GUIDE.md)** - 商品資料多語言支援
  - 商品翻譯資料表設計
  - NestJS 多語言 Entity 與 Service
  - OpenAI API 整合 (自動翻譯)
  - 翻譯管理介面
  - 批次翻譯與快取策略
  - 翻譯佇列處理

## 專案管理

- **[工時紀錄](doc/work-records/)**
  - [2025-12-10 規劃與原型實作](doc/work-records/2025-12-10_planning_log.md)
  - [2025-12-11 實作與架構升級](doc/work-records/2025-12-11_implementation_log.md)
