# Minishop - Bootstrap 4 E-commerce Template

## Описание

Minishop - это современный HTML шаблон для интернет-магазина, построенный на Bootstrap 4 с использованием различных плагинов и библиотек. Шаблон предоставляет готовую основу для создания профессиональных e-commerce сайтов с современным дизайном и богатым функционалом.

## Особенности

- **Bootstrap 4**: Построен на стабильной версии Bootstrap
- **E-commerce Ready**: Готовые страницы для интернет-магазина
- **Responsive Design**: Полностью адаптивный дизайн для всех устройств
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Clean Code**: Чистый и структурированный код
- **Fast Loading**: Оптимизирован для быстрой загрузки
- **Multiple Pages**: Различные страницы для разных функций магазина
- **Rich Components**: Богатый набор компонентов и плагинов
- **Cross Browser**: Поддержка всех современных браузеров
- **Free License**: Свободное использование для коммерческих и некоммерческих проектов

## Технологии

### Основные технологии
- **HTML5**: Семантическая разметка
- **CSS3**: Современные стили и анимации
- **Bootstrap 4**: CSS фреймворк для адаптивного дизайна
- **JavaScript**: ES6+ функциональность
- **SCSS**: Препроцессор CSS

### CSS библиотеки
- **Bootstrap 4**: Основной CSS фреймворк
- **Open Iconic Bootstrap**: Иконки Bootstrap
- **Animate.css**: CSS анимации
- **Owl Carousel**: Карусель и слайдер
- **Magnific Popup**: Модальные окна и галерея
- **AOS**: Анимации при скролле
- **Ionicons**: Иконки
- **Bootstrap Datepicker**: Выбор дат
- **jQuery Timepicker**: Выбор времени
- **Flaticon**: Дополнительные иконки
- **Icomoon**: Набор иконок

### JavaScript библиотеки
- **jQuery**: JavaScript библиотека
- **Bootstrap JS**: JavaScript компоненты Bootstrap
- **Owl Carousel**: Функциональность карусели
- **Magnific Popup**: Модальные окна
- **AOS**: Анимации при скролле
- **Bootstrap Datepicker**: Выбор дат
- **jQuery Timepicker**: Выбор времени

## Структура проекта

```
minishop-master/
├── css/                   # Стили
│   ├── bootstrap.min.css  # Bootstrap CSS
│   ├── open-iconic-bootstrap.min.css  # Иконки Bootstrap
│   ├── animate.css        # CSS анимации
│   ├── owl.carousel.min.css  # Owl Carousel CSS
│   ├── owl.theme.default.min.css  # Тема Owl Carousel
│   ├── magnific-popup.css # Magnific Popup CSS
│   ├── aos.css            # AOS анимации
│   ├── ionicons.min.css   # Ionicons
│   ├── bootstrap-datepicker.css  # Datepicker CSS
│   ├── jquery.timepicker.css  # Timepicker CSS
│   ├── flaticon.css       # Flaticon иконки
│   ├── icomoon.css        # Icomoon иконки
│   └── style.css          # Основные стили
├── js/                    # JavaScript файлы
│   ├── jquery-3.2.1.min.js  # jQuery
│   ├── popper.js          # Popper.js для Bootstrap
│   ├── bootstrap.min.js   # Bootstrap JS
│   ├── owl.carousel.min.js  # Owl Carousel
│   ├── jquery.magnific-popup.min.js  # Magnific Popup
│   ├── aos.js             # AOS анимации
│   ├── bootstrap-datepicker.min.js  # Datepicker
│   ├── jquery.timepicker.min.js  # Timepicker
│   └── main.js            # Основные скрипты
├── scss/                  # SCSS исходники
├── fonts/                 # Шрифты
├── images/                # Изображения
├── index.html             # Главная страница
├── about.html             # О компании
├── blog.html              # Блог
├── blog-single.html       # Отдельная статья блога
├── cart.html              # Корзина
├── checkout.html          # Оформление заказа
├── contact.html           # Контакты
├── product-single.html    # Отдельный товар
├── shop.html              # Магазин/каталог
├── prepros-6.config       # Конфигурация Prepros
└── .DS_Store              # Системный файл macOS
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
  --primary-color: #007bff;
  --secondary-color: #6c757d;
  --success-color: #28a745;
  --danger-color: #dc3545;
  --warning-color: #ffc107;
  --info-color: #17a2b8;
  --light-color: #f8f9fa;
  --dark-color: #343a40;
}
```

