# POS 系統資料庫設計

> **Author**: GeminiCLI Antigravity  
> **Date**: 2025-12-10  
> **Version**: 2.0  
> **Database**: MySQL 8.0+

本文檔定義 POS 系統的完整資料庫結構設計,包含 27 個資料表,支援多商戶架構、總店分店管理與完整多國語系。

## 📐 ER 圖 (Entity-Relationship Diagram)

```mermaid
erDiagram
    %% --- 商品與規格模組 (Product & Variants) ---
    PRODUCTS ||--|{ PRODUCT_VARIANTS : has
    PRODUCTS {
        int id PK
        string name "商品名稱"
        string type "類型 (retail/fnb)"
        string category "分類"
        string status "狀態 (active/inactive/out_of_stock)"
        datetime created_at
    }
    
    PRODUCT_VARIANTS {
        int id PK
        int product_id FK
        string sku "條碼/SKU"
        string spec_name "規格名稱 (如: 紅色/大杯)"
        decimal price "售價"
        int stock_quantity "成品庫存 (零售用)"
    }

    %% --- 客製化選項模組 (F&B Customization) ---
    PRODUCTS ||--|{ OPTION_GROUPS : has
    OPTION_GROUPS ||--|{ OPTION_CHOICES : contains
    
    OPTION_GROUPS {
        int id PK
        int product_id FK
        string name "群組名稱 (如: 甜度、冰塊)"
        boolean is_required "是否必選"
    }

    OPTION_CHOICES {
        int id PK
        int group_id FK
        string name "選項名稱 (如: 半糖)"
        decimal extra_price "加價金額"
    }

    %% --- ERP 原物料與配方 (ERP & Inventory) ---
    MATERIALS {
        int id PK
        string name "原物料名稱 (如: 咖啡豆)"
        string unit "庫存單位 (g, ml)"
        decimal cost_per_unit "單位成本"
        int current_stock "當前庫存量"
        int safety_stock "安全庫存水位"
    }

    %% 配方表 (BOM): 連結 商品變體 與 原物料
    PRODUCT_VARIANTS ||--|{ RECIPES : uses
    MATERIALS ||--|{ RECIPES : part_of
    
    RECIPES {
        int id PK
        int variant_id FK
        int material_id FK
        decimal quantity "消耗數量"
    }

    %% --- 訂單與交易 (Orders & Sales) ---
    ORDERS ||--|{ ORDER_ITEMS : contains
    ORDER_ITEMS ||--|{ ORDER_ITEM_OPTIONS : has
    
    ORDERS {
        int id PK
        string order_number "訂單編號"
        datetime order_time
        string type "類型 (內用/外帶)"
        decimal total_amount "總金額"
        string status "狀態 (pending/paid/cancelled)"
        int member_id FK "會員ID (可選)"
    }

    ORDER_ITEMS {
        int id PK
        int order_id FK
        int variant_id FK "購買的商品規格"
        int quantity "數量"
        decimal unit_price "結帳當下單價"
    }
    
    ORDER_ITEM_OPTIONS {
        int id PK
        int order_item_id FK
        string choice_name "選擇的客製選項 (如: 半糖)"
        decimal extra_price
    }

    %% --- 會員模組 (Members) ---
    MEMBERS ||--o{ ORDERS : places
    MEMBERS {
        int id PK
        string phone "手機號碼"
        string name
        int points "點數"
        string level "等級"
    }
```

**圖表說明**:
- 📊 **24 個資料表**,分為 7 大功能群組
- 🌍 **4 個翻譯表**:支援商品、變體、客製化選項的多國語系
- 🔑 **雙 ID 策略**: 內部 `id` (INT) + 外部 `uid` (ULID)
- 🔗 **完整關聯**: 包含所有外鍵關係與資料完整性約束
- 🎨 **色彩分組**: 不同功能群組使用不同顏色標示

## 🆔 UID 設計策略

為兼顧**隱私性**與**效能**,本系統採用**雙 ID 策略**:

- **內部 ID** (`id`): `INT UNSIGNED AUTO_INCREMENT` - 用於資料庫內部關聯與 JOIN,確保最佳效能
- **外部 UID** (`uid`): `CHAR(26) ULID` - 用於 API 對外公開,保護隱私,防止資訊洩漏

### ULID 特性

- **長度**: 26 字元 (比 UUID 的 36 字元更短)
- **格式**: `01HGW5N8Y3KQJXR4M7VWXYZ123`
- **可排序**: 依時間排序 (前 10 碼為時間戳)
- **唯一性**: 128-bit 隨機性
- **URL 安全**: 使用 Crockford's Base32 編碼

### 使用原則

- **API 層級**: 所有對外 API 使用 `uid` 作為資源識別
- **資料庫層級**: 外鍵關聯使用 `id` 以確保 JOIN 效能
- **查詢流程**: API 先透過 `uid` 查詢取得 `id`,再進行複雜 JOIN 查詢

詳細說明請參閱: [UID 設計策略文件](uid_strategy.md)

## 🗂️ 資料表總覽

資料庫共包含 **20 個資料表**,分為 5 大功能群組:

| 群組 | 資料表數量 | 說明 |
|------|-----------|------|
| 商品管理 | 4 | categories, products, product_variants, product_customizations |
| 訂單管理 | 4 | orders, order_items, order_customizations, payments |
| 會員管理 | 3 | members, member_levels, member_transactions |
| 庫存管理 | 3 | inventory_items, inventory_transactions, recipes |
| 系統管理 | 4 | users, roles, settings, audit_logs |
| 其他 | 2 | combos, combo_items |

---

## 📦 資料表詳細設計

### 1. 系統設定群組

#### 1.1 locales (語言設定表)

系統支援的語言設定。

```sql
CREATE TABLE locales (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '語言 ID',
    code VARCHAR(10) UNIQUE NOT NULL COMMENT '語言代碼 (如: zh-TW, en-US, ja-JP)',
    name VARCHAR(50) NOT NULL COMMENT '語言名稱 (英文)',
    native_name VARCHAR(50) NOT NULL COMMENT '原生名稱',
    flag_emoji VARCHAR(10) NULL COMMENT '旗幟 emoji',
    is_default BOOLEAN DEFAULT FALSE COMMENT '是否為預設語言',
    is_active BOOLEAN DEFAULT TRUE COMMENT '是否啟用',
    sort_order INT DEFAULT 0 COMMENT '排序順序',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    INDEX idx_code (code),
    INDEX idx_is_active (is_active),
    INDEX idx_sort_order (sort_order)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='語言設定表';
```

