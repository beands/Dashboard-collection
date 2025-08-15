# AdminLTE - Bootstrap Admin Dashboard Template

## Описание

AdminLTE - это популярный бесплатный HTML/CSS шаблон админ панели, построенный на Bootstrap 4. Шаблон предоставляет готовую основу для создания современных административных интерфейсов с богатым набором компонентов и плагинов.

## Особенности

- **Bootstrap 4**: Построен на стабильной версии Bootstrap 4.6.0
- **Responsive Design**: Полностью адаптивный дизайн для всех устройств
- **Rich Components**: Богатый набор готовых компонентов и виджетов
- **Multiple Layouts**: Несколько вариантов макетов (index.html, index2.html, index3.html)
- **Plugin Integration**: Интеграция с популярными плагинами и библиотеками
- **SCSS Support**: Поддержка SCSS для кастомизации
- **Modern Build Tools**: Использует современные инструменты сборки (Rollup, PostCSS, Terser)
- **Font Awesome**: Встроенная поддержка Font Awesome иконок
- **Chart.js**: Интеграция с Chart.js для графиков и диаграмм
- **DataTables**: Поддержка DataTables для работы с таблицами

## Технологии

- **Frontend Framework**: Bootstrap 4.6.0
- **CSS Preprocessor**: SCSS
- **JavaScript**: ES6+ с поддержкой модулей
- **Build Tools**: Rollup, PostCSS, Terser, CleanCSS
- **Package Manager**: npm
- **Development Server**: Browser-sync
- **Code Quality**: ESLint, Stylelint
- **Documentation**: Jekyll

## Структура проекта

```
AdminLTE-3.1.0/
├── build/           # Конфигурационные файлы сборки
├── dist/            # Скомпилированные файлы
├── docs/            # Документация
├── pages/           # Дополнительные страницы
├── plugins/         # Плагины и расширения
├── build/scss/      # SCSS исходники
├── build/js/        # JavaScript исходники
├── index.html       # Основная страница
├── index2.html      # Альтернативный макет
├── index3.html      # Третий вариант макета
├── starter.html     # Минимальный шаблон
└── package.json     # Зависимости и скрипты
```

## Установка

1. **Клонирование репозитория**:
   ```bash
   git clone https://github.com/ColorlibHQ/AdminLTE.git
   cd AdminLTE
   ```

2. **Установка зависимостей**:
   ```bash
   npm install
   ```

3. **Сборка проекта**:
   ```bash
   npm run production
   ```

4. **Запуск в режиме разработки**:
   ```bash
   npm run dev
   ```

## Кастомизация

### SCSS переменные
Основные переменные находятся в `build/scss/_variables.scss`:
```scss
$primary: #007bff;
$secondary: #6c757d;
$success: #28a745;
$info: #17a2b8;
$warning: #ffc107;
$danger: #dc3545;
$light: #f8f9fa;
$dark: #343a40;
```

### Компиляция SCSS
```bash
npm run css-compile
npm run css-prefix
npm run css-minify
```

### JavaScript модули
JavaScript код организован в модули и собирается с помощью Rollup:
```bash
npm run js-compile
npm run js-minify
```

## Responsive Design

AdminLTE полностью адаптивен и поддерживает:
- **Mobile First**: Принцип "сначала мобильные"
- **Breakpoints**: Стандартные брейкпоинты Bootstrap
- **Touch Friendly**: Оптимизация для сенсорных устройств
- **Flexible Layouts**: Гибкие макеты для разных размеров экрана

## Поддерживаемые браузеры

- Chrome (последние версии)
- Firefox (последние версии)
- Safari (последние версии)
- Edge (последние версии)
- Internet Explorer 11+

## Лицензия

MIT License - свободное использование для коммерческих и некоммерческих проектов.

## Поддержка

- **GitHub**: https://github.com/ColorlibHQ/AdminLTE
- **Документация**: https://adminlte.io/docs
- **Issues**: https://github.com/ColorlibHQ/AdminLTE/issues
- **Демо**: https://adminlte.io/themes/v3

## Версия

Текущая версия: 3.1.0

## Автор

Colorlib - https://colorlib.com