### Кастомные компоненты
Создание новых компонентов:
```css
.custom-product-card {
  background: white;
  border: 1px solid #e9ecef;
  border-radius: 8px;
  padding: 1rem;
  margin-bottom: 1rem;
  transition: all 0.3s ease;
}

.custom-product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0,0,0,0.1);
}

.custom-button {
  background: var(--primary-color);
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 25px;
  transition: all 0.3s ease;
}

.custom-button:hover {
  background: var(--primary-color-dark);
  transform: scale(1.05);
}
```

## Responsive Design

Minishop полностью адаптивен и поддерживает:
- **Mobile First**: Принцип "сначала мобильные"
- **Bootstrap Breakpoints**: Брейкпоинты Bootstrap 4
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
- **index.html**: Главная страница с слайдером
- **about.html**: О компании
- **contact.html**: Контакты

### E-commerce страницы
- **shop.html**: Каталог товаров
- **product-single.html**: Страница отдельного товара
- **cart.html**: Корзина покупок
- **checkout.html**: Оформление заказа

### Блог
- **blog.html**: Список статей блога
- **blog-single.html**: Отдельная статья блога

## Компоненты

### Основные компоненты
- **Navigation**: Навигационное меню
- **Hero Slider**: Главный слайдер
- **Product Grid**: Сетка товаров
- **Shopping Cart**: Корзина покупок
- **Contact Form**: Форма обратной связи
- **Blog Posts**: Статьи блога

### UI элементы
- **Buttons**: Различные типы кнопок Bootstrap
- **Cards**: Карточки товаров
- **Forms**: Формы ввода
- **Modals**: Модальные окна
- **Carousel**: Карусель и слайдеры
- **Icons**: Иконки и символы

## E-commerce функциональность

### Каталог товаров
```html
<!-- Сетка товаров -->
<div class="row">
  <div class="col-md-6 col-lg-4 mb-4">
    <div class="card product-card">
      <img src="product-image.jpg" class="card-img-top" alt="Товар">
      <div class="card-body">
        <h5 class="card-title">Название товара</h5>
        <p class="card-text">Описание товара</p>
        <div class="d-flex justify-content-between align-items-center">
          <span class="price">$99.99</span>
          <button class="btn btn-primary btn-sm">В корзину</button>
        </div>
      </div>
    </div>
  </div>
</div>
```

### Корзина покупок
```html
<!-- Элемент корзины -->
<div class="cart-item">
  <div class="row align-items-center">
    <div class="col-md-2">
      <img src="product-thumb.jpg" alt="Товар" class="img-fluid">
    </div>
    <div class="col-md-4">
      <h6>Название товара</h6>
      <p class="text-muted">Артикул: 12345</p>
    </div>
    <div class="col-md-2">
      <input type="number" class="form-control" value="1" min="1">
    </div>
    <div class="col-md-2">
      <span class="price">$99.99</span>
    </div>
    <div class="col-md-2">
      <button class="btn btn-danger btn-sm">Удалить</button>
    </div>
  </div>
</div>
```

## Плагины и библиотеки

### Owl Carousel
```html
<!-- Слайдер товаров -->
<div class="owl-carousel owl-theme">
  <div class="item">
    <img src="product1.jpg" alt="Товар 1">
  </div>
  <div class="item">
    <img src="product2.jpg" alt="Товар 2">
  </div>
  <div class="item">
    <img src="product3.jpg" alt="Товар 3">
  </div>
</div>

<script>
$('.owl-carousel').owlCarousel({
  loop: true,
  margin: 10,
  nav: true,
  responsive: {
    0: { items: 1 },
    600: { items: 3 },
    1000: { items: 5 }
  }
});
</script>
```

