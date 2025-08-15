# Mazer - Bootstrap 5 Admin Dashboard Template

## Описание

Mazer - это современный админ дашборд, построенный на Bootstrap 5 с использованием Laravel Mix для сборки. Шаблон предоставляет готовую основу для создания профессиональных административных интерфейсов с современным дизайном и богатым функционалом.

## Особенности

- **Bootstrap 5.0.0-beta1**: Построен на бета версии Bootstrap 5
- **Laravel Mix**: Система сборки на основе Webpack
- **Responsive Design**: Полностью адаптивный дизайн для всех устройств
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Clean Code**: Чистый и структурированный код
- **Fast Loading**: Оптимизирован для быстрой загрузки
- **Rich Components**: Богатый набор компонентов и плагинов
- **Cross Browser**: Поддержка всех современных браузеров
- **MIT License**: Свободное использование для коммерческих и некоммерческих проектов
- **Well Documented**: Хорошая документация для быстрого старта

## Технологии

### Основные технологии
- **Bootstrap 5.0.0-beta1**: CSS фреймворк для адаптивности
- **HTML5**: Семантическая разметка
- **CSS3**: Современные стили и анимации
- **JavaScript**: ES6+ функциональность

### CSS библиотеки
- **Bootstrap 5.0.0-beta1**: Основной CSS фреймворк
- **SCSS**: CSS препроцессор
- **Autoprefixer**: Автоматические префиксы
- **PurgeCSS**: Удаление неиспользуемых CSS

### JavaScript библиотеки
- **@popperjs/core**: 2.6.0 - позиционирование элементов
- **Bootstrap JS**: JavaScript компоненты Bootstrap
- **ApexCharts**: 3.23.1 - библиотека для графиков
- **Chart.js**: 2.9.3 - альтернативная библиотека графиков
- **Choices.js**: 9.0.1 - улучшенные select элементы
- **Dragula**: 3.7.2 - drag & drop функциональность
- **Feather Icons**: 4.28.0 - красивые SVG иконки
- **Perfect Scrollbar**: 1.5.0 - кастомные скроллбары
- **Quill**: 1.3.7 - WYSIWYG редактор
- **Rater.js**: 1.0.1 - рейтинг системы
- **Simple DataTables**: 2.1.13 - легкие таблицы
- **SweetAlert2**: 10.13.0 - красивые алерты
- **Toastify.js**: 1.8.0 - уведомления
- **Toastr**: 2.1.4 - альтернативные уведомления

### Инструменты сборки
- **Laravel Mix**: 6.0.10 - система сборки
- **Webpack**: 5.15.0 - модульный бандлер
- **Sass**: 1.26.11 - CSS препроцессор
- **PostCSS**: 8.2.4 - обработка CSS
- **Browser-sync**: 2.26.13 - синхронизация браузеров
- **Nunjucks**: 3.2.1 - шаблонизатор

## Структура проекта

```
mazer-1.0.0/
├── src/                   # Исходные файлы
│   ├── scss/             # SCSS файлы
│   ├── js/               # JavaScript файлы
│   ├── assets/           # Ресурсы
│   └── nunjucks/         # Nunjucks шаблоны
├── dist/                  # Собранные файлы
├── webpack.mix.js         # Конфигурация Laravel Mix
├── package.json           # Зависимости и скрипты
├── LICENSE                # Лицензия
└── README.md              # Документация
```

## Установка

1. **Клонирование репозитория**:
   ```bash
   git clone [repository-url]
   cd mazer-1.0.0
   ```

2. **Установка зависимостей**:
   ```bash
   npm install
   # или
   yarn install
   ```

3. **Запуск в режиме разработки**:
   ```bash
   npm run dev
   # или
   yarn dev
   ```

4. **Сборка для продакшена**:
   ```bash
   npm run prod
   # или
   yarn prod
   ```

## Кастомизация

### Bootstrap тема
Настройка Bootstrap в `src/scss/_bootstrap.scss`:
```scss
// Переопределение переменных Bootstrap 5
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

### Laravel Mix конфигурация
Настройка в `webpack.mix.js`:
```javascript
const mix = require('laravel-mix');

