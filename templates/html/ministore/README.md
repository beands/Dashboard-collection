# MiniStore - HTML E-commerce Template

## Описание

MiniStore - это современный HTML шаблон для мини-магазина, построенный на Bootstrap с использованием Swiper для слайдеров и современных веб-технологий. Шаблон предоставляет готовую основу для создания компактных e-commerce сайтов с современным дизайном и богатым функционалом.

## Особенности

- **Bootstrap**: Построен на Bootstrap CSS фреймворке
- **Swiper**: Современные слайдеры и карусели
- **E-commerce Ready**: Готовые страницы для мини-магазина
- **Responsive Design**: Полностью адаптивный дизайн для всех устройств
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Clean Code**: Чистый и структурированный код
- **Fast Loading**: Оптимизирован для быстрой загрузки
- **Single Page**: Одностраничное приложение с плавной прокруткой
- **Rich Components**: Богатый набор компонентов и плагинов
- **Cross Browser**: Поддержка всех современных браузеров
- **Free License**: Свободное использование для коммерческих и некоммерческих проектов

## Технологии

### Основные технологии
- **HTML5**: Семантическая разметка
- **CSS3**: Современные стили и анимации
- **Bootstrap**: CSS фреймворк для адаптивного дизайна
- **JavaScript**: ES6+ функциональность
- **Modernizr**: Определение возможностей браузера

### CSS библиотеки
- **Bootstrap**: Основной CSS фреймворк
- **Swiper**: CSS для слайдеров и карусели
- **Custom CSS**: Кастомные стили для мини-магазина
- **Google Fonts**: Шрифты Jost и Lato

### JavaScript библиотеки
- **Bootstrap JS**: JavaScript компоненты Bootstrap
- **Swiper**: Функциональность слайдеров
- **Modernizr**: Определение возможностей браузера
- **Custom Scripts**: Кастомные скрипты для функциональности

## Структура проекта

```
MiniStore-1.0.0/
├── css/                   # Стили
│   └── bootstrap.min.css  # Bootstrap CSS
├── js/                    # JavaScript файлы
│   └── modernizr.js       # Modernizr
├── images/                # Изображения
├── index.html             # Главная страница
└── style.css              # Основные стили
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
Настройка цветовой схемы в `style.css`:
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

MiniStore полностью адаптивен и поддерживает:
- **Mobile First**: Принцип "сначала мобильные"
- **Bootstrap Breakpoints**: Брейкпоинты Bootstrap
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

## Компоненты

### Основные компоненты
- **Navigation**: Навигационное меню
- **Hero Section**: Главная секция с слайдером
- **Product Grid**: Сетка товаров
- **Shopping Cart**: Корзина покупок
- **Contact Form**: Форма обратной связи
- **Footer**: Подвал сайта

### UI элементы
- **Buttons**: Различные типы кнопок Bootstrap
- **Cards**: Карточки товаров
- **Forms**: Формы ввода
- **Modals**: Модальные окна
- **Carousel**: Карусель и слайдеры
- **Icons**: SVG иконки

## Swiper интеграция

### Основной слайдер
```html
<!-- Слайдер товаров -->
<div class="swiper product-swiper">
  <div class="swiper-wrapper">
    <div class="swiper-slide">
      <div class="product-card">
        <img src="product1.jpg" alt="Товар 1">
        <h3>Название товара 1</h3>
        <p class="price">$99.99</p>
        <button class="btn btn-primary">В корзину</button>
      </div>
    </div>
    <div class="swiper-slide">
      <div class="product-card">
        <img src="product2.jpg" alt="Товар 2">
        <h3>Название товара 2</h3>
        <p class="price">$149.99</p>
        <button class="btn btn-primary">В корзину</button>
      </div>
    </div>
  </div>
  <div class="swiper-pagination"></div>
  <div class="swiper-button-next"></div>
  <div class="swiper-button-prev"></div>
</div>

<script>
const productSwiper = new Swiper('.product-swiper', {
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
  breakpoints: {
    768: {
      slidesPerView: 2,
    },
    1024: {
      slidesPerView: 3,
    },
  },
});
</script>
```

### Тестовые слайдеры
```html
<!-- Слайдер отзывов -->
<div class="swiper testimonial-swiper">
  <div class="swiper-wrapper">
    <div class="swiper-slide">
      <div class="testimonial-card">
        <div class="stars">
          <svg class="star-fill"><use xlink:href="#star-fill"></use></svg>
          <svg class="star-fill"><use xlink:href="#star-fill"></use></svg>
          <svg class="star-fill"><use xlink:href="#star-fill"></use></svg>
          <svg class="star-fill"><use xlink:href="#star-fill"></use></svg>
          <svg class="star-fill"><use xlink:href="#star-fill"></use></svg>
        </div>
        <p>"Отличный магазин! Быстрая доставка и качественные товары."</p>
        <h4>Иван Петров</h4>
      </div>
    </div>
  </div>
  <div class="swiper-pagination"></div>
