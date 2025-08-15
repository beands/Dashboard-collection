# Material Dashboard React - Material UI Admin Dashboard Template

## Описание

Material Dashboard React - это профессиональный админ дашборд, построенный на React 16 с использованием Material UI 4. Шаблон предоставляет готовую основу для создания современных административных интерфейсов в стиле Material Design с богатым функционалом и красивыми компонентами.

## Особенности

- **React 16.13.1**: Построен на стабильной версии React
- **Material UI 4.10.0**: Полная библиотека Material Design компонентов
- **Chartist**: Мощная библиотека для графиков и диаграмм
- **Perfect Scrollbar**: Кастомные скроллбары
- **React Router**: Маршрутизация в приложении
- **Responsive Design**: Полностью адаптивный дизайн для всех устройств
- **Modern UI**: Современный Material Design интерфейс
- **Clean Code**: Чистый и структурированный код
- **Fast Loading**: Оптимизирован для быстрой загрузки
- **Cross Browser**: Поддержка всех современных браузеров
- **MIT License**: Свободное использование для коммерческих и некоммерческих проектов

## Технологии

### Основные технологии
- **React**: 16.13.1 - стабильная версия React
- **Material UI**: 4.10.0 - React компоненты Material Design
- **JavaScript**: ES6+ функциональность
- **HTML5**: Семантическая разметка
- **CSS3**: Современные стили и анимации

### UI компоненты
- **@material-ui/core**: 4.10.0 - основные Material UI компоненты
- **@material-ui/icons**: 4.9.1 - иконки Material Design
- **Custom Components**: Кастомные React компоненты
- **Responsive Layouts**: Адаптивные макеты

### Дополнительные библиотеки
- **Chartist**: 0.10.1 - библиотека для графиков
- **React Chartist**: 0.14.3 - React обертка для Chartist
- **Perfect Scrollbar**: 1.5.0 - кастомные скроллбары
- **React Router DOM**: 5.2.0 - маршрутизация
- **React Google Maps**: 9.4.5 - интеграция с Google Maps
- **React Swipeable Views**: 0.13.9 - свайпаемые представления
- **History**: 4.10.1 - управление историей браузера
- **Classnames**: 2.2.6 - утилита для CSS классов

### Инструменты сборки
- **React Scripts**: 3.4.1 - инструменты Create React App
- **Gulp**: 4.0.2 - система сборки
- **Babel**: транспиляция JavaScript
- **ESLint**: линтинг кода
- **Prettier**: форматирование кода

## Структура проекта

```
react-dashboard-material-1.0.0/
├── src/                   # Исходные файлы
│   ├── components/        # React компоненты
│   ├── layouts/           # Макеты страниц
│   ├── views/             # Страницы приложения
│   ├── assets/            # Ресурсы
│   │   ├── css/           # Стили
│   │   ├── images/        # Изображения
│   │   └── jss/           # JSS стили
│   ├── variables/         # Переменные
│   ├── App.js             # Главный компонент
│   └── index.js           # Точка входа
├── public/                # Публичные файлы
├── gulpfile.js            # Конфигурация Gulp
├── package.json           # Зависимости и скрипты
├── .babelrc               # Конфигурация Babel
├── .eslintrc.js           # Конфигурация ESLint
└── README.md              # Документация
```

## Установка

1. **Клонирование репозитория**:
   ```bash
   git clone [repository-url]
   cd react-dashboard-material-1.0.0
   ```

2. **Установка зависимостей**:
   ```bash
   npm install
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
Настройка темы в `src/variables/material-dashboard-react.js`:
```javascript
import { createMuiTheme } from '@material-ui/core/styles';

export const theme = createMuiTheme({
  palette: {
    primary: {
      main: '#00acc1',
    },
    secondary: {
      main: '#ff9800',
    },
  },
  typography: {
    fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
  },
});
```

### JSS стили
Создание стилей с JSS:
```javascript
import { makeStyles } from '@material-ui/core/styles';

const useStyles = makeStyles((theme) => ({
  root: {
    padding: theme.spacing(2),
    backgroundColor: theme.palette.background.paper,
  },
  card: {
    minHeight: 200,
    display: 'flex',
    flexDirection: 'column',
  },
  cardContent: {
    flexGrow: 1,
  },
}));

