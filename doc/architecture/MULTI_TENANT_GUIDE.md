# 多商戶與總店分店架構設計

> **Author**: GeminiCLI Antigravity  
> **Date**: 2025-12-10  
> **Version**: 1.0

本文檔說明 POS 系統的多商戶 (Multi-tenant) 與總店-分店架構設計。

## 🏢 架構概述

### 設計目標

支援兩種使用模式:
1. **單一商戶模式**: 一個品牌,多個門市 (總店-分店)
2. **多商戶模式**: 多個獨立品牌,各自管理門市 (SaaS 平台)

### 架構層級

```
Multi-tenant Platform (多商戶平台)
  └── Tenant (商戶/品牌)
      └── Stores (門市)
          ├── Headquarters (總店)
          └── Branches (分店 1, 2, 3...)
```

---

## 📊 資料表設計

### 1. tenants (商戶表)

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
- `subscription_plan`: 訂閱方案,控制功能權限與門市數量
- `max_stores`: 限制門市數量 (依訂閱方案)
- `settings`: JSON 格式儲存商戶專屬設定

**訂閱方案對照:**

| 方案 | 最大門市數 | 月費 | 功能 |
|------|-----------|------|------|
| free | 1 | $0 | 基本功能 |
| basic | 3 | $99 | 標準功能 |
| pro | 10 | $299 | 進階功能 + 報表 |
| enterprise | 無限 | 議價 | 全功能 + 客製化 |

---

### 2. stores (門市表)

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
- `business_hours`: JSON 格式儲存營業時間
- `latitude/longitude`: 用於地圖定位與外送範圍計算
- **唯一約束**: `(tenant_id, store_code)` 確保同商戶內門市代碼唯一

**營業時間 JSON 範例:**
```json
{
  "mon": "09:00-22:00",
  "tue": "09:00-22:00",
  "wed": "09:00-22:00",
  "thu": "09:00-22:00",
  "fri": "09:00-23:00",
  "sat": "10:00-23:00",
  "sun": "10:00-22:00"
}
```

---

### 3. store_users (門市員工關聯表)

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

## 🔐 資料隔離策略

### Row-Level Security (行級安全)

所有業務表都加入 `tenant_id` 和 `store_id` 欄位,確保資料隔離。

#### 需要加入 tenant_id 的表

```sql
-- 商品相關 (總部管理,所有門市共用)
ALTER TABLE products ADD COLUMN tenant_id INT UNSIGNED NOT NULL AFTER id;
ALTER TABLE categories ADD COLUMN tenant_id INT UNSIGNED NOT NULL AFTER id;
ALTER TABLE product_variants ADD COLUMN tenant_id INT UNSIGNED NOT NULL AFTER id;
ALTER TABLE product_customizations ADD COLUMN tenant_id INT UNSIGNED NOT NULL AFTER id;
ALTER TABLE option_templates ADD COLUMN tenant_id INT UNSIGNED NOT NULL AFTER id;

-- 訂單相關 (門市獨立)
ALTER TABLE orders ADD COLUMN tenant_id INT UNSIGNED NOT NULL AFTER id;
ALTER TABLE orders ADD COLUMN store_id INT UNSIGNED NOT NULL AFTER tenant_id;

-- 會員相關 (商戶內跨店共用)
ALTER TABLE members ADD COLUMN tenant_id INT UNSIGNED NOT NULL AFTER id;

-- 庫存相關 (門市獨立)
ALTER TABLE inventory_items ADD COLUMN tenant_id INT UNSIGNED NOT NULL AFTER id;
ALTER TABLE inventory_items ADD COLUMN store_id INT UNSIGNED NULL AFTER tenant_id;

-- 系統管理
ALTER TABLE users ADD COLUMN tenant_id INT UNSIGNED NOT NULL AFTER id;
ALTER TABLE roles ADD COLUMN tenant_id INT UNSIGNED NOT NULL AFTER id;
```

#### 加入索引和外鍵

