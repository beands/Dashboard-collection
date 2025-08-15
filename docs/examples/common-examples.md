# 🔧 Общие примеры использования

Этот файл содержит общие примеры, которые применимы к большинству шаблонов из Dashboard Collection.

## 📱 Адаптивный дизайн

### CSS Grid Layout
```css
/* Базовый адаптивный grid */
.dashboard-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5rem;
  padding: 1rem;
}

/* Адаптивные колонки */
.dashboard-layout {
  display: grid;
  grid-template-columns: 
    repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
}

/* Мобильная адаптация */
@media (max-width: 768px) {
  .dashboard-grid {
    grid-template-columns: 1fr;
    gap: 1rem;
    padding: 0.5rem;
  }
}
```

### Flexbox Layout
```css
/* Гибкий контейнер */
.flex-container {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  justify-content: space-between;
}

/* Адаптивные элементы */
.flex-item {
  flex: 1 1 300px;
  min-width: 0;
}

/* Мобильная адаптация */
@media (max-width: 768px) {
  .flex-item {
    flex: 1 1 100%;
  }
}
```

## 🎨 Темная/светлая тема

### CSS Variables
```css
/* Определение переменных */
:root {
  --bg-primary: #ffffff;
  --bg-secondary: #f8f9fa;
  --text-primary: #212529;
  --text-secondary: #6c757d;
  --border-color: #dee2e6;
  --accent-color: #007bff;
}

/* Темная тема */
[data-theme="dark"] {
  --bg-primary: #212529;
  --bg-secondary: #343a40;
  --text-primary: #f8f9fa;
  --text-secondary: #adb5bd;
  --border-color: #495057;
  --accent-color: #0d6efd;
}

/* Применение переменных */
body {
  background-color: var(--bg-primary);
  color: var(--text-primary);
}

.card {
  background-color: var(--bg-secondary);
  border: 1px solid var(--border-color);
}
```

### JavaScript переключение темы
```javascript
// Функция переключения темы
function toggleTheme() {
  const currentTheme = document.documentElement.getAttribute('data-theme');
  const newTheme = currentTheme === 'dark' ? 'light' : 'dark';
  
  document.documentElement.setAttribute('data-theme', newTheme);
  localStorage.setItem('theme', newTheme);
}

// Загрузка сохраненной темы
function loadTheme() {
  const savedTheme = localStorage.getItem('theme') || 'light';
  document.documentElement.setAttribute('data-theme', savedTheme);
}

// Инициализация при загрузке страницы
document.addEventListener('DOMContentLoaded', loadTheme);
```

## 📊 Компоненты дашборда

### Статистические карточки
```html
<!-- HTML структура -->
<div class="stats-grid">
  <div class="stat-card">
    <div class="stat-icon">📊</div>
    <div class="stat-content">
      <h3 class="stat-value">1,234</h3>
      <p class="stat-label">Total Users</p>
    </div>
  </div>
  
  <div class="stat-card">
    <div class="stat-icon">💰</div>
    <div class="stat-content">
      <h3 class="stat-value">$45,678</h3>
      <p class="stat-label">Revenue</p>
    </div>
  </div>
</div>
```

```css
/* CSS стили */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
  margin: 2rem 0;
}

.stat-card {
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  padding: 1.5rem;
  display: flex;
  align-items: center;
  gap: 1rem;
  transition: transform 0.2s ease;
}

.stat-card:hover {
  transform: translateY(-2px);
}

.stat-icon {
  font-size: 2rem;
  opacity: 0.8;
}

.stat-value {
  font-size: 1.5rem;
  font-weight: bold;
  margin: 0;
  color: var(--accent-color);
}

.stat-label {
  margin: 0;
  color: var(--text-secondary);
  font-size: 0.9rem;
}
```

### Навигационное меню
```html
<!-- HTML структура -->
<nav class="sidebar">
  <div class="sidebar-header">
    <h2>Dashboard</h2>
  </div>
  
  <ul class="nav-menu">
    <li class="nav-item">
      <a href="#dashboard" class="nav-link active">
        <span class="nav-icon">🏠</span>
        Dashboard
      </a>
    </li>
    <li class="nav-item">
      <a href="#users" class="nav-link">
        <span class="nav-icon">👥</span>
        Users
      </a>
    </li>
    <li class="nav-item">
      <a href="#analytics" class="nav-link">
        <span class="nav-icon">📈</span>
        Analytics
      </a>
    </li>
  </ul>
</nav>
```

```css
/* CSS стили */
.sidebar {
  width: 250px;
  background: var(--bg-secondary);
  border-right: 1px solid var(--border-color);
  height: 100vh;
  position: fixed;
  left: 0;
  top: 0;
}

.sidebar-header {
  padding: 1.5rem;
  border-bottom: 1px solid var(--border-color);
}

.nav-menu {
  list-style: none;
  padding: 0;
  margin: 0;
}

.nav-item {
  margin: 0;
}

.nav-link {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem 1.5rem;
  color: var(--text-primary);
  text-decoration: none;
  transition: background-color 0.2s ease;
}

.nav-link:hover,
.nav-link.active {
  background-color: var(--accent-color);
  color: white;
}

.nav-icon {
  font-size: 1.2rem;
}
```

