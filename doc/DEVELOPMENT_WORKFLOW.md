# 專案開發流程準則 (Development Workflow Guidelines)

> **Author**: GeminiCLI Antigravity  
> **Version**: 1.0  
> **Date**: 2025-12-11  
> **Status**: Active

## 📋 目的 (Purpose)

本文件定義 POS 系統專案的標準開發流程,確保每個新功能或模組都經過完整的規劃、設計與驗證,避免直接跳入開發造成的架構混亂與返工成本。

---

## 🔄 標準開發流程 (Standard Development Process)

所有新增需求必須依序完成以下三個階段:

```
需求規格文件 → 技術設計文件 → 原型 Demo
(Requirements & Spec) → (Technical Design) → (Prototype)
```

### 階段說明

| 階段 | 產出文件 | 目的 | 負責角色 |
|:---|:---|:---|:---|
| **1. 需求規格** | `doc/requirements/[feature]_spec.md` | 整合需求定義、功能規劃、UI/UX 設計 | PM / Tech Lead |
| **2. 技術設計** | `doc/architecture/[feature]_design.md` | 技術架構、API 設計、資料庫 Schema | Tech Lead / Developer |
| **3. 原型 Demo** | `demo/[feature].html` | 可互動的高保真原型,驗證 UX 流程 | Frontend Developer |

### 📝 說明

本專案採用**整合式文件結構**,將「需求定義」與「功能規劃」合併為單一文件 (`[feature]_spec.md`),優點如下:

- ✅ **減少文件碎片化**: 避免需求分散在多個文件中
- ✅ **提升可讀性**: 從需求到規劃一氣呵成,易於理解
- ✅ **降低維護成本**: 需求變更時只需更新一份文件
- ✅ **加速 AI 協作**: AI 可在單一文件中快速產出完整規格

### 🎯 User Stories 的定位

本專案採用 **原型驅動開發 (Prototype-Driven Development)** 模式,User Stories 的撰寫時機如下:

**主流程 (快速驗證)**:
```
需求規格文件 → 技術設計文件 → 原型 Demo
(初步 User Stories)                  (實際測試)
```

**補充流程 (文件化)**:
```
原型 Demo → 使用者測試 → User Stories 文件化 → 正式開發
          (發現細節)    (精確驗收標準)
```

**建議做法**:
- ✅ **需求規格階段**: 在文件中初步列出主要使用者故事 (高層級)
- ✅ **原型完成後**: 基於實際測試經驗,補完詳細的 `user_stories.md` 文件
- ✅ **正式開發前**: 使用 User Stories 作為驗收標準 (Acceptance Criteria)

**優勢**:
- 💡 **更貼近真實**: 基於實際操作經驗撰寫的 User Stories 更精確
- 💡 **避免過度設計**: 不需要事前猜測所有細節
- 💡 **快速迭代**: 先做出可用原型,再補完文件

---

## 📝 各階段詳細說明

### 階段 1️⃣: 需求規格文件 (Requirements & Specification Document)

#### 目的
- 明確定義功能範圍與業務目標
- 將需求轉化為具體的功能模組設計
- 定義使用者互動流程與介面規範
- 作為驗收測試的基準

#### 必要內容

**Part A: 需求定義**
- **業務背景**: 為什麼需要這個功能?
- **目標使用者**: 誰會使用這個功能?定義使用者角色與權限
- **核心需求**: 必須實現的功能清單 (Must Have)
- **次要需求**: 可選的功能清單 (Nice to Have)
- **非功能性需求**: 效能、安全性、相容性要求
- **驗收標準**: 如何判斷功能是否完成?

**Part B: 功能規劃**
- **功能模組拆解**: 將需求拆分為可獨立開發的模組
- **使用者故事 (User Stories)**: 以使用者視角描述功能
- **介面規範**: Wireframe、UI Flow、互動邏輯、色彩系統
- **資料流程**: 資料如何在系統中流動
- **權限設計**: 哪些角色可以使用哪些功能
- **開發排程**: Phase 1, 2, 3... 的時程規劃

