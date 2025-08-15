# Base - React Vite TypeScript Admin Dashboard Template

## Описание

Base - это современный админ дашборд, построенный на React 18 с использованием Vite, TypeScript и Material UI (MUI). Шаблон предоставляет готовую основу для создания профессиональных административных интерфейсов с современным стеком технологий и отличной производительностью.

## Особенности

- **React 18.2.0**: Построен на последней версии React
- **Vite 5.2.0**: Быстрый инструмент сборки и разработки
- **TypeScript 5.2.2**: Полная поддержка типизации
- **Material UI 5.15.20**: Современная версия MUI компонентов
- **Modern Build Tools**: Использует Vite для быстрой разработки
- **Type Safety**: Полная типизация с TypeScript
- **Responsive Design**: Адаптивный дизайн для всех устройств
- **Performance**: Оптимизирован для производительности
- **Developer Experience**: Отличный опыт разработки
- **Hot Reload**: Быстрая перезагрузка при изменениях
- **Code Quality**: ESLint и Prettier для качества кода

## Технологии

### Основные технологии
- **React**: 18.2.0 - современная библиотека для UI
- **Vite**: 5.2.0 - быстрый инструмент сборки
- **TypeScript**: 5.2.2 - типизированный JavaScript
- **Material UI**: 5.15.20 - React компоненты Material Design

### UI компоненты
- **@mui/material**: Основные Material UI компоненты
- **@mui/x-data-grid**: 7.18.0 - расширенные таблицы и сетки
- **@emotion/react**: 11.11.4 - CSS-in-JS библиотека
- **@emotion/styled**: 11.11.5 - стилизованные компоненты

### Дополнительные библиотеки
- **ECharts**: 5.5.1 - библиотека для графиков
- **ECharts for React**: 3.0.2 - React обертка для ECharts
- **React Router DOM**: 6.23.1 - маршрутизация в приложении
- **Iconify React**: 5.0.1 - универсальная библиотека иконок

### Инструменты разработки
- **Vite**: 5.2.0 - инструмент сборки и разработки
- **TypeScript**: 5.2.2 - типизированный JavaScript
- **ESLint**: 8.57.0 - линтер для JavaScript/TypeScript
- **Prettier**: 3.3.2 - форматировщик кода
- **React SWC**: 3.5.0 - быстрый компилятор React

## Структура проекта

```
base-1.0.0/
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
│   └── vite-env.d.ts    # Vite типы
├── package.json         # Зависимости и скрипты
├── tsconfig.json        # Конфигурация TypeScript
├── vite.config.ts       # Конфигурация Vite
├── .eslintrc.cjs        # Конфигурация ESLint
├── .prettierrc.cjs      # Конфигурация Prettier
└── README.md            # Документация
```

## Установка

1. **Клонирование репозитория**:
   ```bash
   git clone [repository-url]
   cd base-1.0.0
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

### TypeScript конфигурация
Основные настройки в `tsconfig.json`:
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true
  }
}
```

### Vite конфигурация
Настройки в `vite.config.ts`:
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react-swc'
import checker from 'vite-plugin-checker'
import tsconfigPaths from 'vite-tsconfig-paths'

export default defineConfig({
  plugins: [
    react(),
    checker({ typescript: true }),
    tsconfigPaths()
  ],
  server: {
    port: 3000,
    open: true
  }
})
```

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

## TypeScript особенности

### Типизация компонентов
```typescript
interface DashboardCardProps {
  title: string;
  value: number;
  icon?: React.ReactNode;
  color?: 'primary' | 'secondary' | 'success' | 'warning' | 'error';
}

const DashboardCard: React.FC<DashboardCardProps> = ({
  title,
  value,
  icon,
  color = 'primary'
}) => {
  return (
    <Card>
      <CardContent>
        <Typography variant="h6">{title}</Typography>
        <Typography variant="h4" color={color}>{value}</Typography>
        {icon}
      </CardContent>
    </Card>
  );
};
```

### Типизация хуков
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
    // Логика загрузки пользователей
  }, []);

  return { users, loading, error };
};
```

## Vite преимущества

### Быстрая разработка
- **Hot Module Replacement**: Мгновенное обновление без перезагрузки
- **Fast Refresh**: Быстрая перезагрузка React компонентов
- **Instant Server Start**: Мгновенный запуск сервера разработки

### Оптимизация сборки
- **Tree Shaking**: Удаление неиспользуемого кода
- **Code Splitting**: Автоматическое разделение кода
- **Lazy Loading**: Ленивая загрузка компонентов

### Современные возможности
- **ES Modules**: Нативная поддержка ES модулей
- **CSS Modules**: Модульная система CSS
- **Asset Optimization**: Оптимизация ресурсов

## Responsive Design

Base полностью адаптивен и поддерживает:
- **Mobile First**: Принцип "сначала мобильные"
- **Breakpoints**: Material UI брейкпоинты
- **Touch Friendly**: Оптимизация для сенсорных устройств
- **Flexible Layouts**: Гибкие макеты для разных размеров экрана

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

# Линтинг кода
npm run lint

# Предварительный просмотр сборки
npm run preview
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

Шаблон распространяется под лицензией, которая позволяет свободное использование для личных и коммерческих проектов.

## Поддержка

- **GitHub**: Основной репозиторий проекта
- **Документация**: Vite и Material UI документация
- **Issues**: Отчеты об ошибках и предложения

## Версия

Текущая версия: 0.0.0 (базовая версия)

## Автор

Разработан для создания современных React приложений с использованием Vite и TypeScript.
