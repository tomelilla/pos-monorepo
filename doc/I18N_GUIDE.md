# 多國語系 (i18n) 實作指南

> **補充章節**: 客戶端多國語系實作

本章節說明如何在 Vue.js + Quasar 專案中實作多國語系支援。

## 🌍 支援語言

- **繁體中文** (zh-TW) - 預設語言
- **英文** (en-US)
- **日文** (ja-JP)
- 可擴展其他語言

---

## 🚀 安裝與設定

### 1. 安裝 Vue I18n

```bash
cd packages/pos-customer
pnpm add vue-i18n@9
```

### 2. 建立語言檔案結構

```bash
mkdir -p src/i18n/locales
```

```
src/i18n/
├── index.ts           # i18n 設定
└── locales/
    ├── zh-TW.ts       # 繁體中文
    ├── en-US.ts       # 英文
    └── ja-JP.ts       # 日文
```

---

## 📝 語言檔案定義

### 繁體中文 (zh-TW.ts)

```typescript
// src/i18n/locales/zh-TW.ts
export default {
  common: {
    confirm: '確認',
    cancel: '取消',
    save: '儲存',
    delete: '刪除',
    edit: '編輯',
    search: '搜尋',
    loading: '載入中...',
    noData: '無資料',
  },
  nav: {
    home: '首頁',
    menu: '菜單',
    cart: '購物車',
    orders: '訂單',
    profile: '個人資料',
  },
  product: {
    name: '商品名稱',
    price: '價格',
    description: '描述',
    addToCart: '加入購物車',
    outOfStock: '已售完',
    customization: '客製化',
  },
  customization: {
    sugar: '甜度',
    ice: '冰塊',
    milk: '奶量',
    temperature: '溫度',
    sugarLevels: {
      0: '無糖',
      3: '微糖',
      5: '半糖',
      7: '少糖',
      10: '全糖',
    },
    iceLevels: {
      0: '去冰',
      3: '微冰',
      5: '半冰',
      7: '少冰',
      10: '正常冰',
    },
  },
  cart: {
    title: '購物車',
    empty: '購物車是空的',
    subtotal: '小計',
    total: '總計',
    checkout: '結帳',
    itemCount: '{count} 項商品',
  },
  order: {
    orderNumber: '訂單編號',
    orderTime: '訂單時間',
    status: '狀態',
    statusPending: '待處理',
    statusPreparing: '製作中',
    statusReady: '已完成',
    statusCompleted: '已取餐',
  },
  payment: {
    method: '付款方式',
    cash: '現金',
    creditCard: '信用卡',
    mobilePay: '行動支付',
    payNow: '立即付款',
  },
  validation: {
    required: '此欄位為必填',
    email: '請輸入有效的 Email',
    phone: '請輸入有效的電話號碼',
    minLength: '至少需要 {min} 個字元',
  },
};
```

### 英文 (en-US.ts)

```typescript
// src/i18n/locales/en-US.ts
export default {
  common: {
    confirm: 'Confirm',
    cancel: 'Cancel',
    save: 'Save',
    delete: 'Delete',
    edit: 'Edit',
    search: 'Search',
    loading: 'Loading...',
    noData: 'No Data',
  },
  nav: {
    home: 'Home',
    menu: 'Menu',
    cart: 'Cart',
    orders: 'Orders',
    profile: 'Profile',
  },
  product: {
    name: 'Product Name',
    price: 'Price',
    description: 'Description',
    addToCart: 'Add to Cart',
    outOfStock: 'Out of Stock',
    customization: 'Customization',
  },
  customization: {
    sugar: 'Sugar',
    ice: 'Ice',
    milk: 'Milk',
    temperature: 'Temperature',
    sugarLevels: {
      0: 'No Sugar',
      3: 'Light',
      5: 'Half',
      7: 'Less',
      10: 'Regular',
    },
    iceLevels: {
      0: 'No Ice',
      3: 'Light Ice',
      5: 'Half Ice',
      7: 'Less Ice',
      10: 'Regular Ice',
    },
  },
  cart: {
    title: 'Shopping Cart',
    empty: 'Your cart is empty',
    subtotal: 'Subtotal',
    total: 'Total',
    checkout: 'Checkout',
    itemCount: '{count} item(s)',
  },
  order: {
    orderNumber: 'Order Number',
    orderTime: 'Order Time',
    status: 'Status',
    statusPending: 'Pending',
    statusPreparing: 'Preparing',
    statusReady: 'Ready',
    statusCompleted: 'Completed',
  },
  payment: {
    method: 'Payment Method',
    cash: 'Cash',
    creditCard: 'Credit Card',
    mobilePay: 'Mobile Pay',
    payNow: 'Pay Now',
  },
  validation: {
    required: 'This field is required',
    email: 'Please enter a valid email',
    phone: 'Please enter a valid phone number',
    minLength: 'Minimum {min} characters required',
  },
};
```

