# 🎨 Руководство по кастомизации

Это руководство поможет вам настроить и персонализировать шаблоны из Dashboard Collection под ваши потребности.

## 🎯 Обзор кастомизации

Кастомизация шаблонов включает в себя:
- Изменение цветовой схемы
- Настройка логотипа и брендинга
- Модификация макета и навигации
- Добавление новых компонентов
- Интеграция с внешними API

## 🎨 Кастомизация React шаблонов

### Изменение цветовой схемы

#### 1. Настройка темы через ThemeProvider

```javascript
// src/theme/index.js
export const lightTheme = {
  colors: {
    primary: '#007bff',
    secondary: '#6c757d',
    success: '#28a745',
    danger: '#dc3545',
    warning: '#ffc107',
    info: '#17a2b8',
    light: '#f8f9fa',
    dark: '#343a40',
  },
  spacing: {
    xs: '0.25rem',
    sm: '0.5rem',
    md: '1rem',
    lg: '1.5rem',
    xl: '3rem',
  },
  borderRadius: {
    sm: '0.25rem',
    md: '0.375rem',
    lg: '0.5rem',
    xl: '1rem',
  },
};

export const darkTheme = {
  ...lightTheme,
  colors: {
    ...lightTheme.colors,
    background: '#1a1a1a',
    surface: '#2d2d2d',
    text: '#ffffff',
  },
};
```

#### 2. Применение темы

```javascript
// src/App.js
import { ThemeProvider } from 'styled-components';
import { lightTheme, darkTheme } from './theme';

function App() {
  const [isDarkMode, setIsDarkMode] = useState(false);
  
  return (
    <ThemeProvider theme={isDarkMode ? darkTheme : lightTheme}>
      <Dashboard />
    </ThemeProvider>
  );
}
```

### Настройка компонентов

#### 1. Кастомизация кнопок

```javascript
// src/components/Button/Button.js
import styled from 'styled-components';

const StyledButton = styled.button`
  background-color: ${props => props.theme.colors.primary};
  color: white;
  border: none;
  padding: ${props => props.theme.spacing.md};
  border-radius: ${props => props.theme.borderRadius.md};
  cursor: pointer;
  transition: all 0.2s ease;
  
  &:hover {
    background-color: ${props => props.theme.colors.primary}dd;
    transform: translateY(-1px);
  }
  
  &:active {
    transform: translateY(0);
  }
`;

export const Button = ({ children, ...props }) => (
  <StyledButton {...props}>{children}</StyledButton>
);
```

#### 2. Кастомизация карточек

```javascript
// src/components/Card/Card.js
import styled from 'styled-components';

const StyledCard = styled.div`
  background: ${props => props.theme.colors.surface};
  border-radius: ${props => props.theme.borderRadius.lg};
  padding: ${props => props.theme.spacing.lg};
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  
  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
  }
`;

export const Card = ({ children, ...props }) => (
  <StyledCard {...props}>{children}</StyledCard>
);
```

### Настройка навигации

#### 1. Кастомизация меню

```javascript
// src/components/Sidebar/Sidebar.js
const menuItems = [
  {
    id: 'dashboard',
    label: 'Дашборд',
    icon: 'dashboard',
    path: '/',
  },
  {
    id: 'analytics',
    label: 'Аналитика',
    icon: 'analytics',
    path: '/analytics',
  },
  {
    id: 'users',
    label: 'Пользователи',
    icon: 'people',
    path: '/users',
  },
  // Добавьте свои пункты меню
];
```

#### 2. Динамическое меню

```javascript
// src/components/Sidebar/DynamicMenu.js
const DynamicMenu = ({ userRole }) => {
  const getMenuItems = (role) => {
    const baseMenu = [
      { id: 'dashboard', label: 'Дашборд', path: '/' },
    ];
    
    if (role === 'admin') {
      return [
        ...baseMenu,
        { id: 'users', label: 'Пользователи', path: '/users' },
        { id: 'settings', label: 'Настройки', path: '/settings' },
      ];
    }
    
    if (role === 'manager') {
      return [
        ...baseMenu,
        { id: 'reports', label: 'Отчеты', path: '/reports' },
      ];
    }
    
    return baseMenu;
  };
  
  return (
    <nav>
      {getMenuItems(userRole).map(item => (
        <MenuItem key={item.id} {...item} />
      ))}
    </nav>
  );
};
```

## 🎨 Кастомизация Bootstrap шаблонов

### Изменение цветовой схемы

#### 1. CSS переменные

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

