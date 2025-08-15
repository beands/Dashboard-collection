# 📚 Примеры использования шаблонов

Эта директория содержит примеры и демонстрации использования различных шаблонов из Dashboard Collection.

## 🎯 Цель

Примеры помогут разработчикам:
- Понять, как использовать каждый шаблон
- Увидеть возможности кастомизации
- Получить практический опыт работы с шаблонами
- Научиться интегрировать шаблоны в свои проекты

## 📁 Структура примеров

```
examples/
├── README.md                    # Этот файл
├── react/                       # Примеры React шаблонов
│   ├── dashboardkit/           # DashboardKit примеры
│   ├── dashdarkx/              # DashDarkX примеры
│   ├── horizon/                # Horizon примеры
│   ├── nickelfox/              # NickelFox примеры
│   └── purple-react/           # Purple React примеры
├── bootstrap/                   # Примеры Bootstrap шаблонов
│   ├── adminlte/               # AdminLTE примеры
│   ├── corona/                 # Corona примеры
│   ├── dashmin/                # DASHMIN примеры
│   ├── mazer/                  # Mazer примеры
│   ├── modernize/              # Modernize примеры
│   ├── pluto/                  # Pluto примеры
│   ├── skydash/                # Skydash примеры
│   └── sneat/                  # Sneat примеры
├── tailwind/                    # Примеры Tailwind CSS шаблонов
│   ├── argon-dashboard/        # Argon Dashboard примеры
│   ├── dattaable/              # DattaAble примеры
│   └── softui/                 # SoftUI примеры
├── nextjs/                      # Примеры Next.js шаблонов
│   └── dashui/                 # DashUI примеры
├── vue/                         # Примеры Vue.js шаблонов
│   ├── spike-vue/              # Spike Vue примеры
│   └── spike-nuxtjs/           # Spike Nuxt.js примеры
└── material-ui/                 # Примеры Material UI шаблонов
    ├── argon-dashboard-material-ui/  # Argon Dashboard Material UI примеры
    ├── react-dashboard-material/     # React Dashboard Material примеры
    └── slim-free-react-mui/         # Slim Free React MUI примеры
```

## 🚀 Быстрый старт

### 1. Выберите шаблон
Просмотрите [обзор шаблонов](../templates-overview.md) для выбора подходящего шаблона.

### 2. Изучите документацию
Каждый шаблон имеет свой README файл с подробными инструкциями.

### 3. Запустите пример
Следуйте инструкциям по установке и запуску в README шаблона.

### 4. Экспериментируйте
Модифицируйте примеры для понимания возможностей кастомизации.

## 📖 Типы примеров

### Базовые примеры
- Простая установка и запуск
- Основная структура компонентов
- Базовые настройки

### Продвинутые примеры
- Кастомизация темы
- Интеграция с API
- Добавление новых функций
- Оптимизация производительности

### Интеграционные примеры
- Подключение к базе данных
- Аутентификация и авторизация
- Интеграция с внешними сервисами
- Деплой на различные платформы

## 🎨 Примеры кастомизации

### Изменение цветовой схемы
```css
/* Пример для Material UI */
:root {
  --primary-color: #3b82f6;
  --secondary-color: #64748b;
  --background-color: #ffffff;
  --text-color: #1f2937;
}

/* Пример для Tailwind CSS */
@layer base {
  :root {
    --color-primary: 59 130 246;
    --color-secondary: 100 116 139;
  }
}
```

### Адаптивный дизайн
```css
/* Пример для Bootstrap */
@media (max-width: 768px) {
  .dashboard-grid {
    grid-template-columns: 1fr;
  }
}

/* Пример для CSS Grid */
.dashboard-layout {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1rem;
}
```

## 🔧 Технические примеры

### React Hooks
```typescript
// Пример использования React hooks
import { useState, useEffect } from 'react'

export const useDashboardData = () => {
  const [data, setData] = useState(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    fetchDashboardData()
      .then(setData)
      .finally(() => setLoading(false))
  }, [])

  return { data, loading }
}
```

### Vue Composition API
```typescript
// Пример использования Vue Composition API
import { ref, computed, onMounted } from 'vue'

export const useDashboard = () => {
  const stats = ref([])
  const isLoading = ref(true)

  const totalUsers = computed(() => 
    stats.value.reduce((sum, stat) => sum + stat.users, 0)
  )

  onMounted(async () => {
    stats.value = await fetchStats()
    isLoading.value = false
  })

  return { stats, isLoading, totalUsers }
}
```

### Material UI темы
```typescript
// Пример создания Material UI темы
import { createTheme } from '@mui/material/styles'

export const customTheme = createTheme({
  palette: {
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
  },
})
```

## 📱 Примеры адаптивности

### Мобильная навигация
```typescript
// Пример адаптивного меню
const [isMobileMenuOpen, setIsMobileMenuOpen] = useState(false)

const MobileMenu = () => (
  <Drawer
    anchor="left"
    open={isMobileMenuOpen}
    onClose={() => setIsMobileMenuOpen(false)}
  >
    <List>
      <ListItem>
        <ListItemIcon><Dashboard /></ListItemIcon>
        <ListItemText primary="Dashboard" />
      </ListItem>
      {/* Другие пункты меню */}
    </List>
  </Drawer>
)
```

### Адаптивные таблицы
```typescript
// Пример адаптивной таблицы
const ResponsiveTable = ({ data }) => {
  const isMobile = useMediaQuery(theme.breakpoints.down('sm'))

  if (isMobile) {
    return (
      <Box>
        {data.map((item, index) => (
          <Card key={index} sx={{ mb: 2 }}>
            <CardContent>
              <Typography variant="h6">{item.name}</Typography>
              <Typography variant="body2">{item.description}</Typography>
            </CardContent>
          </Card>
        ))}
      </Box>
    )
  }

  return (
    <TableContainer component={Paper}>
      <Table>
        <TableHead>
          <TableRow>
            <TableCell>Name</TableCell>
            <TableCell>Description</TableCell>
          </TableRow>
        </TableHead>
        <TableBody>
          {data.map((item, index) => (
            <TableRow key={index}>
              <TableCell>{item.name}</TableCell>
              <TableCell>{item.description}</TableCell>
            </TableRow>
          ))}
        </TableBody>
      </Table>
    </TableContainer>
  )
}
```

## 🚀 Примеры деплоя

### Vercel
```bash
# Установка Vercel CLI
npm i -g vercel

# Деплой
vercel

# Продакшн деплой
vercel --prod
```

### Netlify
```bash
# Установка Netlify CLI
npm install -g netlify-cli

# Деплой
netlify deploy

# Продакшн деплой
netlify deploy --prod
```

### GitHub Pages
```bash
# Добавление скрипта в package.json
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d build"
}

# Деплой
npm run deploy
```

## 📚 Дополнительные ресурсы

- [Документация по установке](../installation.md)
- [Руководство по кастомизации](../customization.md)
- [Обзор шаблонов](../templates-overview.md)
- [GitHub репозиторий](https://github.com/beands/dashboard-collection)

## 🤝 Вклад в примеры

Если у вас есть интересные примеры использования шаблонов, мы будем рады их добавить! Создайте Pull Request с вашими примерами.

## 📞 Поддержка

Если у вас есть вопросы по примерам или нужна помощь:
- Создайте Issue в репозитории
- Обратитесь к документации конкретного шаблона
- Проверьте GitHub Discussions

---

**Примеры Dashboard Collection** - помогут вам быстро освоить любой шаблон! 🚀
