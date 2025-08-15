# Materio - Next.js Material UI Admin Dashboard Template

## Описание

Materio - это мощный и комплексный бесплатный админ дашборд, построенный на Next.js с использованием Material UI (MUI) компонентов. Шаблон предоставляет богатый функционал и высокую кастомизируемость для разработчиков, следуя высочайшим отраслевым стандартам.

## 🚀 Особенности

- **Next.js 13+** - Использует последнюю версию Next.js с App Router
- **Material UI (MUI)** - Полная библиотека React компонентов
- **TypeScript Support** - Поддержка TypeScript для типобезопасности
- **Multiple Layouts** - Вертикальное, горизонтальное и боксовое меню
- **Responsive Design** - Адаптивный дизайн для всех устройств
- **Dark/Light Mode** - Переключение между темной и светлой темами
- **Customizable Theme** - Настраиваемая цветовая схема
- **Performance** - Оптимизированная производительность
- **Accessibility** - Соответствие стандартам доступности
- **Icon Library** - Material Design Icons

## 🛠️ Технологии

- **Frontend Framework**: Next.js 13+
- **UI Library**: Material UI (MUI)
- **Styling**: Emotion (CSS-in-JS)
- **Language Support**: JavaScript + TypeScript
- **State Management**: React Hooks
- **Build Tool**: Next.js
- **Package Manager**: npm/yarn
- **Code Quality**: ESLint, Prettier

## 📁 Структура проекта

```
materio-1.0.0/
├── typescript-version/  # TypeScript версия
├── javascript-version/  # JavaScript версия
├── .github/            # GitHub конфигурация
├── .vscode/            # VS Code настройки
├── CHANGELOG.md        # История изменений
├── LICENSE             # Лицензия
└── README.md           # Документация
```

## 🚀 Установка и запуск

### Требования
- Node.js LTS версия
- npm или yarn

### Быстрый старт
1. Перейдите в папку `typescript-version` или `javascript-version`
2. Установите зависимости:
```bash
# Для npm
npm install --legacy-peer-deps

# Для yarn (рекомендуется)
yarn install
```

3. Запустите сервер разработки:
```bash
# Для npm
npm run dev

# Для yarn
yarn dev
```

4. Откройте http://localhost:3000 в браузере

## 🎨 Кастомизация

### Изменение темы
Отредактируйте файл `src/theme/index.ts`:

```typescript
import { createTheme } from '@mui/material/styles';

const theme = createTheme({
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

### Добавление новых страниц
1. Создайте компонент страницы в `src/pages/`
2. Добавьте маршрут в `src/routes/`
3. Обновите навигационное меню

### Модификация компонентов
Все компоненты находятся в `src/components/` и легко модифицируются.

## 📱 Адаптивность

Шаблон полностью адаптивен и оптимизирован для:
- Мобильных устройств
- Планшетов
- Десктопов
- Больших экранов

## 🌐 Браузерная поддержка

- Chrome (последние версии)
- Firefox (последние версии)
- Safari (последние версии)
- Edge (последние версии)

## 📄 Лицензия

**MIT License** - Подробности в файле LICENSE

### Разрешения
- ✅ Использование в личных проектах
- ✅ Использование в коммерческих проектах
- ✅ Модификация и продажа клиентам

## 🆘 Поддержка

- **Документация**: https://themeselection.com/products/materio-free-mui-react-nextjs-admin-template/
- **Demo**: https://demos.themeselection.com/materio-mui-react-nextjs-admin-template-free/
- **GitHub Issues**: https://github.com/themeselection/materio-mui-react-nextjs-admin-template-free/issues
- **Material UI**: https://mui.com/
- **Next.js**: https://nextjs.org/

## 📞 Контакты

- **Website**: https://themeselection.com/
- **Email**: Поддержка через сайт
- **GitHub**: https://github.com/themeselection
- **Twitter**: https://twitter.com/Theme_Selection

## 🙏 Благодарности

- ThemeSelection Team
- Material UI Team
- Next.js Team
- React Team

---

*Создано с ❤️ командой ThemeSelection*
