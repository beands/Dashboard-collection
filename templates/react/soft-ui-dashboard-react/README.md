# Soft UI Dashboard React - React Admin Dashboard Template

## Описание

Soft UI Dashboard React - это современный админ дашборд, построенный на React с использованием Material UI (MUI) компонентов. Шаблон предоставляет красивый и функциональный интерфейс, следуя принципам Material Design от Google, с готовыми компонентами для быстрой разработки административных панелей.

## 🚀 Особенности

- **React 16.8+** - Использует последнюю версию React с Hooks
- **Material UI (MUI)** - Полная библиотека React компонентов
- **Material Design** - Следует принципам Google Material Design
- **TypeScript Support** - Поддержка TypeScript для типобезопасности
- **Responsive Design** - Адаптивный дизайн для всех устройств
- **Dark/Light Mode** - Переключение между темной и светлой темами
- **Customizable Theme** - Настраиваемая цветовая схема
- **Performance** - Оптимизированная производительность
- **Accessibility** - Соответствие стандартам доступности
- **Icon Library** - Богатая библиотека Material Icons

## 🛠️ Технологии

- **Frontend Framework**: React 16.8+
- **UI Library**: Material UI (MUI) 5.13.0
- **Styling**: Emotion (CSS-in-JS)
- **Routing**: React Router DOM 6.11.1
- **Charts**: Chart.js 3.9.1 + React ChartJS 2
- **Date Picker**: React Flatpickr
- **State Management**: React Hooks
- **Build Tool**: Create React App
- **Package Manager**: npm
- **Code Quality**: ESLint, Prettier

## 📁 Структура проекта

```
soft-ui-dashboard-react-1.0.0/
├── public/         # Статические файлы
├── src/            # Исходный код
│   ├── components/ # React компоненты
│   ├── layouts/    # Макеты страниц
│   ├── pages/      # Страницы приложения
│   ├── theme/      # Настройки темы
│   ├── utils/      # Утилиты
│   └── App.js      # Главный компонент
├── package.json    # Зависимости и скрипты
├── jsconfig.json   # Конфигурация JavaScript
└── README.md       # Документация
```

## 🚀 Установка и запуск

### Требования
- Node.js 14.0.0 или выше
- npm 6.0.0 или выше

### Быстрый старт
1. Установите зависимости:
```bash
npm install
```

2. Запустите проект в режиме разработки:
```bash
npm start
```

3. Откройте http://localhost:3000 в браузере

### Сборка для продакшена
```bash
npm run build
```

### Тестирование
```bash
npm test
```

## 🎨 Кастомизация

### Изменение темы
Отредактируйте файл `src/theme/index.js`:

```javascript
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

**Creative Tim License** - Подробности на https://www.creative-tim.com/license

### Разрешения
- ✅ Использование в личных проектах
- ✅ Использование в коммерческих проектах
- ✅ Модификация и продажа клиентам

## 🆘 Поддержка

- **Документация**: https://www.creative-tim.com/learning-lab/react/overview/soft-ui-dashboard
- **GitHub Issues**: https://github.com/creativetimofficial/soft-ui-dashboard-react/issues
- **Material UI**: https://mui.com/
- **React**: https://reactjs.org/

## 📞 Контакты

- **Website**: https://www.creative-tim.com/
- **Email**: Поддержка через сайт
- **GitHub**: https://github.com/creativetimofficial

## 🙏 Благодарности

- Creative Tim Team
- Material UI Team
- React Team
- Chart.js Team

---

*Создано с ❤️ командой Creative Tim*
