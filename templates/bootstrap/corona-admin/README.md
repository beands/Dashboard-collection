# Corona Admin - Bootstrap 4 Dark Theme Admin Dashboard Template

## Описание

Corona Admin - это бесплатный адаптивный админ шаблон, построенный на Bootstrap 4 с темной темой. Шаблон имеет красочный, привлекательный, но простой и элегантный дизайн. Все компоненты тщательно спроектированы и организованы, что делает его идеальным выбором для быстрого старта вашего проекта.

## Особенности

- **Bootstrap 4**: Построен на стабильной версии Bootstrap 4
- **Dark Theme**: Темная тема с привлекательным дизайном
- **Responsive Design**: Полностью адаптивный дизайн для всех устройств
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Clean Code**: Чистый и хорошо прокомментированный код
- **Fast Loading**: Оптимизирован для быстрой загрузки
- **Multiple Use Cases**: Подходит для различных типов проектов
- **Customizable**: Легко настраивается под ваши требования
- **Well Organized**: Хорошо организованная структура компонентов
- **Cross Browser**: Поддержка всех современных браузеров

## Технологии

### Основные технологии
- **Bootstrap 4**: CSS фреймворк для адаптивности
- **HTML5**: Семантическая разметка
- **CSS3**: Современные стили и анимации
- **JavaScript**: ES6+ функциональность

### CSS библиотеки
- **Bootstrap 4**: Основной CSS фреймворк
- **Custom CSS**: Кастомные стили для темной темы
- **Responsive Grid**: Адаптивная сетка Bootstrap

### JavaScript библиотеки
- **jQuery**: Основная JavaScript библиотека
- **Chart.js**: Библиотека для графиков и диаграмм
- **Gulp**: Инструмент сборки и автоматизации

### Дополнительные ресурсы
- **Material Design Icons**: Иконки Material Design
- **Custom Components**: Кастомные компоненты
- **Responsive Utilities**: Адаптивные утилиты Bootstrap

## Структура проекта

```
corona-free-dark-bootstrap-admin-template-1.0.0/
├── template/              # Основные файлы шаблона
│   ├── assets/           # Ресурсы (CSS, JS, изображения)
│   │   ├── css/          # CSS файлы
│   │   ├── js/           # JavaScript файлы
│   │   └── images/       # Изображения
│   ├── pages/            # Дополнительные страницы
│   └── index.html        # Главная страница
├── documentation/         # Документация
├── LICENSE               # Лицензия MIT
├── CHANGELOG.md          # История изменений
├── README.md             # Документация
└── preview.jpg           # Предварительный просмотр
```

## Use Cases

Corona Admin подходит для создания:
- **Admin Panels**: Административные панели
- **E-commerce Systems**: Системы электронной коммерции
- **Project Management Systems**: Системы управления проектами
- **CMS**: Системы управления контентом
- **CRM**: Системы управления клиентами

## Установка

1. **Клонирование репозитория**:
   ```bash
   git clone https://github.com/BootstrapDash/corona-free-dark-bootstrap-admin-template.git
   cd corona-free-dark-bootstrap-admin-template
   ```

2. **Установка зависимостей**:
   ```bash
   npm install
   ```

3. **Запуск в режиме разработки**:
   ```bash
   gulp serve
   ```

4. **Сборка для продакшена**:
   ```bash
   gulp build
   ```

## Кастомизация

### Цветовая схема
Основные цвета можно изменить в CSS файлах:
```css
:root {
  --primary-color: #007bff;
  --secondary-color: #6c757d;
  --success-color: #28a745;
  --info-color: #17a2b8;
  --warning-color: #ffc107;
  --danger-color: #dc3545;
  --dark-bg: #1a1a1a;
  --card-bg: #2d2d2d;
}
```

### Bootstrap компоненты
Используйте Bootstrap классы для кастомизации:
```html
<!-- Карточка с темной темой -->
<div class="card bg-dark text-white">
  <div class="card-body">
    <h5 class="card-title">Заголовок карточки</h5>
    <p class="card-text">Описание карточки</p>
    <button class="btn btn-primary">Действие</button>
  </div>
</div>

<!-- Адаптивная сетка -->
<div class="row">
  <div class="col-12 col-md-6 col-lg-4">
    <div class="card">Содержимое</div>
  </div>
</div>
```

### Темная тема
Основные стили темной темы:
```css
body {
  background-color: var(--dark-bg);
  color: #ffffff;
}

.card {
  background-color: var(--card-bg);
  border: 1px solid #404040;
}

.navbar {
  background-color: var(--card-bg) !important;
}
```

## Responsive Design

Corona Admin полностью адаптивен и поддерживает:
- **Mobile First**: Принцип "сначала мобильные"
- **Breakpoints**: Bootstrap 4 брейкпоинты
- **Touch Friendly**: Оптимизация для сенсорных устройств
- **Flexible Layouts**: Гибкие макеты для разных размеров экрана

### Bootstrap Grid
```html
<!-- Адаптивная сетка -->
<div class="container-fluid">
  <div class="row">
    <div class="col-12 col-sm-6 col-md-4 col-lg-3">
      <!-- Элемент сетки -->
    </div>
  </div>
</div>
```

## Поддерживаемые браузеры

- Chrome (последние версии)
- Firefox (последние версии)
- Safari (последние версии)
- Opera (последние версии)
- Internet Explorer 10+

## Производительность

- **Optimized CSS**: Оптимизированные CSS файлы
- **Minified JS**: Минифицированные JavaScript файлы
- **Image Optimization**: Оптимизация изображений
- **Gulp Build**: Автоматизация сборки
- **CDN Ready**: Готовность к использованию CDN

## Разработка

### Команды Gulp
```bash
# Запуск сервера разработки
gulp serve

# Сборка для продакшена
gulp build

# Просмотр доступных задач
gulp --tasks
```

### Структура разработки
```bash
# Установка Gulp CLI глобально
npm install --global gulp-cli

# Проверка версии Gulp
gulp --version

# Установка зависимостей
npm install

# Запуск в режиме разработки
gulp serve
```

## Лицензия

MIT License - свободное использование для коммерческих и некоммерческих проектов.

## Поддержка

- **Демо**: https://www.bootstrapdash.com/demo/corona-free/jquery/template/index.html
- **GitHub**: https://github.com/BootstrapDash/corona-free-dark-bootstrap-admin-template
- **BootstrapDash**: https://www.bootstrapdash.com
- **Issues**: Отчеты об ошибках через GitHub

## Версия

Текущая версия: 1.0.0

## Автор

BootstrapDash - https://www.bootstrapdash.com

## Особенности Corona Admin

- **Colorful Design**: Красочный и привлекательный дизайн
- **Simple & Elegant**: Простой и элегантный интерфейс
- **Well Crafted**: Тщательно проработанные компоненты
- **Easy Customization**: Простая кастомизация
- **Clean Code**: Чистый и понятный код
- **Professional Look**: Профессиональный внешний вид
