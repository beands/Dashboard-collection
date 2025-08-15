# Majestic - Bootstrap 5 Landing, E-commerce & Business Template

## Описание

Majestic - это универсальный HTML/CSS шаблон, построенный на Bootstrap 5 для создания лендингов, интернет-магазинов и бизнес-сайтов. Шаблон предоставляет готовую основу для различных типов веб-проектов с современным дизайном и богатым функционалом.

## Особенности

- **Bootstrap 5.0.1**: Построен на последней версии Bootstrap
- **Multiple Use Cases**: Подходит для лендингов, e-commerce и бизнес-сайтов
- **Gulp Build System**: Автоматизация сборки и оптимизации
- **Responsive Design**: Полностью адаптивный дизайн для всех устройств
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Clean Code**: Чистый и структурированный код
- **Fast Loading**: Оптимизирован для быстрой загрузки
- **Cross Browser**: Поддержка всех современных браузеров
- **RTL Support**: Поддержка языков справа налево
- **SEO Ready**: Готовность к поисковой оптимизации

## Технологии

### Основные технологии
- **Bootstrap 5.0.1**: CSS фреймворк для адаптивности
- **HTML5**: Семантическая разметка
- **CSS3**: Современные стили и анимации
- **JavaScript**: ES6+ функциональность

### CSS библиотеки
- **Bootstrap 5.0.1**: Основной CSS фреймворк
- **SCSS**: CSS препроцессор
- **Autoprefixer**: Автоматические префиксы
- **RTL CSS**: Поддержка RTL языков

### JavaScript библиотеки
- **@popperjs/core**: 2.6.0 - позиционирование элементов
- **Bootstrap JS**: JavaScript компоненты Bootstrap
- **Feather Icons**: 4.28.0 - красивые SVG иконки
- **is.js**: 0.9.0 - утилиты для проверки типов

### Инструменты сборки
- **Gulp**: 4.0.2 - система сборки
- **Babel**: 7.10.4 - транспиляция JavaScript
- **Sass**: CSS препроцессор
- **Browser-sync**: 2.26.10 - синхронизация браузеров
- **Webpack Stream**: 6.1.0 - модульная сборка

## Структура проекта

```
majestic-v1.0.1/
├── public/              # Публичные файлы
├── src/                 # Исходные файлы
│   ├── scss/           # SCSS файлы
│   ├── js/             # JavaScript файлы
│   ├── pug/            # Pug шаблоны
│   └── assets/         # Ресурсы
├── gulp/                # Gulp задачи
├── gulpfile.js          # Основной файл Gulp
├── .babelrc             # Конфигурация Babel
├── .eslintrc            # Конфигурация ESLint
├── package.json         # Зависимости и скрипты
└── README.md            # Документация
```

## Use Cases

### Landing Pages
- **Product Launches**: Запуск новых продуктов
- **Service Promotions**: Продвижение услуг
- **Event Pages**: Страницы событий
- **Lead Generation**: Генерация лидов

### E-commerce
- **Online Stores**: Интернет-магазины
- **Product Catalogs**: Каталоги продуктов
- **Shopping Carts**: Корзины покупок
- **Payment Integration**: Интеграция платежей

### Business Websites
- **Corporate Sites**: Корпоративные сайты
- **Service Pages**: Страницы услуг
- **About Us**: О компании
- **Contact Forms**: Контактные формы

## Установка

1. **Клонирование репозитория**:
   ```bash
   git clone [repository-url]
   cd majestic-v1.0.1
   ```

2. **Установка зависимостей**:
   ```bash
   npm install
   ```

3. **Запуск в режиме разработки**:
   ```bash
   npm start
   ```

4. **Сборка для продакшена**:
   ```bash
   npm run build
   ```

## Кастомизация

### Bootstrap тема
Настройка Bootstrap в `src/scss/_bootstrap.scss`:
```scss
// Переопределение переменных Bootstrap
$primary: #007bff;
$secondary: #6c757d;
$success: #28a745;
$info: #17a2b8;
$warning: #ffc107;
$danger: #dc3545;

// Импорт Bootstrap
@import 'bootstrap/scss/bootstrap';
```