**欄位說明:**
- `code`: 語言代碼,遵循 BCP 47 標準 (如: zh-TW, en-US, ja-JP)
- `name`: 英文名稱 (如: Traditional Chinese, English)
- `native_name`: 原生名稱 (如: 繁體中文, English, 日本語)
- `flag_emoji`: 旗幟 emoji,用於 UI 顯示
- `is_default`: 系統預設語言,只能有一個為 TRUE
- `is_active`: 控制語言是否啟用,可透過後台動態管理

---

### 2. 商品管理群組

#### 2.1 categories (商品分類)

商品分類表,支援多層級分類結構。

```sql
CREATE TABLE categories (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '分類 ID (內部使用)',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '分類唯一識別碼 (ULID, 對外使用)',
    parent_id INT UNSIGNED NULL COMMENT '父分類 ID (NULL 表示根分類)',
    name VARCHAR(100) NOT NULL COMMENT '分類名稱',
    description TEXT NULL COMMENT '分類描述',
    image VARCHAR(255) NULL COMMENT '分類圖片路徑',
    sort_order INT DEFAULT 0 COMMENT '排序順序',
    status ENUM('active', 'inactive') DEFAULT 'active' COMMENT '狀態',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    INDEX idx_uid (uid),
    INDEX idx_parent_id (parent_id),
    INDEX idx_status (status),
    INDEX idx_sort_order (sort_order),
    FOREIGN KEY (parent_id) REFERENCES categories(id) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商品分類表';
```

**欄位說明:**
- `parent_id`: 支援樹狀分類結構 (如: 飲料 → 咖啡 → 拿鐵)
- `sort_order`: 用於前端顯示排序
- `status`: 可停用分類而不刪除資料

---

#### 2.2 products (商品主檔)

商品基本資料表。

```sql
CREATE TABLE products (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '商品 ID (內部使用)',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '商品唯一識別碼 (ULID, 對外使用)',
    category_id INT UNSIGNED NOT NULL COMMENT '分類 ID',
    type ENUM('retail', 'fnb') DEFAULT 'fnb' COMMENT '商品類型 (retail: 零售成品, fnb: 餐飲製程)',
    sku VARCHAR(50) UNIQUE NULL COMMENT '商品編號 (Stock Keeping Unit)',
    name VARCHAR(200) NOT NULL COMMENT '商品名稱 (預設語言: 繁中)',
    description TEXT NULL COMMENT '商品描述 (預設語言: 繁中)',
    base_price DECIMAL(10, 2) NOT NULL COMMENT '基礎價格',
    image VARCHAR(255) NULL COMMENT '商品圖片路徑',
    is_available BOOLEAN DEFAULT TRUE COMMENT '是否可販售',
    is_featured BOOLEAN DEFAULT FALSE COMMENT '是否為推薦商品',
    preparation_time INT DEFAULT 0 COMMENT '預估製作時間 (分鐘)',
    calories INT NULL COMMENT '熱量 (卡路里)',
    allergens VARCHAR(255) NULL COMMENT '過敏原資訊',
    tags JSON NULL COMMENT '標籤 (如: ["素食", "辣", "新品"])',
    status ENUM('active', 'inactive', 'out_of_stock', 'discontinued') DEFAULT 'active' COMMENT '狀態',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    INDEX idx_uid (uid),
    INDEX idx_category_id (category_id),
    INDEX idx_sku (sku),
    INDEX idx_status (status),
    INDEX idx_is_available (is_available),
    FULLTEXT idx_name_description (name, description),
    FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商品主檔';
```

#### 2.3 商品多國語系翻譯表 (product_translations)

儲存商品的多國語系翻譯內容。

```sql
CREATE TABLE product_translations (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '翻譯 ID',
    product_id INT UNSIGNED NOT NULL COMMENT '商品 ID',
    locale VARCHAR(10) NOT NULL COMMENT '語言代碼 (如: en-US, ja-JP)',
    name VARCHAR(200) NOT NULL COMMENT '商品名稱 (翻譯)',
    description TEXT NULL COMMENT '商品描述 (翻譯)',
    allergens VARCHAR(255) NULL COMMENT '過敏原資訊 (翻譯)',
    translation_source ENUM('manual', 'ai', 'imported') DEFAULT 'manual' COMMENT '翻譯來源',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    UNIQUE KEY uk_product_locale (product_id, locale),
    INDEX idx_locale (locale),
    INDEX idx_translation_source (translation_source),
    FULLTEXT idx_name_description (name, description),
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    FOREIGN KEY (locale) REFERENCES locales(code) ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商品多國語系翻譯';
```

**欄位說明:**
- `locale`: 語言代碼,關聯到 `locales.code`
- `translation_source`: 
  - `manual`: 手動輸入 (優先級最高)
  - `ai`: AI 自動翻譯
  - `imported`: 從外部匯入
- **外鍵約束**:
  - `product_id → products.id`: 商品刪除時,翻譯也刪除 (CASCADE)
  - `locale → locales.code`: 語言代碼更新時,翻譯也更新 (UPDATE CASCADE)

**欄位說明:**
- `base_price`: 基礎價格,實際售價可能因變體而調整
- `tags`: 使用 JSON 儲存彈性標籤 (MySQL 8.0+ 支援 JSON 查詢)
- `status`: `discontinued` 表示停售但保留歷史資料

---

#### 1.3 product_variants (商品變體)

商品規格變體 (如: 大杯/中杯, 粗麵/細麵)。

