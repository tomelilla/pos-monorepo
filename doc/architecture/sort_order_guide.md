# Sort Order 排序處理指南

> **Author**: GeminiCLI Antigravity  
> **Date**: 2025-12-10

本文檔說明 POS 系統中 `sort_order` 欄位的設計理念、使用方式及最佳實踐。

## 📋 什麼是 Sort Order?

`sort_order` 是一個整數欄位,用於控制資料在前端顯示時的排序順序。

### 使用場景

在 POS 系統中,以下資料表使用 `sort_order`:

| 資料表 | 用途 |
|--------|------|
| `categories` | 控制商品分類的顯示順序 (如: 飲料優先於甜點) |
| `product_variants` | 控制變體選項的顯示順序 (如: 中杯、大杯、特大杯) |
| `member_levels` | 控制會員等級的顯示順序 (如: 一般、銀卡、金卡、白金) |
| `combo_items` | 控制套餐項目的顯示順序 |

---

## 🎯 設計原則

### 1. 數值規則

- **起始值**: 通常從 `0` 或 `1` 開始
- **間隔**: 建議使用 `10` 的倍數 (0, 10, 20, 30...)
- **原因**: 預留空間,方便未來插入新項目

### 2. 排序方向

- **ASC (升冪)**: 數字小的排在前面 (預設)
- **範例**: `0, 10, 20, 30` → 依此順序顯示

### 3. 預設值

```sql
sort_order INT DEFAULT 0 COMMENT '排序順序'
```

---

## 💻 實作範例

### NestJS + TypeORM

#### Entity 定義

```typescript
// src/categories/entities/category.entity.ts
import { Entity, Column, PrimaryGeneratedColumn } from 'typeorm';

@Entity('categories')
export class Category {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ type: 'char', length: 26, unique: true })
  uid: string;

  @Column({ length: 100 })
  name: string;

  @Column({ type: 'int', default: 0, comment: '排序順序' })
  sortOrder: number;

  @Column({ type: 'enum', enum: ['active', 'inactive'], default: 'active' })
  status: string;
}
```

---

#### Service - 查詢時排序

```typescript
// src/categories/categories.service.ts
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Category } from './entities/category.entity';

@Injectable()
export class CategoriesService {
  constructor(
    @InjectRepository(Category)
    private readonly categoryRepository: Repository<Category>,
  ) {}

  // 取得所有分類 (依 sort_order 排序)
  async findAll(): Promise<Category[]> {
    return await this.categoryRepository.find({
      where: { status: 'active' },
      order: { sortOrder: 'ASC' },  // 依 sort_order 升冪排序
    });
  }

  // 取得特定分類的子分類 (依 sort_order 排序)
  async findChildren(parentId: number): Promise<Category[]> {
    return await this.categoryRepository.find({
      where: { 
        parentId,
        status: 'active' 
      },
      order: { sortOrder: 'ASC' },
    });
  }
}
```

---

#### Service - 更新排序

```typescript
// src/categories/categories.service.ts (續)

// 更新單一項目的排序
async updateSortOrder(uid: string, newSortOrder: number): Promise<Category> {
  const category = await this.findByUid(uid);
  category.sortOrder = newSortOrder;
  return await this.categoryRepository.save(category);
}

// 批次更新排序 (拖曳排序)
async batchUpdateSortOrder(updates: UpdateSortOrderDto[]): Promise<void> {
  const queryRunner = this.categoryRepository.manager.connection.createQueryRunner();
  
  await queryRunner.connect();
  await queryRunner.startTransaction();
  
  try {
    for (const update of updates) {
      await queryRunner.manager.update(
        Category,
        { uid: update.uid },
        { sortOrder: update.sortOrder }
      );
    }
    
    await queryRunner.commitTransaction();
  } catch (err) {
    await queryRunner.rollbackTransaction();
    throw err;
  } finally {
    await queryRunner.release();
  }
}

// 自動重新排序 (確保連續性)
async reorderCategories(parentId?: number): Promise<void> {
  const categories = await this.categoryRepository.find({
    where: parentId ? { parentId } : { parentId: null },
    order: { sortOrder: 'ASC' },
  });

  // 重新分配 sort_order (0, 10, 20, 30...)
  for (let i = 0; i < categories.length; i++) {
    categories[i].sortOrder = i * 10;
  }

  await this.categoryRepository.save(categories);
}
```

---

#### DTO 定義

