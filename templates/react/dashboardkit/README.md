# DashboardKit - React Vite Bootstrap Admin Dashboard Template

## Описание

DashboardKit - это современный админ дашборд, построенный на React 18 с использованием Vite, Bootstrap 5 и Styled Components. Шаблон предоставляет готовую основу для создания профессиональных административных интерфейсов с современным дизайном и богатым функционалом.

## Особенности

- **React 18.3.1**: Построен на последней версии React
- **Vite 5.4.1**: Быстрый инструмент сборки и разработки
- **Bootstrap 5.3.3**: Современная версия Bootstrap фреймворка
- **Styled Components**: CSS-in-JS решение для стилизации
- **Responsive Design**: Полностью адаптивный дизайн
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Performance**: Оптимизирован для производительности
- **Developer Experience**: Отличный опыт разработки
- **Hot Reload**: Быстрая перезагрузка при изменениях
- **Code Quality**: ESLint и Prettier для качества кода

## Технологии

### Основные технологии
- **React**: 18.3.1 - современная библиотека для UI
- **Vite**: 5.4.1 - быстрый инструмент сборки
- **Bootstrap**: 5.3.3 - CSS фреймворк для адаптивности
- **Styled Components**: CSS-in-JS библиотека для стилизации

### UI компоненты
- **React Bootstrap**: 2.10.4 - React компоненты Bootstrap
- **Bootstrap**: 5.3.3 - CSS фреймворк
- **Styled Components**: 6.1.13 - CSS-in-JS решение
- **Feather Icons React**: 0.7.0 - красивые SVG иконки

### Дополнительные библиотеки
- **ApexCharts**: 4.3.0 - библиотека для графиков
- **React ApexCharts**: 1.7.0 - React обертка для ApexCharts
- **React Router DOM**: 6.26.1 - маршрутизация в приложении
- **React Copy to Clipboard**: 5.1.0 - копирование в буфер обмена
- **SimpleBar React**: 3.2.6 - кастомные скроллбары
- **React NProgress**: 5.0.53 - индикатор прогресса
- **Lodash ES**: 4.17.21 - утилиты для JavaScript
- **Yup**: 1.4.0 - валидация схем

### Инструменты разработки
- **Vite**: 5.4.1 - инструмент сборки и разработки
- **ESLint**: 9.15.0 - линтер для JavaScript/TypeScript
- **Prettier**: 3.4.1 - форматировщик кода
- **Sass**: 1.77.6 - CSS препроцессор
- **Knip**: 5.30.6 - анализ неиспользуемого кода

## Структура проекта

```
DashboardKit-1.0.0/
├── public/              # Публичные файлы
├── src/                 # Исходный код
│   ├── components/      # React компоненты
│   ├── pages/           # Страницы приложения
│   ├── layouts/         # Макеты страниц
│   ├── theme/           # Настройки темы
│   ├── utils/           # Утилиты и хелперы
│   ├── styles/          # Стили и темы
│   ├── App.jsx          # Главный компонент
│   ├── main.jsx         # Точка входа
│   └── index.css        # Основные стили
├── package.json         # Зависимости и скрипты
├── vite.config.mjs      # Конфигурация Vite
├── eslint.config.mjs    # Конфигурация ESLint
├── .prettierrc          # Конфигурация Prettier
└── README.md            # Документация
```

## Установка

1. **Клонирование репозитория**:
   ```bash
   git clone [repository-url]
   cd DashboardKit-1.0.0
   ```

2. **Установка зависимостей**:
   ```bash
   npm install
   # или
   yarn install
   ```

3. **Запуск в режиме разработки**:
   ```bash
   npm start
   # или
   yarn start
   ```

4. **Сборка для продакшена**:
   ```bash
   npm run build
   # или
   yarn build
   ```

5. **Предварительный просмотр сборки**:
   ```bash
   npm run preview
   # или
   yarn preview
   ```

## Кастомизация

### Bootstrap тема
Настройка Bootstrap в `src/styles/bootstrap.scss`:
```scss
// Переопределение переменных Bootstrap
$primary: #007bff;
$secondary: #6c757d;
$success: #28a745;
$info: #17a2b8;
$warning: #ffc107;
$danger: #dc3545;

// Импорт Bootstrap
@import 'bootstrap/scss/bootstrap';
```

### Styled Components
Создание стилизованных компонентов:
```javascript
import styled from 'styled-components';

const StyledCard = styled.div`
  background: ${props => props.theme.cardBg};
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  
  &:hover {
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
  }
`;

const DashboardCard = ({ children }) => (
  <StyledCard>
    {children}
  </StyledCard>
);
```

### React Bootstrap компоненты
Использование React Bootstrap:
```javascript
import { Card, Button, Row, Col } from 'react-bootstrap';

const DashboardComponent = () => (
  <Row>
    <Col md={6} lg={4}>
      <Card>
        <Card.Body>
          <Card.Title>Заголовок карточки</Card.Title>
          <Card.Text>Описание карточки</Card.Text>
          <Button variant="primary">Действие</Button>
        </Card.Body>
      </Card>
    </Col>
  </Row>
);
```

## Responsive Design

DashboardKit полностью адаптивен и поддерживает:
- **Mobile First**: Принцип "сначала мобильные"
- **Breakpoints**: Bootstrap 5 брейкпоинты
- **Touch Friendly**: Оптимизация для сенсорных устройств
- **Flexible Layouts**: Гибкие макеты для разных размеров экрана

### Bootstrap 5 Grid
```javascript
import { Container, Row, Col } from 'react-bootstrap';

const ResponsiveLayout = () => (
  <Container fluid>
    <Row>
      <Col xs={12} md={6} lg={4}>
        {/* Адаптивный элемент */}
      </Col>
    </Row>
  </Container>
);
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
npm start

# Сборка для продакшена
npm run build

# Предварительный просмотр сборки
npm run preview

# Линтинг кода
npm run lint

# Исправление ошибок линтера
npm run lint:fix

# Форматирование кода
npm run prettier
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
- **Документация**: Bootstrap 5 и React документация
- **Issues**: Отчеты об ошибках и предложения

## Версия

Текущая версия: 3.0.0

## Автор

Разработан для создания современных React приложений с использованием Bootstrap 5 и Vite.

## Особенности DashboardKit

- **Modern Stack**: Современный стек технологий
- **Bootstrap 5**: Последняя версия Bootstrap
- **Styled Components**: CSS-in-JS подход
- **Performance**: Оптимизированная производительность
- **Developer Experience**: Отличный опыт разработки
- **Responsive**: Полностью адаптивный дизайн
