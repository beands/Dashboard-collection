# 🌟 Corona - Bootstrap 5 Admin Dashboard

## 📋 Описание

Corona Admin - это админ шаблон, который отличается высокой адаптивностью и простотой использования. Bootstrap 5 шаблон имеет красочный дизайн, оставаясь внимательным к основам и красоте. Все компоненты тщательно и скрупулезно спланированы и размещены в шаблоне, что делает его впечатляюще хорошо проработанным.

## ✨ Особенности

- 🎨 Цветной дизайн с вниманием к основам и красоте
- 📱 Высокая адаптивность
- 🔧 Простота использования
- 📊 Все необходимые компоненты тщательно спланированы
- 🚀 Впечатляюще хорошо проработанный
- 📦 Упакован всеми необходимыми возможностями
- 🎯 Не перегружен бесполезными функциями
- 🏢 Идеальный выбор для различных типов проектов

## 🚀 Быстрый старт

### Требования
- Веб-сервер (локальный или хостинг)
- Современный веб-браузер
- Базовые знания HTML/CSS/JavaScript

### Установка
```bash
# Клонирование репозитория
git clone https://github.com/beands/dashboard-collection.git

# Переход в директорию шаблона
cd templates/bootstrap/corona

# Откройте index.html в браузере
# Или запустите локальный сервер
python -m http.server 8000
```

### Локальный сервер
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

## 🏗️ Структура проекта

```
corona-free-dark-bootstrap-admin-template-1.0.0/
├── template/             # Основные файлы шаблона
│   ├── assets/          # Ресурсы (CSS, JS, изображения)
│   ├── pages/           # Примеры страниц
│   └── index.html       # Главная страница
├── documentation/        # Документация
└── README.md            # Описание шаблона
```

## 🎨 Кастомизация

### Изменение цветовой схемы
```css
/* assets/css/custom.css */
:root {
  --primary-color: #007bff;
  --secondary-color: #6c757d;
  --success-color: #28a745;
  --danger-color: #dc3545;
  --warning-color: #ffc107;
  --info-color: #17a2b8;
  --light-color: #f8f9fa;
  --dark-color: #343a40;
}

/* Применение к компонентам */
.btn-primary {
  background-color: var(--primary-color);
  border-color: var(--primary-color);
}

.navbar-dark {
  background-color: var(--dark-color) !important;
}

.card {
  border-color: var(--light-color);
}
```

### Настройка компонентов
```html
<!-- В HTML файле -->
<div class="card custom-card">
  <div class="card-body">
    <h5 class="card-title">Заголовок карточки</h5>
    <p class="card-text">Содержимое карточки</p>
  </div>
</div>
```

```css
/* CSS для кастомных карточек */
.custom-card {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  position: relative;
}

.custom-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(255, 255, 255, 0.1);
  border-radius: inherit;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.custom-card:hover::before {
  opacity: 1;
}
```

## 📱 Адаптивность

Corona полностью адаптивен и оптимизирован для всех устройств:
- 📱 Мобильные устройства (320px+)
- 📱 Планшеты (768px+)
- 💻 Десктоп (1024px+)
- 🖥️ Большие экраны (1440px+)

## 🔧 Технологии

- **Bootstrap 5** - CSS фреймворк
- **HTML5** - Семантическая разметка
- **CSS3** - Современные CSS возможности
- **JavaScript** - Интерактивность
- **jQuery** - JavaScript библиотека (если используется)

## 🎨 Готовые компоненты

Шаблон включает множество готовых компонентов:
- 📊 Dashboard виджеты
- 📱 Навигационные меню
- 📊 Таблицы и формы
- 🎨 UI элементы (кнопки, карточки, алерты)
- 📊 Графики и диаграммы
- 🔍 Поиск и фильтрация
- 📱 Sidebar и навигация

## 🚀 Производительность

Corona оптимизирован для:
- 🚀 Быстрой загрузки страниц
- 📱 Эффективной работы на мобильных устройствах
- 🔍 Лучшего SEO
- 🌍 Кроссбраузерной совместимости

## 📚 Документация

Подробная документация доступна в папке `documentation/`:
- [Компоненты](documentation/components.md)
- [JavaScript API](documentation/javascript.md)
- [CSS классы](documentation/css.md)
- [Примеры страниц](documentation/pages.md)

## 🎯 Применение

Corona идеально подходит для:
- 🏢 **Админ панелей** - Управление бизнесом
- 🛒 **E-commerce платформ** - Управление магазином
- 📊 **Систем управления проектами** - Мониторинг задач
- 🛒 **Систем управления контентом** - CMS
- 👥 **CRM систем** - Управление клиентами

## 🌟 Особенности дизайна

- 🎨 **Цветовой дизайн** - Привлекательные цвета
- 📱 **Внимание к основам** - Функциональность превыше всего
- 🎯 **Красота** - Эстетически приятный интерфейс
- 🔧 **Тщательное планирование** - Все компоненты продуманы
- 📦 **Хорошая проработка** - Качество на высоком уровне

## 🤝 Вклад в проект

Мы приветствуем вклад в развитие шаблона! Пожалуйста, ознакомьтесь с [руководством по вкладу](../../../CONTRIBUTING.md).

## 📄 Лицензия

Этот шаблон распространяется под лицензией MIT. См. файл [LICENSE](../../../LICENSE) для получения дополнительной информации.

## 👥 Авторы

**Beands Media**
- 🌐 Website: [https://beands-media.ru](https://beands-media.ru)
- 📧 Email: [kruykoff@gmail.com](mailto:kruykoff@gmail.com)
- 🐙 GitHub: [@beands](https://github.com/beands)

## 🙏 Благодарности

Благодарим всех авторов и контрибьюторов оригинального Corona шаблона.

## 📞 Поддержка

Если у вас есть вопросы или предложения:
- Создайте [Issue](https://github.com/beands/dashboard-collection/issues)
- Свяжитесь с нами по email: [kruykoff@gmail.com](mailto:kruykoff@gmail.com)

## 🌟 Преимущества Corona

- 🎨 **Красивый дизайн** - Привлекательный внешний вид
- 📱 **Высокая адаптивность** - Работает на всех устройствах
- 🔧 **Простота использования** - Интуитивно понятный интерфейс
- 📊 **Полный функционал** - Все необходимые компоненты
- 🚀 **Быстрая разработка** - Готовые решения для быстрого старта

---

**Corona** - часть коллекции Dashboard Collection от Beands Media
