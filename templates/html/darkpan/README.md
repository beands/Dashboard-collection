# DarkPan - Bootstrap 5 Admin Dashboard Template

## Описание

DarkPan - это современный админ дашборд, построенный на Bootstrap 5 с темной темой. Шаблон предоставляет готовую основу для создания профессиональных административных интерфейсов с современным дизайном и богатым функционалом.

## Особенности

- **Bootstrap 5**: Построен на последней версии Bootstrap
- **Dark Theme**: Темная тема для комфортной работы
- **Responsive Design**: Полностью адаптивный дизайн для всех устройств
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Clean Code**: Чистый и структурированный код
- **Fast Loading**: Оптимизирован для быстрой загрузки
- **Multiple Pages**: Различные страницы для разных функций
- **Rich Components**: Богатый набор компонентов и плагинов
- **Cross Browser**: Поддержка всех современных браузеров
- **Free License**: Свободное использование для коммерческих и некоммерческих проектов

## Технологии

### Основные технологии
- **HTML5**: Семантическая разметка
- **CSS3**: Современные стили и анимации
- **Bootstrap 5**: CSS фреймворк для адаптивного дизайна
- **JavaScript**: ES6+ функциональность
- **SCSS**: Препроцессор CSS

### CSS библиотеки
- **Bootstrap 5**: Основной CSS фреймворк
- **Custom CSS**: Кастомные стили для админ панели
- **SCSS**: Переменные и миксины
- **Responsive Utilities**: Адаптивные утилиты Bootstrap

### JavaScript библиотеки
- **jQuery**: JavaScript библиотека
- **Bootstrap JS**: JavaScript компоненты Bootstrap
- **Custom Scripts**: Кастомные скрипты для функциональности

## Структура проекта

```
darkpan-1.0.0/
├── css/                   # Стили
│   ├── bootstrap.min.css  # Bootstrap CSS
│   └── style.css          # Кастомные стили
├── js/                    # JavaScript файлы
│   ├── bootstrap.bundle.min.js  # Bootstrap JS
│   └── custom.js          # Кастомные скрипты
├── lib/                   # Дополнительные библиотеки
├── scss/                  # SCSS исходники
├── img/                   # Изображения
├── index.html             # Главная страница
├── 404.html              # Страница 404
├── blank.html             # Пустая страница
├── button.html            # Страница кнопок
├── chart.html             # Страница графиков
├── element.html           # Страница элементов
├── form.html              # Страница форм
├── signin.html            # Страница входа
├── signup.html            # Страница регистрации
├── table.html             # Страница таблиц
├── typography.html        # Страница типографики
├── widget.html            # Страница виджетов
├── READ-ME.txt            # Документация
└── LICENSE.txt            # Лицензия
```

## Установка

1. **Скачивание шаблона**:
   - Скачайте архив с шаблоном
   - Распакуйте в нужную папку

2. **Запуск**:
   - Откройте `index.html` в браузере
   - Или используйте локальный сервер

3. **Локальный сервер**:
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Node.js
   npx serve .
   
   # PHP
   php -S localhost:8000
   ```

## Кастомизация

### Bootstrap тема
Настройка цветовой схемы в `css/style.css`:
```css
:root {
  --primary-color: #0d6efd;
  --secondary-color: #6c757d;
  --success-color: #198754;
  --danger-color: #dc3545;
  --warning-color: #ffc107;
  --info-color: #0dcaf0;
  --light-color: #f8f9fa;
  --dark-color: #212529;
}
```

### Темная тема
Основные цвета темной темы:
```css
.dark-theme {
  --bg-primary: #1a1a1a;
  --bg-secondary: #2d2d2d;
  --text-primary: #ffffff;
  --text-secondary: #b0b0b0;
  --border-color: #404040;
}
```

### Кастомные компоненты
Создание новых компонентов:
```css
.custom-card {
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  padding: 1.5rem;
  margin-bottom: 1rem;
}

.custom-button {
  background: var(--primary-color);
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  transition: all 0.3s ease;
}

.custom-button:hover {
  background: var(--primary-color-dark);
  transform: translateY(-2px);
}
```

## Responsive Design

DarkPan полностью адаптивен и поддерживает:
- **Mobile First**: Принцип "сначала мобильные"
- **Bootstrap Breakpoints**: Брейкпоинты Bootstrap 5
- **Touch Friendly**: Оптимизация для сенсорных устройств
- **Flexible Layouts**: Гибкие макеты для разных размеров экрана

### Bootstrap Grid
```html
<!-- Адаптивная сетка -->
<div class="row">
  <div class="col-12 col-md-6 col-lg-4">
    <!-- Элемент сетки -->
  </div>
  <div class="col-12 col-md-6 col-lg-4">
    <!-- Элемент сетки -->
  </div>
  <div class="col-12 col-md-12 col-lg-4">
    <!-- Элемент сетки -->
  </div>
</div>

