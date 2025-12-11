# 報表系統規格書 (Reporting System Specification)

> **Author**: GeminiCLI Antigravity  
> **Date**: 2025-12-11

## 1. 系統概述 (Overview)

報表系統是 POS 系統的核心決策支援模組,旨在為商家提供即時、視覺化的營運數據分析,協助管理者快速掌握營收狀況、商品表現、會員行為與庫存健康度。

### 1.1 核心目標

- **即時性**: 提供當日即時數據更新 (每 5 分鐘刷新)
- **視覺化**: 使用圖表呈現趨勢與佔比,降低數據解讀門檻
- **可操作性**: 支援日期範圍篩選、門市對比、匯出報表
- **多維度**: 涵蓋營收、商品、訂單、會員、庫存等核心面向

### 1.2 使用者角色

| 角色 | 權限範圍 | 主要需求 |
|:---|:---|:---|
| **總店管理者** | 查看所有門市數據、跨店對比 | 集團營收總覽、門市績效排名 |
| **分店店長** | 僅查看所屬門市數據 | 單店營收、商品排行、員工績效 |
| **財務人員** | 查看財務相關報表 | 營收明細、支付方式統計、發票記錄 |
| **庫存管理員** | 查看庫存與原物料報表 | 低庫存警示、原物料用量預測 |

---

## 2. 功能模組設計 (Functional Modules)

### 2.1 營收總覽 (Revenue Overview)

#### 2.1.1 核心指標卡片 (KPI Cards)

顯示當日/本週/本月的關鍵指標:

| 指標 | 計算邏輯 | 顯示格式 |
|:---|:---|:---|
| **總營收** | `SUM(orders.total_amount)` | `NT$ 123,456` + 較昨日增減百分比 |
| **訂單數** | `COUNT(orders.id)` | `1,234 筆` + 較昨日增減 |
| **平均客單價** | `總營收 / 訂單數` | `NT$ 350` |
| **會員消費佔比** | `會員訂單金額 / 總營收` | `65%` |

#### 2.1.2 營收趨勢圖 (Revenue Trend Chart)

- **圖表類型**: 折線圖 (Line Chart)
- **時間維度**: 
  - 今日: 每小時營收 (00:00 - 23:00)
  - 本週: 每日營收 (週一 - 週日)
  - 本月: 每日營收 (1 - 31 日)
  - 自訂區間: 依選擇的日期範圍
- **數據點**: 營收金額、訂單數量 (雙 Y 軸)
- **互動功能**: 
  - Hover 顯示詳細數據
  - 點擊數據點可下鑽至訂單明細

#### 2.1.3 門市對比 (Store Comparison)

- **圖表類型**: 柱狀圖 (Bar Chart)
- **維度**: 各門市營收排名
- **篩選**: 支援按日期範圍、商品類別篩選

---

### 2.2 商品分析 (Product Analytics)

#### 2.2.1 銷售排行榜 (Top Selling Products)

**資料表格**:

| 排名 | 商品名稱 | 銷售數量 | 營收貢獻 | 毛利率 | 趨勢 |
|:---:|:---|---:|---:|---:|:---:|
| 1 | 珍珠奶茶 | 350 杯 | NT$ 35,000 | 68% | ↑ 15% |
| 2 | 黑糖鮮奶 | 280 杯 | NT$ 28,000 | 65% | ↓ 5% |

**互動功能**:
- 支援按「銷量」或「營收」排序
- 點擊商品可查看詳細銷售曲線
- 顯示「較上期」增減趨勢

#### 2.2.2 品類佔比 (Category Distribution)

- **圖表類型**: 圓餅圖 (Pie Chart) 或環形圖 (Doughnut Chart)
- **維度**: 商品類別 (飲料、甜點、周邊商品等)
- **數據**: 各類別營收佔比、銷量佔比

#### 2.2.3 商品組合分析 (Product Mix Analysis)

- **目的**: 分析哪些商品常被一起購買 (購物籃分析)
- **呈現方式**: 關聯矩陣或 Sankey 圖
- **應用**: 推薦套餐組合、交叉銷售策略