### SCSS переменные
Основные переменные в `src/scss/_variables.scss`:
```scss
// Цвета
$primary-color: #007bff;
$secondary-color: #6c757d;
$accent-color: #28a745;

// Размеры
$container-max-width: 1200px;
$section-padding: 80px;
$border-radius: 8px;

// Шрифты
$font-family-base: 'Inter', sans-serif;
$font-size-base: 16px;
$line-height-base: 1.6;
```

### Gulp задачи
Основные задачи в `gulpfile.js`:
```javascript
// Запуск в режиме разработки
gulp.task('start', gulp.series('clean', 'compile:all', 'serve', 'watch'));

// Сборка для продакшена
gulp.task('build', gulp.series('clean', 'compile:all', 'optimize'));

// Оптимизация
gulp.task('optimize', gulp.parallel('minify-css', 'minify-js', 'optimize-images'));
```

## Responsive Design

Majestic полностью адаптивен и поддерживает:
- **Mobile First**: Принцип "сначала мобильные"
- **Breakpoints**: Bootstrap 5 брейкпоинты
- **Touch Friendly**: Оптимизация для сенсорных устройств
- **Flexible Layouts**: Гибкие макеты для разных размеров экрана

### Bootstrap 5 Grid
```html
<!-- Адаптивная сетка -->
<div class="container-fluid">
  <div class="row">
    <div class="col-12 col-sm-6 col-md-4 col-lg-3">
      <!-- Элемент сетки -->
    </div>
  </div>
</div>

<!-- Адаптивные утилиты -->
<div class="d-none d-md-block">Скрыто на мобильных</div>
<div class="d-md-none">Только на мобильных</div>
```

## Gulp Build System

### Основные задачи
```bash
# Запуск всех задач
gulp

# Только сборка
gulp compile:all

# Продакшн сборка
gulp build

# Очистка
gulp clean

# Наблюдение за файлами
gulp watch
```

### Оптимизация
- **CSS Minification**: Минификация CSS файлов
- **JavaScript Minification**: Минификация JS файлов
- **Image Optimization**: Оптимизация изображений
- **Source Maps**: Карты исходного кода
- **Autoprefixer**: Автоматические CSS префиксы

## Поддерживаемые браузеры

- Chrome (последние 5 версии)
- Firefox (последние 5 версии)
- Safari (последние 5 версии)
- Edge (последние 5 версии)

## Производительность

- **Optimized CSS**: Оптимизированные CSS файлы
- **Minified JS**: Минифицированные JavaScript файлы
- **Image Optimization**: Оптимизация изображений
- **Gulp Build**: Автоматизация сборки
- **CDN Ready**: Готовность к использованию CDN

## Развертывание

### GitHub Pages
```bash
# Развертывание на GitHub Pages
npm run deploy

# Отладка развертывания
npm run deploy:debug
```

### Ручное развертывание
```bash
# Сборка для продакшена
npm run build

# Загрузите содержимое папки live на ваш хостинг
```

## Лицензия

ISC License - свободное использование для коммерческих и некоммерческих проектов.

## Поддержка

- **GitHub**: Основной репозиторий проекта
- **Documentation**: Bootstrap 5 и Gulp документация
- **Issues**: Отчеты об ошибках и предложения

## Версия

Текущая версия: 1.0.1

## Автор

Разработан для создания универсальных веб-сайтов с использованием Bootstrap 5 и Gulp.

## Особенности Majestic

- **Universal Template**: Универсальный шаблон
- **Multiple Use Cases**: Различные варианты использования
- **Bootstrap 5**: Последняя версия Bootstrap
- **Gulp Build**: Автоматизация сборки
- **Performance**: Оптимизированная производительность
- **Developer Experience**: Отличный опыт разработки
- **Responsive**: Полностью адаптивный дизайн
- **RTL Support**: Поддержка RTL языков
