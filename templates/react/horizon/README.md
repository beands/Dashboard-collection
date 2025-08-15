# Horizon - React Vite TypeScript Material UI Admin Dashboard Template

## Описание

Horizon - это современный админ дашборд, построенный на React 18 с использованием Vite, TypeScript и Material UI (MUI). Шаблон предоставляет готовую основу для создания профессиональных административных интерфейсов с современным дизайном и богатым функционалом.

## Особенности

- **React 18.3.1**: Построен на последней версии React
- **Vite 5.3.4**: Быстрый инструмент сборки и разработки
- **TypeScript 5.2.2**: Полная поддержка типизации
- **Material UI 5.16.6**: Современная версия MUI компонентов
- **Emotion**: CSS-in-JS решение для стилизации
- **Responsive Design**: Полностью адаптивный дизайн
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Performance**: Оптимизирован для производительности
- **Developer Experience**: Отличный опыт разработки
- **Hot Reload**: Быстрая перезагрузка при изменениях

## Технологии

### Основные технологии
- **React**: 18.3.1 - современная библиотека для UI
- **Vite**: 5.3.4 - быстрый инструмент сборки
- **TypeScript**: 5.2.2 - язык программирования с типизацией
- **Material UI**: 5.16.6 - React компоненты Material Design
- **Emotion**: CSS-in-JS библиотека для стилизации

### UI компоненты
- **@mui/material**: Основные Material UI компоненты
- **@mui/x-data-grid**: 7.14.0 - таблицы данных
- **@mui/x-date-pickers**: 7.15.0 - выбор дат
- **@emotion/react**: 11.13.0 - CSS-in-JS библиотека
- **@emotion/styled**: 11.13.0 - стилизованные компоненты

### Дополнительные библиотеки
- **ECharts**: 5.5.1 - библиотека для графиков
- **ECharts for React**: 3.0.2 - React обертка для ECharts
- **React Router DOM**: 6.26.0 - маршрутизация в приложении
- **Swiper**: 11.1.12 - современные слайдеры
- **Day.js**: 1.11.13 - работа с датами
- **Iconify React**: 5.0.2 - библиотека иконок

### Инструменты разработки
- **Vite**: 5.3.4 - инструмент сборки и разработки
- **TypeScript**: 5.2.2 - компилятор TypeScript
- **ESLint**: 8.57.0 - линтер для TypeScript
- **Prettier**: 3.3.3 - форматировщик кода
- **Vite Plugin Checker**: Проверка типов TypeScript

## Структура проекта

```
horizon-v1.0.0/
├── public/              # Публичные файлы
├── src/                 # Исходный код
│   ├── components/      # React компоненты
│   ├── pages/           # Страницы приложения
│   ├── layouts/         # Макеты страниц
│   ├── theme/           # Настройки темы
│   ├── utils/           # Утилиты и хелперы
│   ├── types/           # TypeScript типы
│   ├── App.tsx          # Главный компонент
│   ├── main.tsx         # Точка входа
│   └── index.css        # Основные стили
├── package.json         # Зависимости и скрипты
├── vite.config.ts       # Конфигурация Vite
├── tsconfig.json        # Конфигурация TypeScript
├── .eslintrc.cjs        # Конфигурация ESLint
└── README.md            # Документация
```

## Установка

1. **Клонирование репозитория**:
   ```bash
   git clone [repository-url]
   cd horizon-v1.0.0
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
   npm run preview
   ```

## Кастомизация

### Material UI тема
Настройка темы в `src/theme/theme.ts`:
```typescript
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

### TypeScript компоненты
Создание типизированных компонентов:
```typescript
import React from 'react';
import { Box, Typography } from '@mui/material';

interface DashboardCardProps {
  title: string;
  value: number;
  color?: string;
}

const DashboardCard: React.FC<DashboardCardProps> = ({ 
  title, 
  value, 
  color = 'primary.main' 
}) => (
  <Box sx={{ p: 2, bgcolor: 'background.paper', borderRadius: 1 }}>
    <Typography variant="h6" color="text.secondary">
      {title}
    </Typography>
    <Typography variant="h4" color={color}>
      {value}
    </Typography>
  </Box>
);
```

### ECharts графики
Использование ECharts для графиков:
```typescript
import ReactECharts from 'echarts-for-react';

const ChartComponent: React.FC = () => {
  const option = {
    title: {
      text: 'Продажи по месяцам'
    },
    xAxis: {
      type: 'category',
      data: ['Янв', 'Фев', 'Мар', 'Апр', 'Май', 'Июн']
    },
    yAxis: {
      type: 'value'
    },
    series: [{
      data: [120, 200, 150, 80, 70, 110],
      type: 'bar'
    }]
  };

  return <ReactECharts option={option} style={{ height: '400px' }} />;
};
```

## Responsive Design

Horizon полностью адаптивен и поддерживает:
- **Mobile First**: Принцип "сначала мобильные"
- **Breakpoints**: Material UI брейкпоинты
- **Touch Friendly**: Оптимизация для сенсорных устройств
- **Flexible Layouts**: Гибкие макеты для разных размеров экрана

### Material UI Grid
```typescript
import { Grid, Paper } from '@mui/material';

const ResponsiveLayout: React.FC = () => (
  <Grid container spacing={3}>
    <Grid item xs={12} md={6} lg={4}>
      <Paper sx={{ p: 2 }}>
        {/* Адаптивный элемент */}
      </Paper>
    </Grid>
  </Grid>
);
```

## TypeScript особенности

### Типизация пропсов
```typescript
interface UserCardProps {
  user: {
    id: number;
    name: string;
    email: string;
    avatar?: string;
  };
  onEdit?: (id: number) => void;
  onDelete?: (id: number) => void;
}

const UserCard: React.FC<UserCardProps> = ({ user, onEdit, onDelete }) => (
  <Card>
    <CardContent>
      <Typography variant="h6">{user.name}</Typography>
      <Typography color="text.secondary">{user.email}</Typography>
    </CardContent>
  </Card>
);
```

### Хуки с типизацией
```typescript
import { useState, useEffect } from 'react';

interface User {
  id: number;
  name: string;
  email: string;
}

const useUsers = () => {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState<boolean>(false);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    // Загрузка пользователей
  }, []);

  return { users, loading, error };
};
```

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
npm run preview

# Линтинг кода
npm run lint

# Исправление ошибок линтера
npm run lint:fix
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
- **Документация**: Material UI и TypeScript документация
- **Issues**: Отчеты об ошибках и предложения

## Версия

Текущая версия: 0.0.0

## Автор

Разработан для создания современных React приложений с использованием TypeScript, Material UI и Vite.

## Особенности Horizon

- **Modern Stack**: Современный стек технологий
- **TypeScript**: Полная типизация
- **Material UI**: Последняя версия MUI
- **Vite**: Быстрый инструмент сборки
- **Performance**: Оптимизированная производительность
- **Developer Experience**: Отличный опыт разработки
- **Responsive**: Полностью адаптивный дизайн
- **Horizon Design**: Уникальный дизайн в стиле Horizon