#### 範例檔案
- `doc/requirements/pos_requirements.md` - POS 核心需求
- `doc/requirements/reporting_system_spec.md` - 報表系統完整規格 (需求+規劃)

#### 產出標準
- ✅ 業主或 PM 確認簽核
- ✅ 需求清單明確且可量化
- ✅ 功能模組清晰且可獨立測試
- ✅ UI/UX 流程完整無斷點
- ✅ 驗收標準可測試
- ✅ 開發排程合理且可追蹤

#### 文件格式規範

**標頭格式** (統一標準):
```markdown
# 文件標題 (Document Title)

> **Author**: GeminiCLI Antigravity  
> **Date**: YYYY-MM-DD

文件內容...
```

**說明**:
- ✅ **Author**: 固定格式 `GeminiCLI {模型名稱}`,例如 `GeminiCLI Antigravity`
- ✅ **Date**: 文件建立日期,格式 `YYYY-MM-DD`
- ❌ **不使用**: `Version`, `Status` 等欄位 (透過 Git 管理版本)
- 📝 **Markdown 換行**: 行尾加兩個空白 (`  `) 以確保渲染正確

**範例**:
- `doc/requirements/pos_requirements.md`
- `doc/requirements/reporting_system_spec.md`
- `doc/architecture/database_design.md`

---

### 階段 2️⃣: 技術設計文件 (Technical Design Document)

#### 目的
- 定義技術實作細節
- 確保前後端開發者理解一致
- 作為 Code Review 的參考標準

#### 必要內容
- **系統架構圖**: 元件關聯與資料流
- **資料庫設計**: 
  - ER 圖 (Entity-Relationship Diagram)
  - 資料表 Schema (欄位、型別、索引、約束)
  - 範例 SQL 查詢
- **API 規格**:
  - RESTful Endpoints 或 GraphQL Schema
  - Request/Response 範例
  - 錯誤碼定義
- **前端元件設計**:
  - 元件樹狀結構
  - Props / Events 定義
  - State 管理策略
- **安全性設計**: 認證、授權、資料加密
- **效能優化**: 快取策略、索引設計、分頁機制

#### 範例檔案
- `doc/architecture/database_design.md` - 資料庫設計
- `doc/architecture/api_specification.md` - API 規格
- `doc/architecture/system_architecture.md` - 系統架構

#### 產出標準
- ✅ 資料庫 Schema 完整且符合正規化
- ✅ API 規格明確且包含範例
- ✅ 前端元件設計可復用且易測試

---

### 階段 3️⃣: 原型 Demo (Interactive Prototype)

#### 目的
- 在正式開發前驗證 UX 流程
- 快速收集使用者回饋並調整
- 作為前端開發的視覺參考

#### 必要內容
- **高保真 UI**: 使用真實的色彩、字體、間距
- **互動邏輯**: 按鈕點擊、表單驗證、狀態切換
- **模擬數據**: 使用接近真實的測試數據
- **響應式設計**: 支援桌面、平板、手機瀏覽

#### 技術選擇
- **靜態原型**: HTML + CSS + Vanilla JS (適合快速驗證)
- **框架原型**: Vue.js + Quasar (適合複雜互動)

#### 範例檔案
- `demo/pos-system.html` - POS 收銀前台
- `demo/backend-admin.html` - 後台管理系統
- `demo/customer-app.html` - 顧客點餐 App
- `demo/kds-view.html` - 廚房顯示系統

#### 產出標準
- ✅ 可在瀏覽器中直接開啟並互動
- ✅ 涵蓋主要使用者流程 (Happy Path)
- ✅ 視覺設計符合品牌規範

---

## 🚫 禁止的開發模式 (Anti-Patterns)

### ❌ 直接跳入開發
**錯誤做法**:
```
業主口頭需求 → 直接寫 Code → 發現需求理解錯誤 → 大量返工
```

**正確做法**:
```
業主口頭需求 → 撰寫需求文件並確認 → 規劃設計 → 開發
```

