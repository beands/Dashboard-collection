# Soft UI Dashboard React - Material UI 5 Admin Dashboard Template

## Описание

Soft UI Dashboard React - это современный админ дашборд, построенный на React с использованием Material UI 5 и Emotion. Шаблон предоставляет готовую основу для создания профессиональных административных интерфейсов с мягким, современным дизайном и богатым функционалом.

## Особенности

- **React**: Построен на React 16.8+ с поддержкой хуков
- **Material UI 5.13.0**: Последняя версия Material Design компонентов
- **Emotion**: CSS-in-JS решение для стилизации
- **Chart.js**: Мощная библиотека для графиков и диаграмм
- **Responsive Design**: Полностью адаптивный дизайн для всех устройств
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Clean Code**: Чистый и структурированный код
- **Fast Loading**: Оптимизирован для быстрой загрузки
- **Cross Browser**: Поддержка всех современных браузеров
- **RTL Support**: Поддержка языков справа налево
- **MIT License**: Свободное использование для коммерческих и некоммерческих проектов

## Технологии

### Основные технологии
- **React**: >=16.8.0 - современная библиотека для UI с поддержкой хуков
- **Material UI**: 5.13.0 - React компоненты Material Design
- **JavaScript**: ES6+ функциональность
- **HTML5**: Семантическая разметка
- **CSS3**: Современные стили и анимации

### UI компоненты
- **@mui/material**: 5.13.0 - основные Material UI компоненты
- **@mui/icons-material**: 5.11.16 - иконки Material Design
- **@mui/styled-engine**: 5.12.3 - движок стилизации
- **Custom Components**: Кастомные React компоненты
- **Responsive Layouts**: Адаптивные макеты

### Дополнительные библиотеки
- **Chart.js**: 3.9.1 - библиотека для графиков
- **React Chart.js 2**: 3.0.5 - React обертка для Chart.js
- **React CountUp**: 6.4.2 - анимированные счетчики
- **React Flatpickr**: 3.10.13 - выбор дат и времени
- **React Router DOM**: 6.11.1 - маршрутизация
- **UUID**: 9.0.0 - генерация уникальных идентификаторов
- **Chroma.js**: 2.4.2 - работа с цветами

### Стилизация
- **Emotion**: 11.11.0 - CSS-in-JS библиотека
- **@emotion/react**: 11.11.0 - React интеграция Emotion
- **@emotion/styled**: 11.11.0 - стилизованные компоненты
- **@emotion/cache**: 11.11.0 - кэширование стилей
- **Stylis**: 4.2.0 - CSS препроцессор
- **Stylis Plugin RTL**: 2.1.1 - поддержка RTL

### Инструменты разработки
- **React Scripts**: 5.0.1 - инструменты Create React App
- **ESLint**: 8.40.0 - линтинг кода
- **Prettier**: 2.8.8 - форматирование кода
- **Testing Library**: тестирование React компонентов

## Структура проекта

```
soft-ui-dashboard-react-1.0.0/
├── src/                   # Исходные файлы
│   ├── components/        # React компоненты
│   ├── layouts/           # Макеты страниц
│   ├── pages/             # Страницы приложения
│   ├── assets/            # Ресурсы
│   │   ├── images/        # Изображения
│   │   └── styles/        # Стили
│   ├── theme/             # Настройки темы
│   ├── utils/             # Утилиты
│   ├── App.js             # Главный компонент
│   └── index.js           # Точка входа
├── public/                # Публичные файлы
├── package.json           # Зависимости и скрипты
└── README.md              # Документация
```

## Установка

1. **Клонирование репозитория**:
   ```bash
   git clone [repository-url]
   cd soft-ui-dashboard-react-1.0.0
   ```

2. **Установка зависимостей**:
   ```bash
   npm install
   # или для совместимости с peer dependencies
   npm run install:peer-deps
   ```

3. **Запуск в режиме разработки**:
   ```bash
   npm start
   ```

4. **Сборка для продакшена**:
   ```bash
   npm run build
   ```

## Кастомизация

### Material UI тема
Настройка темы в `src/theme/theme.js`:
```javascript
import { createTheme } from '@mui/material/styles';

export const theme = createTheme({
  palette: {
    primary: {
      main: '#5E72E4',
      light: '#7986CB',
      dark: '#3F51B5',
    },
    secondary: {
      main: '#F7FAFC',
      light: '#FFFFFF',
      dark: '#E2E8F0',
    },
  },
  typography: {
    fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
  },
  shape: {
    borderRadius: 8,
  },
});
```

### Emotion стили
Создание стилей с Emotion:
```javascript
import styled from '@emotion/styled';

const StyledCard = styled.div`
  background: ${props => props.theme.palette.background.paper};
  border-radius: ${props => props.theme.shape.borderRadius}px;
  padding: ${props => props.theme.spacing(2)};
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  
  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
  }
`;

const MyComponent = () => (
  <StyledCard>
    <h2>Заголовок</h2>
    <p>Содержимое карточки</p>
  </StyledCard>
);
```

