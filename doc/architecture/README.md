# 系統架構文件

> **Author**: GeminiCLI Antigravity  
> **Last Updated**: 2025-12-10

本目錄包含 POS 系統的架構設計與技術規格文件。

## 📁 文件列表

### 核心架構

- **[system_architecture.md](system_architecture.md)** - 系統架構設計  
  完整的系統架構說明,包含:
  - 🏗️ 五層架構設計 (客戶端、API 閘道、應用服務、資料層、外部服務)
  - 🔄 資料流程與互動模式
  - 🛡️ 安全性設計 (身份驗證、加密、權限控管)
  - 📊 效能優化策略 (快取、資料庫優化、前端優化)
  - 🚀 部署架構建議 (開發/測試/生產環境)
  - 💡 技術選型建議 (Node.js 全端 vs PHP 後端)
  - 🔮 未來擴展性考量 (微服務化、多店支援、大數據分析)

- **[database_design.md](database_design.md)** - 資料庫設計  
  完整的資料庫結構設計,包含:
  - 📐 ER 圖 (實體關聯圖)
  - 🗂️ 20 個資料表詳細結構定義
  - 🔐 索引策略 (主鍵、唯一鍵、外鍵、全文索引)
  - 🔄 資料完整性約束
  - 📊 資料字典
  - 🚀 初始化腳本 (預設角色、管理員、會員等級、系統設定)
  - 🔧 維護建議 (定期維護、效能監控)

- **[api_specification.md](api_specification.md)** - API 規格文件  
  完整的 RESTful API 規格定義,包含:
  - 🌐 通用規範 (Base URL、HTTP 方法、請求/回應格式)
  - 🔐 認證機制 (JWT Token)
  - ❌ 錯誤處理 (狀態碼、錯誤代碼)
  - 📡 7 大模組 API 端點 (認證、商品、訂單、會員、庫存、報表、系統設定)
  - 📊 Webhook 機制 (選配)
  - 🔧 速率限制

- **[uid_strategy.md](uid_strategy.md)** - UID 設計策略  
  雙 ID 策略詳細說明,包含:
  - 🆔 ULID 特性與優勢
  - 🏗️ 實作策略 (資料庫 + API 層級)
  - 💻 程式碼實作範例 (NestJS + TypeORM/Prisma)
  - 🔄 資料遷移策略
  - 🔐 安全性優勢
  - 📝 最佳實踐

- **[sort_order_guide.md](sort_order_guide.md)** - Sort Order 排序處理指南  
  完整的排序欄位處理說明,包含:
  - 📋 設計原則與數值規則
  - 💻 NestJS 完整實作 (Entity, Service, Controller, DTO)
  - 🎨 前端拖曳排序元件 (Vue.js + Quasar)
  - 📊 三種常見使用模式 (固定間隔、連續數字、Lexorank)
  - 🔧 最佳實踐與效能優化
  - 🚨 常見問題解答

### 待建立文件

以下文件將在後續開發階段補充:

- **deployment_guide.md** - 部署指南  
  - 環境需求
  - 安裝步驟
  - 設定檔說明
  - 常見問題排解

- **security_guidelines.md** - 安全性指南  
  - 安全檢查清單
  - 常見漏洞防護
  - 資料保護規範
  - 稽核日誌規範

## 🎨 架構圖資源

架構相關的圖片資源存放於 `../assets/` 目錄:

- `pos_system_architecture.png` - 系統架構圖
- `pos_database_er_diagram.png` - 資料庫 ER 圖

## 📚 相關文件

- [需求規格書](../requirements/pos_requirements.md)
- [建議補充功能](../requirements/suggested_features.md)
- [專案 README](../../README.md)