```typescript
// src/categories/dto/update-sort-order.dto.ts
import { IsString, IsNumber, Min } from 'class-validator';

export class UpdateSortOrderDto {
  @IsString()
  uid: string;

  @IsNumber()
  @Min(0)
  sortOrder: number;
}

// src/categories/dto/batch-update-sort-order.dto.ts
import { IsArray, ValidateNested } from 'class-validator';
import { Type } from 'class-transformer';

export class BatchUpdateSortOrderDto {
  @IsArray()
  @ValidateNested({ each: true })
  @Type(() => UpdateSortOrderDto)
  updates: UpdateSortOrderDto[];
}
```

---

#### Controller

```typescript
// src/categories/categories.controller.ts
import { Controller, Get, Patch, Body, Param } from '@nestjs/common';
import { CategoriesService } from './categories.service';
import { UpdateSortOrderDto, BatchUpdateSortOrderDto } from './dto';

@Controller('categories')
export class CategoriesController {
  constructor(private readonly categoriesService: CategoriesService) {}

  // 取得所有分類 (已排序)
  @Get()
  findAll() {
    return this.categoriesService.findAll();
  }

  // 更新單一項目排序
  @Patch(':uid/sort-order')
  updateSortOrder(
    @Param('uid') uid: string,
    @Body('sortOrder') sortOrder: number,
  ) {
    return this.categoriesService.updateSortOrder(uid, sortOrder);
  }

  // 批次更新排序 (拖曳排序)
  @Patch('batch-sort-order')
  batchUpdateSortOrder(@Body() dto: BatchUpdateSortOrderDto) {
    return this.categoriesService.batchUpdateSortOrder(dto.updates);
  }

  // 自動重新排序
  @Patch('reorder')
  reorder(@Body('parentId') parentId?: number) {
    return this.categoriesService.reorderCategories(parentId);
  }
}
```

---

## 🎨 前端實作 (Vue.js + Quasar)

### 拖曳排序元件

```vue
<template>
  <div class="category-list">
    <draggable 
      v-model="categories" 
      @end="onDragEnd"
      handle=".drag-handle"
      animation="200"
    >
      <div 
        v-for="category in categories" 
        :key="category.uid"
        class="category-item"
      >
        <q-icon name="drag_indicator" class="drag-handle" />
        <span>{{ category.name }}</span>
        <span class="sort-order">{{ category.sortOrder }}</span>
      </div>
    </draggable>

    <q-btn 
      label="儲存排序" 
      color="primary" 
      @click="saveSortOrder"
      :loading="saving"
    />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import draggable from 'vuedraggable';
import { api } from '@/services/api';
import { useQuasar } from 'quasar';

const $q = useQuasar();
const categories = ref<Category[]>([]);
const saving = ref(false);

// 載入分類
async function loadCategories() {
  const response = await api.get('/categories');
  categories.value = response.data;
}

// 拖曳結束時更新本地 sortOrder
function onDragEnd() {
  categories.value.forEach((category, index) => {
    category.sortOrder = index * 10;
  });
}

// 儲存排序到後端
async function saveSortOrder() {
  saving.value = true;
  
  try {
    const updates = categories.value.map(category => ({
      uid: category.uid,
      sortOrder: category.sortOrder,
    }));

    await api.patch('/categories/batch-sort-order', { updates });
    
    $q.notify({
      type: 'positive',
      message: '排序已儲存',
    });
  } catch (error) {
    $q.notify({
      type: 'negative',
      message: '儲存失敗',
    });
  } finally {
    saving.value = false;
  }
}

// 初始化
loadCategories();
</script>

<style scoped>
.category-item {
  display: flex;
  align-items: center;
  padding: 12px;
  margin-bottom: 8px;
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  cursor: move;
}

.drag-handle {
  margin-right: 12px;
  cursor: grab;
  color: #999;
}

.drag-handle:active {
  cursor: grabbing;
}

.sort-order {
  margin-left: auto;
  color: #999;
  font-size: 12px;
}
</style>
```

---

## 📊 常見使用模式

### 模式 1: 固定間隔 (推薦)

使用 10 的倍數,方便插入新項目。

```typescript
// 初始資料
categories = [
  { name: '飲料', sortOrder: 0 },
  { name: '甜點', sortOrder: 10 },
  { name: '輕食', sortOrder: 20 },
];

// 插入新分類 "咖啡" 在 "飲料" 和 "甜點" 之間
categories.push({ name: '咖啡', sortOrder: 5 });

// 結果: 飲料(0) → 咖啡(5) → 甜點(10) → 輕食(20)
```

---

### 模式 2: 連續數字

簡單直觀,但插入時需要重新排序。