```sql
CREATE TABLE product_variants (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '變體 ID (內部使用)',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '變體唯一識別碼 (ULID, 對外使用)',
    product_id INT UNSIGNED NOT NULL COMMENT '商品 ID',
    sku VARCHAR(50) UNIQUE NULL COMMENT '變體專屬 SKU (零售業用)',
    name VARCHAR(100) NOT NULL COMMENT '變體名稱 (如: 大杯, 粗麵, 紅色)',
    price_adjustment DECIMAL(10, 2) DEFAULT 0.00 COMMENT '價格調整',
    stock_quantity INT DEFAULT 0 COMMENT '成品庫存量 (零售業用)',
    is_default BOOLEAN DEFAULT FALSE COMMENT '是否為預設選項',
    sort_order INT DEFAULT 0 COMMENT '排序順序',
    status ENUM('active', 'inactive', 'out_of_stock') DEFAULT 'active' COMMENT '狀態',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    INDEX idx_uid (uid),
    INDEX idx_product_id (product_id),
    INDEX idx_sku (sku),
    INDEX idx_status (status),
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商品變體表';
```

**範例資料 (Hybrid Model):**
- **餐飲業 (F&B)**: `type=fnb`, `stock_quantity` 忽略 (看 Recipe)
  - 拿鐵 (中杯): `name='Medium'`, `price_adjustment=0`
  - 拿鐵 (大杯): `name='Large'`, `price_adjustment=20`
- **零售業 (Retail)**: `type=retail`, `stock_quantity` 使用中
  - 公仔 (紅色): `sku='TOY-RED'`, `stock_quantity=50`
  - 公仔 (藍色): `sku='TOY-BLUE'`, `stock_quantity=20`

---

#### 2.5 商品變體翻譯表 (product_variant_translations)

儲存商品變體的多國語系翻譯。

```sql
CREATE TABLE product_variant_translations (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '翻譯 ID',
    variant_id INT UNSIGNED NOT NULL COMMENT '變體 ID',
    locale VARCHAR(10) NOT NULL COMMENT '語言代碼',
    name VARCHAR(100) NOT NULL COMMENT '變體名稱 (翻譯)',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    UNIQUE KEY uk_variant_locale (variant_id, locale),
    INDEX idx_locale (locale),
    FOREIGN KEY (variant_id) REFERENCES product_variants(id) ON DELETE CASCADE,
    FOREIGN KEY (locale) REFERENCES locales(code) ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商品變體翻譯';
```

**範例資料:**
```
variant_id=1 (中杯), locale='en-US', name='Medium'
variant_id=2 (大杯), locale='en-US', name='Large'
variant_id=1 (中杯), locale='ja-JP', name='Mサイズ'
```

---

#### 2.6 product_customizations (商品客製化選項)

商品客製化設定 (如: 甜度、冰塊、奶量)。

```sql
CREATE TABLE product_customizations (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '客製化 ID',
    product_id INT UNSIGNED NOT NULL COMMENT '商品 ID',
    customization_type ENUM('sugar', 'ice', 'milk', 'temperature', 'spice', 'other') NOT NULL COMMENT '客製化類型',
    name VARCHAR(100) NOT NULL COMMENT '客製化名稱 (如: 甜度, 辣度) - 預設語言',
    options JSON NOT NULL COMMENT '選項清單 (如: ["無糖", "微糖", "半糖"]) - 預設語言',
    default_value VARCHAR(50) NULL COMMENT '預設值',
    is_required BOOLEAN DEFAULT FALSE COMMENT '是否必選',
    sort_order INT DEFAULT 0 COMMENT '排序順序',
    option_template_id INT UNSIGNED NULL COMMENT '引用全域範本 ID (若有值則優先使用範本設定)',
    status ENUM('active', 'inactive') DEFAULT 'active' COMMENT '狀態',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    INDEX idx_product_id (product_id),
    INDEX idx_customization_type (customization_type),
    INDEX idx_template_id (option_template_id),
    INDEX idx_status (status),
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    FOREIGN KEY (option_template_id) REFERENCES option_templates(id) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商品客製化選項表';
```

**範例資料 (JSON):**
```json
{
  "product_id": 5,
  "customization_type": "sugar",
  "name": "甜度",
  "options": ["無糖", "微糖", "半糖", "少糖", "全糖"],
  "default_value": "半糖"
}
```

---

#### 2.7 商品客製化翻譯表 (product_customization_translations)

儲存商品客製化選項的多國語系翻譯。

```sql
CREATE TABLE product_customization_translations (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '翻譯 ID',
    customization_id INT UNSIGNED NOT NULL COMMENT '客製化 ID',
    locale VARCHAR(10) NOT NULL COMMENT '語言代碼',
    name VARCHAR(100) NOT NULL COMMENT '客製化名稱 (翻譯)',
    options JSON NOT NULL COMMENT '選項清單 (翻譯)',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    UNIQUE KEY uk_customization_locale (customization_id, locale),
    INDEX idx_locale (locale),
    FOREIGN KEY (customization_id) REFERENCES product_customizations(id) ON DELETE CASCADE,
    FOREIGN KEY (locale) REFERENCES locales(code) ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商品客製化翻譯';
```

**範例資料:**
```json
{
  "customization_id": 1,
  "locale": "ja-JP",
  "name": "甘さ",
  "options": ["無糖", "微糖", "半分", "少なめ", "普通"]
}
```

---

#### 2.8 option_templates (全域選項範本)

全域管理的客製化選項範本 (如: 標準甜度、標準冰塊)。

```sql
CREATE TABLE option_templates (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '範本 ID',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '範本唯一識別碼',
    name VARCHAR(100) NOT NULL COMMENT '範本名稱 (後台管理用)',
    customization_type ENUM('sugar', 'ice', 'milk', 'temperature', 'spice', 'other') NOT NULL COMMENT '客製化類型',
    options_config JSON NOT NULL COMMENT '選項配置 (包含選項名稱與加價規則)',
    is_active BOOLEAN DEFAULT TRUE COMMENT '是否啟用',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_uid (uid),
    INDEX idx_type (customization_type)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='全域選項範本';
```

**options_config JSON 範例:**
```json
[
  {"name": "無糖", "price": 0, "is_default": false},
  {"name": "半糖", "price": 0, "is_default": true},
  {"name": "全糖", "price": 0, "is_default": false}
]
```

#### 2.9 option_template_translations (全域選項範本翻譯)

```sql
CREATE TABLE option_template_translations (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    template_id INT UNSIGNED NOT NULL,
    locale VARCHAR(10) NOT NULL,
    options_config_translated JSON NOT NULL COMMENT '翻譯後的選項名稱',
    
    UNIQUE KEY uk_template_locale (template_id, locale),
    FOREIGN KEY (template_id) REFERENCES option_templates(id) ON DELETE CASCADE,
    FOREIGN KEY (locale) REFERENCES locales(code) ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='選項範本翻譯';
```