#### 2. Переопределение Bootstrap классов

```css
/* assets/css/overrides.css */
.btn {
  border-radius: 0.5rem;
  font-weight: 500;
  transition: all 0.2s ease;
}

.btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

.card {
  border: none;
  border-radius: 1rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}
```

### Кастомизация компонентов

#### 1. Кастомные кнопки

```html
<!-- HTML -->
<button class="btn btn-custom btn-lg">
  <i class="fas fa-rocket"></i>
  Запустить
</button>
```

```css
/* CSS */
.btn-custom {
  background: linear-gradient(45deg, #007bff, #0056b3);
  border: none;
  color: white;
  position: relative;
  overflow: hidden;
}

.btn-custom::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: left 0.5s;
}

.btn-custom:hover::before {
  left: 100%;
}
```

#### 2. Кастомные карточки

```html
<!-- HTML -->
<div class="card custom-card">
  <div class="card-body">
    <h5 class="card-title">Заголовок карточки</h5>
    <p class="card-text">Содержимое карточки</p>
  </div>
</div>
```

```css
/* CSS */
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

## 🎨 Кастомизация Tailwind CSS шаблонов

### Настройка конфигурации

#### 1. Расширение темы

```javascript
// tailwind.config.js
module.exports = {
  content: ['./src/**/*.{js,jsx,ts,tsx}'],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#eff6ff',
          100: '#dbeafe',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
          900: '#1e3a8a',
        },
        secondary: {
          50: '#f8fafc',
          100: '#f1f5f9',
          500: '#64748b',
          600: '#475569',
          700: '#334155',
          900: '#0f172a',
        },
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
      spacing: {
        '18': '4.5rem',
        '88': '22rem',
        '128': '32rem',
      },
      borderRadius: {
        '4xl': '2rem',
      },
      animation: {
        'fade-in': 'fadeIn 0.5s ease-in-out',
        'slide-up': 'slideUp 0.3s ease-out',
      },
      keyframes: {
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        slideUp: {
          '0%': { transform: 'translateY(20px)', opacity: '0' },
          '100%': { transform: 'translateY(0)', opacity: '1' },
        },
      },
    },
  },
  plugins: [
    require('@tailwindcss/forms'),
    require('@tailwindcss/typography'),
  ],
};
```

#### 2. Кастомные компоненты

```javascript
// src/components/Button.jsx
const Button = ({ variant = 'primary', size = 'md', children, ...props }) => {
  const baseClasses = 'inline-flex items-center justify-center font-medium rounded-lg transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-offset-2';
  
  const variants = {
    primary: 'bg-primary-600 text-white hover:bg-primary-700 focus:ring-primary-500',
    secondary: 'bg-secondary-600 text-white hover:bg-secondary-700 focus:ring-secondary-500',
    outline: 'border border-primary-600 text-primary-600 hover:bg-primary-50 focus:ring-primary-500',
  };
  
  const sizes = {
    sm: 'px-3 py-2 text-sm',
    md: 'px-4 py-2 text-base',
    lg: 'px-6 py-3 text-lg',
  };
  
  const classes = `${baseClasses} ${variants[variant]} ${sizes[size]}`;
  
  return (
    <button className={classes} {...props}>
      {children}
    </button>
  );
};
```

### Кастомные утилиты

```css
/* src/styles/custom.css */
@layer utilities {
  .text-gradient {
    @apply bg-clip-text text-transparent bg-gradient-to-r from-primary-600 to-secondary-600;
  }
  
  .glass-effect {
    @apply bg-white/10 backdrop-blur-md border border-white/20;
  }
  
  .shadow-soft {
    @apply shadow-[0_2px_15px_-3px_rgba(0,0,0,0.07),0_10px_20px_-2px_rgba(0,0,0,0.04)];
  }
}
```

## 🔧 Интеграция с внешними API

### Настройка API клиента

```javascript
// src/services/api.js
import axios from 'axios';