```sql
-- 所有表都加入 tenant_id 索引
ALTER TABLE products ADD INDEX idx_tenant_id (tenant_id);
ALTER TABLE orders ADD INDEX idx_tenant_id (tenant_id);
ALTER TABLE orders ADD INDEX idx_store_id (store_id);
-- ... 其他表

-- 加入外鍵約束
ALTER TABLE products ADD FOREIGN KEY (tenant_id) REFERENCES tenants(id);
ALTER TABLE orders ADD FOREIGN KEY (tenant_id) REFERENCES tenants(id);
ALTER TABLE orders ADD FOREIGN KEY (store_id) REFERENCES stores(id);
-- ... 其他表
```

---

## 💻 後端實作 (NestJS)

### Entity 定義

```typescript
// src/tenants/entities/tenant.entity.ts
import { Entity, Column, PrimaryGeneratedColumn, OneToMany } from 'typeorm';
import { Store } from '../../stores/entities/store.entity';

@Entity('tenants')
export class Tenant {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ type: 'char', length: 26, unique: true })
  uid: string;

  @Column({ name: 'tenant_name', length: 200 })
  tenantName: string;

  @Column({ name: 'tenant_code', length: 50, unique: true })
  tenantCode: string;

  @Column({
    name: 'business_type',
    type: 'enum',
    enum: ['restaurant', 'cafe', 'retail', 'bakery', 'other'],
    default: 'restaurant',
  })
  businessType: string;

  @Column({
    name: 'subscription_plan',
    type: 'enum',
    enum: ['free', 'basic', 'pro', 'enterprise'],
    default: 'basic',
  })
  subscriptionPlan: string;

  @Column({ name: 'max_stores', default: 1 })
  maxStores: number;

  @Column({ name: 'is_active', default: true })
  isActive: boolean;

  @Column({ type: 'json', nullable: true })
  settings: any;

  @OneToMany(() => Store, store => store.tenant)
  stores: Store[];
}

// src/stores/entities/store.entity.ts
import { Entity, Column, ManyToOne, JoinColumn } from 'typeorm';
import { Tenant } from '../../tenants/entities/tenant.entity';

@Entity('stores')
export class Store {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ type: 'char', length: 26, unique: true })
  uid: string;

  @Column({ name: 'tenant_id' })
  tenantId: number;

  @Column({ name: 'store_code', length: 50 })
  storeCode: string;

  @Column({ name: 'store_name', length: 200 })
  storeName: string;

  @Column({
    name: 'store_type',
    type: 'enum',
    enum: ['headquarters', 'branch'],
    default: 'branch',
  })
  storeType: string;

  @Column({ type: 'json', nullable: true })
  businessHours: any;

  @Column({ name: 'is_active', default: true })
  isActive: boolean;

  @ManyToOne(() => Tenant, tenant => tenant.stores)
  @JoinColumn({ name: 'tenant_id' })
  tenant: Tenant;
}
```

---

### Tenant Interceptor (自動過濾)

```typescript
// src/common/interceptors/tenant.interceptor.ts
import { Injectable, NestInterceptor, ExecutionContext, CallHandler } from '@nestjs/common';
import { Observable } from 'rxjs';

@Injectable()
export class TenantInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const user = request.user;

    // 從 JWT Token 取得 tenant_id 和 store_id
    if (user) {
      request.tenantId = user.tenantId;
      request.storeId = user.storeId;
    }

    return next.handle();
  }
}

// 在 main.ts 中全域註冊
app.useGlobalInterceptors(new TenantInterceptor());
```

---

### Service 層自動過濾

```typescript
// src/products/products.service.ts
import { Injectable, Scope, Inject } from '@nestjs/common';
import { REQUEST } from '@nestjs/core';
import { Request } from 'express';

@Injectable({ scope: Scope.REQUEST })
export class ProductsService {
  constructor(
    @InjectRepository(Product)
    private productRepository: Repository<Product>,
    @Inject(REQUEST) private request: Request,
  ) {}

  // 自動過濾 tenant_id
  async findAll() {
    return await this.productRepository.find({
      where: { tenantId: this.request['tenantId'] },
    });
  }

  // 建立時自動加入 tenant_id
  async create(dto: CreateProductDto) {
    const product = this.productRepository.create({
      ...dto,
      tenantId: this.request['tenantId'],
    });
    return await this.productRepository.save(product);
  }
}
```