### Chart.js графики
Создание графиков с Chart.js:
```javascript
import React from 'react';
import { Line } from 'react-chartjs-2';

const ChartComponent = () => {
  const data = {
    labels: ['Январь', 'Февраль', 'Март', 'Апрель', 'Май', 'Июнь'],
    datasets: [
      {
        label: 'Продажи',
        data: [12, 19, 3, 5, 2, 3],
        fill: false,
        borderColor: 'rgb(94, 114, 228)',
        backgroundColor: 'rgba(94, 114, 228, 0.1)',
        tension: 0.4
      }
    ]
  };

  const options = {
    responsive: true,
    plugins: {
      legend: {
        position: 'top',
      },
      title: {
        display: true,
        text: 'График продаж'
      }
    },
    scales: {
      y: {
        beginAtZero: true
      }
    }
  };

  return <Line data={data} options={options} />;
};
```

## Responsive Design

Soft UI Dashboard React полностью адаптивен и поддерживает:
- **Mobile First**: Принцип "сначала мобильные"
- **Material UI Breakpoints**: Брейкпоинты Material Design
- **Touch Friendly**: Оптимизация для сенсорных устройств
- **Flexible Layouts**: Гибкие макеты для разных размеров экрана

### Material UI Grid
```javascript
import React from 'react';
import { Grid, Paper } from '@mui/material';

const ResponsiveLayout = () => (
  <Grid container spacing={3}>
    <Grid item xs={12} md={6} lg={4}>
      <Paper sx={{ p: 2 }}>
        {/* Адаптивный элемент */}
      </Paper>
    </Grid>
    <Grid item xs={12} md={6} lg={4}>
      <Paper sx={{ p: 2 }}>
        {/* Адаптивный элемент */}
      </Paper>
    </Grid>
    <Grid item xs={12} md={12} lg={4}>
      <Paper sx={{ p: 2 }}>
        {/* Адаптивный элемент */}
      </Paper>
    </Grid>
  </Grid>
);
```

## Компоненты

### Основные компоненты
- **Dashboard**: Главная панель с виджетами
- **Navigation**: Навигационное меню Material Design
- **Cards**: Карточки для отображения информации
- **Tables**: Таблицы данных
- **Forms**: Формы ввода
- **Charts**: Графики и диаграммы Chart.js
- **Icons**: Material Design иконки

### UI элементы
- **Buttons**: Различные типы кнопок Material Design
- **Alerts**: Уведомления и предупреждения
- **Modals**: Модальные окна
- **Tabs**: Вкладки
- **Progress**: Индикаторы прогресса
- **Badges**: Значки и метки
- **Snackbars**: Всплывающие уведомления

## RTL поддержка

Soft UI Dashboard React поддерживает языки справа налево:
```javascript
import { CacheProvider } from '@emotion/react';
import createCache from '@emotion/cache';
import rtlPlugin from 'stylis-plugin-rtl';
import { prefixer } from 'stylis';

const cacheRtl = createCache({
  key: 'muirtl',
  stylisPlugins: [prefixer, rtlPlugin],
});

const RTLWrapper = ({ children }) => (
  <CacheProvider value={cacheRtl}>
    {children}
  </CacheProvider>
);
```

## Поддерживаемые браузеры

- Chrome (последние версии)
- Firefox (последние версии)
- Safari (последние версии)
- Edge (последние версии)

## Производительность

- **Optimized React**: Оптимизированные React компоненты
- **Efficient Rendering**: Эффективный рендеринг
- **Code Splitting**: Разделение кода
- **Lazy Loading**: Ленивая загрузка компонентов
- **Tree Shaking**: Удаление неиспользуемого кода
- **Emotion CSS-in-JS**: Оптимизированная стилизация

## Разработка

### Команды разработки
```bash
# Запуск в режиме разработки
npm start

# Сборка для продакшена
npm run build

# Тестирование
npm test

# Eject (не рекомендуется)
npm run eject

# Очистка и переустановка
npm run install:clean
```

### Структура компонентов
```javascript
import React from 'react';
import PropTypes from 'prop-types';
import styled from '@emotion/styled';

const StyledComponent = styled.div`
  padding: ${props => props.theme.spacing(2)};
  background-color: ${props => props.theme.palette.background.paper};
`;

const MyComponent = ({ title, children }) => {
  return (
    <StyledComponent>
      <h2>{title}</h2>
      {children}
    </StyledComponent>
  );
};

MyComponent.propTypes = {
  title: PropTypes.string.isRequired,
  children: PropTypes.node
};

export default MyComponent;
```

## Развертывание

### Продакшн сборка
```bash
# Сборка для продакшена
npm run build

# Загрузите содержимое папки build на ваш хостинг
```

### GitHub Pages
```bash
# Развертывание на GitHub Pages
npm run deploy
```

## Лицензия

MIT License - свободное использование для коммерческих и некоммерческих проектов.

## Поддержка

- **Creative Tim**: https://www.creative-tim.com/
- **GitHub**: Основной репозиторий проекта
- **Issues**: Отчеты об ошибках и предложения

## Версия

Текущая версия: 4.0.1

## Автор

Creative Tim - https://www.creative-tim.com/

## Особенности Soft UI Dashboard React

- **Material Design**: Полное соответствие Material Design
- **React Hooks**: Поддержка современных React хуков
- **Material UI 5**: Последняя версия Material UI
- **Emotion**: Современная CSS-in-JS библиотека
- **Chart.js**: Мощные графики и диаграммы
- **Performance**: Оптимизированная производительность
- **Developer Experience**: Отличный опыт разработки
- **Responsive**: Полностью адаптивный дизайн
- **RTL Support**: Поддержка RTL языков
- **Modern Stack**: Современный стек технологий
- **Well Organized**: Хорошо организованная структура
