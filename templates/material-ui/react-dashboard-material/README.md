# React Dashboard Material - Material UI React Admin Dashboard

## Описание

React Dashboard Material - это современный админ дашборд, построенный на React с использованием Material UI (MUI) компонентов. Шаблон предоставляет готовую основу для создания административных интерфейсов с использованием последних версий React и Material Design принципов.

## 🚀 Особенности

- **React 18+** - Использует последнюю версию React с новыми возможностями
- **Material UI (MUI)** - Полная библиотека React компонентов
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
   cd templates/material-ui/react-dashboard-material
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
react-dashboard-material/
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
    mode: 'light', // или 'dark'
    primary: {
      main: '#1976d2',
      light: '#42a5f5',
      dark: '#1565c0',
    },
    secondary: {
      main: '#9c27b0',
      light: '#ba68c8',
      dark: '#7b1fa2',
    },
    background: {
      default: '#fafafa',
      paper: '#ffffff',
    },
  },
  typography: {
    fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
    h1: {
      fontSize: '2.5rem',
      fontWeight: 300,
    },
    h2: {
      fontSize: '2rem',
      fontWeight: 400,
    },
  },
  shape: {
    borderRadius: 8,
  },
  components: {
    MuiButton: {
      styleOverrides: {
        root: {
          textTransform: 'none',
          borderRadius: 8,
        },
      },
    },
    MuiCard: {
      styleOverrides: {
        root: {
          boxShadow: '0 2px 8px rgba(0,0,0,0.1)',
        },
      },
    },
  },
})
```

### Создание новых компонентов

```typescript
// src/components/ui/StatCard.tsx
import React from 'react'
import { Card, CardContent, Typography, Box, SxProps } from '@mui/material'

interface StatCardProps {
  title: string
  value: string | number
  icon?: React.ReactNode
  color?: string
  sx?: SxProps
}

export const StatCard: React.FC<StatCardProps> = ({ 
  title, 
  value, 
  icon, 
  color = 'primary.main',
  sx 
}) => {
  return (
    <Card sx={{ height: '100%', ...sx }}>
      <CardContent>
        <Box display="flex" alignItems="center" justifyContent="space-between">
          <Box>
            <Typography variant="body2" color="text.secondary" gutterBottom>
              {title}
            </Typography>
            <Typography variant="h4" component="div" color={color}>
              {value}
            </Typography>
          </Box>
          {icon && (
            <Box color={color}>
              {icon}
            </Box>
          )}
        </Box>
      </CardContent>
    </Card>
  )
}
```

### Добавление новых страниц

```typescript
// src/pages/Dashboard.tsx
import React from 'react'
import { Container, Typography, Grid, Box } from '@mui/material'
import { StatCard } from '../components/ui/StatCard'
import { 
  People, 
  TrendingUp, 
  ShoppingCart, 
  AttachMoney 
} from '@mui/icons-material'

export const DashboardPage: React.FC = () => {
  return (
    <Container maxWidth="lg" sx={{ mt: 4, mb: 4 }}>
      <Typography variant="h4" component="h1" gutterBottom>
        Dashboard
      </Typography>
      
      <Grid container spacing={3}>
        <Grid item xs={12} sm={6} md={3}>
          <StatCard
            title="Total Users"
            value="1,234"
            icon={<People fontSize="large" />}
            color="primary.main"
          />
        </Grid>
        <Grid item xs={12} sm={6} md={3}>
          <StatCard
            title="Revenue"
            value="$45,678"
            icon={<AttachMoney fontSize="large" />}
            color="success.main"
          />
        </Grid>
        <Grid item xs={12} sm={6} md={3}>
          <StatCard
            title="Orders"
            value="567"
            icon={<ShoppingCart fontSize="large" />}
            color="warning.main"
          />
        </Grid>
        <Grid item xs={12} sm={6} md={3}>
          <StatCard
            title="Growth"
            value="+12.5%"
            icon={<TrendingUp fontSize="large" />}
            color="info.main"
          />
        </Grid>
      </Grid>
    </Container>
  )
}
```

## 📱 Responsive Design

Material UI предоставляет встроенную систему breakpoints:

```typescript
import { useTheme } from '@mui/material/styles'
import { useMediaQuery, Box } from '@mui/material'

const ResponsiveComponent = () => {
  const theme = useTheme()
  const isMobile = useMediaQuery(theme.breakpoints.down('sm'))
  const isTablet = useMediaQuery(theme.breakpoints.between('sm', 'md'))
  const isDesktop = useMediaQuery(theme.breakpoints.up('md'))

  return (
    <Box
      sx={{
        display: 'grid',
        gridTemplateColumns: {
          xs: '1fr',
          sm: 'repeat(2, 1fr)',
          md: 'repeat(3, 1fr)',
          lg: 'repeat(4, 1fr)',
        },
        gap: { xs: 2, sm: 3, md: 4 },
        p: { xs: 2, sm: 3, md: 4 },
      }}
    >
      {/* Контент */}
    </Box>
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

### Основные компоненты

```typescript
import {
  // Layout
  Container,
  Grid,
  Box,
  Paper,
  Card,
  CardContent,
  CardHeader,
  
  // Navigation
  AppBar,
  Toolbar,
  Drawer,
  List,
  ListItem,
  ListItemIcon,
  ListItemText,
  
  // Forms
  TextField,
  Button,
  Select,
  MenuItem,
  FormControl,
  InputLabel,
  Checkbox,
  Radio,
  RadioGroup,
  FormControlLabel,
  
  // Data Display
  Typography,
  Table,
  TableBody,
  TableCell,
  TableContainer,
  TableHead,
  TableRow,
  
  // Feedback
  Alert,
  Snackbar,
  Dialog,
  DialogTitle,
  DialogContent,
  DialogActions,
  
  // Utils
  IconButton,
  Tooltip,
  Chip,
  Avatar,
  Divider,
} from '@mui/material'
```

### Иконки

```typescript
import {
  // Navigation
  Menu,
  Close,
  ArrowBack,
  ArrowForward,
  
  // Dashboard
  Dashboard,
  Home,
  Settings,
  Person,
  Notifications,
  
  // Actions
  Add,
  Edit,
  Delete,
  Search,
  FilterList,
  
  // Status
  CheckCircle,
  Error,
  Warning,
  Info,
  
  // Business
  Business,
  ShoppingCart,
  AttachMoney,
  TrendingUp,
  Analytics,
} from '@mui/icons-material'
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

**React Dashboard Material** - создан для быстрой разработки современных Material Design админ панелей на React.
