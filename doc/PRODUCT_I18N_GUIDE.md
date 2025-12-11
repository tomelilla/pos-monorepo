# 商品多國語系與 AI 翻譯

> **補充章節**: 商品資料多國語系實作與 AI 翻譯整合

本章節說明如何實作商品資料的多國語系支援,以及整合 AI 自動翻譯功能。

## 📊 資料庫設計

### 資料表結構

```sql
-- 語言設定表
CREATE TABLE locales (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    code VARCHAR(10) UNIQUE NOT NULL COMMENT '語言代碼',
    name VARCHAR(50) NOT NULL COMMENT '語言名稱 (英文)',
    native_name VARCHAR(50) NOT NULL COMMENT '原生名稱',
    flag_emoji VARCHAR(10) NULL COMMENT '旗幟 emoji',
    is_default BOOLEAN DEFAULT FALSE COMMENT '是否為預設語言',
    is_active BOOLEAN DEFAULT TRUE COMMENT '是否啟用',
    sort_order INT DEFAULT 0 COMMENT '排序',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_code (code),
    INDEX idx_is_active (is_active)
);

-- 商品主檔 (預設語言: 繁中)
CREATE TABLE products (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    uid CHAR(26) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL COMMENT '商品名稱 (繁中)',
    description TEXT NULL COMMENT '商品描述 (繁中)',
    -- ... 其他欄位
);

-- 商品翻譯表
CREATE TABLE product_translations (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    product_id INT UNSIGNED NOT NULL,
    locale VARCHAR(10) NOT NULL COMMENT '語言代碼',
    name VARCHAR(200) NOT NULL COMMENT '商品名稱 (翻譯)',
    description TEXT NULL COMMENT '商品描述 (翻譯)',
    allergens VARCHAR(255) NULL COMMENT '過敏原資訊 (翻譯)',
    translation_source ENUM('manual', 'ai', 'imported') DEFAULT 'manual',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    UNIQUE KEY uk_product_locale (product_id, locale),
    INDEX idx_locale (locale),
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    FOREIGN KEY (locale) REFERENCES locales(code) ON UPDATE CASCADE
);

-- 初始語言設定
INSERT INTO locales (code, name, native_name, flag_emoji, is_default, is_active, sort_order) VALUES
('zh-TW', 'Traditional Chinese', '繁體中文', '🇹🇼', TRUE, TRUE, 0),
('en-US', 'English', 'English', '🇺🇸', FALSE, TRUE, 10),
('ja-JP', 'Japanese', '日本語', '🇯🇵', FALSE, TRUE, 20);
```

**設計要點**:
- ✅ `locale` 使用 VARCHAR(10),保持彈性
- ✅ 外鍵關聯到 `locales.code`,確保語言代碼有效
- ✅ `ON UPDATE CASCADE`,語言代碼變更時自動更新翻譯
- ✅ 可透過後台動態管理支援的語言 (啟用/停用)

---

## 💻 後端實作 (NestJS)

### Entity 定義

```typescript
// src/products/entities/product.entity.ts
import { Entity, Column, OneToMany } from 'typeorm';
import { ProductTranslation } from './product-translation.entity';

@Entity('products')
export class Product {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ type: 'char', length: 26, unique: true })
  uid: string;

  @Column({ length: 200, comment: '商品名稱 (預設語言: 繁中)' })
  name: string;

  @Column({ type: 'text', nullable: true, comment: '商品描述 (預設語言: 繁中)' })
  description: string;

  @OneToMany(() => ProductTranslation, translation => translation.product, {
    cascade: true,
  })
  translations: ProductTranslation[];
}

// src/products/entities/product-translation.entity.ts
import { Entity, Column, ManyToOne, JoinColumn } from 'typeorm';

@Entity('product_translations')
export class ProductTranslation {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'product_id' })
  productId: number;

  @Column({ length: 10, comment: '語言代碼' })
  locale: string;

  @Column({ length: 200, comment: '商品名稱 (翻譯)' })
  name: string;

  @Column({ type: 'text', nullable: true, comment: '商品描述 (翻譯)' })
  description: string;

  @Column({ type: 'varchar', length: 255, nullable: true })
  allergens: string;

  @Column({
    type: 'enum',
    enum: ['manual', 'ai', 'imported'],
    default: 'manual',
  })
  translationSource: string;

  @ManyToOne(() => Product, product => product.translations)
  @JoinColumn({ name: 'product_id' })
  product: Product;
}
```

---

### Service 層

