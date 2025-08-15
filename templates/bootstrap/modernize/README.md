# Modernize - Bootstrap 5 Vite Admin Dashboard Template

## Описание

Modernize - это современный админ дашборд, построенный на Bootstrap 5 с использованием Vite для сборки и ApexCharts для графиков. Шаблон предоставляет готовую основу для создания профессиональных административных интерфейсов с современным дизайном и богатым функционалом.

## Особенности

- **Bootstrap 5.2.3**: Построен на последней версии Bootstrap
- **Vite**: Быстрый инструмент сборки и разработки
- **ApexCharts**: Мощная библиотека для графиков и диаграмм
- **Responsive Design**: Полностью адаптивный дизайн для всех устройств
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Clean Code**: Чистый и структурированный код
- **Fast Loading**: Оптимизирован для быстрой загрузки
- **Cross Browser**: Поддержка всех современных браузеров
- **Sass Support**: Поддержка SCSS препроцессора
- **jQuery Integration**: Совместимость с jQuery

## Технологии

### Основные технологии
- **Bootstrap 5.2.3**: CSS фреймворк для адаптивности
- **HTML5**: Семантическая разметка
- **CSS3**: Современные стили и анимации
- **JavaScript**: ES6+ функциональность

### CSS библиотеки
- **Bootstrap 5.2.3**: Основной CSS фреймворк
- **Sass**: 1.54.8 - CSS препроцессор
- **Custom CSS**: Кастомные стили для админ панели
- **Responsive Grid**: Адаптивная сетка Bootstrap

### JavaScript библиотеки
- **jQuery**: 3.6.3 - основная JavaScript библиотека
- **Bootstrap JS**: JavaScript компоненты Bootstrap
- **ApexCharts**: 3.37.0 - библиотека для графиков
- **Custom JS**: Пользовательские скрипты

### Инструменты сборки
- **Vite**: Быстрый инструмент сборки
- **Sass**: CSS препроцессор
- **Modern Build**: Современная система сборки

## Структура проекта

```
Modernize-1.0.0/
├── src/                   # Исходные файлы
│   ├── scss/             # SCSS файлы
│   ├── js/               # JavaScript файлы
│   ├── assets/           # Ресурсы
│   └── index.html        # Главная страница
├── dist/                  # Собранные файлы
├── package.json           # Зависимости и скрипты
├── vite.config.js         # Конфигурация Vite
└── README.md              # Документация
```

## Установка

1. **Клонирование репозитория**:
   ```bash
   git clone [repository-url]
   cd Modernize-1.0.0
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

### Vite конфигурация
Настройка в `vite.config.js`:
```javascript
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [],
  css: {
    preprocessorOptions: {
      scss: {
        additionalData: `@import "src/scss/_variables.scss";`
      }
    }
  },
  build: {
    outDir: 'dist',
    assetsDir: 'assets'
  }
});
```

## Responsive Design

Modernize полностью адаптивен и поддерживает:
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

## ApexCharts интеграция

### Базовый график
```javascript
// Инициализация ApexCharts
import ApexCharts from 'apexcharts';

const chartOptions = {
    chart: {
        type: 'line',
        height: 350
    },
    series: [{
        name: 'Продажи',
        data: [30, 40, 35, 50, 49, 60, 70, 91, 125]
    }],
    xaxis: {
        categories: ['Янв', 'Фев', 'Мар', 'Апр', 'Май', 'Июн', 'Июл', 'Авг', 'Сен']
    },
    colors: ['#007bff'],
    stroke: {
        curve: 'smooth'
    }
};

const chart = new ApexCharts(document.querySelector("#chart"), chartOptions);
chart.render();
```

### Различные типы графиков
```javascript
// Столбчатая диаграмма
const barChartOptions = {
    chart: {
        type: 'bar',
        height: 350
    },
    series: [{
        name: 'Доход',
        data: [400, 430, 448, 470, 540, 580, 690, 1100, 1200, 1380]
    }],
    xaxis: {
        categories: ['Янв', 'Фев', 'Мар', 'Апр', 'Май', 'Июн', 'Июл', 'Авг', 'Сен', 'Окт']
    }
};

// Круговая диаграмма
const pieChartOptions = {
    chart: {
        type: 'pie',
        height: 350
    },
    series: [44, 55, 13, 43, 22],
    labels: ['Team A', 'Team B', 'Team C', 'Team D', 'Team E']
};
```

## Vite Build System

### Основные команды
```bash
# Запуск в режиме разработки
npm start

# Сборка для продакшена
npm run build

# Предварительный просмотр сборки
npm run preview
```

### Оптимизация
- **Fast HMR**: Быстрая горячая перезагрузка
- **Tree Shaking**: Удаление неиспользуемого кода
- **Code Splitting**: Автоматическое разделение кода
- **Asset Optimization**: Оптимизация ресурсов
- **Modern ES**: Поддержка современных ES модулей

## jQuery интеграция

### Базовые операции
```javascript
$(document).ready(function() {
    // Инициализация компонентов
    $('.dropdown-toggle').dropdown();
    
    // Обработка событий
    $('#submitBtn').on('click', function(e) {
        e.preventDefault();
        // Логика отправки формы
    });
    
    // AJAX запросы
    $.ajax({
        url: '/api/data',
        method: 'GET',
        success: function(response) {
            // Обработка ответа
        }
    });
});
```

### Bootstrap компоненты
```javascript
// Модальные окна
$('#myModal').modal('show');

// Уведомления
$('.toast').toast('show');

// Табы
$('#myTab a[href="#profile"]').tab('show');
```

## Поддерживаемые браузеры

- Chrome (последние версии)
- Firefox (последние версии)
- Safari (последние версии)
- Edge (последние версии)

## Производительность

- **Fast Build**: Быстрая сборка с Vite
- **Optimized CSS**: Оптимизированные CSS файлы
- **Minified JS**: Минифицированные JavaScript файлы
- **Tree Shaking**: Удаление неиспользуемого кода
- **Modern ES**: Современные ES модули

## Развертывание

### Продакшн сборка
```bash
# Сборка для продакшена
npm run build

# Загрузите содержимое папки dist на ваш хостинг
```

### GitHub Pages
```bash
# Сборка
npm run build

# Развертывание
git add dist -f
git commit -m "Deploy to GitHub Pages"
git subtree push --prefix dist origin gh-pages
```

## Лицензия

MIT License - свободное использование для коммерческих и некоммерческих проектов.

## Поддержка

- **GitHub**: Основной репозиторий проекта
- **Documentation**: Bootstrap 5, Vite и ApexCharts документация
- **Issues**: Отчеты об ошибках и предложения

## Версия

Текущая версия: 1.0.0

## Автор

Разработан для создания современных Bootstrap 5 приложений с использованием Vite и ApexCharts.

## Особенности Modernize

- **Bootstrap 5**: Последняя версия Bootstrap
- **Vite**: Быстрый инструмент сборки
- **ApexCharts**: Мощные графики и диаграммы
- **Performance**: Оптимизированная производительность
- **Developer Experience**: Отличный опыт разработки
- **Responsive**: Полностью адаптивный дизайн
- **Modern Stack**: Современный стек технологий
- **jQuery Ready**: Готовность к использованию jQuery