---

### 2. 套餐管理 (Combo Management)

#### 2.1 combos (套餐主檔)

```sql
CREATE TABLE combos (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '套餐 ID (內部使用)',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '套餐唯一識別碼 (ULID, 對外使用)',
    name VARCHAR(200) NOT NULL COMMENT '套餐名稱',
    description TEXT NULL COMMENT '套餐描述',
    image VARCHAR(255) NULL COMMENT '套餐圖片',
    original_price DECIMAL(10, 2) NOT NULL COMMENT '原價 (各商品價格總和)',
    combo_price DECIMAL(10, 2) NOT NULL COMMENT '套餐價',
    discount_rate DECIMAL(5, 2) NULL COMMENT '折扣率 (如: 0.85 表示 85 折)',
    is_available BOOLEAN DEFAULT TRUE COMMENT '是否可販售',
    valid_from DATETIME NULL COMMENT '有效起始時間',
    valid_until DATETIME NULL COMMENT '有效結束時間',
    status ENUM('active', 'inactive') DEFAULT 'active' COMMENT '狀態',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    INDEX idx_uid (uid),
    INDEX idx_status (status),
    INDEX idx_is_available (is_available),
    INDEX idx_valid_period (valid_from, valid_until)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='套餐主檔';
```

---

#### 2.2 combo_items (套餐項目)

```sql
CREATE TABLE combo_items (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '套餐項目 ID',
    combo_id INT UNSIGNED NOT NULL COMMENT '套餐 ID',
    product_id INT UNSIGNED NOT NULL COMMENT '商品 ID',
    quantity INT DEFAULT 1 COMMENT '數量',
    is_optional BOOLEAN DEFAULT FALSE COMMENT '是否為可選項',
    sort_order INT DEFAULT 0 COMMENT '排序順序',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    
    INDEX idx_combo_id (combo_id),
    INDEX idx_product_id (product_id),
    FOREIGN KEY (combo_id) REFERENCES combos(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='套餐項目表';
```

---

### 3. 訂單管理 (Order Management)

#### 3.1 orders (訂單主檔)

```sql
CREATE TABLE orders (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '訂單 ID (內部使用)',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '訂單唯一識別碼 (ULID, 對外使用)',
    order_number VARCHAR(50) UNIQUE NOT NULL COMMENT '訂單編號 (如: POS20251210001)',
    order_type ENUM('dine_in', 'takeout', 'delivery', 'kiosk') NOT NULL COMMENT '訂單類型',
    table_number VARCHAR(20) NULL COMMENT '桌號 (內用時使用)',
    customer_name VARCHAR(100) NULL COMMENT '客戶姓名',
    customer_phone VARCHAR(20) NULL COMMENT '客戶電話',
    member_id INT UNSIGNED NULL COMMENT '會員 ID (若為會員)',
    user_id INT UNSIGNED NOT NULL COMMENT '操作員 ID',
    
    subtotal DECIMAL(10, 2) NOT NULL COMMENT '小計',
    discount_amount DECIMAL(10, 2) DEFAULT 0.00 COMMENT '折扣金額',
    service_charge DECIMAL(10, 2) DEFAULT 0.00 COMMENT '服務費',
    tax_amount DECIMAL(10, 2) DEFAULT 0.00 COMMENT '稅金',
    total_amount DECIMAL(10, 2) NOT NULL COMMENT '總金額',
    
    status ENUM('pending', 'confirmed', 'preparing', 'ready', 'completed', 'cancelled') DEFAULT 'pending' COMMENT '訂單狀態',
    payment_status ENUM('unpaid', 'partial', 'paid', 'refunded') DEFAULT 'unpaid' COMMENT '付款狀態',
    
    notes TEXT NULL COMMENT '訂單備註',
    invoice_number VARCHAR(50) NULL COMMENT '發票號碼',
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    completed_at TIMESTAMP NULL COMMENT '完成時間',
    
    INDEX idx_uid (uid),
    INDEX idx_order_number (order_number),
    INDEX idx_order_type (order_type),
    INDEX idx_member_id (member_id),
    INDEX idx_user_id (user_id),
    INDEX idx_status (status),
    INDEX idx_payment_status (payment_status),
    INDEX idx_created_at (created_at),
    FOREIGN KEY (member_id) REFERENCES members(id) ON DELETE SET NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='訂單主檔';
```

**訂單編號生成規則:**
- 格式: `POS + YYYYMMDD + 流水號`
- 範例: `POS20251210001`

---

#### 3.2 order_items (訂單項目)

```sql
CREATE TABLE order_items (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '訂單項目 ID (內部使用)',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '訂單項目唯一識別碼 (ULID, 對外使用)',
    order_id INT UNSIGNED NOT NULL COMMENT '訂單 ID',
    product_id INT UNSIGNED NOT NULL COMMENT '商品 ID',
    product_name VARCHAR(200) NOT NULL COMMENT '商品名稱 (快照)',
    variant_id INT UNSIGNED NULL COMMENT '變體 ID',
    variant_name VARCHAR(100) NULL COMMENT '變體名稱 (快照)',
    quantity INT NOT NULL DEFAULT 1 COMMENT '數量',
    unit_price DECIMAL(10, 2) NOT NULL COMMENT '單價',
    subtotal DECIMAL(10, 2) NOT NULL COMMENT '小計',
    notes TEXT NULL COMMENT '項目備註',
    status ENUM('pending', 'preparing', 'ready', 'served', 'cancelled') DEFAULT 'pending' COMMENT '項目狀態',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    
    INDEX idx_uid (uid),
    INDEX idx_order_id (order_id),
    INDEX idx_product_id (product_id),
    INDEX idx_status (status),
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE RESTRICT,
    FOREIGN KEY (variant_id) REFERENCES product_variants(id) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='訂單項目表';
```

**設計說明:**
- 儲存 `product_name` 和 `variant_name` 快照,避免商品修改後影響歷史訂單顯示

---

#### 3.3 order_customizations (訂單客製化)