```typescript
// src/products/products.service.ts
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Product } from './entities/product.entity';
import { ProductTranslation } from './entities/product-translation.entity';
import { TranslationService } from '../translation/translation.service';

@Injectable()
export class ProductsService {
  constructor(
    @InjectRepository(Product)
    private productRepository: Repository<Product>,
    @InjectRepository(ProductTranslation)
    private translationRepository: Repository<ProductTranslation>,
    private translationService: TranslationService,
  ) {}

  // 建立商品並自動翻譯
  async create(dto: CreateProductDto, autoTranslate: boolean = true) {
    const product = this.productRepository.create(dto);
    await this.productRepository.save(product);

    // 自動翻譯
    if (autoTranslate) {
      await this.translateProduct(product.id, ['en-US', 'ja-JP']);
    }

    return product;
  }

  // 取得商品 (含指定語言)
  async findByUid(uid: string, locale: string = 'zh-TW'): Promise<any> {
    const product = await this.productRepository.findOne({
      where: { uid },
      relations: ['translations'],
    });

    if (!product) {
      throw new NotFoundException();
    }

    // 如果是預設語言,直接回傳
    if (locale === 'zh-TW') {
      return product;
    }

    // 尋找翻譯
    const translation = product.translations.find(t => t.locale === locale);

    if (translation) {
      return {
        ...product,
        name: translation.name,
        description: translation.description,
        allergens: translation.allergens,
        _translationSource: translation.translationSource,
      };
    }

    // 沒有翻譯,回傳預設語言
    return product;
  }

  // AI 翻譯商品
  async translateProduct(productId: number, targetLocales: string[]) {
    const product = await this.productRepository.findOne({
      where: { id: productId },
    });

    if (!product) {
      throw new NotFoundException();
    }

    const translations = [];

    for (const locale of targetLocales) {
      // 檢查是否已有翻譯
      const existing = await this.translationRepository.findOne({
        where: { productId, locale },
      });

      if (existing) {
        continue; // 跳過已存在的翻譯
      }

      // 使用 AI 翻譯
      const translatedName = await this.translationService.translate(
        product.name,
        'zh-TW',
        locale,
      );

      const translatedDescription = product.description
        ? await this.translationService.translate(
            product.description,
            'zh-TW',
            locale,
          )
        : null;

      const translatedAllergens = product.allergens
        ? await this.translationService.translate(
            product.allergens,
            'zh-TW',
            locale,
          )
        : null;

      // 儲存翻譯
      const translation = this.translationRepository.create({
        productId,
        locale,
        name: translatedName,
        description: translatedDescription,
        allergens: translatedAllergens,
        translationSource: 'ai',
      });

      translations.push(translation);
    }

    if (translations.length > 0) {
      await this.translationRepository.save(translations);
    }

    return translations;
  }

  // 手動更新翻譯
  async updateTranslation(
    productId: number,
    locale: string,
    dto: UpdateTranslationDto,
  ) {
    let translation = await this.translationRepository.findOne({
      where: { productId, locale },
    });

    if (translation) {
      Object.assign(translation, dto);
      translation.translationSource = 'manual';
    } else {
      translation = this.translationRepository.create({
        productId,
        locale,
        ...dto,
        translationSource: 'manual',
      });
    }

    return await this.translationRepository.save(translation);
  }
}
```

---

### AI 翻譯服務

```typescript
// src/translation/translation.service.ts
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import OpenAI from 'openai';

@Injectable()
export class TranslationService {
  private openai: OpenAI;

  constructor(private configService: ConfigService) {
    this.openai = new OpenAI({
      apiKey: this.configService.get('OPENAI_API_KEY'),
    });
  }

  async translate(
    text: string,
    sourceLocale: string,
    targetLocale: string,
  ): Promise<string> {
    const languageMap = {
      'zh-TW': '繁體中文',
      'en-US': 'English',
      'ja-JP': '日本語',
    };

    const sourceLang = languageMap[sourceLocale] || sourceLocale;
    const targetLang = languageMap[targetLocale] || targetLocale;

    try {
      const response = await this.openai.chat.completions.create({
        model: 'gpt-4o-mini',
        messages: [
          {
            role: 'system',
            content: `你是專業的翻譯助手。請將以下${sourceLang}文字翻譯成${targetLang}。只回傳翻譯結果,不要加上任何說明。保持專業且符合餐飲業用語。`,
          },
          {
            role: 'user',
            content: text,
          },
        ],
        temperature: 0.3,
      });

      return response.choices[0].message.content.trim();
    } catch (error) {
      console.error('Translation error:', error);
      return text; // 翻譯失敗時回傳原文
    }
  }

  // 批次翻譯
  async batchTranslate(
    texts: string[],
    sourceLocale: string,
    targetLocale: string,
  ): Promise<string[]> {
    const promises = texts.map(text =>
      this.translate(text, sourceLocale, targetLocale),
    );
    return await Promise.all(promises);
  }
}
```