</div>
```

## E-commerce функциональность

### Каталог товаров
```html
<!-- Сетка товаров -->
<div class="row">
  <div class="col-md-6 col-lg-4 mb-4">
    <div class="product-card">
      <img src="product-image.jpg" class="img-fluid" alt="Товар">
      <div class="product-info">
        <h5 class="product-title">Название товара</h5>
        <p class="product-description">Краткое описание товара</p>
        <div class="product-meta">
          <span class="price">$99.99</span>
          <button class="btn btn-primary btn-sm add-to-cart">В корзину</button>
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
      <button class="btn btn-danger btn-sm remove-item">Удалить</button>
    </div>
  </div>
</div>
```

## Поиск и фильтрация

### Поиск товаров
```html
<!-- Форма поиска -->
<div class="search-popup">
  <div class="search-popup-container">
    <form role="search" method="get" class="search-form">
      <input type="search" class="search-field" placeholder="Введите поисковый запрос" name="s" />
      <button type="submit" class="search-submit">
        <svg class="search"><use xlink:href="#search"></use></svg>
      </button>
    </form>
  </div>
</div>
```

### Фильтрация по категориям
```html
<!-- Фильтр категорий -->
<div class="category-filter">
  <button class="btn btn-outline-primary active" data-category="all">Все</button>
  <button class="btn btn-outline-primary" data-category="electronics">Электроника</button>
  <button class="btn btn-outline-primary" data-category="clothing">Одежда</button>
  <button class="btn btn-outline-primary" data-category="books">Книги</button>
</div>
```

## Поддерживаемые браузеры

- Chrome (последние версии)
- Firefox (последние версии)
- Safari (последние версии)
- Edge (последние версии)

## Производительность

- **Optimized CSS**: Оптимизированные CSS файлы
- **Efficient HTML**: Эффективная HTML структура
- **Fast Loading**: Быстрая загрузка страниц
- **Responsive Images**: Адаптивные изображения
- **Lazy Loading**: Ленивая загрузка для слайдеров

## Разработка

### Структура HTML
```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MiniStore - Мини-магазин</title>
    
    <!-- CSS файлы -->
    <link rel="stylesheet" href="css/bootstrap.min.css">
    <link rel="stylesheet" href="style.css">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@9/swiper-bundle.min.css">
    
    <!-- Шрифты -->
    <link href="https://fonts.googleapis.com/css2?family=Jost:wght@300;400;500&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
</head>
<body>
    <!-- Навигация -->
    <nav class="navbar navbar-expand-lg navbar-light bg-light">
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
    <script src="js/modernizr.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/swiper@9/swiper-bundle.min.js"></script>
    <script src="js/main.js"></script>
</body>
</html>
```

### CSS структура
```css
/* Переменные */
:root {
  --primary-color: #007bff;
  --secondary-color: #6c757d;
  --success-color: #28a745;
}

/* Компоненты */
.product-card {
  background: white;
  border: 1px solid #e9ecef;
  border-radius: 8px;
  padding: 1rem;
  transition: all 0.3s ease;
}

.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0,0,0,0.1);
}

.product-title {
  color: var(--primary-color);
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.price {
  font-size: 1.25rem;
  font-weight: bold;
  color: var(--success-color);
}

/* Адаптивность */
@media (max-width: 768px) {
  .product-card {
    margin-bottom: 1rem;
  }
  
  .swiper-button-next,
  .swiper-button-prev {
    display: none;
  }
}
```

## Развертывание

### Продакшн
1. Минифицируйте CSS файлы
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

- **GitHub**: Основной репозиторий проекта
- **Bootstrap**: https://getbootstrap.com/
- **Swiper**: https://swiperjs.com/

## Автор

Разработан для создания современных мини-магазинов.

## Особенности MiniStore

- **Bootstrap**: CSS фреймворк для адаптивности
- **Swiper**: Современные слайдеры
- **E-commerce Ready**: Готовые страницы магазина
- **Responsive**: Полностью адаптивный дизайн
- **Modern UI**: Современный интерфейс
- **Clean Code**: Чистый код
- **Fast Loading**: Быстрая загрузка
- **Single Page**: Одностраничное приложение
- **Rich Components**: Богатые компоненты
- **Cross Browser**: Кроссбраузерность
- **Free License**: Свободная лицензия
- **Shopping Cart**: Корзина покупок
- **Product Catalog**: Каталог товаров
- **Search Functionality**: Функция поиска
- **Smooth Scrolling**: Плавная прокрутка