### 日文 (ja-JP.ts)

```typescript
// src/i18n/locales/ja-JP.ts
export default {
  common: {
    confirm: '確認',
    cancel: 'キャンセル',
    save: '保存',
    delete: '削除',
    edit: '編集',
    search: '検索',
    loading: '読み込み中...',
    noData: 'データなし',
  },
  nav: {
    home: 'ホーム',
    menu: 'メニュー',
    cart: 'カート',
    orders: '注文',
    profile: 'プロフィール',
  },
  product: {
    name: '商品名',
    price: '価格',
    description: '説明',
    addToCart: 'カートに追加',
    outOfStock: '売り切れ',
    customization: 'カスタマイズ',
  },
  // ... 其他翻譯
};
```

---

## ⚙️ i18n 設定

### i18n 初始化

```typescript
// src/i18n/index.ts
import { createI18n } from 'vue-i18n';
import zhTW from './locales/zh-TW';
import enUS from './locales/en-US';
import jaJP from './locales/ja-JP';

// 從 localStorage 讀取語言設定,預設為繁中
const savedLocale = localStorage.getItem('locale') || 'zh-TW';

export const i18n = createI18n({
  legacy: false, // 使用 Composition API 模式
  locale: savedLocale,
  fallbackLocale: 'zh-TW',
  messages: {
    'zh-TW': zhTW,
    'en-US': enUS,
    'ja-JP': jaJP,
  },
  globalInjection: true,
});

// 語言選項
export const localeOptions = [
  { value: 'zh-TW', label: '繁體中文', flag: '🇹🇼' },
  { value: 'en-US', label: 'English', flag: '🇺🇸' },
  { value: 'ja-JP', label: '日本語', flag: '🇯🇵' },
];
```

### 在 main.ts 中註冊

```typescript
// src/main.ts
import { createApp } from 'vue';
import { Quasar } from 'quasar';
import { i18n } from './i18n';
import App from './App.vue';

const app = createApp(App);

app.use(Quasar);
app.use(i18n);

app.mount('#app');
```

---

## 🎨 在元件中使用

### 基本用法

```vue
<template>
  <div>
    <!-- 使用 $t() -->
    <h1>{{ $t('nav.menu') }}</h1>
    
    <!-- 使用參數 -->
    <p>{{ $t('cart.itemCount', { count: cartItems.length }) }}</p>
    
    <!-- 按鈕 -->
    <q-btn :label="$t('common.confirm')" />
  </div>
</template>

<script setup lang="ts">
import { useI18n } from 'vue-i18n';

const { t, locale } = useI18n();

// 在 script 中使用
console.log(t('common.loading'));

// 切換語言
function changeLanguage(lang: string) {
  locale.value = lang;
  localStorage.setItem('locale', lang);
}
</script>
```

### 語言切換器元件

```vue
<!-- src/components/LanguageSwitcher.vue -->
<template>
  <q-btn-dropdown
    flat
    :label="currentLocaleLabel"
    icon="language"
  >
    <q-list>
      <q-item
        v-for="option in localeOptions"
        :key="option.value"
        clickable
        v-close-popup
        @click="changeLocale(option.value)"
      >
        <q-item-section avatar>
          <span class="text-h6">{{ option.flag }}</span>
        </q-item-section>
        <q-item-section>
          <q-item-label>{{ option.label }}</q-item-label>
        </q-item-section>
        <q-item-section side>
          <q-icon
            v-if="locale === option.value"
            name="check"
            color="primary"
          />
        </q-item-section>
      </q-item>
    </q-list>
  </q-btn-dropdown>
</template>

<script setup lang="ts">
import { computed } from 'vue';
import { useI18n } from 'vue-i18n';
import { localeOptions } from '@/i18n';

const { locale } = useI18n();

const currentLocaleLabel = computed(() => {
  return localeOptions.find(opt => opt.value === locale.value)?.label || '';
});

function changeLocale(newLocale: string) {
  locale.value = newLocale;
  localStorage.setItem('locale', newLocale);
  
  // 可選: 通知後端更新使用者偏好
  // await api.updateUserPreference({ locale: newLocale });
}
</script>
```

---

## 🔧 進階用法