### ❌ 缺少技術規格
**錯誤做法**:
```
有需求文件 → 直接開發 → 前後端理解不一致 → API 不斷修改
```

**正確做法**:
```
需求文件 → 技術規格 (API + DB) → 前後端依規格開發 → 一次整合成功
```

### ❌ 沒有原型驗證
**錯誤做法**:
```
設計稿 → 直接開發 → 上線後發現 UX 流程不順 → 重新設計
```

**正確做法**:
```
設計稿 → 互動原型 → 使用者測試 → 調整後再開發 → 減少返工
```

---

## 📂 文件組織結構 (Document Organization)

```
pos/
├── doc/
│   ├── requirements/              # 需求與規劃文件
│   │   ├── pos_requirements.md    # 核心需求
│   │   ├── reporting_system_spec.md  # 報表系統規格
│   │   ├── user_stories.md        # 使用者故事 (原型測試後補完)
│   │   └── [feature]_spec.md      # 其他功能規格
│   │
│   ├── architecture/              # 技術規格文件
│   │   ├── system_architecture.md # 系統架構
│   │   ├── database_design.md     # 資料庫設計
│   │   ├── api_specification.md   # API 規格
│   │   └── [feature]_design.md    # 功能技術設計
│   │
│   └── work-records/              # 工作記錄
│       └── YYYY-MM-DD_log.md
│
└── demo/                          # 原型 Demo
    ├── pos-system.html
    ├── backend-admin.html
    ├── customer-app.html
    ├── kds-view.html
    └── [feature].html
```

---

## 🎯 實際案例: 報表系統開發流程

### ✅ 正確流程示範

#### Step 1: 需求規格文件
- **檔案**: `doc/requirements/reporting_system_spec.md`
- **內容**: 
  - **Part A (需求)**: 定義 6 大報表模組、使用者角色、驗收標準
  - **Part B (規劃)**: 功能模組設計、UI/UX 規範、圖表類型選擇、互動設計、開發排程
- **產出時間**: 2025-12-11 13:54 (約 20 分鐘)

#### Step 2: 技術設計文件
- **檔案**: `doc/requirements/reporting_system_spec.md` (Section 3: 技術架構)
- **內容**: 技術棧選型、API 設計、資料庫優化策略 (索引、快取、聚合表)
- **產出時間**: 2025-12-11 13:54 (整合在同一文件中)
- **補充**: 若技術設計較複雜,可獨立建立 `doc/architecture/reporting_design.md`

#### Step 3: 原型 Demo (待開發)
- **檔案**: `demo/reports-dashboard.html`
- **內容**: 互動式報表介面,包含圖表 (Chart.js/ECharts) 與數據表格
- **預計時間**: 30-40 分鐘

---

## 🔍 品質檢查清單 (Quality Checklist)

### 階段 1: 需求規格文件檢查

**需求定義部分**
- [ ] 業務目標明確且可量化
- [ ] 目標使用者清楚定義 (角色與權限)
- [ ] 核心需求與次要需求已區分
- [ ] 非功能性需求已列出 (效能、安全性)
- [ ] 驗收標準可測試
- [ ] 業主或 PM 已確認簽核

**功能規劃部分**
- [ ] 功能模組拆解合理且可獨立開發
- [ ] 使用者故事涵蓋主要流程
- [ ] UI/UX 流程完整無斷點
- [ ] 介面規範清晰 (Wireframe/UI Flow)
- [ ] 權限設計符合安全性要求
- [ ] 開發排程合理且可追蹤 (Phase 劃分)

### 階段 2: 技術設計文件檢查
- [ ] 系統架構圖清晰易懂
- [ ] 資料庫 Schema 完整且符合正規化
- [ ] ER 圖正確呈現資料表關聯
- [ ] API 規格明確且包含 Request/Response 範例
- [ ] 錯誤碼定義完整
- [ ] 前端元件設計可復用且易測試
- [ ] 安全性設計完整 (認證、授權、加密)
- [ ] 效能優化策略明確 (快取、索引、分頁)

