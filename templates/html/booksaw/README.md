# Booksaw - HTML Bookstore Admin Dashboard Template

## Описание

Booksaw - это HTML/CSS шаблон админ панели для интернет-магазина книг с современным дизайном. Шаблон предоставляет готовую основу для создания административных интерфейсов электронной коммерции в сфере книготорговли с полным набором страниц для управления магазином.

## 🚀 Особенности

- **HTML5 & CSS3** - Современные веб-стандарты
- **Bootstrap Framework** - Основан на Bootstrap для адаптивности
- **Bookstore Focused** - Специализирован для книжных магазинов
- **Single Page Application** - Компактный одностраничный дизайн
- **Responsive Design** - Адаптивный дизайн для всех устройств
- **Modern UI** - Современный пользовательский интерфейс
- **Clean Code** - Чистый и понятный код
- **Fast Loading** - Оптимизированная загрузка
- **Free License** - Бесплатно для личного и коммерческого использования
- **TemplatesJungle** - Шаблон от TemplatesJungle.com
- **Iconify Integration** - Интеграция с Iconify иконками

## 🛠️ Технологии

- **Frontend Framework**: Bootstrap
- **CSS**: Normalize.css, Vendor.css
- **JavaScript**: jQuery 1.11.0
- **Icons**: Iconify, Icomoon
- **Sliders**: Swiper Slider
- **Lightbox**: Chocolat.js, Magnific Popup
- **Navigation**: SlideNav
- **Utilities**: Modernizr.js
- **Package Manager**: npm
- **Development**: Node.js

## 📁 Структура проекта

```
booksaw-1.0.0/
├── css/                     # CSS файлы
│   ├── normalize.css        # CSS нормализация
│   ├── vendor.css           # Стили библиотек
│   └── ajax-loader.gif      # Анимация загрузки
├── icomoon/                 # Icomoon иконки
├── images/                  # Изображения
├── js/                      # JavaScript файлы
│   ├── jquery-1.11.0.min.js # jQuery библиотека
│   ├── modernizr.js         # Modernizr утилиты
│   ├── plugins.js           # Плагины и расширения
│   ├── script.js            # Основной JavaScript
│   ├── slideNav.js          # Навигационное меню
│   └── slideNav.min.js      # Минифицированная навигация
├── index.html               # Главная страница
├── style.css                # Основные стили
└── readme.txt               # Документация
```

## 🚀 Установка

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

### Требования
- Веб-сервер (локальный или хостинг)
- Современный веб-браузер
- Базовые знания HTML/CSS/JavaScript

## 🎨 Кастомизация

### Изменение цветовой схемы
```css
/* В style.css или создайте custom.css */
:root {
  --primary-color: #007bff;
  --secondary-color: #6c757d;
  --accent-color: #28a745;
  --text-color: #333;
  --light-color: #f8f9fa;
}

/* Применение к компонентам */
.btn-primary {
  background-color: var(--primary-color);
  border-color: var(--primary-color);
}
```

### Настройка слайдеров
```javascript
// Инициализация Swiper
var swiper = new Swiper('.swiper-container', {
    slidesPerView: 1,
    spaceBetween: 30,
    loop: true,
    pagination: {
        el: '.swiper-pagination',
        clickable: true,
    },
    navigation: {
        nextEl: '.swiper-button-next',
        prevEl: '.swiper-button-prev',
    },
});
```

## 📱 Адаптивность

- **Mobile First** - Дизайн сначала для мобильных устройств
- **Responsive Grid** - Адаптивная сетка Bootstrap
- **Touch Friendly** - Оптимизировано для сенсорных экранов
- **Cross Browser** - Поддержка всех современных браузеров

## 🌐 Поддержка браузеров

- Chrome (последние версии)
- Firefox (последние версии)
- Safari (последние версии)
- Edge (последние версии)
- Internet Explorer 11+

## 📄 Лицензия

Этот шаблон распространяется под лицензией TemplatesJungle. См. файл [LICENSE](../../../LICENSE) для получения дополнительной информации.

**Бесплатно для личного и коммерческого использования** с условием сохранения ссылки на TemplatesJungle.com в футере.

## 🆘 Поддержка

- **Демо**: [Live Demo](https://demo.templatesjungle.com/booksaw/)
- **Полная версия**: [Gumroad](https://templatesjungle.gumroad.com/l/booksaw-free-html-bookstore-template)
- **GitHub**: [Dashboard Collection](https://github.com/beands/dashboard-collection)
- **Issues**: [Создать Issue](https://github.com/beands/dashboard-collection/issues)

## 🔄 Обновления

- **Версия**: 1.0.0
- **Последнее обновление**: 2024
- **Статус**: Активно поддерживается
- **Совместимость**: Bootstrap 4+, jQuery 1.11+

## 📚 Особенности книжного магазина

- **Управление книгами** - Добавление, редактирование, удаление
- **Категории книг** - Организация по жанрам и темам
- **Поиск книг** - Поиск по названию, автору, ISBN
- **Фильтрация** - Фильтры по цене, жанру, издательству
- **Корзина покупок** - Полнофункциональная корзина
- **Оформление заказа** - Процесс покупки
- **Управление авторами** - Информация об авторах
- **Издательства** - Список издательств
- **Отзывы и рейтинги** - Система отзывов
- **Рекомендации** - Персонализированные рекомендации

## 🎭 Bookstore Focus

- **Книжная тематика** - Специализация на книгах
- **Литературный дизайн** - Элегантный интерфейс
- **Категории литературы** - Разделы по жанрам
- **Авторские страницы** - Детальная информация об авторах
- **Издательская информация** - Данные об издательствах
- **ISBN поддержка** - Международные стандарты книжной нумерации
- **Языковые версии** - Поддержка разных языков

## 🌟 Особенности дизайна

- **Modern Layout** - Современная компоновка
- **Clean Typography** - Чистая типографика
- **Professional Look** - Профессиональный вид
- **User Experience** - Отличный пользовательский опыт
- **Iconify Integration** - Интеграция с современными иконками
- **Responsive Images** - Адаптивные изображения

## 📖 Демо и примеры

- **Главная страница**: [Dashboard](https://demo.templatesjungle.com/booksaw/)
- **Полная версия**: Доступна на Gumroad
- **Документация**: Включена в readme.txt
- **Поддержка**: Через TemplatesJungle.com

---

*Booksaw - это профессиональный e-commerce шаблон для книжных магазинов, который поможет вам быстро создать современный интернет-магазин книг с красивым дизайном и богатым функционалом.*