```sql
CREATE TABLE order_customizations (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '客製化 ID',
    order_item_id INT UNSIGNED NOT NULL COMMENT '訂單項目 ID',
    customization_type ENUM('sugar', 'ice', 'milk', 'temperature', 'spice', 'other') NOT NULL COMMENT '客製化類型',
    customization_name VARCHAR(100) NOT NULL COMMENT '客製化名稱 (如: 甜度)',
    value VARCHAR(100) NOT NULL COMMENT '選擇值 (如: 半糖)',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    
    INDEX idx_order_item_id (order_item_id),
    INDEX idx_customization_type (customization_type),
    FOREIGN KEY (order_item_id) REFERENCES order_items(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='訂單客製化表';
```

---

#### 3.4 payments (付款記錄)

```sql
CREATE TABLE payments (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '付款 ID (內部使用)',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '付款唯一識別碼 (ULID, 對外使用)',
    order_id INT UNSIGNED NOT NULL COMMENT '訂單 ID',
    payment_method ENUM('cash', 'credit_card', 'debit_card', 'mobile_pay', 'member_balance', 'other') NOT NULL COMMENT '付款方式',
    amount DECIMAL(10, 2) NOT NULL COMMENT '付款金額',
    transaction_id VARCHAR(100) NULL COMMENT '交易流水號',
    card_last4 VARCHAR(4) NULL COMMENT '卡號末四碼',
    status ENUM('pending', 'completed', 'failed', 'refunded') DEFAULT 'pending' COMMENT '付款狀態',
    notes TEXT NULL COMMENT '備註',
    paid_at TIMESTAMP NULL COMMENT '付款時間',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    
    INDEX idx_uid (uid),
    INDEX idx_order_id (order_id),
    INDEX idx_payment_method (payment_method),
    INDEX idx_status (status),
    INDEX idx_transaction_id (transaction_id),
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='付款記錄表';
```

**設計說明:**
- 支援一筆訂單多種付款方式 (如: 部分現金 + 部分信用卡)

---

### 4. 會員管理 (Member Management)

#### 4.1 member_levels (會員等級)

```sql
CREATE TABLE member_levels (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '等級 ID (內部使用)',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '等級唯一識別碼 (ULID, 對外使用)',
    level_name VARCHAR(50) NOT NULL COMMENT '等級名稱 (如: 一般會員, VIP)',
    level_code VARCHAR(20) UNIQUE NOT NULL COMMENT '等級代碼',
    discount_rate DECIMAL(5, 2) DEFAULT 1.00 COMMENT '折扣率 (如: 0.95 表示 95 折)',
    points_multiplier DECIMAL(5, 2) DEFAULT 1.00 COMMENT '積點倍率',
    min_spending DECIMAL(10, 2) DEFAULT 0.00 COMMENT '升級所需最低累積消費',
    benefits JSON NULL COMMENT '會員權益 (JSON 格式)',
    sort_order INT DEFAULT 0 COMMENT '排序順序',
    status ENUM('active', 'inactive') DEFAULT 'active' COMMENT '狀態',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    INDEX idx_uid (uid),
    INDEX idx_level_code (level_code),
    INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='會員等級表';
```

---

#### 4.2 members (會員資料)

```sql
CREATE TABLE members (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '會員 ID (內部使用)',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '會員唯一識別碼 (ULID, 對外使用)',
    member_number VARCHAR(50) UNIQUE NOT NULL COMMENT '會員編號',
    level_id INT UNSIGNED NOT NULL COMMENT '會員等級 ID',
    name VARCHAR(100) NOT NULL COMMENT '姓名',
    phone VARCHAR(20) UNIQUE NOT NULL COMMENT '手機號碼',
    email VARCHAR(100) NULL COMMENT 'Email',
    birthday DATE NULL COMMENT '生日',
    gender ENUM('male', 'female', 'other', 'prefer_not_to_say') NULL COMMENT '性別',
    
    points INT DEFAULT 0 COMMENT '目前點數',
    balance DECIMAL(10, 2) DEFAULT 0.00 COMMENT '儲值餘額',
    total_spending DECIMAL(10, 2) DEFAULT 0.00 COMMENT '累積消費金額',
    total_orders INT DEFAULT 0 COMMENT '累積訂單數',
    
    avatar VARCHAR(255) NULL COMMENT '頭像路徑',
    address TEXT NULL COMMENT '地址',
    notes TEXT NULL COMMENT '備註',
    
    status ENUM('active', 'inactive', 'blocked') DEFAULT 'active' COMMENT '狀態',
    registered_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '註冊時間',
    last_visit_at TIMESTAMP NULL COMMENT '最後消費時間',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    INDEX idx_uid (uid),
    INDEX idx_member_number (member_number),
    INDEX idx_phone (phone),
    INDEX idx_email (email),
    INDEX idx_level_id (level_id),
    INDEX idx_status (status),
    FOREIGN KEY (level_id) REFERENCES member_levels(id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='會員資料表';
```

---

#### 4.3 member_transactions (會員交易記錄)

```sql
CREATE TABLE member_transactions (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '交易 ID',
    member_id INT UNSIGNED NOT NULL COMMENT '會員 ID',
    transaction_type ENUM('purchase', 'refund', 'points_earn', 'points_redeem', 'balance_topup', 'balance_deduct', 'adjustment') NOT NULL COMMENT '交易類型',
    order_id INT UNSIGNED NULL COMMENT '關聯訂單 ID',
    amount DECIMAL(10, 2) DEFAULT 0.00 COMMENT '金額變動',
    points INT DEFAULT 0 COMMENT '點數變動',
    balance_before DECIMAL(10, 2) DEFAULT 0.00 COMMENT '交易前餘額',
    balance_after DECIMAL(10, 2) DEFAULT 0.00 COMMENT '交易後餘額',
    points_before INT DEFAULT 0 COMMENT '交易前點數',
    points_after INT DEFAULT 0 COMMENT '交易後點數',
    description VARCHAR(255) NULL COMMENT '交易說明',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    
    INDEX idx_member_id (member_id),
    INDEX idx_transaction_type (transaction_type),
    INDEX idx_order_id (order_id),
    INDEX idx_created_at (created_at),
    FOREIGN KEY (member_id) REFERENCES members(id) ON DELETE RESTRICT,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='會員交易記錄表';
```