---

### 2.3 訂單統計 (Order Analytics)

#### 2.3.1 訂單類型分布

- **維度**: 內用 (Dine-in) / 外帶 (Takeout) / 外送 (Delivery)
- **圖表**: 堆疊柱狀圖 (Stacked Bar Chart)
- **時間軸**: 按小時/日/週顯示各類型訂單量

#### 2.3.2 高峰時段分析 (Peak Hours)

- **圖表類型**: 熱力圖 (Heatmap)
- **維度**: 
  - X 軸: 時段 (00:00 - 23:00)
  - Y 軸: 星期 (週一 - 週日)
  - 顏色深度: 訂單數量
- **應用**: 排班優化、備料規劃

#### 2.3.3 訂單完成效率

| 指標 | 計算邏輯 | 目標值 |
|:---|:---|:---|
| **平均備餐時間** | `AVG(order_items.completed_at - orders.created_at)` | < 8 分鐘 |
| **訂單取消率** | `取消訂單數 / 總訂單數` | < 2% |
| **顧客等待時間** | `AVG(orders.picked_up_at - orders.created_at)` | < 15 分鐘 |

---

### 2.4 會員分析 (Member Analytics)

#### 2.4.1 會員消費排行 (Top Spenders)

**資料表格**:

| 排名 | 會員姓名 | 會員等級 | 累計消費 | 訂單數 | 平均客單價 |
|:---:|:---|:---:|---:|---:|---:|
| 1 | 王小明 | 💎 VIP | NT$ 25,000 | 85 | NT$ 294 |
| 2 | 李小華 | 🥇 金卡 | NT$ 18,500 | 62 | NT$ 298 |

#### 2.4.2 會員等級分布

- **圖表**: 圓餅圖
- **維度**: 一般會員 / 銀卡 / 金卡 / VIP
- **數據**: 各等級人數、消費佔比

#### 2.4.3 會員成長趨勢

- **圖表**: 折線圖
- **數據**: 新增會員數、活躍會員數 (30 天內有消費)
- **時間軸**: 按月顯示

#### 2.4.4 點數使用分析

| 指標 | 數值 |
|:---|---:|
| **累計發放點數** | 1,250,000 點 |
| **已使用點數** | 850,000 點 (68%) |
| **點數負債** | NT$ 40,000 (未使用點數價值) |

---

### 2.5 庫存警示 (Inventory Alerts)

#### 2.5.1 低庫存商品列表

**資料表格**:

| 商品/原物料 | 當前庫存 | 安全庫存 | 預估可用天數 | 狀態 |
|:---|---:|---:|---:|:---:|
| 珍珠 | 5 kg | 10 kg | 2 天 | 🔴 緊急 |
| 鮮奶 | 15 L | 20 L | 3 天 | 🟡 注意 |
| 茶葉 (烏龍) | 8 kg | 5 kg | 7 天 | 🟢 正常 |

**警示規則**:
- 🔴 **緊急**: 低於安全庫存 50%
- 🟡 **注意**: 低於安全庫存 80%
- 🟢 **正常**: 高於安全庫存

#### 2.5.2 原物料用量預測

- **圖表**: 折線圖 + 預測線 (虛線)
- **演算法**: 基於過去 30 天平均用量 + 季節性調整
- **應用**: 自動生成採購建議

#### 2.5.3 庫存週轉率

| 指標 | 計算邏輯 | 目標值 |
|:---|:---|:---|
| **庫存週轉率** | `銷售成本 / 平均庫存價值` | > 12 次/年 |
| **平均庫存天數** | `365 / 庫存週轉率` | < 30 天 |

---

### 2.6 支付方式分析 (Payment Analytics)

#### 2.6.1 支付方式佔比

- **圖表**: 環形圖
- **維度**: 現金 / 信用卡 / 行動支付 (LINE Pay, Apple Pay) / 會員點數
- **數據**: 各支付方式的訂單數、金額佔比

#### 2.6.2 支付趨勢