<!-- Адаптивные утилиты -->
<div class="d-none d-md-block">Скрыто на мобильных</div>
<div class="d-md-none">Только на мобильных</div>
```

## Страницы шаблона

### Основные страницы
- **index.html**: Главная панель с виджетами
- **404.html**: Страница ошибки 404
- **blank.html**: Пустая страница для кастомизации

### Компоненты
- **button.html**: Различные типы кнопок
- **chart.html**: Графики и диаграммы
- **element.html**: UI элементы и компоненты
- **form.html**: Формы ввода и валидации
- **table.html**: Таблицы данных
- **typography.html**: Типографика и текст
- **widget.html**: Виджеты и информационные блоки

### Аутентификация
- **signin.html**: Страница входа в систему
- **signup.html**: Страница регистрации

## Компоненты

### Основные компоненты
- **Dashboard**: Главная панель с виджетами
- **Navigation**: Навигационное меню
- **Cards**: Карточки для отображения информации
- **Tables**: Таблицы данных
- **Forms**: Формы ввода
- **Buttons**: Различные типы кнопок
- **Icons**: Иконки и символы

### UI элементы
- **Buttons**: Различные типы кнопок Bootstrap
- **Alerts**: Уведомления и предупреждения
- **Modals**: Модальные окна
- **Tabs**: Вкладки
- **Progress**: Индикаторы прогресса
- **Badges**: Значки и метки
- **Tooltips**: Всплывающие подсказки

## Bootstrap 5 особенности

### Новые компоненты
```html
<!-- Offcanvas -->
<button class="btn btn-primary" type="button" data-bs-toggle="offcanvas" data-bs-target="#offcanvasExample">
  Открыть боковую панель
</button>

<div class="offcanvas offcanvas-start" tabindex="-1" id="offcanvasExample">
  <div class="offcanvas-header">
    <h5 class="offcanvas-title">Боковая панель</h5>
    <button type="button" class="btn-close" data-bs-dismiss="offcanvas"></button>
  </div>
  <div class="offcanvas-body">
    Содержимое боковой панели
  </div>
</div>

<!-- Toast уведомления -->
<div class="toast" role="alert">
  <div class="toast-header">
    <strong class="me-auto">Уведомление</strong>
    <button type="button" class="btn-close" data-bs-dismiss="toast"></button>
  </div>
  <div class="toast-body">
    Текст уведомления
  </div>
</div>
```

### Утилиты Bootstrap 5
```html
<!-- Flexbox утилиты -->
<div class="d-flex justify-content-between align-items-center">
  <span>Левая часть</span>
  <span>Правая часть</span>
</div>

<!-- Spacing утилиты -->
<div class="p-3 m-2 border rounded">
  Отступы и границы
</div>

<!-- Text утилиты -->
<p class="text-primary fw-bold fs-4">
  Стилизованный текст
</p>
```

## Поддерживаемые браузеры

- Chrome (последние версии)
- Firefox (последние версии)
- Safari (последние версии)
- Edge (последние версии)

## Производительность

- **Optimized CSS**: Оптимизированные CSS файлы
- **Minified JS**: Минифицированные JavaScript файлы
- **Efficient HTML**: Эффективная HTML структура
- **Fast Loading**: Быстрая загрузка страниц
- **Responsive Images**: Адаптивные изображения

## Разработка

### Структура HTML
```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DarkPan - Admin Dashboard</title>
    <link href="css/bootstrap.min.css" rel="stylesheet">
    <link href="css/style.css" rel="stylesheet">
</head>
<body>
    <!-- Навигация -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
        <!-- Содержимое навигации -->
    </nav>
    
    <!-- Основной контент -->
    <main class="container-fluid">
        <!-- Содержимое страницы -->
    </main>
    
    <!-- Скрипты -->
    <script src="js/bootstrap.bundle.min.js"></script>
    <script src="js/custom.js"></script>
</body>
</html>
```

### SCSS структура
```scss
// Переменные
$primary-color: #0d6efd;
$secondary-color: #6c757d;
$dark-bg: #1a1a1a;

// Миксины
@mixin dark-card {
  background: $dark-bg;
  border: 1px solid #404040;
  border-radius: 8px;
  padding: 1.5rem;
}

// Компоненты
.dark-card {
  @include dark-card;
  
  &:hover {
    transform: translateY(-2px);
    transition: transform 0.3s ease;
  }
}
```

## Развертывание

### Продакшн
1. Минифицируйте CSS и JS файлы
2. Оптимизируйте изображения
3. Включите сжатие на сервере
4. Настройте кэширование

### Локальный сервер
```bash
# Python
python -m http.server 8000

# Node.js
npx serve .

# PHP
php -S localhost:8000
```

## Лицензия

Free License - свободное использование для коммерческих и некоммерческих проектов.

## Поддержка

- **HTML Codex**: https://htmlcodex.com/
- **Bootstrap**: https://getbootstrap.com/
- **GitHub**: Основной репозиторий проекта

## Автор

HTML Codex - https://htmlcodex.com/

## Особенности DarkPan

- **Bootstrap 5**: Последняя версия Bootstrap
- **Dark Theme**: Темная тема для комфортной работы
- **Responsive**: Полностью адаптивный дизайн
- **Modern UI**: Современный интерфейс
- **Clean Code**: Чистый код
- **Fast Loading**: Быстрая загрузка
- **Multiple Pages**: Различные страницы
- **Rich Components**: Богатые компоненты
- **Cross Browser**: Кроссбраузерность
- **Free License**: Свободная лицензия
