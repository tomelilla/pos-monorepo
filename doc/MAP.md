# 🗺️ 專案文件地圖 (Documentation Map)

> **最後更新**: 2025-12-11
> **目的**: 協助專案經理與開發人員快速定位文件，並標示閱讀優先級。這份地圖將專案龐大的文件庫分為三個層級，讓您只需關注當下重要的資訊。

## 🟢 Level 1: 決策核心 (Decision Makers)
**必讀**。定義了產品方向、核心功能與整體架構。若有變更，必須經過審慎評估。

| 文件名稱 | 說明 | 狀態 |
| :--- | :--- | :--- |
| **[核心需求規格書](requirements/pos_requirements.md)** | 定義 POS 核心功能 (商品、客製化選項、訂單、會員、ERP)。 | ✅ **已確認 (Stable)** |
| **[系統架構設計](architecture/system_architecture.md)** | 五層架構、技術選型與系統邊界。 | ✅ **已確認 (Stable)** |
| **[建議補充功能](requirements/suggested_features.md)** | 待討論的進階功能池 (KDS, 報表等)。 | 📝 **規劃中 (Draft)** |
| **[部署模式比較](requirements/pos_deployment_modes.md)** | 分析硬體成本與功能差異 (通用 vs 限定)。 | ✅ **已確認 (Stable)** |

## 🟡 Level 2: 執行細節 (Implementation Specs)
**查閱用**。開發時的詳細依據，通常由技術負責人維護。您只需在我們回報「架構調整」時抽樣檢查。

### 架構與設計 (Architecture)
| 文件名稱 | 說明 | 狀態 |
| :--- | :--- | :--- |
| **[資料庫設計](architecture/database_design.md)** | 完整 ER 圖、Schema 定義、雙 ID 策略。 | 🔄 **隨開發更新** |
| **[API 規格書](architecture/api_specification.md)** | Hybrid (GraphQL + REST) 介面定義。 | 🔄 **隨開發更新** |
| **[多商戶架構指南](architecture/MULTI_TENANT_GUIDE.md)** | SaaS 資料隔離與租戶管理設計。 | ✅ **穩定** |
| **[UID 策略](architecture/uid_strategy.md)** | ULID 與 Auto-increment ID 並存策略。 | ✅ **穩定** |

### 開發指南 (Dev Guides)
| 文件名稱 | 說明 | 狀態 |
| :--- | :--- | :--- |
| **[開發總指南](DEVELOPMENT_GUIDE.md)** | 環境建置、Git 流程、專案結構。 | ✅ **穩定** |
| **[GraphQL 開發指南](GRAPHQL_GUIDE.md)** | 前端查詢與後端 Resolver 實作規範。 | ✅ **穩定** |
| **[多國語系指南](I18N_GUIDE.md)** | i18n 實作與翻譯流程。 | 🚧 **完善中** |
| **[商品翻譯指南](PRODUCT_I18N_GUIDE.md)** | 商品資料的 AI 自動翻譯架構。 | ✅ **穩定** |

## ⚪ Level 3: 紀錄歸檔 (Records & Logs)
**存檔用**。過程紀錄、會議筆記。僅供回溯歷史使用。

- 📂 **[工時與進度紀錄](work-records/)**: 每日工作日誌，紀錄決策過程與耗時。
- 📂 **[業主原始需求](../業主需求.md)**: 原始訪談筆記。
- 📄 **[使用者故事](requirements/user_stories.md)**: 詳細的使用者情境描述 (用作測試案例參考)。

---

## 🛠️ 文件維護規則 (Maintenance Rules)

1. **單一透過性 (Single Source of Truth)**: `Level 1` 文件擁有最高指導原則。程式碼實作與 `Level 2` 文件若有衝突，以 `Level 1` 為準，或需提出修正 `Level 1` 的請求。
2. **Review 策略**:
   - **每週檢查**: 快速掃描 **Level 1** 文件確認方向。
   - **功能驗收時**: 檢查對應功能的 **Level 2** 規格與測試結果。
   - **Level 3** 文件僅作唯讀存檔，不建議回頭修改。
