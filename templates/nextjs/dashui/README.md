# DashUI - Next.js React Bootstrap Admin Dashboard Template

## Описание

DashUI - это современный админ дашборд, построенный на Next.js 13 с использованием React 18, Bootstrap 5 и SCSS. Шаблон предоставляет готовую основу для создания профессиональных административных интерфейсов с современным дизайном и богатым функционалом.

## Особенности

- **Next.js 13.2.4**: Построен на последней версии Next.js
- **React 18.2.0**: Современная версия React
- **Bootstrap 5.2.3**: Последняя версия Bootstrap фреймворка
- **SCSS Support**: Поддержка SCSS для кастомизации
- **Responsive Design**: Полностью адаптивный дизайн
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Performance**: Оптимизирован для производительности
- **Developer Experience**: Отличный опыт разработки
- **Hot Reload**: Быстрая перезагрузка при изменениях
- **Code Quality**: ESLint для качества кода

## Технологии

### Основные технологии
- **Next.js**: 13.2.4 - React фреймворк для продакшена
- **React**: 18.2.0 - современная библиотека для UI
- **Bootstrap**: 5.2.3 - CSS фреймворк для адаптивности
- **SCSS**: CSS препроцессор для стилизации

### UI компоненты
- **React Bootstrap**: 2.7.2 - React компоненты Bootstrap
- **Bootstrap**: 5.2.3 - CSS фреймворк
- **React Bootstrap Icons**: 1.10.2 - Bootstrap иконки для React
- **React Feather**: 2.0.10 - красивые SVG иконки

### Дополнительные библиотеки
- **ApexCharts**: 3.37.3 - библиотека для графиков
- **React ApexCharts**: 1.4.0 - React обертка для ApexCharts
- **React Copy to Clipboard**: 5.1.0 - копирование в буфер обмена
- **React Dropzone**: 14.2.3 - drag & drop функциональность
- **SimpleBar React**: 3.2.3 - кастомные скроллбары
- **React Responsive**: 9.0.2 - адаптивные компоненты

### Инструменты разработки
- **Next.js**: 13.2.4 - инструмент сборки и разработки
- **ESLint**: 8.37.0 - линтер для JavaScript/TypeScript
- **SCSS**: 1.60.0 - CSS препроцессор
- **Node Sass**: 7.0.3 - компилятор SCSS
- **Vercel Analytics**: 1.0.0 - аналитика

## Структура проекта

```
DashUI-1.0.0/
├── components/            # React компоненты
├── layouts/              # Макеты страниц
├── pages/                # Страницы Next.js
├── public/               # Публичные файлы
├── styles/               # SCSS стили
├── hooks/                # React хуки
├── widgets/              # Виджеты дашборда
├── sub-components/       # Подкомпоненты
├── data/                 # Данные и конфигурация
├── routes/               # Маршруты
├── next.config.js        # Конфигурация Next.js
├── jsconfig.json         # Конфигурация JavaScript
├── .eslintrc.json        # Конфигурация ESLint
└── package.json          # Зависимости и скрипты
```

## Установка

1. **Клонирование репозитория**:
   ```bash
   git clone [repository-url]
   cd DashUI-1.0.0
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

5. **Запуск продакшн версии**:
   ```bash
   npm start
   ```

## Кастомизация

### Bootstrap тема
Настройка Bootstrap в `styles/bootstrap.scss`:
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

### Next.js компоненты
Создание страниц в `pages/`:
```javascript
// pages/dashboard.js
import Layout from '../layouts/DashboardLayout';
import DashboardWidgets from '../components/DashboardWidgets';

export default function Dashboard() {
  return (
    <Layout>
      <DashboardWidgets />
    </Layout>
  );
}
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

DashUI полностью адаптивен и поддерживает:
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

## Next.js особенности

### App Router
```javascript
// pages/_app.js
import '../styles/globals.scss';

function MyApp({ Component, pageProps }) {
  return <Component {...pageProps} />;
}

export default MyApp;
```

### API Routes
```javascript
// pages/api/users.js
export default function handler(req, res) {
  if (req.method === 'GET') {
    res.status(200).json({ users: [] });
  } else {
    res.status(405).json({ message: 'Method not allowed' });
  }
}
```

### Image Optimization
```javascript
import Image from 'next/image';

const OptimizedImage = () => (
  <Image
    src="/dashboard-image.jpg"
    alt="Dashboard"
    width={500}
    height={300}
    priority
  />
);
```

## Производительность

- **Fast Build**: Быстрая сборка с Next.js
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

# Запуск продакшн версии
npm start

# Линтинг кода
npm run lint
```

### Развертывание
```bash
# Развертывание на Vercel
npm run build
vercel --prod

# Ручное развертывание
npm run build
# Загрузите содержимое папки .next на ваш хостинг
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
- **Документация**: Next.js и Bootstrap документация
- **Issues**: Отчеты об ошибках и предложения

## Версия

Текущая версия: 0.1.0

## Автор

Разработан для создания современных Next.js приложений с использованием Bootstrap 5 и React.

## Особенности DashUI

- **Modern Stack**: Современный стек технологий
- **Next.js 13**: Последняя версия Next.js
- **Bootstrap 5**: Последняя версия Bootstrap
- **SCSS Support**: Поддержка SCSS
- **Performance**: Оптимизированная производительность
- **Developer Experience**: Отличный опыт разработки
- **Responsive**: Полностью адаптивный дизайн