- **目的**: 觀察消費者支付習慣變化
- **圖表**: 堆疊面積圖 (Stacked Area Chart)
- **時間軸**: 按月顯示各支付方式佔比變化

---

## 3. 技術架構 (Technical Architecture)

### 3.1 前端技術棧

| 技術 | 用途 | 選型理由 |
|:---|:---|:---|
| **Chart.js** | 基礎圖表庫 | 輕量、易用、支援響應式 |
| **ECharts** | 進階圖表 (熱力圖、Sankey) | 功能強大、視覺效果佳 |
| **Vue.js 3** | 框架 | 響應式數據綁定、元件化 |
| **Quasar** | UI 框架 | 內建 Grid 系統、響應式元件 |
| **Day.js** | 日期處理 | 輕量替代 Moment.js |

### 3.2 後端 API 設計

#### 3.2.1 RESTful Endpoints

```
GET /api/reports/revenue/overview
  Query: ?start_date=2025-12-01&end_date=2025-12-11&store_id=1
  Response: { today, week, month, trend_data }

GET /api/reports/products/top-selling
  Query: ?limit=20&sort_by=revenue&period=week
  Response: [{ product_id, name, quantity, revenue, margin }]

GET /api/reports/orders/peak-hours
  Query: ?date_range=last_30_days
  Response: { heatmap_data: [[hour, day, count]] }

GET /api/reports/members/top-spenders
  Query: ?limit=50&period=month
  Response: [{ member_id, name, tier, total_spent }]

GET /api/reports/inventory/alerts
  Response: [{ item_id, name, current_stock, safe_stock, status }]

GET /api/reports/payments/distribution
  Query: ?period=month
  Response: { cash, credit_card, mobile_pay, points }
```

#### 3.2.2 GraphQL Schema (選配)

```graphql
type RevenueOverview {
  today: RevenueMetrics!
  week: RevenueMetrics!
  month: RevenueMetrics!
  trendData: [TrendPoint!]!
}

type RevenueMetrics {
  totalRevenue: Float!
  orderCount: Int!
  avgOrderValue: Float!
  memberRatio: Float!
  changePercent: Float!
}

type TrendPoint {
  timestamp: DateTime!
  revenue: Float!
  orderCount: Int!
}

type Query {
  revenueOverview(
    startDate: DateTime!
    endDate: DateTime!
    storeId: ID
  ): RevenueOverview!
  
  topSellingProducts(
    limit: Int = 20
    sortBy: ProductSortBy!
    period: Period!
  ): [ProductSales!]!
}
```

### 3.3 資料庫查詢優化

#### 3.3.1 索引策略

```sql
-- 營收查詢優化
CREATE INDEX idx_orders_created_store ON orders(created_at, store_id, status);
CREATE INDEX idx_orders_member ON orders(member_id, created_at);

-- 商品銷售分析
CREATE INDEX idx_order_items_product ON order_items(product_id, created_at);

-- 會員分析
CREATE INDEX idx_members_tier_created ON members(tier, created_at);
```

#### 3.3.2 快取策略

| 報表類型 | 快取時間 | 更新機制 |
|:---|:---|:---|
| **即時數據** (今日營收) | 5 分鐘 | Redis TTL |
| **歷史數據** (上月報表) | 24 小時 | 每日凌晨 2:00 更新 |
| **統計數據** (會員排行) | 1 小時 | 定時任務 |

#### 3.3.3 聚合表設計

為提升查詢效能,建立預聚合表:

```sql
-- 每日營收彙總表
CREATE TABLE daily_revenue_summary (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  date DATE NOT NULL,
  store_id BIGINT NOT NULL,
  total_revenue DECIMAL(10,2),
  order_count INT,
  member_order_count INT,
  avg_order_value DECIMAL(10,2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE KEY uk_date_store (date, store_id)
);

-- 商品銷售彙總表
CREATE TABLE product_sales_summary (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  date DATE NOT NULL,
  product_id BIGINT NOT NULL,
  quantity_sold INT,
  revenue DECIMAL(10,2),
  cost DECIMAL(10,2),
  margin DECIMAL(10,2),
  UNIQUE KEY uk_date_product (date, product_id)
);
```