### 階段 3: 原型 Demo 檢查
- [ ] 可在瀏覽器中直接開啟並互動
- [ ] 涵蓋主要使用者流程 (Happy Path)
- [ ] 視覺設計符合品牌規範
- [ ] 響應式設計支援多裝置 (桌面/平板/手機)
- [ ] 互動邏輯符合預期 (按鈕、表單、狀態)
- [ ] 使用接近真實的模擬數據

---

## 🤝 AI 協作模式下的流程調整

### AI 輔助開發的優勢
- **快速產出文件**: 20 分鐘完成傳統需 2-3 天的規格書
- **即時驗證**: 邊寫邊檢查技術可行性
- **原型快速迭代**: 30 分鐘完成高保真原型

### AI 協作時的注意事項
1. **明確指示階段**: 告訴 AI 目前在哪個階段 (需求/規劃/開發/原型)
2. **逐步推進**: 不要跳過階段,即使 AI 可以快速產出
3. **人工審核**: AI 產出的文件仍需人工審核與確認
4. **保持文件同步**: 需求變更時,同步更新所有相關文件

### 標準對話流程
```
使用者: "我想新增 [功能名稱]"
AI: "好的,讓我們先建立需求規格文件..."
     → 產出需求規格文件 (需求定義 + 功能規劃)
     → 詢問是否確認
     → 產出技術設計文件 (或整合在規格文件中)
     → 詢問是否確認
     → 產出原型 Demo
```

---

## 📊 效益評估 (Benefits)

### 傳統開發模式 (無流程規範)
```
需求理解錯誤 → 返工 (3 天)
API 設計不一致 → 前後端整合失敗 → 返工 (2 天)
UX 流程不順 → 上線後重新設計 → 返工 (5 天)
總計: 10 天返工成本
```

### 標準流程模式
```
需求規格文件 (1.5 天) → 技術設計文件 (1 天) → 原型 (0.5 天)
前期投入: 3 天
返工成本: 0.5 天 (僅需微調)
總計: 3.5 天 (節省 65% 時間)
```

### AI 輔助流程模式
```
需求規格文件 (30 分鐘) → 技術設計文件 (30 分鐘) → 原型 (40 分鐘)
前期投入: 100 分鐘 (約 1.7 小時)
返工成本: 10 分鐘
總計: 1.8 小時 (節省 97% 時間)
```

---

## 🔄 流程持續改進 (Continuous Improvement)

### 定期回顧
- **每月**: 檢視本月新增功能的流程遵循度
- **每季**: 評估流程是否需要調整
- **每年**: 更新文件範本與最佳實踐

### 改進指標
- **需求變更率**: 開發中的需求變更次數 (目標 < 10%)
- **返工時間**: 因需求或設計問題導致的返工時間 (目標 < 5%)
- **文件完整度**: 新功能的文件覆蓋率 (目標 100%)

---

## 📚 參考資料

