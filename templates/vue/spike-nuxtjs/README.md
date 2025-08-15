# Spike Nuxt.js - Nuxt.js Admin Dashboard Template

## Описание

Spike Nuxt.js - это современный админ дашборд, построенный на Nuxt.js 3 с использованием Vue.js 3 и Composition API. Шаблон предоставляет полнофункциональную основу для создания сервер-рендеринг (SSR) административных интерфейсов с автоматической оптимизацией и SEO-готовностью.

## 🚀 Особенности

- **Nuxt.js 3** - Использует последнюю версию Nuxt с Nitro сервером
- **Vue.js 3** - Основан на Vue 3 с Composition API
- **SSR/SSG** - Сервер-рендеринг и статическая генерация
- **Auto-imports** - Автоматический импорт компонентов и композаблов
- **File-based Routing** - Маршрутизация на основе файловой системы
- **TypeScript Support** - Полная поддержка TypeScript
- **Responsive Design** - Адаптивный дизайн для всех устройств
- **Dark/Light Mode** - Поддержка темной и светлой темы
- **Fast Performance** - Оптимизирован для быстрой загрузки
- **SEO Ready** - Готовность к поисковой оптимизации

## 🛠️ Технологии

- **Framework**: Nuxt.js 3
- **Frontend**: Vue.js 3
- **Build Tool**: Vite (через Nuxt)
- **Language**: JavaScript/TypeScript
- **Styling**: CSS/SCSS/Tailwind CSS
- **State Management**: Pinia (Nuxt 3) или Vuex
- **Package Manager**: npm/yarn
- **Server**: Nitro (Nuxt 3)

## 📦 Установка

1. **Клонируйте репозиторий:**
   ```bash
   git clone <repository-url>
   cd templates/vue/spike-nuxtjs
   ```

2. **Установите зависимости:**
   ```bash
   npm install
   # или
   yarn install
   ```

3. **Запустите проект:**
   ```bash
   npm run dev
   # или
   yarn dev
   ```

4. **Откройте браузер:**
   ```
   http://localhost:3000
   ```

## 🏗️ Структура проекта

```
spike-nuxtjs/
├── .nuxt/                  # Автогенерируемые файлы Nuxt
├── assets/                 # Ресурсы (изображения, стили)
├── components/             # Vue компоненты (автоимпорт)
│   ├── common/            # Общие компоненты
│   ├── layout/            # Компоненты макета
│   └── ui/                # UI элементы
├── composables/            # Composition API функции (автоимпорт)
├── layouts/                # Макеты страниц
├── middleware/             # Middleware функции
├── pages/                  # Страницы (автоматическая маршрутизация)
├── plugins/                # Nuxt плагины
├── public/                 # Статические файлы
├── server/                 # Серверные API роуты
├── stores/                 # Управление состоянием (Pinia)
├── utils/                  # Утилиты и хелперы
├── app.vue                 # Корневой компонент
├── nuxt.config.ts          # Конфигурация Nuxt
├── package.json            # Зависимости и скрипты
└── README.md               # Документация
```

## 🎨 Кастомизация

### Изменение цветовой схемы

Отредактируйте CSS переменные в `assets/css/variables.css`:

```css
:root {
  --primary-color: #3b82f6;
  --secondary-color: #64748b;
  --success-color: #10b981;
  --warning-color: #f59e0b;
  --danger-color: #ef4444;
  --background-color: #ffffff;
  --text-color: #1f2937;
}

[data-theme="dark"] {
  --background-color: #1f2937;
  --text-color: #f9fafb;
}
```

### Добавление новых страниц

Создайте новый файл в `pages/` (автоматическая маршрутизация):

```vue
<!-- pages/analytics.vue -->
<template>
  <div class="analytics-page">
    <h1>Analytics Dashboard</h1>
    <!-- Ваш контент -->
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const title = ref('Analytics')

// SEO метаданные
useHead({
  title: 'Analytics Dashboard',
  meta: [
    { name: 'description', content: 'Analytics dashboard for admin panel' }
  ]
})

onMounted(() => {
  console.log('Analytics page mounted')
})
</script>

<style scoped>
.analytics-page {
  padding: 2rem;
}
</style>
```

### Создание API роутов

Создайте файл в `server/api/`:

```typescript
// server/api/users.get.ts
export default defineEventHandler(async (event) => {
  // Получение пользователей
  return [
    { id: 1, name: 'John Doe', email: 'john@example.com' },
    { id: 2, name: 'Jane Smith', email: 'jane@example.com' }
  ]
})
```

## 📱 Responsive Design

Шаблон использует CSS Grid и Flexbox для адаптивности:

```css
.dashboard-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5rem;
  padding: 1rem;
}

@media (max-width: 768px) {
  .dashboard-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
  }
}
```

## 🚀 Деплой

### Nuxt Hosting (Рекомендуется)

1. **Nuxt Hosting:**
   ```bash
   npm run build
   npm run preview
   ```

2. **Vercel:**
   - Подключите GitHub репозиторий
   - Vercel автоматически определит Nuxt.js проект

3. **Netlify:**
   - Настройте команду сборки: `npm run build`
   - Папка для публикации: `.output/public`

### Другие платформы

```bash
# Сборка для продакшена
npm run build

# Предварительный просмотр сборки
npm run preview

# Статическая генерация
npm run generate
```

## 🔧 Скрипты

- `npm run dev` - Запуск в режиме разработки
- `npm run build` - Сборка для продакшена
- `npm run preview` - Предварительный просмотр сборки
- `npm run generate` - Статическая генерация
- `npm run lint` - Проверка кода ESLint
- `npm run type-check` - Проверка TypeScript типов

## 🎯 Nuxt 3 Features

### Auto-imports

```vue
<template>
  <div>
    <h1>{{ $t('welcome') }}</h1>
    <NuxtLink to="/dashboard">Dashboard</NuxtLink>
  </div>
</template>

<script setup>
// useHead, useRoute, useRouter автоматически импортируются
useHead({
  title: 'Welcome Page'
})

const route = useRoute()
const router = useRouter()
</script>
```

### Composables

```typescript
// composables/useAuth.ts
export const useAuth = () => {
  const user = ref(null)
  const isAuthenticated = computed(() => !!user.value)

  const login = async (credentials) => {
    // Логика аутентификации
  }

  const logout = () => {
    user.value = null
  }

  return {
    user: readonly(user),
    isAuthenticated,
    login,
    logout
  }
}
```

## 📚 Документация

- [Nuxt.js 3 Documentation](https://nuxt.com/docs)
- [Vue.js 3 Documentation](https://vuejs.org/)
- [Nuxt Modules](https://nuxt.com/modules)
- [Nitro Server](https://nitro.unjs.io/)

## 🤝 Поддержка

Если у вас есть вопросы или проблемы:

- Создайте Issue в репозитории
- Обратитесь к документации Nuxt.js
- Проверьте Nuxt.js Community на Discord
- Посетите Stack Overflow

## 📄 Лицензия

Этот шаблон распространяется под лицензией MIT. См. файл LICENSE для подробностей.

---

**Spike Nuxt.js** - создан для быстрой разработки современных SSR админ панелей на Nuxt.js 3.