---

### Controller 層

```typescript
// src/products/products.controller.ts
import { Controller, Get, Post, Patch, Param, Body, Query } from '@nestjs/common';
import { ProductsService } from './products.service';

@Controller('products')
export class ProductsController {
  constructor(private readonly productsService: ProductsService) {}

  // 建立商品 (可選自動翻譯)
  @Post()
  create(
    @Body() dto: CreateProductDto,
    @Query('autoTranslate') autoTranslate: boolean = true,
  ) {
    return this.productsService.create(dto, autoTranslate);
  }

  // 取得商品 (支援多語言)
  @Get(':uid')
  findOne(
    @Param('uid') uid: string,
    @Query('locale') locale: string = 'zh-TW',
  ) {
    return this.productsService.findByUid(uid, locale);
  }

  // 手動觸發 AI 翻譯
  @Post(':uid/translate')
  async translateProduct(
    @Param('uid') uid: string,
    @Body('locales') locales: string[],
  ) {
    const product = await this.productsService.findByUid(uid);
    return await this.productsService.translateProduct(product.id, locales);
  }

  // 更新翻譯
  @Patch(':uid/translations/:locale')
  updateTranslation(
    @Param('uid') uid: string,
    @Param('locale') locale: string,
    @Body() dto: UpdateTranslationDto,
  ) {
    // 先取得 product
    const product = await this.productsService.findByUid(uid);
    return this.productsService.updateTranslation(product.id, locale, dto);
  }
}
```

---

## 🎨 前端實作

### API 服務

```typescript
// src/services/products.service.ts
import api from './api';

export const productsService = {
  // 取得商品 (自動使用當前語言)
  async getByUid(uid: string, locale?: string) {
    const currentLocale = locale || localStorage.getItem('locale') || 'zh-TW';
    const response = await api.get(`/products/${uid}`, {
      params: { locale: currentLocale },
    });
    return response.data.data;
  },

  // 建立商品 (自動翻譯)
  async create(data: any, autoTranslate: boolean = true) {
    const response = await api.post('/products', data, {
      params: { autoTranslate },
    });
    return response.data.data;
  },

  // 手動翻譯商品
  async translate(uid: string, locales: string[]) {
    const response = await api.post(`/products/${uid}/translate`, { locales });
    return response.data.data;
  },

  // 更新翻譯
  async updateTranslation(uid: string, locale: string, data: any) {
    const response = await api.patch(
      `/products/${uid}/translations/${locale}`,
      data,
    );
    return response.data.data;
  },
};
```

### 商品表單元件 (含翻譯功能)

```vue
<!-- src/components/products/ProductForm.vue -->
<template>
  <q-form @submit="onSubmit">
    <!-- 基本資訊 (繁中) -->
    <q-input
      v-model="form.name"
      label="商品名稱 (繁中)"
      required
    />
    
    <q-input
      v-model="form.description"
      type="textarea"
      label="商品描述 (繁中)"
    />

    <!-- 自動翻譯選項 -->
    <q-toggle
      v-model="autoTranslate"
      label="儲存後自動翻譯為其他語言"
    />

    <!-- 翻譯語言選擇 -->
    <q-select
      v-if="autoTranslate"
      v-model="targetLocales"
      :options="localeOptions"
      label="翻譯語言"
      multiple
      emit-value
      map-options
    />

    <q-btn type="submit" label="儲存" color="primary" />
  </q-form>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { productsService } from '@/services/products.service';
import { useQuasar } from 'quasar';

const $q = useQuasar();

const form = ref({
  name: '',
  description: '',
  basePrice: 0,
});

const autoTranslate = ref(true);
const targetLocales = ref(['en-US', 'ja-JP']);

const localeOptions = [
  { label: 'English', value: 'en-US' },
  { label: '日本語', value: 'ja-JP' },
];

async function onSubmit() {
  try {
    $q.loading.show({ message: '儲存中...' });

    const product = await productsService.create(form.value, autoTranslate.value);

    $q.notify({
      type: 'positive',
      message: autoTranslate.value
        ? '商品已建立並正在翻譯...'
        : '商品已建立',
    });

    // 重置表單
    form.value = { name: '', description: '', basePrice: 0 };
  } catch (error) {
    $q.notify({
      type: 'negative',
      message: '儲存失敗',
    });
  } finally {
    $q.loading.hide();
  }
}
</script>
```

