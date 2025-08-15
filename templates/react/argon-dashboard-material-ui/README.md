# Argon Dashboard Material UI - React Admin Dashboard Template

## Описание

Argon Dashboard Material UI - это современный админ дашборд, построенный на React 18 с использованием Material UI (MUI) компонентов. Шаблон предоставляет готовую основу для создания профессиональных административных интерфейсов с акцентом на Material Design и современные веб-технологии.

## Особенности

- **React 18.2.0**: Построен на последней версии React
- **Material UI 5.13.1**: Использует современную версию MUI
- **Material Design**: Следует принципам Material Design
- **TypeScript Support**: Поддержка TypeScript для типизации
- **Responsive Design**: Полностью адаптивный дизайн
- **Dark/Light Mode**: Поддержка темной и светлой темы
- **Customizable Theme**: Настраиваемая цветовая схема
- **Performance**: Оптимизирован для производительности
- **Accessibility**: Соответствие стандартам доступности
- **Icon Library**: Богатая библиотека Material Icons
- **Chart Integration**: Интеграция с Chart.js
- **Modern Build Tools**: Использует Create React App

## Технологии

### Основные технологии
- **React**: 18.2.0 - современная библиотека для UI
- **Material UI**: 5.13.1 - React компоненты Material Design
- **Emotion**: CSS-in-JS решение для стилизации
- **React Router**: 6.11.1 - маршрутизация в приложении

### UI компоненты
- **@mui/material**: Основные Material UI компоненты
- **@mui/icons-material**: Material Design иконки
- **@mui/styled-engine**: Стилизация компонентов
- **@emotion/react**: CSS-in-JS библиотека
- **@emotion/styled**: Стилизованные компоненты
- **@emotion/cache**: Кэширование стилей

### Дополнительные библиотеки
- **Chart.js**: 3.9.1 - библиотека для графиков
- **React Chart.js 2**: 3.0.4 - React обертка для Chart.js
- **Swiper**: 9.3.2 - современные слайдеры
- **React Perfect Scrollbar**: 1.5.8 - кастомные скроллбары
- **React CountUp**: 6.4.2 - анимированные счетчики
- **React Tag Input**: 1.0.7 - ввод тегов
- **React GitHub Button**: 1.4.0 - GitHub кнопки

### Инструменты разработки
- **Create React App**: 5.0.1 - инструмент для создания React приложений
- **ESLint**: 8.40.0 - линтер для JavaScript
- **Prettier**: 2.8.8 - форматировщик кода
- **Testing Library**: тестирование React компонентов

## Структура проекта

```
argon-dashboard-material-ui-1.0.0/
├── public/              # Публичные файлы
│   ├── index.html      # Основной HTML файл
│   ├── favicon.ico     # Иконка сайта
│   └── manifest.json   # PWA манифест
├── src/                # Исходный код
│   ├── components/     # React компоненты
│   ├── layouts/        # Макеты страниц
│   ├── pages/          # Страницы приложения
│   ├── theme/          # Настройки темы
│   ├── utils/          # Утилиты и хелперы
│   ├── App.js          # Главный компонент
│   ├── index.js        # Точка входа
│   └── theme.js        # Конфигурация темы
├── package.json        # Зависимости и скрипты
├── jsconfig.json       # Конфигурация JavaScript
├── .eslintrc.json      # Конфигурация ESLint
├── .prettierrc.json    # Конфигурация Prettier
└── README.md           # Документация
```

## Установка

1. **Клонирование репозитория**:
   ```bash
   git clone https://github.com/creativetimofficial/argon-dashboard-material-ui.git
   cd argon-dashboard-material-ui
   ```

2. **Установка зависимостей**:
   ```bash
   npm install
   # или
   pnpm install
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

### Настройка темы
Основные настройки темы находятся в `src/theme/theme.js`:
```javascript
import { createTheme } from '@mui/material/styles';

const theme = createTheme({
  palette: {
    primary: {
      main: '#5E72E4',
    },
    secondary: {
      main: '#F7FAFC',
    },
  },
  typography: {
    fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
  },
});
```

### Цветовая схема
Основные цвета можно изменить в настройках темы:
```javascript
palette: {
  primary: {
    main: '#5E72E4',    // Основной цвет
    light: '#7986CB',   // Светлый оттенок
    dark: '#3F51B5',    // Темный оттенок
  },
  secondary: {
    main: '#F7FAFC',    // Вторичный цвет
  },
}
```

### Компоненты
Все компоненты находятся в `src/components/` и могут быть легко модифицированы:
```javascript
import { Box, Typography } from '@mui/material';

const CustomComponent = () => (
  <Box>
    <Typography variant="h4">Заголовок</Typography>
  </Box>
);
```

## Responsive Design

Argon Dashboard полностью адаптивен и поддерживает:
- **Mobile First**: Принцип "сначала мобильные"
- **Breakpoints**: Material UI брейкпоинты
- **Touch Friendly**: Оптимизация для сенсорных устройств
- **Flexible Layouts**: Гибкие макеты для разных размеров экрана

## Material Design

Шаблон следует принципам Material Design:
- **Elevation**: Тени и глубина элементов
- **Typography**: Иерархия текста
- **Color**: Семантическое использование цветов
- **Motion**: Плавные анимации и переходы
- **Components**: Стандартные Material UI компоненты

## Производительность

- **Code Splitting**: Автоматическое разделение кода
- **Lazy Loading**: Ленивая загрузка компонентов
- **Optimized Builds**: Оптимизированные сборки
- **Tree Shaking**: Удаление неиспользуемого кода
- **Bundle Analysis**: Анализ размера бандла

## Тестирование

```bash
# Запуск тестов
npm test

# Запуск тестов в режиме watch
npm test -- --watch

# Покрытие тестами
npm test -- --coverage
```

## Развертывание

### GitHub Pages
```bash
npm run deploy
```

### Другие платформы
```bash
npm run build
# Загрузите содержимое папки build на ваш хостинг
```

## Поддерживаемые браузеры

- Chrome (последние версии)
- Firefox (последние версии)
- Safari (последние версии)
- Edge (последние версии)

## Лицензия

Creative Tim License - см. [https://www.creative-tim.com/license](https://www.creative-tim.com/license)

## Поддержка

- **GitHub**: https://github.com/creativetimofficial/argon-dashboard-material-ui
- **Демо**: https://themewagon.github.io/argon-dashboard-material-ui/
- **Issues**: https://github.com/creativetimofficial/argon-dashboard-material-ui/issues
- **Creative Tim**: https://www.creative-tim.com

## Версия

Текущая версия: 3.0.1

## Автор

Creative Tim - https://www.creative-tim.com