### Magnific Popup
```html
<!-- Галерея изображений -->
<div class="gallery">
  <a href="large-image1.jpg" class="image-popup">
    <img src="thumb-image1.jpg" alt="Изображение 1">
  </a>
  <a href="large-image2.jpg" class="image-popup">
    <img src="thumb-image2.jpg" alt="Изображение 2">
  </a>
</div>

<script>
$('.image-popup').magnificPopup({
  type: 'image',
  gallery: {
    enabled: true
  }
});
</script>
```

### AOS (Animate On Scroll)
```html
<!-- Анимации при скролле -->
<div class="row">
  <div class="col-md-6" data-aos="fade-right">
    <h3>Заголовок с анимацией</h3>
    <p>Текст с анимацией при скролле</p>
  </div>
  <div class="col-md-6" data-aos="fade-left">
    <img src="image.jpg" alt="Изображение">
  </div>
</div>

<script>
AOS.init({
  duration: 1000,
  once: true
});
</script>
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
- **Efficient HTML**: Эффективная HTML структура
- **Fast Loading**: Быстрая загрузка страниц
- **Responsive Images**: Адаптивные изображения
- **Lazy Loading**: Ленивая загрузка для карусели

## Разработка

### Структура HTML
```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minishop - Интернет-магазин</title>
    
    <!-- CSS файлы -->
    <link rel="stylesheet" href="css/bootstrap.min.css">
    <link rel="stylesheet" href="css/style.css">
    <link rel="stylesheet" href="css/owl.carousel.min.css">
    <link rel="stylesheet" href="css/magnific-popup.css">
</head>
<body>
    <!-- Навигация -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
        <!-- Содержимое навигации -->
    </nav>
    
    <!-- Основной контент -->
    <main>
        <!-- Содержимое страницы -->
    </main>
    
    <!-- Подвал -->
    <footer class="bg-dark text-white">
        <!-- Содержимое подвала -->
    </footer>
    
    <!-- JavaScript файлы -->
    <script src="js/jquery-3.2.1.min.js"></script>
    <script src="js/bootstrap.min.js"></script>
    <script src="js/owl.carousel.min.js"></script>
    <script src="js/main.js"></script>
</body>
</html>
```

### SCSS структура
```scss
// Переменные
$primary-color: #007bff;
$secondary-color: #6c757d;
$success-color: #28a745;

// Миксины
@mixin product-card {
  background: white;
  border: 1px solid #e9ecef;
  border-radius: 8px;
  padding: 1rem;
  transition: all 0.3s ease;
  
  &:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 25px rgba(0,0,0,0.1);
  }
}

// Компоненты
.product-card {
  @include product-card;
  
  .card-title {
    color: $primary-color;
    font-weight: 600;
  }
  
  .price {
    font-size: 1.25rem;
    font-weight: bold;
    color: $success-color;
  }
}
```

## Развертывание

### Продакшн
1. Минифицируйте CSS и JS файлы
2. Оптимизируйте изображения
3. Включите сжатие на сервере
4. Настройте кэширование
5. Оптимизируйте загрузку шрифтов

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

- **Colorlib**: https://colorlib.com/
- **Bootstrap**: https://getbootstrap.com/
- **GitHub**: Основной репозиторий проекта

## Автор

Colorlib - https://colorlib.com/

## Особенности Minishop

- **Bootstrap 4**: Стабильная версия Bootstrap
- **E-commerce Ready**: Готовые страницы магазина
- **Responsive**: Полностью адаптивный дизайн
- **Modern UI**: Современный интерфейс
- **Clean Code**: Чистый код
- **Fast Loading**: Быстрая загрузка
- **Multiple Pages**: Различные страницы
- **Rich Components**: Богатые компоненты
- **Cross Browser**: Кроссбраузерность
- **Free License**: Свободная лицензия
- **Shopping Cart**: Корзина покупок
- **Product Catalog**: Каталог товаров
- **Blog System**: Система блога
- **Contact Forms**: Формы обратной связи
