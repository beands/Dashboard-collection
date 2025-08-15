# Argon Dashboard Material UI - Material UI Admin Dashboard Template

## Описание

Argon Dashboard Material UI - это современный админ дашборд, построенный на React с использованием Material UI (MUI) компонентов. Шаблон предоставляет красивый и функциональный интерфейс, следуя принципам Material Design от Google, с готовыми компонентами для быстрой разработки административных панелей.

## 🚀 Особенности

- **Material UI (MUI)** - Полная библиотека React компонентов
- **React 18+** - Использует последнюю версию React с новыми возможностями
- **Material Design** - Следует принципам Google Material Design
- **TypeScript Support** - Полная поддержка TypeScript для типобезопасности
- **Responsive Design** - Адаптивный дизайн для всех устройств
- **Dark/Light Mode** - Поддержка темной и светлой темы
- **Customizable Theme** - Легкая кастомизация цветов и стилей
- **Fast Performance** - Оптимизирован для быстрой загрузки
- **Accessibility** - Встроенная поддержка доступности (a11y)
- **Icon Library** - Интеграция с Material Icons

## 🛠️ Технологии

- **Frontend Framework**: React 18+
- **UI Library**: Material UI (MUI) v5+
- **Language**: TypeScript/JavaScript
- **Styling**: Emotion (CSS-in-JS)
- **State Management**: React Context API / Redux Toolkit
- **Build Tool**: Vite / Create React App
- **Package Manager**: npm/yarn
- **Icon System**: Material Icons

## 📦 Установка

1. **Клонируйте репозиторий:**
   ```bash
   git clone <repository-url>
   cd templates/material-ui/argon-dashboard-material-ui
   ```

2. **Установите зависимости:**
   ```bash
   npm install
   # или
   yarn install
   ```

3. **Запустите проект:**
   ```bash
   npm run dev
   # или
   yarn dev
   ```

4. **Откройте браузер:**
   ```
   http://localhost:3000
   ```

## 🏗️ Структура проекта

```
argon-dashboard-material-ui/
├── public/                 # Статические файлы
├── src/                    # Исходный код
│   ├── assets/            # Ресурсы (изображения, шрифты)
│   ├── components/        # React компоненты
│   │   ├── common/        # Общие компоненты
│   │   ├── layout/        # Компоненты макета
│   │   ├── ui/            # UI элементы
│   │   └── charts/        # Графики и диаграммы
│   ├── hooks/             # Custom React hooks
│   ├── layouts/           # Макеты страниц
│   ├── pages/             # Страницы приложения
│   ├── routes/            # Конфигурация маршрутизации
│   ├── stores/            # Управление состоянием
│   ├── styles/            # Глобальные стили и темы
│   ├── types/             # TypeScript типы
│   ├── utils/             # Утилиты и хелперы
│   ├── App.tsx            # Корневой компонент
│   └── main.tsx           # Точка входа
├── package.json           # Зависимости и скрипты
├── tsconfig.json          # Конфигурация TypeScript
└── README.md              # Документация
```

## 🎨 Кастомизация

### Изменение темы Material UI

Отредактируйте `src/styles/theme.ts`:

```typescript
import { createTheme } from '@mui/material/styles'

export const theme = createTheme({
  palette: {
    primary: {
      main: '#3b82f6',
      light: '#60a5fa',
      dark: '#1d4ed8',
    },
    secondary: {
      main: '#64748b',
      light: '#94a3b8',
      dark: '#475569',
    },
    background: {
      default: '#ffffff',
      paper: '#f8fafc',
    },
  },
  typography: {
    fontFamily: '"Inter", "Roboto", "Helvetica", "Arial", sans-serif',
    h1: {
      fontSize: '2.5rem',
      fontWeight: 700,
    },
    h2: {
      fontSize: '2rem',
      fontWeight: 600,
    },
  },
  components: {
    MuiButton: {
      styleOverrides: {
        root: {
          borderRadius: 8,
          textTransform: 'none',
        },
      },
    },
    MuiCard: {
      styleOverrides: {
        root: {
          borderRadius: 12,
          boxShadow: '0 4px 6px -1px rgb(0 0 0 / 0.1)',
        },
      },
    },
  },
})
```

### Создание новых компонентов