---

## 4. UI/UX 設計規範

### 4.1 佈局結構

```
┌─────────────────────────────────────────────────┐
│ Header: 報表系統 | 日期選擇器 | 門市選擇 | 匯出  │
├─────────────────────────────────────────────────┤
│ Sidebar:                │ Main Content:         │
│ - 營收總覽              │ ┌───────────────────┐ │
│ - 商品分析              │ │ KPI Cards (4格)   │ │
│ - 訂單統計              │ └───────────────────┘ │
│ - 會員分析              │ ┌───────────────────┐ │
│ - 庫存警示              │ │ 營收趨勢圖        │ │
│ - 支付方式              │ │ (Chart.js)        │ │
│                         │ └───────────────────┘ │
│                         │ ┌─────────┬─────────┐ │
│                         │ │商品排行 │品類佔比 │ │
│                         │ └─────────┴─────────┘ │
└─────────────────────────────────────────────────┘
```

### 4.2 色彩系統

| 用途 | 顏色 | Hex Code |
|:---|:---|:---|
| **主色調** | 深藍 | `#1e3a8a` |
| **成功/增長** | 綠色 | `#10b981` |
| **警告** | 黃色 | `#f59e0b` |
| **危險/下降** | 紅色 | `#ef4444` |
| **中性** | 灰色 | `#6b7280` |
| **背景** | 淺灰 | `#f9fafb` |

### 4.3 響應式設計

| 裝置 | 斷點 | 佈局調整 |
|:---|:---|:---|
| **桌面** | ≥ 1280px | 側邊欄 + 主內容 (雙欄) |
| **平板** | 768px - 1279px | 可收合側邊欄 |
| **手機** | < 768px | 單欄佈局,圖表垂直堆疊 |

### 4.4 互動設計

- **Loading 狀態**: 骨架屏 (Skeleton Screen) 而非 Spinner
- **空狀態**: 顯示友善提示與操作建議
- **錯誤處理**: Toast 通知 + 重試按鈕
- **數據更新**: 右上角顯示「最後更新時間」+ 手動刷新按鈕

---

## 5. 資料匯出功能

### 5.1 支援格式

| 格式 | 用途 | 實作方式 |
|:---|:---|:---|
| **Excel (.xlsx)** | 詳細數據分析 | SheetJS (xlsx) |
| **PDF** | 列印報表 | jsPDF + html2canvas |
| **CSV** | 資料匯入其他系統 | 原生 Blob API |
| **圖片 (.png)** | 分享圖表 | Chart.js toBase64Image() |

### 5.2 匯出內容

- **完整報表**: 包含所有圖表與數據表格
- **單一圖表**: 支援右鍵匯出個別圖表
- **自訂範圍**: 使用者可選擇要匯出的日期範圍與模組

---

## 6. 權限控制

### 6.1 角色權限矩陣

| 功能模組 | 總店管理者 | 分店店長 | 財務人員 | 庫存管理員 |
|:---|:---:|:---:|:---:|:---:|
| 營收總覽 | ✅ 全部門市 | ✅ 所屬門市 | ✅ 全部門市 | ❌ |
| 商品分析 | ✅ | ✅ | ✅ | ✅ |
| 訂單統計 | ✅ | ✅ | ✅ | ❌ |
| 會員分析 | ✅ | ✅ | ❌ | ❌ |
| 庫存警示 | ✅ | ✅ | ❌ | ✅ |
| 支付方式 | ✅ | ✅ | ✅ | ❌ |
| 匯出報表 | ✅ | ✅ | ✅ | ⚠️ 僅庫存 |

### 6.2 資料隔離

- **多商戶模式**: 使用 `tenant_id` 過濾數據
- **門市隔離**: 使用 `store_id` 限制查詢範圍
- **API 層驗證**: 每個請求驗證 JWT Token 中的角色與門市權限

---

## 7. 效能指標

### 7.1 載入時間目標

