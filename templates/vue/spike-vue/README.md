# Spike Vue - Vue.js Admin Dashboard Template

## Описание

Spike Vue - это современный админ дашборд, построенный на Vue.js 3 с использованием Composition API и Vite. Шаблон предоставляет быструю и отзывчивую основу для создания административных интерфейсов с использованием прогрессивного JavaScript фреймворка.

## 🚀 Особенности

- **Vue.js 3** - Использует последнюю версию Vue с Composition API
- **Vite** - Быстрый сборщик для современной веб-разработки
- **Composition API** - Новый способ организации логики компонентов
- **TypeScript Support** - Полная поддержка TypeScript (опционально)
- **Responsive Design** - Адаптивный дизайн для всех устройств
- **Dark/Light Mode** - Поддержка темной и светлой темы
- **Fast Performance** - Оптимизирован для быстрой загрузки
- **Hot Module Replacement** - Мгновенное обновление при изменениях

## 🛠️ Технологии

- **Frontend Framework**: Vue.js 3
- **Build Tool**: Vite
- **Language**: JavaScript/TypeScript
- **Styling**: CSS/SCSS
- **State Management**: Pinia (Vue 3) или Vuex
- **Package Manager**: npm/yarn
- **Router**: Vue Router 4

## 📦 Установка

1. **Клонируйте репозиторий:**
   ```bash
   git clone <repository-url>
   cd templates/vue/spike-vue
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
   http://localhost:5173
   ```

## 🏗️ Структура проекта

```
spike-vue/
├── public/                 # Статические файлы
├── src/                    # Исходный код
│   ├── assets/            # Ресурсы (изображения, стили)
│   ├── components/        # Vue компоненты
│   │   ├── common/        # Общие компоненты
│   │   ├── layout/        # Компоненты макета
│   │   └── ui/            # UI элементы
│   ├── composables/       # Composition API функции
│   ├── layouts/           # Макеты страниц
│   ├── pages/             # Страницы приложения
│   ├── router/            # Конфигурация маршрутизации
│   ├── stores/            # Управление состоянием (Pinia/Vuex)
│   ├── styles/            # Глобальные стили
│   ├── utils/             # Утилиты и хелперы
│   ├── App.vue            # Корневой компонент
│   └── main.js            # Точка входа
├── index.html             # HTML шаблон
├── package.json           # Зависимости и скрипты
├── vite.config.js         # Конфигурация Vite
└── README.md              # Документация
```

## 🎨 Кастомизация

### Изменение цветовой схемы

Отредактируйте CSS переменные в `src/styles/variables.css`:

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

Создайте новый компонент в `src/pages/`:

```vue
<!-- src/pages/Analytics.vue -->
<template>
  <div class="analytics-page">
    <h1>Analytics Dashboard</h1>
    <!-- Ваш контент -->
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const title = ref('Analytics')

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

Добавьте маршрут в `src/router/index.js`:

```javascript
import Analytics from '@/pages/Analytics.vue'

const routes = [
  // ... существующие маршруты
  {
    path: '/analytics',
    name: 'Analytics',
    component: Analytics,
    meta: { requiresAuth: true }
  }
]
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

### Netlify/Vercel

1. Подключите ваш GitHub репозиторий к платформе
2. Настройте команду сборки: `npm run build`
3. Укажите папку для публикации: `dist`

### Другие платформы

```bash
# Сборка для продакшена
npm run build

# Предварительный просмотр сборки
npm run preview
```

## 🔧 Скрипты

- `npm run dev` - Запуск в режиме разработки
- `npm run build` - Сборка для продакшена
- `npm run preview` - Предварительный просмотр сборки
- `npm run lint` - Проверка кода ESLint
- `npm run type-check` - Проверка TypeScript типов (если используется)

## 🎯 Vue 3 Composition API

### Пример использования

```vue
<template>
  <div class="counter">
    <h2>Count: {{ count }}</h2>
    <button @click="increment">Increment</button>
    <button @click="decrement">Decrement</button>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const count = ref(0)
const doubleCount = computed(() => count.value * 2)

const increment = () => count.value++
const decrement = () => count.value--

onMounted(() => {
  console.log('Counter component mounted')
})
</script>
```

## 📚 Документация

- [Vue.js 3 Documentation](https://vuejs.org/)
- [Vite Documentation](https://vitejs.dev/)
- [Vue Router 4](https://router.vuejs.org/)
- [Pinia State Management](https://pinia.vuejs.org/)

## 🤝 Поддержка

Если у вас есть вопросы или проблемы:

- Создайте Issue в репозитории
- Обратитесь к документации Vue.js
- Проверьте Vue.js Community на Discord
- Посетите Stack Overflow

## 📄 Лицензия

Этот шаблон распространяется под лицензией MIT. См. файл LICENSE для подробностей.

---

**Spike Vue** - создан для быстрой разработки современных админ панелей на Vue.js 3.