---

### 5. 庫存管理 (Inventory Management)

#### 5.1 inventory_items (庫存項目)

```sql
CREATE TABLE inventory_items (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '庫存項目 ID (內部使用)',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '庫存項目唯一識別碼 (ULID, 對外使用)',
    item_code VARCHAR(50) UNIQUE NOT NULL COMMENT '項目編號',
    item_name VARCHAR(200) NOT NULL COMMENT '項目名稱',
    category VARCHAR(100) NULL COMMENT '分類 (如: 原物料, 包材, 成品SKU)',
    unit VARCHAR(20) NOT NULL COMMENT '單位 (如: kg, L, 個)',
    quantity DECIMAL(10, 3) DEFAULT 0.000 COMMENT '目前庫存量 (對應 ERP Materials 或 Retail Stock)',
    safe_stock DECIMAL(10, 3) DEFAULT 0.000 COMMENT '安全庫存量',
    cost_price DECIMAL(10, 2) DEFAULT 0.00 COMMENT '成本單價',
    supplier VARCHAR(200) NULL COMMENT '供應商',
    notes TEXT NULL COMMENT '備註',
    status ENUM('active', 'inactive') DEFAULT 'active' COMMENT '狀態',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    INDEX idx_uid (uid),
    INDEX idx_item_code (item_code),
    INDEX idx_category (category),
    INDEX idx_status (status),
    FULLTEXT idx_item_name (item_name)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='庫存項目表';
```

---

#### 5.2 inventory_transactions (庫存異動記錄)

```sql
CREATE TABLE inventory_transactions (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '異動 ID',
    item_id INT UNSIGNED NOT NULL COMMENT '庫存項目 ID',
    transaction_type ENUM('purchase', 'sale', 'adjustment', 'stocktake', 'waste', 'transfer') NOT NULL COMMENT '異動類型',
    quantity DECIMAL(10, 3) NOT NULL COMMENT '異動數量 (正數為入庫, 負數為出庫)',
    quantity_before DECIMAL(10, 3) NOT NULL COMMENT '異動前數量',
    quantity_after DECIMAL(10, 3) NOT NULL COMMENT '異動後數量',
    reference_type VARCHAR(50) NULL COMMENT '關聯類型 (如: order, recipe)',
    reference_id INT UNSIGNED NULL COMMENT '關聯 ID',
    unit_cost DECIMAL(10, 2) NULL COMMENT '單位成本',
    notes TEXT NULL COMMENT '備註',
    user_id INT UNSIGNED NOT NULL COMMENT '操作人員 ID',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    
    INDEX idx_item_id (item_id),
    INDEX idx_transaction_type (transaction_type),
    INDEX idx_created_at (created_at),
    INDEX idx_reference (reference_type, reference_id),
    FOREIGN KEY (item_id) REFERENCES inventory_items(id) ON DELETE RESTRICT,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='庫存異動記錄表';
```

---

#### 5.3 recipes (配方表 / BOM)

```sql
CREATE TABLE recipes (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '配方 ID',
    variant_id INT UNSIGNED NOT NULL COMMENT '變體 ID (精確對應規格)',
    inventory_item_id INT UNSIGNED NOT NULL COMMENT '庫存項目 ID (原物料)',
    quantity_needed DECIMAL(10, 3) NOT NULL COMMENT '所需數量',
    notes VARCHAR(255) NULL COMMENT '備註',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    INDEX idx_variant_id (variant_id),
    INDEX idx_inventory_item_id (inventory_item_id),
    UNIQUE KEY uk_variant_item (variant_id, inventory_item_id),
    FOREIGN KEY (variant_id) REFERENCES product_variants(id) ON DELETE CASCADE,
    FOREIGN KEY (inventory_item_id) REFERENCES inventory_items(id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='配方表 (BOM)';
```

**範例資料 (Latte BOM):**
```
variant_id=101 (熱拿鐵-中杯) -> Uses: 咖啡豆(20g), 牛奶(200ml)
variant_id=102 (熱拿鐵-大杯) -> Uses: 咖啡豆(30g), 牛奶(300ml)
```

---

### 6. 系統管理 (System Management)

#### 6.1 roles (角色)

```sql
CREATE TABLE roles (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '角色 ID (內部使用)',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '角色唯一識別碼 (ULID, 對外使用)',
    role_name VARCHAR(50) UNIQUE NOT NULL COMMENT '角色名稱',
    role_code VARCHAR(20) UNIQUE NOT NULL COMMENT '角色代碼',
    description TEXT NULL COMMENT '角色描述',
    permissions JSON NOT NULL COMMENT '權限設定 (JSON 格式)',
    is_system BOOLEAN DEFAULT FALSE COMMENT '是否為系統內建角色',
    status ENUM('active', 'inactive') DEFAULT 'active' COMMENT '狀態',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    INDEX idx_uid (uid),
    INDEX idx_role_code (role_code),
    INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='角色表';
```

**權限 JSON 範例:**
```json
{
  "products": ["view", "create", "update", "delete"],
  "orders": ["view", "create", "update"],
  "members": ["view"],
  "reports": ["view", "export"],
  "settings": []
}
```

---

#### 6.2 users (使用者)

```sql
CREATE TABLE users (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '使用者 ID (內部使用)',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '使用者唯一識別碼 (ULID, 對外使用)',
    role_id INT UNSIGNED NOT NULL COMMENT '角色 ID',
    username VARCHAR(50) UNIQUE NOT NULL COMMENT '帳號',
    password_hash VARCHAR(255) NOT NULL COMMENT '密碼雜湊',
    display_name VARCHAR(100) NOT NULL COMMENT '顯示名稱',
    email VARCHAR(100) NULL COMMENT 'Email',
    phone VARCHAR(20) NULL COMMENT '電話',
    avatar VARCHAR(255) NULL COMMENT '頭像',
    last_login_at TIMESTAMP NULL COMMENT '最後登入時間',
    last_login_ip VARCHAR(45) NULL COMMENT '最後登入 IP',
    status ENUM('active', 'inactive', 'locked') DEFAULT 'active' COMMENT '狀態',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    INDEX idx_uid (uid),
    INDEX idx_username (username),
    INDEX idx_role_id (role_id),
    INDEX idx_status (status),
    FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='使用者表';
```