| 報表類型 | 目標載入時間 | 優化策略 |
|:---|:---|:---|
| **即時數據** (今日營收) | < 500ms | Redis 快取 + 聚合表 |
| **歷史數據** (上月報表) | < 1s | 預計算 + CDN |
| **複雜圖表** (熱力圖) | < 2s | 分頁載入 + 虛擬滾動 |

### 7.2 資料量估算

假設單店每日 500 筆訂單:

| 資料表 | 每日新增 | 每月累積 | 查詢策略 |
|:---|---:|---:|:---|
| `orders` | 500 筆 | 15,000 筆 | 分區表 (按月) |
| `order_items` | 1,500 筆 | 45,000 筆 | 索引優化 |
| `daily_revenue_summary` | 1 筆 | 30 筆 | 直接查詢 |

---

## 8. 開發排程

### 8.1 Phase 1: 核心報表 (Week 1-2)

- [ ] 營收總覽 (KPI Cards + 趨勢圖)
- [ ] 商品銷售排行
- [ ] 訂單類型分布
- [ ] 基礎 UI 框架 (Header, Sidebar, Grid)

### 8.2 Phase 2: 進階分析 (Week 3-4)

- [ ] 會員分析模組
- [ ] 庫存警示系統
- [ ] 高峰時段熱力圖
- [ ] 支付方式統計

### 8.3 Phase 3: 優化與整合 (Week 5-6)

- [ ] 資料匯出功能 (Excel, PDF, CSV)
- [ ] 權限控制整合
- [ ] 效能優化 (快取、聚合表)
- [ ] 響應式設計調整

### 8.4 Phase 4: 測試與上線 (Week 7-8)

- [ ] 單元測試 (Jest)
- [ ] E2E 測試 (Playwright)
- [ ] 壓力測試 (k6)
- [ ] 使用者驗收測試 (UAT)

---

## 9. 未來擴充方向

### 9.1 AI 智能分析

- **銷售預測**: 使用機器學習預測未來 7 天營收
- **異常檢測**: 自動識別營收異常波動並發送警報
- **推薦系統**: 基於銷售數據推薦最佳套餐組合

### 9.2 行動端 App

- **管理者 Dashboard**: 隨時查看關鍵指標
- **推播通知**: 低庫存警示、營收達標通知
- **語音查詢**: "今天營收多少?" → Siri/Google Assistant 整合

### 9.3 第三方整合

- **Google Analytics**: 整合線上訂單數據
- **會計系統**: 自動產生財務報表
- **ERP 系統**: 庫存與採購自動化

---

## 10. 參考資料

### 10.1 設計靈感

- **Shopify Analytics**: 電商報表最佳實踐
- **Square Dashboard**: POS 系統報表標竿
- **Google Analytics**: 數據視覺化典範

### 10.2 技術文件

- [Chart.js Documentation](https://www.chartjs.org/docs/)
- [Apache ECharts Examples](https://echarts.apache.org/examples/)
- [Vue.js Best Practices](https://vuejs.org/guide/best-practices/)

---

## 附錄 A: 資料字典

### A.1 營收相關欄位

| 欄位名稱 | 資料型別 | 說明 | 範例 |
|:---|:---|:---|:---|
| `total_revenue` | DECIMAL(10,2) | 總營收 (含稅) | 123456.78 |
| `net_revenue` | DECIMAL(10,2) | 淨營收 (扣除折扣) | 120000.00 |
| `tax_amount` | DECIMAL(10,2) | 營業稅 | 5880.00 |
| `discount_amount` | DECIMAL(10,2) | 折扣金額 | 3456.78 |

### A.2 訂單狀態定義

| 狀態碼 | 狀態名稱 | 說明 |
|:---|:---|:---|
| `pending` | 待處理 | 訂單已建立,尚未開始製作 |
| `preparing` | 製作中 | 廚房正在製作 |
| `ready` | 待取餐 | 已完成,等待顧客取餐 |
| `completed` | 已完成 | 顧客已取餐 |
| `cancelled` | 已取消 | 訂單已取消 |

---

**文件結束**

> 如有任何疑問或需要補充說明,請聯繫專案負責人。