mix.js('src/js/app.js', 'dist/js')
   .sass('src/scss/app.scss', 'dist/css')
   .options({
       processCssUrls: false,
       postCss: [
           require('autoprefixer'),
           require('purgecss')({
               content: ['src/**/*.html', 'src/**/*.js'],
               defaultExtractor: content => content.match(/[\w-/:]+(?<!:)/g) || []
           })
       ]
   })
   .version();
```

## Responsive Design

Mazer полностью адаптивен и поддерживает:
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

## Laravel Mix Build System

### Основные команды
```bash
# Запуск в режиме разработки
npm run dev

# Наблюдение за файлами
npm run watch

# Горячая перезагрузка
npm run hot

# Сборка для продакшена
npm run prod
```

### Оптимизация
- **CSS Minification**: Минификация CSS файлов
- **JavaScript Minification**: Минификация JS файлов
- **Image Optimization**: Оптимизация изображений
- **Source Maps**: Карты исходного кода
- **PurgeCSS**: Удаление неиспользуемого CSS
- **Autoprefixer**: Автоматические CSS префиксы

## Компоненты

### Графики и диаграммы
```javascript
// ApexCharts
import ApexCharts from 'apexcharts';

const chartOptions = {
    chart: {
        type: 'line'
    },
    series: [{
        name: 'Продажи',
        data: [30, 40, 35, 50, 49, 60]
    }],
    xaxis: {
        categories: ['Янв', 'Фев', 'Мар', 'Апр', 'Май', 'Июн']
    }
};

const chart = new ApexCharts(document.querySelector("#chart"), chartOptions);
chart.render();
```

### Таблицы
```javascript
// Simple DataTables
import DataTable from 'simple-datatables';

const dataTable = new DataTable('#myTable', {
    searchable: true,
    sortable: true,
    perPage: 10
});
```

### Уведомления
```javascript
// SweetAlert2
import Swal from 'sweetalert2';

Swal.fire({
    title: 'Успешно!',
    text: 'Операция выполнена',
    icon: 'success',
    confirmButtonText: 'OK'
});

// Toastify
import Toastify from 'toastify-js';

Toastify({
    text: "Уведомление",
    duration: 3000,
    gravity: "top",
    position: "right"
}).showToast();
```

## Поддерживаемые браузеры

- Chrome (последние версии)
- Firefox (последние версии)
- Safari (последние версии)
- Edge (последние версии)

## Производительность

- **Optimized CSS**: Оптимизированные CSS файлы
- **Minified JS**: Минифицированные JavaScript файлы
- **Image Optimization**: Оптимизация изображений
- **PurgeCSS**: Удаление неиспользуемого CSS
- **Laravel Mix**: Автоматизация сборки
- **CDN Ready**: Готовность к использованию CDN

## Развертывание

### Продакшн сборка
```bash
# Сборка для продакшена
npm run prod

# Загрузите содержимое папки dist на ваш хостинг
```

### GitHub Pages
```bash
# Сборка
npm run prod

# Развертывание
git add dist -f
git commit -m "Deploy to GitHub Pages"
git subtree push --prefix dist origin gh-pages
```

## Лицензия

MIT License - свободное использование для коммерческих и некоммерческих проектов.

## Поддержка

- **GitHub**: Основной репозиторий проекта
- **Documentation**: Bootstrap 5 и Laravel Mix документация
- **Issues**: Отчеты об ошибках и предложения

## Версия

Текущая версия: 1.0.0

## Автор

zuramai - разработчик Mazer шаблона

## Особенности Mazer

- **Bootstrap 5**: Последняя версия Bootstrap
- **Laravel Mix**: Современная система сборки
- **Rich Components**: Богатый набор компонентов
- **Performance**: Оптимизированная производительность
- **Developer Experience**: Отличный опыт разработки
- **Responsive**: Полностью адаптивный дизайн
- **Modern Stack**: Современный стек технологий
- **Well Organized**: Хорошо организованная структура