---

#### 6.3 settings (系統設定)

```sql
CREATE TABLE settings (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '設定 ID',
    category VARCHAR(50) NOT NULL COMMENT '設定分類 (如: general, payment, invoice)',
    setting_key VARCHAR(100) NOT NULL COMMENT '設定鍵',
    setting_value TEXT NULL COMMENT '設定值',
    value_type ENUM('string', 'number', 'boolean', 'json') DEFAULT 'string' COMMENT '值類型',
    description VARCHAR(255) NULL COMMENT '說明',
    is_public BOOLEAN DEFAULT FALSE COMMENT '是否為公開設定 (前端可讀取)',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    UNIQUE KEY uk_category_key (category, setting_key),
    INDEX idx_category (category)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='系統設定表';
```

**範例資料:**
```
category='general', setting_key='store_name', setting_value='我的餐廳'
category='payment', setting_key='enable_credit_card', setting_value='true', value_type='boolean'
category='invoice', setting_key='current_invoice_number', setting_value='AA12345678'
```

---

#### 6.4 audit_logs (稽核日誌)

```sql
CREATE TABLE audit_logs (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '日誌 ID',
    user_id INT UNSIGNED NULL COMMENT '操作人員 ID',
    action VARCHAR(50) NOT NULL COMMENT '操作動作 (如: create, update, delete)',
    table_name VARCHAR(100) NOT NULL COMMENT '資料表名稱',
    record_id INT UNSIGNED NULL COMMENT '記錄 ID',
    changes JSON NULL COMMENT '變更內容 (JSON 格式)',
    ip_address VARCHAR(45) NULL COMMENT 'IP 位址',
    user_agent TEXT NULL COMMENT 'User Agent',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    
    INDEX idx_user_id (user_id),
    INDEX idx_action (action),
    INDEX idx_table_name (table_name),
    INDEX idx_record_id (record_id),
    INDEX idx_created_at (created_at),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='稽核日誌表';
```

---

## 🔐 索引策略

### 主鍵索引 (Primary Key)
所有資料表皆使用 `AUTO_INCREMENT` 的 `id` 作為主鍵。

### 唯一索引 (Unique Key)
- `categories`: 無
- `products`: `sku`
- `product_variants`: `(product_id, variant_type, name)` 組合唯一
- `orders`: `order_number`
- `members`: `member_number`, `phone`
- `member_levels`: `level_code`
- `inventory_items`: `item_code`
- `roles`: `role_name`, `role_code`
- `users`: `username`
- `settings`: `(category, setting_key)` 組合唯一

### 外鍵索引 (Foreign Key)
所有外鍵欄位皆自動建立索引,確保關聯查詢效能。

### 全文索引 (Fulltext)
- `products`: `(name, description)` - 支援商品搜尋
- `inventory_items`: `item_name` - 支援庫存項目搜尋

### 複合索引 (Composite Index)
- `orders`: `(order_type, status)` - 支援訂單列表篩選
- `inventory_transactions`: `(reference_type, reference_id)` - 支援關聯查詢

---

## 🔄 資料完整性約束

### 外鍵約束策略

| 關聯 | ON DELETE 策略 | 說明 |
|------|---------------|------|
| `categories.parent_id` | SET NULL | 刪除父分類時,子分類變為根分類 |
| `products.category_id` | RESTRICT | 有商品的分類不可刪除 |
| `product_variants.product_id` | CASCADE | 刪除商品時,同步刪除變體 |
| `orders.member_id` | SET NULL | 刪除會員時,訂單保留但會員資訊清空 |
| `order_items.order_id` | CASCADE | 刪除訂單時,同步刪除訂單項目 |
| `payments.order_id` | RESTRICT | 有付款記錄的訂單不可刪除 |

---

## 📊 資料字典

完整的資料字典請參考各資料表的欄位說明 (COMMENT)。

---

## 🚀 初始化腳本

### 建立資料庫

```sql
CREATE DATABASE pos_system
    DEFAULT CHARACTER SET utf8mb4
    DEFAULT COLLATE utf8mb4_unicode_ci;

USE pos_system;
```

### 初始資料

#### 預設角色

```sql
INSERT INTO roles (role_name, role_code, description, permissions, is_system) VALUES
('系統管理員', 'admin', '擁有所有權限', '{"*": ["*"]}', TRUE),
('店長', 'manager', '店務管理權限', '{"products": ["*"], "orders": ["*"], "members": ["*"], "reports": ["*"], "inventory": ["*"]}', TRUE),
('收銀員', 'cashier', '收銀與點餐權限', '{"products": ["view"], "orders": ["view", "create", "update"], "members": ["view"]}', TRUE),
('廚房人員', 'kitchen', '廚房出餐權限', '{"orders": ["view", "update"]}', TRUE);
```

#### 預設管理員帳號

```sql
-- 密碼: admin123 (請務必在正式環境中修改)
INSERT INTO users (role_id, username, password_hash, display_name, status) VALUES
(1, 'admin', '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', '系統管理員', 'active');
```

#### 預設會員等級

```sql
INSERT INTO member_levels (level_name, level_code, discount_rate, points_multiplier, min_spending, benefits) VALUES
('一般會員', 'regular', 1.00, 1.00, 0, '{"birthday_gift": false}'),
('銀卡會員', 'silver', 0.95, 1.20, 5000, '{"birthday_gift": true, "free_delivery": false}'),
('金卡會員', 'gold', 0.90, 1.50, 20000, '{"birthday_gift": true, "free_delivery": true, "priority_service": true}'),
('白金會員', 'platinum', 0.85, 2.00, 50000, '{"birthday_gift": true, "free_delivery": true, "priority_service": true, "exclusive_offers": true}');
```

#### 預設語言設定

```sql
INSERT INTO locales (code, name, native_name, flag_emoji, is_default, is_active, sort_order) VALUES
('zh-TW', 'Traditional Chinese', '繁體中文', '🇹🇼', TRUE, TRUE, 0),
('en-US', 'English', 'English', '🇺🇸', FALSE, TRUE, 10),
('ja-JP', 'Japanese', '日本語', '🇯🇵', FALSE, TRUE, 20);
```