### 翻譯管理元件

```vue
<!-- src/components/products/TranslationManager.vue -->
<template>
  <q-card>
    <q-card-section>
      <div class="text-h6">商品翻譯管理</div>
    </q-card-section>

    <q-card-section>
      <!-- 語言切換 -->
      <q-tabs v-model="currentLocale" dense>
        <q-tab name="zh-TW" label="繁中 (原文)" />
        <q-tab name="en-US" label="English" />
        <q-tab name="ja-JP" label="日本語" />
      </q-tabs>

      <q-separator />

      <q-tab-panels v-model="currentLocale" animated>
        <!-- 繁中 (原文) -->
        <q-tab-panel name="zh-TW">
          <div class="q-gutter-md">
            <q-input v-model="product.name" label="商品名稱" readonly />
            <q-input
              v-model="product.description"
              type="textarea"
              label="商品描述"
              readonly
            />
          </div>
        </q-tab-panel>

        <!-- 英文翻譯 -->
        <q-tab-panel name="en-US">
          <div class="q-gutter-md">
            <q-input
              v-model="translations['en-US'].name"
              label="Product Name"
            />
            <q-input
              v-model="translations['en-US'].description"
              type="textarea"
              label="Description"
            />
            <q-btn
              label="儲存翻譯"
              color="primary"
              @click="saveTranslation('en-US')"
            />
            <q-btn
              label="AI 重新翻譯"
              color="secondary"
              outline
              @click="retranslate('en-US')"
            />
          </div>
        </q-tab-panel>

        <!-- 日文翻譯 -->
        <q-tab-panel name="ja-JP">
          <!-- 類似英文 -->
        </q-tab-panel>
      </q-tab-panels>
    </q-card-section>
  </q-card>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { productsService } from '@/services/products.service';

const props = defineProps<{
  productUid: string;
}>();

const currentLocale = ref('zh-TW');
const product = ref<any>({});
const translations = ref<any>({
  'en-US': { name: '', description: '' },
  'ja-JP': { name: '', description: '' },
});

onMounted(async () => {
  // 載入商品資料
  product.value = await productsService.getByUid(props.productUid, 'zh-TW');
  
  // 載入翻譯
  const enProduct = await productsService.getByUid(props.productUid, 'en-US');
  const jaProduct = await productsService.getByUid(props.productUid, 'ja-JP');
  
  translations.value['en-US'] = {
    name: enProduct.name,
    description: enProduct.description,
  };
  
  translations.value['ja-JP'] = {
    name: jaProduct.name,
    description: jaProduct.description,
  };
});

async function saveTranslation(locale: string) {
  await productsService.updateTranslation(
    props.productUid,
    locale,
    translations.value[locale],
  );
  // 顯示成功訊息
}

async function retranslate(locale: string) {
  await productsService.translate(props.productUid, [locale]);
  // 重新載入翻譯
}
</script>
```

---

## 🔧 最佳實踐

### 1. 翻譯快取

```typescript
// 快取翻譯結果,避免重複呼叫 AI API
@Injectable()
export class TranslationService {
  private cache = new Map<string, string>();

  async translate(text: string, source: string, target: string) {
    const cacheKey = `${text}:${source}:${target}`;
    
    if (this.cache.has(cacheKey)) {
      return this.cache.get(cacheKey);
    }

    const result = await this.callAI(text, source, target);
    this.cache.set(cacheKey, result);
    
    return result;
  }
}
```

### 2. 批次翻譯

新增多個商品時,批次呼叫翻譯 API 以提升效率。

### 3. 翻譯佇列

使用訊息佇列 (如 Bull) 處理翻譯任務,避免阻塞主流程。

```typescript
// 使用 Bull Queue
@Processor('translation')
export class TranslationProcessor {
  @Process('translate-product')
  async handleTranslation(job: Job) {
    const { productId, locales } = job.data;
    await this.productsService.translateProduct(productId, locales);
  }
}
```

---

## 📚 相關資源

- [OpenAI API 文件](https://platform.openai.com/docs/api-reference)
- [Google Cloud Translation API](https://cloud.google.com/translate/docs)
- [資料庫設計](./database_design.md)
- [多國語系指南](./I18N_GUIDE.md)
