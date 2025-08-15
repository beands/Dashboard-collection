# Carpatin Dashboard - React Vite Material UI Admin Dashboard Template

## Описание

Carpatin Dashboard - это современный админ дашборд, построенный на React 18 с использованием Vite, Material UI (MUI) и Emotion. Шаблон предоставляет готовую основу для создания профессиональных административных интерфейсов с современным дизайном и богатым функционалом.

## Особенности

- **React 18.2.0**: Построен на последней версии React
- **Vite 5.0.7**: Быстрый инструмент сборки и разработки
- **Material UI 5.14.20**: Современная версия MUI компонентов
- **Emotion**: CSS-in-JS решение для стилизации
- **Responsive Design**: Полностью адаптивный дизайн
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Performance**: Оптимизирован для производительности
- **Developer Experience**: Отличный опыт разработки
- **Hot Reload**: Быстрая перезагрузка при изменениях
- **Code Quality**: ESLint для качества кода

## Технологии

### Основные технологии
- **React**: 18.2.0 - современная библиотека для UI
- **Vite**: 5.0.7 - быстрый инструмент сборки
- **Material UI**: 5.14.20 - React компоненты Material Design
- **Emotion**: CSS-in-JS библиотека для стилизации

### UI компоненты
- **@mui/material**: Основные Material UI компоненты
- **@mui/icons-material**: 5.14.19 - Material Design иконки
- **@mui/lab**: 5.0.0-alpha.155 - экспериментальные компоненты
- **@emotion/react**: 11.11.1 - CSS-in-JS библиотека
- **@emotion/styled**: 11.11.0 - стилизованные компоненты

### Дополнительные библиотеки
- **ApexCharts**: 3.44.2 - библиотека для графиков
- **React ApexCharts**: 1.4.1 - React обертка для ApexCharts
- **React Router DOM**: 6.20.1 - маршрутизация в приложении
- **Heroicons React**: 2.0.18 - красивые SVG иконки
- **Formik**: 2.4.5 - управление формами
- **Yup**: 1.3.2 - валидация схем
- **Date-fns**: 2.30.0 - работа с датами
- **Numeral**: 2.0.6 - форматирование чисел
- **React Helmet Async**: 2.0.3 - управление мета-тегами
- **SimpleBar React**: 3.2.4 - кастомные скроллбары

### Инструменты разработки
- **Vite**: 5.0.7 - инструмент сборки и разработки
- **ESLint**: 8.55.0 - линтер для JavaScript
- **GitHub Pages**: Развертывание на GitHub Pages

## Структура проекта

```
carpatin-dashboard-free-main/
├── public/              # Публичные файлы
├── src/                 # Исходный код
│   ├── components/      # React компоненты
│   ├── pages/           # Страницы приложения
│   ├── layouts/         # Макеты страниц
│   ├── theme/           # Настройки темы
│   ├── utils/           # Утилиты и хелперы
│   ├── App.jsx          # Главный компонент
│   ├── main.jsx         # Точка входа
│   └── index.css        # Основные стили
├── package.json         # Зависимости и скрипты
├── vite.config.mts      # Конфигурация Vite
├── .eslintrc            # Конфигурация ESLint
└── README.md            # Документация
```

## Установка

1. **Клонирование репозитория**:
   ```bash
   git clone [repository-url]
   cd carpatin-dashboard-free-main
   ```

2. **Установка зависимостей**:
   ```bash
   npm install
   ```

3. **Запуск в режиме разработки**:
   ```bash
   npm run dev
   ```

4. **Сборка для продакшена**:
   ```bash
   npm run build
   ```

5. **Предварительный просмотр сборки**:
   ```bash
   npm start
   ```

## Кастомизация

### Material UI тема
Настройка темы в `src/theme/theme.js`:
```javascript
import { createTheme } from '@mui/material/styles';

export const theme = createTheme({
  palette: {
    primary: {
      main: '#1976d2',
    },
    secondary: {
      main: '#dc004e',
    },
  },
  typography: {
    fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
  },
});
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

### Графики и диаграммы
Использование ApexCharts:
```javascript
import ReactApexChart from 'react-apexcharts';

const ChartComponent = () => {
  const options = {
    chart: {
      type: 'line'
    },
    series: [{
      name: 'Продажи',
      data: [30, 40, 35, 50, 49, 60]
    }]
  };

  return (
    <ReactApexChart 
      options={options} 
      series={options.series} 
      type="line" 
      height={350} 
    />
  );
};
```

## Responsive Design

Carpatin Dashboard полностью адаптивен и поддерживает:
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

- **Fast Build**: Быстрая сборка с Vite
- **Optimized Bundles**: Оптимизированные бандлы
- **Code Splitting**: Автоматическое разделение кода
- **Lazy Loading**: Ленивая загрузка компонентов
- **Tree Shaking**: Удаление неиспользуемого кода

## Разработка

### Команды разработки
```bash
# Запуск в режиме разработки
npm run dev

# Сборка для продакшена
npm run build

# Предварительный просмотр сборки
npm start
```

### Развертывание
```bash
# Развертывание на GitHub Pages
npm run deploy

# Ручное развертывание
npm run build
# Загрузите содержимое папки dist на ваш хостинг
```

## Поддерживаемые браузеры

- Chrome (последние версии)
- Firefox (последние версии)
- Safari (последние версии)
- Edge (последние версии)

## Лицензия

MIT License - свободное использование для коммерческих и некоммерческих проектов.

## Поддержка

- **GitHub**: Основной репозиторий проекта
- **Документация**: Material UI и Vite документация
- **Issues**: Отчеты об ошибках и предложения
- **Devias**: https://devias.io/

## Версия

Текущая версия: 2.0.0

## Автор

Devias - https://devias.io/

## Особенности Carpatin Design

- **Modern Aesthetics**: Современная эстетика
- **Clean Interface**: Чистый интерфейс
- **Professional Look**: Профессиональный вид
- **User Experience**: Отличный пользовательский опыт
- **Design Consistency**: Консистентность дизайна
