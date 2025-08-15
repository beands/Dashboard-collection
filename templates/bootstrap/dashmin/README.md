# Dashmin - Bootstrap Admin Dashboard Template

## Описание

Dashmin - это бесплатный HTML/CSS шаблон админ панели, построенный на Bootstrap. Шаблон предоставляет готовую основу для создания административных интерфейсов с современным дизайном и богатым набором компонентов. Разработан HTML Codex для быстрого старта проектов.

## Особенности

- **Bootstrap Framework**: Построен на стабильной версии Bootstrap
- **Multiple Pages**: Готовые страницы для всех разделов админ панели
- **Responsive Design**: Полностью адаптивный дизайн для всех устройств
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Clean Code**: Чистый и структурированный код
- **Fast Loading**: Оптимизирован для быстрой загрузки
- **SCSS Support**: Поддержка SCSS для кастомизации
- **Rich Components**: Богатый набор компонентов и виджетов
- **Cross Browser**: Поддержка всех современных браузеров
- **Free License**: Бесплатно для личного и коммерческого использования

## Технологии

### Основные технологии
- **HTML5**: Семантическая разметка
- **CSS3**: Современные стили и анимации
- **Bootstrap**: CSS фреймворк для адаптивности
- **JavaScript**: ES6+ функциональность

### CSS библиотеки
- **Bootstrap**: Основной CSS фреймворк
- **SCSS**: CSS препроцессор
- **Custom CSS**: Кастомные стили для админ панели
- **Responsive Grid**: Адаптивная сетка Bootstrap

### JavaScript библиотеки
- **jQuery**: Основная JavaScript библиотека
- **Bootstrap JS**: JavaScript компоненты Bootstrap
- **Chart.js**: Библиотека для графиков и диаграмм
- **Custom JS**: Пользовательские скрипты

### Дополнительные ресурсы
- **Font Awesome**: Иконки
- **Google Fonts**: Веб-шрифты
- **Responsive Utilities**: Адаптивные утилиты Bootstrap

## Структура проекта

```
dashmin-1.0.0/
├── css/                   # CSS файлы
│   ├── bootstrap.css     # Bootstrap фреймворк
│   ├── style.css         # Основные стили
│   └── custom.css        # Кастомные стили
├── js/                   # JavaScript файлы
├── lib/                  # Библиотеки
├── scss/                 # SCSS исходники
├── img/                  # Изображения
├── index.html            # Главная страница
├── dashboard.html        # Страница дашборда
├── chart.html            # Страница с графиками
├── table.html            # Страница с таблицами
├── form.html             # Страница с формами
├── element.html          # Элементы интерфейса
├── button.html           # Кнопки и элементы управления
├── typography.html       # Типографика
├── widget.html           # Виджеты
├── signin.html           # Страница входа
├── signup.html           # Страница регистрации
├── 404.html              # Страница ошибки
├── blank.html            # Пустая страница
└── LICENSE.txt           # Лицензия
```

## Страницы шаблона

### Основные страницы
- **index.html**: Главная страница дашборда
- **dashboard.html**: Расширенный дашборд
- **chart.html**: Графики и диаграммы
- **table.html**: Таблицы данных
- **form.html**: Формы и элементы ввода

### Дополнительные страницы
- **element.html**: UI элементы и компоненты
- **button.html**: Кнопки и элементы управления
- **typography.html**: Типографика и текстовые элементы
- **widget.html**: Виджеты и информационные блоки
- **signin.html**: Страница авторизации
- **signup.html**: Страница регистрации
- **404.html**: Страница ошибки 404
- **blank.html**: Пустая страница для кастомизации

## Установка

1. **Скачайте шаблон**:
   ```bash
   git clone [repository-url]
   cd dashmin-1.0.0
   ```

2. **Запустите локальный сервер**:
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Python 2
   python -m SimpleHTTPServer 8000
   
   # Node.js
   npx serve .
   
   # PHP
   php -S localhost:8000
   ```

3. **Откройте в браузере**:
   ```
   http://localhost:8000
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
  --light-color: #f8f9fa;
  --dark-color: #343a40;
}
```

### Bootstrap компоненты
Используйте Bootstrap классы для кастомизации:
```html
<!-- Карточка с информацией -->
<div class="card">
  <div class="card-header">
    <h5 class="card-title">Заголовок карточки</h5>
  </div>
  <div class="card-body">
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

### SCSS переменные
Основные переменные в `scss/_variables.scss`:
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

## Responsive Design

Dashmin полностью адаптивен и поддерживает:
- **Mobile First**: Принцип "сначала мобильные"
- **Breakpoints**: Bootstrap брейкпоинты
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
- Edge (последние версии)
- Internet Explorer 11+

## Производительность

- **Optimized CSS**: Оптимизированные CSS файлы
- **Minified JS**: Минифицированные JavaScript файлы
- **Image Optimization**: Оптимизация изображений
- **SCSS Compilation**: Компиляция SCSS в CSS
- **CDN Ready**: Готовность к использованию CDN

## Лицензия

HTML Codex License - см. файл LICENSE.txt для получения дополнительной информации.

## Поддержка

- **HTML Codex**: https://htmlcodex.com
- **Template Link**: https://htmlcodex.com/bootstrap-admin-template-free
- **License**: https://htmlcodex.com/license
- **About**: https://htmlcodex.com/about-us
- **Issues**: Отчеты об ошибках через HTML Codex

## Версия

Текущая версия: 1.0.0

## Автор

HTML Codex - https://htmlcodex.com

## О HTML Codex

HTML Codex - один из ведущих создателей и издателей бесплатных HTML шаблонов, HTML лендингов, HTML email шаблонов и HTML сниппетов в мире. Компания специализируется на создании качественных и современных веб-решений.

## Особенности Dashmin

- **Professional Design**: Профессиональный дизайн
- **Easy Customization**: Простая кастомизация
- **Well Documented**: Хорошая документация
- **Regular Updates**: Регулярные обновления
- **Community Support**: Поддержка сообщества
- **Free for Commercial Use**: Бесплатно для коммерческого использования