- [Agile Software Development](https://agilemanifesto.org/)
- [IEEE Software Requirements Specification](https://standards.ieee.org/standard/830-1998.html)
- [Google Design Sprint](https://www.gv.com/sprint/)

---

## 🚀 新專案啟動檢查清單 (New Project Checklist)

本檢查清單協助您快速啟動新專案,確保遵循標準開發流程。

### Phase 0: 專案初始化 (Project Setup)

#### 📁 目錄結構建立
```bash
project-name/
├── .agent/
│   └── rules/
│       └── ai_collaboration_rules.md    # AI 協作規則
├── doc/
│   ├── DEVELOPMENT_WORKFLOW.md          # 開發流程準則 (複製此檔案)
│   ├── MAP.md                            # 文件地圖
│   ├── requirements/                     # 需求文件目錄
│   │   └── README.md
│   ├── architecture/                     # 架構文件目錄
│   │   └── README.md
│   └── work-records/                     # 工作記錄目錄
│       └── YYYY-MM-DD_log.md
├── demo/                                 # 原型 Demo 目錄
├── src/                                  # 原始碼目錄 (視專案而定)
├── README.md                             # 專案說明
└── .gitignore
```

#### ✅ 初始化檢查項目
- [ ] 建立專案目錄結構
- [ ] 複製 `DEVELOPMENT_WORKFLOW.md` 到新專案
- [ ] 建立 `README.md` (使用下方範本)
- [ ] 建立 `.gitignore` (視技術棧而定)
- [ ] 初始化 Git repository: `git init`
- [ ] 建立初始 commit: `git add . && git commit -m "chore: 初始化專案"`

---

### Phase 1: 需求規劃 (Requirements Planning)

#### 📋 需求收集
- [ ] 與業主/PM 進行需求訪談
- [ ] 記錄原始需求 (可建立 `業主需求.md`)
- [ ] 確認專案目標與範圍
- [ ] 定義目標使用者 (User Personas)
- [ ] 確認非功能性需求 (效能、安全性、相容性)

#### 📝 需求規格文件
- [ ] 建立 `doc/requirements/[project]_spec.md`
- [ ] 使用標準文件標頭格式:
  ```markdown
  # 專案名稱規格書
  
  > **Author**: GeminiCLI Antigravity  
  > **Date**: YYYY-MM-DD
  ```
- [ ] **Part A: 需求定義**
  - [ ] 業務背景與目標
  - [ ] 目標使用者與角色定義
  - [ ] 核心需求清單 (Must Have)
  - [ ] 次要需求清單 (Nice to Have)
  - [ ] 非功能性需求
  - [ ] 驗收標準
- [ ] **Part B: 功能規劃**
  - [ ] 功能模組拆解
  - [ ] 初步 User Stories (高層級)
  - [ ] UI/UX 流程設計
  - [ ] 權限設計
  - [ ] 開發排程 (Phase 劃分)
- [ ] 業主/PM 確認簽核

---

### Phase 2: 技術設計 (Technical Design)

#### 🏗️ 技術棧選擇
- [ ] 確認前端技術 (如: Vue.js, React, Next.js)
- [ ] 確認後端技術 (如: NestJS, Express, Django)
- [ ] 確認資料庫 (如: MySQL, PostgreSQL, MongoDB)
- [ ] 確認部署方式 (如: Docker, Vercel, AWS)

#### 🗄️ 資料庫設計
- [ ] 建立 `doc/architecture/database_design.md`
- [ ] 繪製 ER 圖 (使用 Mermaid 或其他工具)
- [ ] 定義資料表 Schema (欄位、型別、索引、約束)
- [ ] 設計索引策略
- [ ] 撰寫初始化 SQL 腳本

#### 🔌 API 設計
- [ ] 建立 `doc/architecture/api_specification.md`
- [ ] 定義 API 架構 (RESTful / GraphQL / Hybrid)
- [ ] 列出所有 API Endpoints
- [ ] 定義 Request/Response 格式
- [ ] 定義錯誤碼與錯誤處理
- [ ] 設計認證與授權機制

#### 🎨 系統架構
- [ ] 建立 `doc/architecture/system_architecture.md`
- [ ] 繪製系統架構圖
- [ ] 定義前後端元件結構
- [ ] 設計快取策略 (如需要)
- [ ] 設計效能優化方案

---

### Phase 3: 原型開發 (Prototype Development)

#### 🎨 UI/UX 設計
- [ ] 確認設計風格 (色彩、字體、間距)
- [ ] 繪製 Wireframe (低保真)
- [ ] 設計主要頁面 UI (高保真)

#### 💻 原型實作
- [ ] 建立 `demo/[feature].html` 原型檔案
- [ ] 實作核心使用者流程
- [ ] 加入模擬數據
- [ ] 確保響應式設計 (桌面/平板/手機)
- [ ] 測試互動邏輯

#### 🧪 使用者測試
- [ ] 邀請目標使用者測試原型
- [ ] 記錄使用者反饋
- [ ] 調整 UI/UX 設計
- [ ] 補完詳細的 `doc/requirements/user_stories.md`

---

### Phase 4: 正式開發 (Development)

#### 🛠️ 開發環境設定
- [ ] 安裝必要的開發工具
- [ ] 設定 IDE / Editor
- [ ] 設定 Linter / Formatter (ESLint, Prettier)
- [ ] 設定 Git Hooks (如: Husky)

#### 🏗️ 專案架構建立
- [ ] 初始化前端專案 (如: `npm create vite@latest`)
- [ ] 初始化後端專案 (如: `nest new project-name`)
- [ ] 建立資料庫與初始化資料
- [ ] 設定環境變數 (`.env`)

#### 🔄 迭代開發
- [ ] 按照 Phase 排程進行開發
- [ ] 遵循 Git 工作流程 (feature branch)
- [ ] 撰寫單元測試
- [ ] 進行 Code Review
- [ ] 定期更新工作記錄 (`doc/work-records/`)

---

### Phase 5: 測試與部署 (Testing & Deployment)

#### 🧪 測試
- [ ] 單元測試 (Unit Tests)
- [ ] 整合測試 (Integration Tests)
- [ ] E2E 測試 (End-to-End Tests)
- [ ] 使用者驗收測試 (UAT)

#### 🚀 部署
- [ ] 建立 Dockerfile (如需要)
- [ ] 設定 CI/CD Pipeline
- [ ] 部署到測試環境
- [ ] 部署到正式環境
- [ ] 監控與日誌設定

---

## 📄 README.md 範本

```markdown
# 專案名稱

> **Author**: GeminiCLI Antigravity  
> **🗺️ Documentation Map**: 請參閱 **[doc/MAP.md](doc/MAP.md)** 以快速掌握專案文件全貌。  
> **📋 Development Workflow**: 所有新功能開發請遵循 **[開發流程準則](doc/DEVELOPMENT_WORKFLOW.md)**

本專案為 [簡短描述專案目的]。

## 🚀 Demo 快速預覽

- **[功能 A Demo](demo/feature-a.html)** - 功能 A 的互動式原型
- **[功能 B Demo](demo/feature-b.html)** - 功能 B 的互動式原型

## 📊 專案狀態

- ✅ **需求規劃**: 已完成
- ✅ **技術設計**: 已完成
- 🚧 **原型開發**: 進行中
- ⏳ **正式開發**: 待開始

## 技術棧

- **Frontend**: [技術名稱]
- **Backend**: [技術名稱]
- **Database**: [技術名稱]
- **API**: [RESTful / GraphQL]

## 系統文件

### 需求規格
- **[需求規格書](doc/requirements/[project]_spec.md)** - 完整的需求與功能規劃

### 架構設計
- **[系統架構設計](doc/architecture/system_architecture.md)** - 系統架構說明
- **[資料庫設計](doc/architecture/database_design.md)** - 資料庫結構
- **[API 規格](doc/architecture/api_specification.md)** - API 端點定義

## 開發指南

- **[開發流程準則](doc/DEVELOPMENT_WORKFLOW.md)** - ⭐ 必讀!標準開發流程規範

## 快速開始

\`\`\`bash
# 安裝依賴
npm install

# 啟動開發伺服器
npm run dev

# 執行測試
npm test
\`\`\`

## 授權

[授權資訊]
```

---

## 💡 使用建議

### 新專案啟動流程

1. **複製此文件** 到新專案的 `doc/` 目錄
2. **按照檢查清單** 逐步完成每個階段
3. **使用 README 範本** 建立專案說明
4. **遵循文件格式規範** 建立所有文件
5. **定期更新工作記錄** 追蹤進度

### AI 協作模式

當與 AI (如 GeminiCLI) 協作時:
1. **明確指示階段**: 告訴 AI 目前在哪個 Phase
2. **提供檢查清單**: 讓 AI 知道需要完成哪些項目
3. **逐步推進**: 不要跳過階段
4. **人工審核**: AI 產出的文件仍需人工確認

---

**文件結束**

> 如有任何疑問或建議,請聯繫專案負責人。