const apiClient = axios.create({
  baseURL: process.env.REACT_APP_API_URL || 'https://api.example.com',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Интерцептор для добавления токена
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('authToken');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Интерцептор для обработки ошибок
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Перенаправление на страницу входа
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default apiClient;
```

### Использование API в компонентах

```javascript
// src/components/Dashboard/Dashboard.jsx
import { useState, useEffect } from 'react';
import apiClient from '../../services/api';

const Dashboard = () => {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchData = async () => {
      try {
        setLoading(true);
        const response = await apiClient.get('/dashboard/stats');
        setData(response.data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, []);

  if (loading) return <div>Загрузка...</div>;
  if (error) return <div>Ошибка: {error}</div>;

  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
      {data?.stats.map((stat) => (
        <div key={stat.id} className="bg-white rounded-lg p-6 shadow-soft">
          <h3 className="text-lg font-semibold text-gray-900">{stat.title}</h3>
          <p className="text-3xl font-bold text-primary-600">{stat.value}</p>
        </div>
      ))}
    </div>
  );
};
```

## 🎭 Темная тема

### Переключение темы

```javascript
// src/hooks/useTheme.js
import { useState, useEffect } from 'react';

export const useTheme = () => {
  const [isDark, setIsDark] = useState(() => {
    const saved = localStorage.getItem('theme');
    return saved ? saved === 'dark' : window.matchMedia('(prefers-color-scheme: dark)').matches;
  });

  useEffect(() => {
    const root = window.document.documentElement;
    if (isDark) {
      root.classList.add('dark');
      localStorage.setItem('theme', 'dark');
    } else {
      root.classList.remove('dark');
      localStorage.setItem('theme', 'light');
    }
  }, [isDark]);

  const toggleTheme = () => setIsDark(!isDark);

  return { isDark, toggleTheme };
};
```

### Применение темной темы

```css
/* src/styles/theme.css */
@layer base {
  :root {
    --bg-primary: #ffffff;
    --text-primary: #1f2937;
    --border-color: #e5e7eb;
  }

  .dark {
    --bg-primary: #1f2937;
    --text-primary: #f9fafb;
    --border-color: #374151;
  }
}

@layer components {
  .card {
    background-color: var(--bg-primary);
    color: var(--text-primary);
    border-color: var(--border-color);
  }
}
```

## 📱 Адаптивность

### Медиа-запросы

```css
/* src/styles/responsive.css */
/* Мобильные устройства */
@media (max-width: 640px) {
  .sidebar {
    transform: translateX(-100%);
  }
  
  .main-content {
    margin-left: 0;
  }
}

/* Планшеты */
@media (min-width: 641px) and (max-width: 1024px) {
  .sidebar {
    width: 200px;
  }
  
  .main-content {
    margin-left: 200px;
  }
}

/* Десктоп */
@media (min-width: 1025px) {
  .sidebar {
    width: 250px;
  }
  
  .main-content {
    margin-left: 250px;
  }
}
```

### Адаптивные компоненты

```javascript
// src/components/ResponsiveGrid.jsx
const ResponsiveGrid = ({ children, cols = 1 }) => {
  const gridCols = {
    1: 'grid-cols-1',
    2: 'grid-cols-1 md:grid-cols-2',
    3: 'grid-cols-1 md:grid-cols-2 lg:grid-cols-3',
    4: 'grid-cols-1 md:grid-cols-2 lg:grid-cols-4',
  };

  return (
    <div className={`grid gap-6 ${gridCols[cols]}`}>
      {children}
    </div>
  );
};
```

## 🚀 Оптимизация производительности

### Ленивая загрузка компонентов

```javascript
// src/components/LazyComponent.jsx
import { lazy, Suspense } from 'react';

const LazyChart = lazy(() => import('./Chart'));

const LazyComponent = () => (
  <Suspense fallback={<div>Загрузка...</div>}>
    <LazyChart />
  </Suspense>
);
```

### Мемоизация компонентов

```javascript
// src/components/OptimizedComponent.jsx
import { memo, useMemo } from 'react';

const OptimizedComponent = memo(({ data, filters }) => {
  const filteredData = useMemo(() => {
    return data.filter(item => 
      filters.every(filter => filter(item))
    );
  }, [data, filters]);

  return (
    <div>
      {filteredData.map(item => (
        <div key={item.id}>{item.name}</div>
      ))}
    </div>
  );
});
```

## 📚 Дополнительные ресурсы

- [React Styled Components](https://styled-components.com/docs)
- [Bootstrap Customization](https://getbootstrap.com/docs/5.3/customize/)
- [Tailwind CSS Configuration](https://tailwindcss.com/docs/configuration)
- [CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)

## 🆘 Поддержка

Для получения помощи по кастомизации:
- 📧 Email: [kruykoff@gmail.com](mailto:kruykoff@gmail.com)
- 🐙 GitHub: [@beands](https://github.com/beands)
- 🌐 Website: [https://beands-media.ru](https://beands-media.ru)

---

**Dashboard Collection** - создано с ❤️ командой Beands Media