#### 預設系統設定

```sql
INSERT INTO settings (category, setting_key, setting_value, value_type, description, is_public) VALUES
('general', 'store_name', 'POS 系統', 'string', '店名', TRUE),
('general', 'tax_rate', '0.05', 'number', '稅率 (5%)', TRUE),
('general', 'service_charge_rate', '0.10', 'number', '服務費率 (10%)', TRUE),
('invoice', 'current_invoice_prefix', 'AA', 'string', '目前發票字軌', FALSE),
('invoice', 'current_invoice_number', '00000001', 'string', '目前發票號碼', FALSE),
('payment', 'enable_cash', 'true', 'boolean', '啟用現金支付', TRUE),
('payment', 'enable_credit_card', 'true', 'boolean', '啟用信用卡支付', TRUE),
('payment', 'enable_mobile_pay', 'true', 'boolean', '啟用行動支付', TRUE);
```

---

## 🔧 維護建議

### 定期維護

1. **索引優化**: 每月檢查並優化索引
   ```sql
   ANALYZE TABLE products, orders, order_items;
   ```

2. **資料清理**: 定期歸檔舊資料
   - 建議保留 2 年內的訂單資料
   - 超過 2 年的資料可移至歷史資料庫

3. **備份策略**:
   - 每日全量備份
   - 每小時增量備份 (生產環境)
   - 異地備份

### 效能監控

監控以下慢查詢**優勢**:
- 統一設計風格
- 減少重複程式碼
- 集中維護
- 型別共享
- 版本一致性

---

#### 1.2 tenants (商戶表)

多商戶架構的核心表,支援 SaaS 模式。

```sql
CREATE TABLE tenants (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '商戶 ID',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '商戶唯一識別碼 (ULID)',
    tenant_name VARCHAR(200) NOT NULL COMMENT '商戶名稱',
    tenant_code VARCHAR(50) UNIQUE NOT NULL COMMENT '商戶代碼 (唯一)',
    business_type ENUM('restaurant', 'cafe', 'retail', 'bakery', 'other') DEFAULT 'restaurant' COMMENT '業態類型',
    contact_name VARCHAR(100) NULL COMMENT '聯絡人姓名',
    contact_phone VARCHAR(20) NULL COMMENT '聯絡電話',
    contact_email VARCHAR(100) NULL COMMENT '聯絡信箱',
    subscription_plan ENUM('free', 'basic', 'pro', 'enterprise') DEFAULT 'basic' COMMENT '訂閱方案',
    subscription_expires_at DATETIME NULL COMMENT '訂閱到期日',
    max_stores INT DEFAULT 1 COMMENT '最大門市數量',
    is_active BOOLEAN DEFAULT TRUE COMMENT '是否啟用',
    settings JSON NULL COMMENT '商戶設定 (稅率、服務費等)',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    INDEX idx_uid (uid),
    INDEX idx_tenant_code (tenant_code),
    INDEX idx_is_active (is_active)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商戶表';
```

**欄位說明:**
- `tenant_code`: 商戶代碼,用於子網域 (如: `ginger.pos-system.com`)
- `subscription_plan`: 訂閱方案,控制功能權限
- `max_stores`: 限制門市數量 (依訂閱方案)
- `settings`: JSON 格式儲存商戶專屬設定

---

#### 1.3 stores (門市表)

門市資料表,支援總店-分店架構。

```sql
CREATE TABLE stores (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '門市 ID',
    uid CHAR(26) UNIQUE NOT NULL COMMENT '門市唯一識別碼 (ULID)',
    tenant_id INT UNSIGNED NOT NULL COMMENT '商戶 ID',
    store_code VARCHAR(50) NOT NULL COMMENT '門市代碼',
    store_name VARCHAR(200) NOT NULL COMMENT '門市名稱',
    store_type ENUM('headquarters', 'branch') DEFAULT 'branch' COMMENT '總店/分店',
    address VARCHAR(500) NULL COMMENT '門市地址',
    phone VARCHAR(20) NULL COMMENT '門市電話',
    latitude DECIMAL(10, 8) NULL COMMENT '緯度',
    longitude DECIMAL(11, 8) NULL COMMENT '經度',
    business_hours JSON NULL COMMENT '營業時間',
    is_active BOOLEAN DEFAULT TRUE COMMENT '是否營業中',
    settings JSON NULL COMMENT '門市設定 (印表機、POS 設定等)',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '建立時間',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新時間',
    
    INDEX idx_uid (uid),
    INDEX idx_tenant_id (tenant_id),
    INDEX idx_store_code (store_code),
    INDEX idx_store_type (store_type),
    INDEX idx_is_active (is_active),
    UNIQUE KEY uk_tenant_store_code (tenant_id, store_code),
    FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='門市表';
```

**欄位說明:**
- `store_type`: `headquarters` (總店) 或 `branch` (分店)
- `business_hours`: JSON 格式儲存營業時間 (如: `{"mon": "09:00-22:00"}`)
- `latitude/longitude`: 用於地圖定位與外送範圍計算
- **唯一約束**: `(tenant_id, store_code)` 確保同商戶內門市代碼唯一

---

#### 1.4 store_users (門市員工關聯表)

員工與門市的多對多關聯表。

```sql
CREATE TABLE store_users (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY COMMENT '關聯 ID',
    store_id INT UNSIGNED NOT NULL COMMENT '門市 ID',
    user_id INT UNSIGNED NOT NULL COMMENT '員工 ID',
    is_manager BOOLEAN DEFAULT FALSE COMMENT '是否為店長',
    assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '指派時間',
    
    UNIQUE KEY uk_store_user (store_id, user_id),
    INDEX idx_store_id (store_id),
    INDEX idx_user_id (user_id),
    FOREIGN KEY (store_id) REFERENCES stores(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='門市員工關聯';
```

**說明:**
- 員工可以被指派到多個門市
- `is_manager`: 標記店長權限
- 刪除門市或員工時,自動刪除關聯 (CASCADE)

---

## 📚 相關文件

- [系統架構設計](system_architecture.md)
- [API 規格文件](api_specification.md)
- [UID 設計策略](uid_strategy.md)
- [需求規格書](../requirements/pos_requirements.md)