```typescript
// src/components/ui/CustomCard.tsx
import React from 'react'
import { Card, CardContent, CardHeader, Typography, Box } from '@mui/material'

interface CustomCardProps {
  title: string
  children: React.ReactNode
  icon?: React.ReactNode
}

export const CustomCard: React.FC<CustomCardProps> = ({ title, children, icon }) => {
  return (
    <Card sx={{ height: '100%' }}>
      <CardHeader
        title={
          <Box display="flex" alignItems="center" gap={1}>
            {icon}
            <Typography variant="h6" component="h2">
              {title}
            </Typography>
          </Box>
        }
      />
      <CardContent>
        {children}
      </CardContent>
    </Card>
  )
}
```

### Добавление новых страниц

```typescript
// src/pages/Analytics.tsx
import React from 'react'
import { Container, Typography, Grid, Paper } from '@mui/material'
import { CustomCard } from '../components/ui/CustomCard'
import { AnalyticsIcon } from '@mui/icons-material/Analytics'

export const AnalyticsPage: React.FC = () => {
  return (
    <Container maxWidth="lg" sx={{ mt: 4, mb: 4 }}>
      <Typography variant="h4" component="h1" gutterBottom>
        Analytics Dashboard
      </Typography>
      
      <Grid container spacing={3}>
        <Grid item xs={12} md={6} lg={4}>
          <CustomCard title="Total Users" icon={<AnalyticsIcon />}>
            <Typography variant="h3" color="primary">
              1,234
            </Typography>
          </CustomCard>
        </Grid>
        {/* Другие карточки */}
      </Grid>
    </Container>
  )
}
```

## 📱 Responsive Design

Material UI предоставляет встроенную систему breakpoints:

```typescript
import { useTheme } from '@mui/material/styles'
import { useMediaQuery } from '@mui/material'

const MyComponent = () => {
  const theme = useTheme()
  const isMobile = useMediaQuery(theme.breakpoints.down('md'))
  const isTablet = useMediaQuery(theme.breakpoints.between('md', 'lg'))

  return (
    <Grid container spacing={isMobile ? 2 : 3}>
      <Grid item xs={12} md={6} lg={4}>
        {/* Контент */}
      </Grid>
    </Grid>
  )
}
```

## 🚀 Деплой

### Vercel (Рекомендуется)

1. Подключите ваш GitHub репозиторий к Vercel
2. Vercel автоматически определит React проект
3. Настройте переменные окружения если необходимо

### Другие платформы

```bash
# Сборка для продакшена
npm run build

# Запуск продакшн версии
npm start
```

## 🔧 Скрипты

- `npm run dev` - Запуск в режиме разработки
- `npm run build` - Сборка для продакшена
- `npm start` - Запуск продакшн версии
- `npm run lint` - Проверка кода ESLint
- `npm run type-check` - Проверка TypeScript типов

## 🎯 Material UI Features

### Компоненты

```typescript
import {
  Button,
  TextField,
  Select,
  MenuItem,
  FormControl,
  InputLabel,
  Box,
  Typography,
  Card,
  CardContent,
  Grid,
  Container,
  AppBar,
  Toolbar,
  IconButton,
  Drawer,
  List,
  ListItem,
  ListItemIcon,
  ListItemText,
} from '@mui/material'
```

### Иконки

```typescript
import {
  Dashboard,
  Person,
  Settings,
  Notifications,
  Search,
  Menu,
  Close,
  Add,
  Edit,
  Delete,
} from '@mui/icons-material'
```

### Hooks

```typescript
import {
  useTheme,
  useMediaQuery,
  useScrollTrigger,
  useColorMode,
} from '@mui/material'
```

## 📚 Документация

- [Material UI Documentation](https://mui.com/)
- [React Documentation](https://react.dev/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs)
- [Material Design Guidelines](https://m2.material.io/)

## 🤝 Поддержка

Если у вас есть вопросы или проблемы:

- Создайте Issue в репозитории
- Обратитесь к документации Material UI
- Проверьте Material UI Community
- Посетите Stack Overflow

## 📄 Лицензия

Этот шаблон распространяется под лицензией MIT. См. файл LICENSE для подробностей.

---

**Argon Dashboard Material UI** - создан для быстрой разработки современных Material Design админ панелей на React.