## 🔍 Поиск и фильтрация

### Поисковая строка
```html
<!-- HTML структура -->
<div class="search-container">
  <div class="search-input-wrapper">
    <input 
      type="text" 
      class="search-input" 
      placeholder="Search..."
      id="searchInput"
    >
    <button class="search-button">🔍</button>
  </div>
</div>
```

```css
/* CSS стили */
.search-container {
  margin: 1rem 0;
}

.search-input-wrapper {
  position: relative;
  max-width: 400px;
}

.search-input {
  width: 100%;
  padding: 0.75rem 1rem;
  padding-right: 3rem;
  border: 1px solid var(--border-color);
  border-radius: 8px;
  background: var(--bg-primary);
  color: var(--text-primary);
  font-size: 1rem;
}

.search-input:focus {
  outline: none;
  border-color: var(--accent-color);
  box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.1);
}

.search-button {
  position: absolute;
  right: 0.5rem;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  font-size: 1.2rem;
  cursor: pointer;
  color: var(--text-secondary);
}
```

### JavaScript функциональность поиска
```javascript
// Функция поиска
function searchItems(query) {
  const items = document.querySelectorAll('.searchable-item');
  const searchTerm = query.toLowerCase();
  
  items.forEach(item => {
    const text = item.textContent.toLowerCase();
    const isVisible = text.includes(searchTerm);
    
    item.style.display = isVisible ? 'block' : 'none';
  });
}

// Обработчик ввода
document.getElementById('searchInput').addEventListener('input', (e) => {
  searchItems(e.target.value);
});

// Debounced поиск для производительности
function debounce(func, wait) {
  let timeout;
  return function executedFunction(...args) {
    const later = () => {
      clearTimeout(timeout);
      func(...args);
    };
    clearTimeout(timeout);
    timeout = setTimeout(later, wait);
  };
}

const debouncedSearch = debounce(searchItems, 300);
```

## 📋 Таблицы данных

### Адаптивная таблица
```html
<!-- HTML структура -->
<div class="table-container">
  <table class="data-table">
    <thead>
      <tr>
        <th>Name</th>
        <th>Email</th>
        <th>Status</th>
        <th>Actions</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>John Doe</td>
        <td>john@example.com</td>
        <td><span class="status active">Active</span></td>
        <td>
          <button class="btn-edit">✏️</button>
          <button class="btn-delete">🗑️</button>
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

```css
/* CSS стили */
.table-container {
  overflow-x: auto;
  border: 1px solid var(--border-color);
  border-radius: 8px;
}

.data-table {
  width: 100%;
  border-collapse: collapse;
  background: var(--bg-primary);
}

.data-table th,
.data-table td {
  padding: 1rem;
  text-align: left;
  border-bottom: 1px solid var(--border-color);
}

.data-table th {
  background: var(--bg-secondary);
  font-weight: 600;
  color: var(--text-primary);
}

.data-table tr:hover {
  background: var(--bg-secondary);
}

.status {
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.875rem;
  font-weight: 500;
}

.status.active {
  background: #d4edda;
  color: #155724;
}

.btn-edit,
.btn-delete {
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.5rem;
  margin: 0 0.25rem;
  border-radius: 4px;
  transition: background-color 0.2s ease;
}

.btn-edit:hover {
  background: rgba(0, 123, 255, 0.1);
}

.btn-delete:hover {
  background: rgba(220, 53, 69, 0.1);
}

/* Мобильная адаптация */
@media (max-width: 768px) {
  .data-table {
    font-size: 0.875rem;
  }
  
  .data-table th,
  .data-table td {
    padding: 0.75rem 0.5rem;
  }
}
```

## 📱 Мобильная навигация

### Гамбургер меню
```html
<!-- HTML структура -->
<header class="header">
  <button class="menu-toggle" id="menuToggle">
    <span class="hamburger"></span>
  </button>
  
  <h1 class="header-title">Dashboard</h1>
  
  <nav class="mobile-nav" id="mobileNav">
    <ul class="mobile-nav-menu">
      <li><a href="#dashboard">Dashboard</a></li>
      <li><a href="#users">Users</a></li>
      <li><a href="#analytics">Analytics</a></li>
    </ul>
  </nav>
</header>
```

```css
/* CSS стили */
.header {
  display: flex;
  align-items: center;
  padding: 1rem;
  background: var(--bg-primary);
  border-bottom: 1px solid var(--border-color);
  position: relative;
}

.menu-toggle {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.5rem;
}

.hamburger {
  display: block;
  width: 20px;
  height: 2px;
  background: var(--text-primary);
  position: relative;
  transition: background-color 0.2s ease;
}