---

## 📊 權限設計

### 角色定義

| 角色 | 權限範圍 | 說明 |
|------|---------|------|
| **Platform Admin** | 所有商戶 | 平台管理員,可管理所有商戶 |
| **Tenant Admin** | 單一商戶所有門市 | 商戶管理員,可管理旗下所有門市 |
| **Store Manager** | 單一門市 | 店長,只能管理自己的門市 |
| **Staff** | 單一門市 | 員工,只能操作 POS |

### 權限檢查

```typescript
// src/common/guards/tenant.guard.ts
import { Injectable, CanActivate, ExecutionContext, ForbiddenException } from '@nestjs/common';

@Injectable()
export class TenantGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const user = request.user;
    const resourceTenantId = request.params.tenantId || request.body.tenantId;

    // 檢查使用者是否有權限存取該商戶資料
    if (user.role !== 'platform_admin' && user.tenantId !== resourceTenantId) {
      throw new ForbiddenException('無權限存取此商戶資料');
    }

    return true;
  }
}
```

---

## 📈 報表統計

### 總店報表 (跨門市統計)

```sql
-- 所有分店銷售統計
SELECT 
    s.store_name,
    COUNT(o.id) as order_count,
    SUM(o.final_amount) as total_sales,
    AVG(o.final_amount) as avg_order_value
FROM stores s
LEFT JOIN orders o ON o.store_id = s.id AND o.tenant_id = s.tenant_id
WHERE s.tenant_id = ?
  AND o.created_at >= '2024-01-01'
GROUP BY s.id
ORDER BY total_sales DESC;
```

### 分店報表 (單一門市)

```sql
-- 單一分店每日銷售
SELECT 
    DATE(created_at) as date,
    COUNT(id) as order_count,
    SUM(final_amount) as total_sales
FROM orders
WHERE tenant_id = ? 
  AND store_id = ?
  AND created_at >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY DATE(created_at)
ORDER BY date DESC;
```

---

## 🚀 初始化資料

```sql
-- 建立預設商戶
INSERT INTO tenants (uid, tenant_name, tenant_code, business_type, subscription_plan, max_stores, is_active) VALUES
('01HGW5N8Y3KQJXR4M7VWXYZ001', 'Ginger Live 總公司', 'GINGER', 'cafe', 'pro', 10, TRUE);

-- 建立總店
INSERT INTO stores (uid, tenant_id, store_code, store_name, store_type, address, phone, is_active) VALUES
('01HGW5N8Y3KQJXR4M7VWXYZ002', 1, 'HQ', 'Ginger Live 總店', 'headquarters', '台北市信義區信義路五段7號', '02-1234-5678', TRUE);

-- 建立分店
INSERT INTO stores (uid, tenant_id, store_code, store_name, store_type, address, phone, is_active) VALUES
('01HGW5N8Y3KQJXR4M7VWXYZ003', 1, 'BR01', 'Ginger Live 信義店', 'branch', '台北市信義區松仁路100號', '02-2345-6789', TRUE),
('01HGW5N8Y3KQJXR4M7VWXYZ004', 1, 'BR02', 'Ginger Live 東區店', 'branch', '台北市大安區忠孝東路四段181號', '02-3456-7890', TRUE),
('01HGW5N8Y3KQJXR4M7VWXYZ005', 1, 'BR03', 'Ginger Live 西門店', 'branch', '台北市萬華區成都路10號', '02-4567-8901', TRUE);
```

---

## 📚 相關文件

- [資料庫設計](./database_design.md)
- [系統架構設計](./system_architecture.md)
- [API 規格文件](./api_specification.md)
