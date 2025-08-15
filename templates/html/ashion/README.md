# Ashion - HTML Fashion E-commerce Admin Dashboard Template

## Описание

Ashion - это HTML/CSS шаблон админ панели для интернет-магазина модной одежды с современным дизайном. Шаблон предоставляет готовую основу для создания административных интерфейсов электронной коммерции в сфере моды с полным набором страниц для управления магазином.

## 🚀 Особенности

- **HTML5 & CSS3** - Современные веб-стандарты
- **Bootstrap Framework** - Основан на Bootstrap для адаптивности
- **Fashion E-commerce** - Специализирован для модной одежды
- **Multiple Pages** - Готовые страницы для всех разделов магазина
- **Responsive Design** - Адаптивный дизайн для всех устройств
- **Modern UI** - Современный пользовательский интерфейс
- **Clean Code** - Чистый и понятный код
- **Fast Loading** - Оптимизированная загрузка
- **SCSS Support** - Поддержка SCSS препроцессора
- **Rich Components** - Богатая библиотека компонентов
- **Elegant Icons** - Элегантные иконки
- **Colorlib Template** - Шаблон от Colorlib

## 🛠️ Технологии

- **Frontend Framework**: Bootstrap
- **CSS Preprocessor**: SCSS
- **JavaScript**: jQuery 3.3.1
- **Icons**: Font Awesome, Elegant Icons
- **Carousel**: Owl Carousel, Slick Slider
- **Effects**: Magnific Popup, MixItUp
- **Navigation**: SlickNav
- **UI Components**: jQuery UI
- **Utilities**: NiceScroll, Countdown
- **Package Manager**: npm
- **Development**: Node.js

## 📁 Структура проекта

```
ashion-master/
├── css/                     # CSS файлы
│   ├── bootstrap.min.css   # Bootstrap фреймворк
│   ├── style.css           # Основные стили
│   ├── font-awesome.min.css # Font Awesome иконки
│   ├── elegant-icons.css   # Elegant Icons
│   ├── jquery-ui.min.css   # jQuery UI стили
│   ├── magnific-popup.css  # Magnific Popup
│   ├── owl.carousel.min.css # Owl Carousel
│   └── slicknav.min.css    # SlickNav навигация
├── js/                      # JavaScript файлы
│   ├── jquery-3.3.1.min.js # jQuery библиотека
│   ├── bootstrap.min.js     # Bootstrap JavaScript
│   ├── jquery-ui.min.js     # jQuery UI
│   ├── main.js              # Основной JavaScript
│   ├── owl.carousel.min.js  # Owl Carousel
│   ├── jquery.magnific-popup.min.js # Magnific Popup
│   ├── jquery.slicknav.js   # SlickNav
│   ├── mixitup.min.js       # MixItUp фильтрация
│   ├── jquery.countdown.min.js # Обратный отсчет
│   └── jquery.nicescroll.min.js # NiceScroll
├── fonts/                   # Шрифты
├── img/                     # Изображения
├── sass/                    # SCSS файлы
├── Source/                  # Исходные файлы
├── index.html               # Главная страница
├── shop.html                # Страница магазина
├── product-details.html     # Страница товара
├── shop-cart.html           # Корзина
├── checkout.html            # Оформление заказа
├── blog.html                # Блог
├── blog-details.html        # Страница блога
├── contact.html             # Контакты
└── main.html                # Основная страница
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
  --primary-color: #ff6b6b;
  --secondary-color: #4ecdc4;
  --accent-color: #45b7d1;
  --text-color: #2d3436;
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
// Инициализация Owl Carousel
$('.owl-carousel').owlCarousel({
    loop: true,
    margin: 10,
    nav: true,
    responsive: {
        0: {
            items: 1
        },
        600: {
            items: 3
        },
        1000: {
            items: 5
        }
    }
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

Этот шаблон распространяется под лицензией Colorlib. См. файл [LICENSE](../../../LICENSE) для получения дополнительной информации.

## 🆘 Поддержка

- **Документация**: [Colorlib Templates](https://colorlib.com/wp/templates/)
- **GitHub**: [Dashboard Collection](https://github.com/beands/dashboard-collection)
- **Issues**: [Создать Issue](https://github.com/beands/dashboard-collection/issues)

## 🔄 Обновления

- **Версия**: 1.0.0
- **Последнее обновление**: 2024
- **Статус**: Активно поддерживается
- **Совместимость**: Bootstrap 4+, jQuery 3.3+

## 📊 Особенности e-commerce

- **Управление товарами** - Добавление, редактирование, удаление
- **Категории товаров** - Организация по категориям
- **Корзина покупок** - Полнофункциональная корзина
- **Оформление заказа** - Процесс покупки
- **Блог** - Новости и статьи о моде
- **Контакты** - Форма обратной связи
- **Поиск** - Поиск по товарам
- **Фильтрация** - Фильтры по цене и характеристикам
- **Галерея товаров** - Красивое отображение товаров
- **Детали товаров** - Подробная информация о товарах

## 🎭 Fashion Focus

- **Модная одежда** - Специализация на одежде
- **Стильный дизайн** - Элегантный интерфейс
- **Категории моды** - Разделы по типам одежды
- **Тренды** - Отображение модных трендов
- **Lookbook** - Каталог образов
- **Размеры** - Таблицы размеров
- **Цвета** - Выбор цветов товаров

## 🌟 Особенности дизайна

- **Elegant Icons** - Элегантные иконки
- **Modern Layout** - Современная компоновка
- **Clean Typography** - Чистая типографика
- **Professional Look** - Профессиональный вид
- **User Experience** - Отличный пользовательский опыт

---

*Ashion - это профессиональный e-commerce шаблон для модной одежды, который поможет вам быстро создать современный интернет-магазин с красивым дизайном и богатым функционалом.*