const MyComponent = () => {
  const classes = useStyles();
  
  return (
    <div className={classes.root}>
      <Card className={classes.card}>
        <CardContent className={classes.cardContent}>
          {/* Содержимое */}
        </CardContent>
      </Card>
    </div>
  );
};
```

### Chartist графики
Создание графиков с Chartist:
```javascript
import React from 'react';
import Chartist from 'react-chartist';

const ChartComponent = () => {
  const data = {
    labels: ['Янв', 'Фев', 'Мар', 'Апр', 'Май', 'Июн'],
    series: [
      [12, 9, 7, 8, 5, 10],
      [2, 1, 3.5, 7, 3, 5]
    ]
  };

  const options = {
    high: 12,
    low: 0,
    showArea: true,
    showLine: false,
    showPoint: false,
    fullWidth: true,
    axisX: {
      showLabel: true,
      showGrid: true
    }
  };

  const type = 'Line';

  return (
    <Chartist
      data={data}
      options={options}
      type={type}
      className="ct-chart"
    />
  );
};
```

## Responsive Design

Material Dashboard React полностью адаптивен и поддерживает:
- **Mobile First**: Принцип "сначала мобильные"
- **Material UI Breakpoints**: Брейкпоинты Material Design
- **Touch Friendly**: Оптимизация для сенсорных устройств
- **Flexible Layouts**: Гибкие макеты для разных размеров экрана

### Material UI Grid
```javascript
import React from 'react';
import { Grid, Paper } from '@material-ui/core';

const ResponsiveLayout = () => (
  <Grid container spacing={3}>
    <Grid item xs={12} md={6} lg={4}>
      <Paper>
        {/* Адаптивный элемент */}
      </Paper>
    </Grid>
    <Grid item xs={12} md={6} lg={4}>
      <Paper>
        {/* Адаптивный элемент */}
      </Paper>
    </Grid>
    <Grid item xs={12} md={12} lg={4}>
      <Paper>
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
- **Charts**: Графики и диаграммы Chartist
- **Icons**: Material Design иконки

### UI элементы
- **Buttons**: Различные типы кнопок Material Design
- **Alerts**: Уведомления и предупреждения
- **Modals**: Модальные окна
- **Tabs**: Вкладки
- **Progress**: Индикаторы прогресса
- **Badges**: Значки и метки
- **Snackbars**: Всплывающие уведомления

## Gulp Build System

### Основные задачи
```bash
# Запуск всех задач
gulp

# Только сборка
gulp build

# Наблюдение за файлами
gulp watch

# Очистка
gulp clean
```

### Оптимизация
- **CSS Minification**: Минификация CSS файлов
- **JavaScript Minification**: Минификация JS файлов
- **Image Optimization**: Оптимизация изображений
- **Source Maps**: Карты исходного кода
- **Babel Transpilation**: Транспиляция ES6+ в ES5

## Поддерживаемые браузеры

- Chrome (последние версии)
- Firefox (последние версии)
- Safari (последние версии)
- Edge (последние версии)
- Internet Explorer 11+

## Производительность

- **Optimized React**: Оптимизированные React компоненты
- **Efficient Rendering**: Эффективный рендеринг
- **Code Splitting**: Разделение кода
- **Lazy Loading**: Ленивая загрузка компонентов
- **Tree Shaking**: Удаление неиспользуемого кода
- **Gulp Build**: Автоматизация сборки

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

# Линтинг
npm run lint:check
npm run lint:fix
```

### Структура компонентов
```javascript
import React from 'react';
import PropTypes from 'prop-types';
import { makeStyles } from '@material-ui/core/styles';

const useStyles = makeStyles((theme) => ({
  root: {
    padding: theme.spacing(2),
  },
}));

const MyComponent = ({ title, children }) => {
  const classes = useStyles();
  
  return (
    <div className={classes.root}>
      <h2>{title}</h2>
      {children}
    </div>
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
- **Documentation**: Документация в папке documentation/
- **Issues**: Отчеты об ошибках и предложения

## Версия

Текущая версия: 1.9.0

## Автор

Creative Tim - https://www.creative-tim.com/

## Особенности Material Dashboard React

- **Material Design**: Полное соответствие Material Design
- **React 16**: Стабильная версия React
- **Material UI 4**: Последняя версия Material UI
- **Chartist**: Мощные графики и диаграммы
- **Performance**: Оптимизированная производительность
- **Developer Experience**: Отличный опыт разработки
- **Responsive**: Полностью адаптивный дизайн
- **Modern Stack**: Современный стек технологий
- **Well Organized**: Хорошо организованная структура