```typescript
// 初始資料
categories = [
  { name: '飲料', sortOrder: 0 },
  { name: '甜點', sortOrder: 1 },
  { name: '輕食', sortOrder: 2 },
];

// 插入新分類時,需要更新後續項目
async function insertAt(index: number, newCategory: Category) {
  // 將插入點之後的項目 sortOrder 都 +1
  await this.categoryRepository
    .createQueryBuilder()
    .update(Category)
    .set({ sortOrder: () => 'sort_order + 1' })
    .where('sort_order >= :index', { index })
    .execute();

  // 插入新項目
  newCategory.sortOrder = index;
  await this.categoryRepository.save(newCategory);
}
```

---

### 模式 3: 分數系統 (Lexorank)

用於複雜的拖曳排序,支援無限插入而不需重新排序。

```typescript
// 使用 lexorank 套件
import { LexoRank } from 'lexorank';

// 初始資料
const rank1 = LexoRank.middle();
const rank2 = rank1.genNext();
const rank3 = rank2.genNext();

categories = [
  { name: '飲料', sortOrder: rank1.toString() },  // "0|hzzzzz:"
  { name: '甜點', sortOrder: rank2.toString() },  // "0|i00007:"
  { name: '輕食', sortOrder: rank3.toString() },  // "0|i0000f:"
];

// 在 "飲料" 和 "甜點" 之間插入
const newRank = rank1.between(rank2);
categories.push({ 
  name: '咖啡', 
  sortOrder: newRank.toString()  // "0|i00003:"
});

// 優點: 永遠不需要重新排序其他項目
// 缺點: sortOrder 變成字串,需要修改資料表結構
```

---

## 🔧 最佳實踐

### 1. 使用固定間隔

✅ **推薦**: 使用 10 的倍數 (0, 10, 20, 30...)

```typescript
// 好的做法
sortOrder: 0, 10, 20, 30, 40

// 不好的做法
sortOrder: 0, 1, 2, 3, 4  // 插入時需要重新排序
```

---

### 2. 提供自動重新排序功能

當 `sort_order` 變得混亂時,提供一鍵重新排序:

```typescript
// 重新排序按鈕
@Patch('reorder')
async reorder() {
  const items = await this.repository.find({ 
    order: { sortOrder: 'ASC' } 
  });
  
  items.forEach((item, index) => {
    item.sortOrder = index * 10;
  });
  
  await this.repository.save(items);
  return { message: '重新排序完成' };
}
```

---

### 3. 交易處理批次更新

使用資料庫交易確保批次更新的原子性:

```typescript
async batchUpdate(updates: UpdateSortOrderDto[]) {
  return await this.repository.manager.transaction(async (manager) => {
    for (const update of updates) {
      await manager.update(
        Category,
        { uid: update.uid },
        { sortOrder: update.sortOrder }
      );
    }
  });
}
```

---

### 4. 前端樂觀更新

拖曳時立即更新 UI,不等待後端回應:

```typescript
function onDragEnd() {
  // 立即更新本地狀態
  categories.value.forEach((item, index) => {
    item.sortOrder = index * 10;
  });
  
  // 非同步儲存到後端
  saveSortOrder().catch(() => {
    // 失敗時重新載入
    loadCategories();
  });
}
```

---

### 5. 索引優化

確保 `sort_order` 有索引:

```sql
CREATE INDEX idx_sort_order ON categories(sort_order);

-- 複合索引 (常用於分組排序)
CREATE INDEX idx_parent_sort ON categories(parent_id, sort_order);
```

---

## 🚨 常見問題

### Q1: sort_order 重複怎麼辦?

**A**: 系統應該允許重複,但查詢時可加上第二排序條件:

```typescript
find({
  order: { 
    sortOrder: 'ASC',
    createdAt: 'ASC'  // 第二排序條件
  }
})
```

---

### Q2: 如何處理大量資料的排序?

**A**: 使用分頁 + 局部排序:

```typescript
// 只對當前頁面的資料排序
async findPaginated(page: number, limit: number) {
  return await this.repository.find({
    skip: (page - 1) * limit,
    take: limit,
    order: { sortOrder: 'ASC' }
  });
}
```

---

### Q3: 是否需要唯一約束?

**A**: 通常**不需要**。允許重複可以簡化邏輯:

```sql
-- ❌ 不建議
sort_order INT UNIQUE

-- ✅ 建議
sort_order INT DEFAULT 0
INDEX idx_sort_order (sort_order)
```

---

## 📚 相關文件

- [資料庫設計](database_design.md)
- [API 規格文件](api_specification.md)
- [NestJS 官方文件 - Ordering](https://docs.nestjs.com/techniques/database#ordering)
- [Vue Draggable](https://github.com/SortableJS/vue.draggable.next)