.hamburger::before,
.hamburger::after {
  content: '';
  position: absolute;
  width: 20px;
  height: 2px;
  background: var(--text-primary);
  transition: transform 0.2s ease;
}

.hamburger::before {
  top: -6px;
}

.hamburger::after {
  bottom: -6px;
}

.mobile-nav {
  display: none;
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: var(--bg-primary);
  border-bottom: 1px solid var(--border-color);
  z-index: 1000;
}

.mobile-nav.active {
  display: block;
}

.mobile-nav-menu {
  list-style: none;
  padding: 0;
  margin: 0;
}

.mobile-nav-menu li a {
  display: block;
  padding: 1rem;
  color: var(--text-primary);
  text-decoration: none;
  border-bottom: 1px solid var(--border-color);
}

.mobile-nav-menu li a:hover {
  background: var(--bg-secondary);
}

/* Мобильная адаптация */
@media (max-width: 768px) {
  .menu-toggle {
    display: block;
  }
  
  .header-title {
    margin-left: 1rem;
  }
}
```

```javascript
// JavaScript функциональность
document.getElementById('menuToggle').addEventListener('click', function() {
  const mobileNav = document.getElementById('mobileNav');
  const hamburger = document.querySelector('.hamburger');
  
  mobileNav.classList.toggle('active');
  
  // Анимация гамбургера
  if (mobileNav.classList.contains('active')) {
    hamburger.style.background = 'transparent';
    hamburger.querySelector('::before').style.transform = 'rotate(45deg)';
    hamburger.querySelector('::after').style.transform = 'rotate(-45deg)';
  } else {
    hamburger.style.background = 'var(--text-primary)';
    hamburger.querySelector('::before').style.transform = 'none';
    hamburger.querySelector('::after').style.transform = 'none';
  }
});

// Закрытие меню при клике вне его
document.addEventListener('click', function(e) {
  const mobileNav = document.getElementById('mobileNav');
  const menuToggle = document.getElementById('menuToggle');
  
  if (!mobileNav.contains(e.target) && !menuToggle.contains(e.target)) {
    mobileNav.classList.remove('active');
  }
});
```

## 🚀 Утилиты и хелперы

### Функция форматирования дат
```javascript
// Форматирование дат
function formatDate(date, format = 'short') {
  const d = new Date(date);
  
  const options = {
    short: { 
      year: 'numeric', 
      month: 'short', 
      day: 'numeric' 
    },
    long: { 
      year: 'numeric', 
      month: 'long', 
      day: 'numeric',
      weekday: 'long'
    },
    time: { 
      hour: '2-digit', 
      minute: '2-digit' 
    }
  };
  
  return d.toLocaleDateString('ru-RU', options[format]);
}

// Примеры использования
console.log(formatDate(new Date())); // "15 авг. 2025"
console.log(formatDate(new Date(), 'long')); // "пятница, 15 августа 2025"
console.log(formatDate(new Date(), 'time')); // "16:43"
```

### Функция форматирования чисел
```javascript
// Форматирование чисел
function formatNumber(number, options = {}) {
  const {
    decimals = 2,
    currency = false,
    locale = 'ru-RU'
  } = options;
  
  if (currency) {
    return new Intl.NumberFormat(locale, {
      style: 'currency',
      currency: 'RUB',
      minimumFractionDigits: decimals,
      maximumFractionDigits: decimals
    }).format(number);
  }
  
  return new Intl.NumberFormat(locale, {
    minimumFractionDigits: decimals,
    maximumFractionDigits: decimals
  }).format(number);
}

// Примеры использования
console.log(formatNumber(1234.56)); // "1 234,56"
console.log(formatNumber(1234.56, { currency: true })); // "1 234,56 ₽"
console.log(formatNumber(1234.56, { decimals: 0 })); // "1 235"
```

### Функция валидации форм
```javascript
// Валидация форм
const validators = {
  required: (value) => value && value.trim().length > 0 || 'Это поле обязательно',
  email: (value) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value) || 'Неверный формат email',
  minLength: (min) => (value) => value.length >= min || `Минимальная длина ${min} символов`,
  maxLength: (max) => (value) => value.length <= max || `Максимальная длина ${max} символов`
};

function validateField(value, rules) {
  for (const rule of rules) {
    const result = rule(value);
    if (result !== true) {
      return result; // Возвращаем ошибку
    }
  }
  return true; // Валидация прошла успешно
}

// Пример использования
const emailValidation = validateField('test@example.com', [
  validators.required,
  validators.email
]);

if (emailValidation !== true) {
  console.log(emailValidation); // Выведет ошибку, если есть
}
```

## 📚 Дополнительные ресурсы

- [Документация по установке](../installation.md)
- [Руководство по кастомизации](../customization.md)
- [Обзор шаблонов](../templates-overview.md)

---

**Общие примеры Dashboard Collection** - основа для работы с любым шаблоном! 🚀