### 複數形式

```typescript
// locales/zh-TW.ts
export default {
  cart: {
    itemCount: '沒有商品 | 1 項商品 | {count} 項商品',
  },
};

// 使用
$t('cart.itemCount', count)
```

### 日期與數字格式化

```typescript
// src/i18n/index.ts
export const i18n = createI18n({
  // ...
  datetimeFormats: {
    'zh-TW': {
      short: {
        year: 'numeric',
        month: '2-digit',
        day: '2-digit',
      },
      long: {
        year: 'numeric',
        month: 'long',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit',
      },
    },
    'en-US': {
      short: {
        year: 'numeric',
        month: '2-digit',
        day: '2-digit',
      },
      long: {
        year: 'numeric',
        month: 'long',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit',
      },
    },
  },
  numberFormats: {
    'zh-TW': {
      currency: {
        style: 'currency',
        currency: 'TWD',
      },
    },
    'en-US': {
      currency: {
        style: 'currency',
        currency: 'USD',
      },
    },
  },
});

// 使用
{{ $d(new Date(), 'long') }}
{{ $n(price, 'currency') }}
```

### 動態載入語言包 (Lazy Loading)

```typescript
// src/i18n/index.ts
import { createI18n } from 'vue-i18n';

export const i18n = createI18n({
  legacy: false,
  locale: 'zh-TW',
  fallbackLocale: 'zh-TW',
  messages: {
    'zh-TW': {}, // 預設空物件
  },
});

// 動態載入語言包
export async function loadLocaleMessages(locale: string) {
  const messages = await import(`./locales/${locale}.ts`);
  i18n.global.setLocaleMessage(locale, messages.default);
  return messages.default;
}

// 切換語言時載入
export async function setLocale(locale: string) {
  if (!i18n.global.availableLocales.includes(locale)) {
    await loadLocaleMessages(locale);
  }
  i18n.global.locale.value = locale;
  localStorage.setItem('locale', locale);
}
```

---

## 📦 共用元件庫中的 i18n

在 `packages/shared` 中也可以定義共用的翻譯:

```typescript
// packages/shared/src/i18n/common.ts
export const commonTranslations = {
  'zh-TW': {
    common: {
      confirm: '確認',
      cancel: '取消',
      // ...
    },
  },
  'en-US': {
    common: {
      confirm: 'Confirm',
      cancel: 'Cancel',
      // ...
    },
  },
};

// 在各專案中合併
import { commonTranslations } from '@pos/shared/i18n';

export const i18n = createI18n({
  messages: {
    'zh-TW': {
      ...commonTranslations['zh-TW'],
      ...localTranslations,
    },
  },
});
```

---

## 🌐 後端 API 整合

### 根據語言回傳內容

```typescript
// API 請求時帶上語言參數
const api = axios.create({
  baseURL: 'http://localhost:3000/api/v1',
});

api.interceptors.request.use((config) => {
  const locale = localStorage.getItem('locale') || 'zh-TW';
  config.headers['Accept-Language'] = locale;
  return config;
});

// 後端根據 Accept-Language 回傳對應語言的商品描述
```

---

## 📚 最佳實踐

### 1. 命名規範

✅ **使用階層式命名**:
```typescript
{
  product: {
    name: '商品名稱',
    price: '價格',
  }
}
```

❌ **避免扁平式命名**:
```typescript
{
  productName: '商品名稱',
  productPrice: '價格',
}
```

### 2. 保持一致性

所有語言檔案的 key 結構必須一致:

```typescript
// ✅ 正確
'zh-TW': { common: { confirm: '確認' } }
'en-US': { common: { confirm: 'Confirm' } }

// ❌ 錯誤
'zh-TW': { common: { confirm: '確認' } }
'en-US': { button: { confirm: 'Confirm' } }
```

### 3. 使用 TypeScript 型別

```typescript
// src/i18n/types.ts
export interface LocaleMessages {
  common: {
    confirm: string;
    cancel: string;
    // ...
  };
  product: {
    name: string;
    price: string;
    // ...
  };
}

// 確保所有語言檔案符合型別
const zhTW: LocaleMessages = {
  // ...
};
```

### 4. 提取共用翻譯

將常用的翻譯放在 shared 套件中,避免重複。

---

## 🔗 相關資源

- [Vue I18n 官方文件](https://vue-i18n.intlify.dev/)
- [Quasar i18n 整合](https://quasar.dev/options/app-internationalization)
- [ICU Message Format](https://unicode-org.github.io/icu/userguide/format_parse/messages/)
