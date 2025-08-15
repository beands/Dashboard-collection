# 📥 Руководство по установке

Это руководство поможет вам установить и настроить шаблоны из Dashboard Collection.

## 🎯 Обзор

Dashboard Collection содержит различные типы шаблонов админ панелей:
- **React Dashboard Templates** - для современных веб-приложений
- **Bootstrap Templates** - для быстрого прототипирования
- **Tailwind CSS Templates** - для гибкого дизайна
- **Next.js Templates** - для серверного рендеринга
- **Vue.js & Nuxt.js Templates** - для прогрессивных веб-приложений
- **Material UI Templates** - для Material Design

## ⚙️ Требования

### Общие требования
- Современный веб-браузер (Chrome, Firefox, Safari, Edge)
- Базовые знания HTML, CSS и JavaScript
- Текстовый редактор (VS Code, Sublime Text, Atom)

### Для React/Vue/Next.js шаблонов
- **Node.js** версии 16.0.0 или выше
- **npm** версии 8.0.0 или выше
- **Git** для клонирования репозитория

### Для Bootstrap/Tailwind шаблонов
- Веб-сервер (локальный или хостинг)
- Возможно, потребуется PHP (для некоторых шаблонов)

## 🚀 Установка

### 1. Клонирование репозитория

```bash
# Клонирование основного репозитория
git clone https://github.com/beands/dashboard-collection.git

# Переход в директорию проекта
cd dashboard-collection
```

### 2. Выбор шаблона

Перейдите в папку с нужным типом шаблона:

```bash
# Для React шаблонов
cd templates/react/dashboardkit

# Для Bootstrap шаблонов
cd templates/bootstrap/adminlte

# Для Tailwind шаблонов
cd templates/tailwind/argon-dashboard
```

### 3. Установка зависимостей

#### React/Vue/Next.js шаблоны
```bash
# Установка зависимостей
npm install

# Или с использованием Yarn
yarn install
```

#### Bootstrap/Tailwind шаблоны
```bash
# Обычно не требуют установки зависимостей
# Просто откройте index.html в браузере
```

## 🎨 Запуск шаблонов

### React/Vue/Next.js шаблоны

```bash
# Запуск в режиме разработки
npm start

# Или
npm run dev

# Сборка для продакшена
npm run build
```

### Bootstrap/Tailwind шаблоны

```bash
# Запуск локального сервера (если требуется)
python -m http.server 8000

# Или с использованием Node.js
npx serve .

# Или просто откройте index.html в браузере
```

## 🔧 Настройка

### Настройка React шаблонов

1. **Конфигурация API**
```javascript
// src/config/api.js
export const API_BASE_URL = 'https://your-api.com';
export const API_KEY = 'your-api-key';
```

2. **Настройка темы**
```javascript
// src/theme/index.js
export const theme = {
  colors: {
    primary: '#007bff',
    secondary: '#6c757d',
    // ... другие цвета
  }
};
```

3. **Настройка роутинга**
```javascript
// src/routes/index.js
import { createBrowserRouter } from 'react-router-dom';

const router = createBrowserRouter([
  {
    path: '/',
    element: <Dashboard />,
  },
  // ... другие маршруты
]);
```

### Настройка Bootstrap шаблонов

1. **Настройка цветовой схемы**
```css
/* assets/css/custom.css */
:root {
  --primary-color: #007bff;
  --secondary-color: #6c757d;
  --success-color: #28a745;
}
```

2. **Настройка навигации**
```html
<!-- В HTML файле -->
<nav class="navbar navbar-expand-lg navbar-dark bg-primary">
  <!-- Настройка меню -->
</nav>
```

### Настройка Tailwind шаблонов

1. **Настройка конфигурации**
```javascript
// tailwind.config.js
module.exports = {
  content: ['./src/**/*.{js,jsx,ts,tsx}'],
  theme: {
    extend: {
      colors: {
        primary: '#007bff',
        secondary: '#6c757d',
      },
    },
  },
  plugins: [],
};
```

## 🌐 Развертывание

### Локальное развертывание

```bash
# Сборка проекта
npm run build

# Запуск локального сервера
npx serve -s build
```

### Развертывание на хостинге

1. **Netlify**
```bash
# Установка Netlify CLI
npm install -g netlify-cli

# Развертывание
netlify deploy
```

2. **Vercel**
```bash
# Установка Vercel CLI
npm install -g vercel

# Развертывание
vercel
```

3. **GitHub Pages**
```bash
# Добавление в package.json
"homepage": "https://username.github.io/repository-name"

# Развертывание
npm run deploy
```

## 🔍 Решение проблем

### Частые проблемы

#### Ошибка "Module not found"
```bash
# Удаление node_modules и переустановка
rm -rf node_modules package-lock.json
npm install
```

#### Ошибка порта
```bash
# Изменение порта
PORT=3001 npm start
```

#### Проблемы с зависимостями
```bash
# Очистка кэша npm
npm cache clean --force

# Переустановка зависимостей
npm install
```

### Получение помощи

Если у вас возникли проблемы:
1. Проверьте [Issues](https://github.com/beands/dashboard-collection/issues)
2. Создайте новый Issue с подробным описанием проблемы
3. Обратитесь к документации конкретного шаблона

## 📚 Дополнительные ресурсы

- [React Documentation](https://reactjs.org/docs/)
- [Vue.js Documentation](https://vuejs.org/guide/)
- [Next.js Documentation](https://nextjs.org/docs)
- [Bootstrap Documentation](https://getbootstrap.com/docs/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)

## 🆘 Поддержка

Для получения поддержки:
- 📧 Email: [kruykoff@gmail.com](mailto:kruykoff@gmail.com)
- 🐙 GitHub: [@beands](https://github.com/beands)
- 🌐 Website: [https://beands-media.ru](https://beands-media.ru)

---

**Dashboard Collection** - создано с ❤️ командой Beands Media
