# Argon Dashboard Tailwind - Tailwind CSS Admin Dashboard Template

## Описание

Argon Dashboard Tailwind - это современный админ дашборд, построенный на Tailwind CSS 3.0. Шаблон предоставляет готовую основу для создания административных интерфейсов с использованием утилитарного подхода к CSS и современного дизайна в стиле Argon.

## Особенности

- **Tailwind CSS 3.0.19**: Построен на последней версии Tailwind CSS
- **Utility-First CSS**: Утилитарный подход к стилизации
- **Argon Design**: Современный дизайн в стиле Argon
- **Responsive Design**: Полностью адаптивный дизайн
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Clean Code**: Чистый и структурированный код
- **Fast Loading**: Оптимизирован для быстрой загрузки
- **Customizable**: Легко настраиваемый дизайн
- **Cross Browser**: Поддержка всех современных браузеров
- **PostCSS Integration**: Интеграция с PostCSS для расширенной функциональности

## Технологии

### Основные технологии
- **Tailwind CSS**: 3.0.19 - утилитарный CSS фреймворк
- **PostCSS**: 8.4.6 - инструмент для трансформации CSS
- **Autoprefixer**: 10.4.2 - автоматическое добавление префиксов
- **PostCSS CLI**: 9.1.0 - командная строка для PostCSS

### Дополнительные библиотеки
- **Highlight.js**: 11.4.0 - подсветка синтаксиса кода
- **Tailwind CSS Transforms**: 2.2.0 - дополнительные трансформации
- **CLI**: 1.0.1 - инструменты командной строки

### Инструменты сборки
- **Tailwind CLI**: Встроенный инструмент сборки
- **PostCSS**: Обработка CSS после компиляции
- **Autoprefixer**: Автоматические CSS префиксы

## Структура проекта

```
argon-dashboard-tailwind-1.0.1/
├── src/                    # Исходные файлы
│   └── styles.css         # Основной CSS файл с Tailwind директивами
├── build/                  # Скомпилированные файлы
│   └── assets/
│       └── css/           # Скомпилированный CSS
├── tailwind.config.js      # Конфигурация Tailwind CSS
├── postcss.config.js       # Конфигурация PostCSS
├── package.json            # Зависимости и скрипты
├── LICENSE                 # Лицензия
├── CHANGELOG.md            # История изменений
└── README.md               # Документация
```

## Установка

1. **Клонирование репозитория**:
   ```bash
   git clone [repository-url]
   cd argon-dashboard-tailwind-1.0.1
   ```

2. **Установка зависимостей**:
   ```bash
   npm install
   ```

3. **Сборка CSS**:
   ```bash
   npm run build
   ```

4. **Запуск локального сервера**:
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Node.js
   npx serve build/
   
   # PHP
   php -S localhost:8000 -t build/
   ```

## Кастомизация

### Tailwind конфигурация
Основные настройки находятся в `tailwind.config.js`:
```javascript
module.exports = {
  content: [
    "./src/**/*.{html,js,jsx,ts,tsx}",
    "./build/**/*.html"
  ],
  theme: {
    extend: {
      colors: {
        primary: '#5E72E4',
        secondary: '#F7FAFC',
        success: '#2DCE89',
        info: '#11CDEF',
        warning: '#FB6340',
        danger: '#F5365C',
      },
      fontFamily: {
        sans: ['Inter', 'sans-serif'],
      },
    },
  },
  plugins: [
    require('tailwindcss-transforms'),
  ],
}
```

### CSS переменные
Основные стили в `src/styles.css`:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .btn-primary {
    @apply bg-primary text-white px-4 py-2 rounded-lg hover:bg-primary-dark transition-colors;
  }
  
  .card {
    @apply bg-white rounded-lg shadow-md p-6;
  }
}
```

### Цветовая схема
Основные цвета Argon Dashboard:
```css
:root {
  --primary: #5E72E4;      /* Основной цвет */
  --secondary: #F7FAFC;    /* Вторичный цвет */
  --success: #2DCE89;      /* Успех */
  --info: #11CDEF;         /* Информация */
  --warning: #FB6340;      /* Предупреждение */
  --danger: #F5365C;       /* Опасность */
}
```

## Utility-First подход

Tailwind CSS использует утилитарный подход к CSS:

### Примеры использования
```html
<!-- Карточка с отступами и тенью -->
<div class="bg-white rounded-lg shadow-md p-6 m-4">
  <h2 class="text-2xl font-bold text-gray-800 mb-4">Заголовок</h2>
  <p class="text-gray-600">Описание карточки</p>
</div>

<!-- Кнопка с hover эффектом -->
<button class="bg-primary hover:bg-primary-dark text-white px-6 py-3 rounded-lg transition-colors duration-200">
  Нажми меня
</button>

<!-- Адаптивная сетка -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  <!-- Элементы сетки -->
</div>
```

### Responsive классы
```html
<!-- Адаптивные размеры -->
<div class="text-sm md:text-base lg:text-lg xl:text-xl">
  Адаптивный текст
</div>

<!-- Адаптивные отступы -->
<div class="p-4 md:p-6 lg:p-8">
  Адаптивные отступы
</div>
```

## Responsive Design

Argon Dashboard Tailwind полностью адаптивен:

### Breakpoints
- **sm**: 640px и выше
- **md**: 768px и выше
- **lg**: 1024px и выше
- **xl**: 1280px и выше
- **2xl**: 1536px и выше

### Mobile First
```html
<!-- Сначала мобильные, затем десктоп -->
<div class="w-full md:w-1/2 lg:w-1/3">
  Адаптивная ширина
</div>
```

## Производительность

- **Purge CSS**: Автоматическое удаление неиспользуемых стилей
- **Minification**: Минификация CSS для продакшена
- **Tree Shaking**: Удаление неиспользуемых утилит
- **Optimized Builds**: Оптимизированные сборки

## PostCSS интеграция

```javascript
// postcss.config.js
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

## Поддерживаемые браузеры

- Chrome (последние версии)
- Firefox (последние версии)
- Safari (последние версии)
- Edge (последние версии)
- Internet Explorer 11+ (с полифилами)

## Лицензия

Creative Tim License - см. файл LICENSE для получения дополнительной информации.

## Поддержка

- **GitHub**: Основной репозиторий проекта
- **Документация**: Tailwind CSS документация
- **Issues**: Отчеты об ошибках и предложения
- **Creative Tim**: https://www.creative-tim.com

## Версия

Текущая версия: 1.0.1

## Автор

Creative Tim - https://www.creative-tim.com

## Особенности Argon Design

- **Modern Aesthetics**: Современная эстетика
- **Clean Interface**: Чистый интерфейс
- **Professional Look**: Профессиональный вид
- **User Experience**: Отличный пользовательский опыт
- **Design Consistency**: Консистентность дизайна
