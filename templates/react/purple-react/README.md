# Purple React - Free React Admin Dashboard Template

## Описание

Purple React - это бесплатный React Admin Dashboard Template, упакованный с основными компонентами, UI элементами и встроенными примерами страниц для быстрого старта вашего проекта. Шаблон предоставляет готовую основу для создания профессиональных административных интерфейсов с современным дизайном и богатым функционалом.

## Особенности

- **React**: Построен на современной библиотеке React
- **React Bootstrap**: UI компоненты на основе Bootstrap
- **Material Design Icons**: Красивые иконки Material Design
- **Chart.js**: Библиотека для графиков и диаграмм
- **Responsive Design**: Полностью адаптивный дизайн для всех устройств
- **Modern UI**: Современный и элегантный пользовательский интерфейс
- **Clean Code**: Чистый и структурированный код
- **Fast Loading**: Оптимизирован для быстрой загрузки
- **Cross Browser**: Поддержка всех современных браузеров
- **MIT License**: Свободное использование для коммерческих и некоммерческих проектов

## Технологии

### Основные технологии
- **React**: Современная библиотека для UI
- **React Bootstrap**: React компоненты на основе Bootstrap
- **JavaScript**: ES6+ функциональность
- **HTML5**: Семантическая разметка
- **CSS3**: Современные стили и анимации

### UI компоненты
- **React Bootstrap**: Полная библиотека Bootstrap компонентов для React
- **Material Design Icons**: Иконки Material Design
- **Custom Components**: Кастомные React компоненты
- **Responsive Layouts**: Адаптивные макеты

### Дополнительные библиотеки
- **Chart.js**: Библиотека для графиков и диаграмм
- **React Router**: Маршрутизация в приложении
- **State Management**: Управление состоянием
- **Form Handling**: Обработка форм

## Демо

Посетите: https://www.bootstrapdash.com/demo/purple-react-free/template/demo_1/preview/dashboard

## Структура проекта

```
purple-react-free/
├── template/
│   └── demo_1/
│       ├── src/
│       │   ├── app/
│       │   ├── assets/
│       │   │   ├── images/
│       │   │   └── styles/
│       │   └── index.js
│       ├── public/
│       ├── .gitignore
│       ├── CHANGELOG.md
│       └── package.json
├── CHANGELOG.md
├── documentation/
├── LICENSE
└── README.md
```

## Установка

### Предварительные требования
- Node.js и npm установлены
- Git (для клонирования)

### Установка зависимостей

1. **Клонирование репозитория**:
   ```bash
   git clone https://github.com/BootstrapDash/purple-react-free.git
   cd purple-react-free
   ```

2. **Переход в директорию шаблона**:
   ```bash
   cd template/demo_1
   ```

3. **Установка зависимостей**:
   ```bash
   npm install
   ```

4. **Запуск в режиме разработки**:
   ```bash
   npm start
   ```

5. **Открытие в браузере**:
   Шаблон автоматически откроется в вашем браузере по умолчанию.

## Кастомизация

### React Bootstrap компоненты
Использование React Bootstrap компонентов:
```jsx
import React from 'react';
import { Card, Button, Row, Col } from 'react-bootstrap';

const DashboardCard = ({ title, value, icon }) => (
  <Card className="mb-4">
    <Card.Body>
      <Row className="align-items-center">
        <Col>
          <h6 className="text-uppercase text-muted mb-1">{title}</h6>
          <h4 className="mb-0">{value}</h4>
        </Col>
        <Col xs="auto">
          <div className="icon icon-shape bg-primary text-white rounded-circle shadow">
            <i className={icon}></i>
          </div>
        </Col>
      </Row>
    </Card.Body>
  </Card>
);
```

### Material Design Icons
Использование Material Design Icons:
```jsx
import React from 'react';

const IconExample = () => (
  <div>
    <i className="mdi mdi-home"></i>
    <i className="mdi mdi-account"></i>
    <i className="mdi mdi-settings"></i>
    <i className="mdi mdi-chart-line"></i>
  </div>
);
```

### Chart.js интеграция
Создание графиков с Chart.js:
```jsx
import React from 'react';
import { Line } from 'react-chartjs-2';

const ChartComponent = () => {
  const data = {
    labels: ['Январь', 'Февраль', 'Март', 'Апрель', 'Май', 'Июнь'],
    datasets: [
      {
        label: 'Продажи',
        data: [12, 19, 3, 5, 2, 3],
        fill: false,
        borderColor: 'rgb(75, 192, 192)',
        tension: 0.1
      }
    ]
  };

  const options = {
    responsive: true,
    plugins: {
      legend: {
        position: 'top',
      },
      title: {
        display: true,
        text: 'График продаж'
      }
    }
  };

  return <Line data={data} options={options} />;
};
```

## Responsive Design

Purple React полностью адаптивен и поддерживает:
- **Mobile First**: Принцип "сначала мобильные"
- **Bootstrap Grid**: Адаптивная сетка Bootstrap
- **Touch Friendly**: Оптимизация для сенсорных устройств
- **Flexible Layouts**: Гибкие макеты для разных размеров экрана

### React Bootstrap Grid
```jsx
import React from 'react';
import { Container, Row, Col } from 'react-bootstrap';

const ResponsiveLayout = () => (
  <Container fluid>
    <Row>
      <Col xs={12} md={6} lg={4}>
        {/* Адаптивный элемент */}
      </Col>
      <Col xs={12} md={6} lg={4}>
        {/* Адаптивный элемент */}
      </Col>
      <Col xs={12} md={12} lg={4}>
        {/* Адаптивный элемент */}
      </Col>
    </Row>
  </Container>
);
```

## Компоненты

### Основные компоненты
- **Dashboard**: Главная панель с виджетами
- **Navigation**: Навигационное меню
- **Cards**: Карточки для отображения информации
- **Tables**: Таблицы данных
- **Forms**: Формы ввода
- **Charts**: Графики и диаграммы
- **Icons**: Material Design иконки

### UI элементы
- **Buttons**: Различные типы кнопок
- **Alerts**: Уведомления и предупреждения
- **Modals**: Модальные окна
- **Tabs**: Вкладки
- **Progress**: Индикаторы прогресса
- **Badges**: Значки и метки

## Поддерживаемые браузеры

- Chrome (последние версии)
- Firefox (последние версии)
- Safari (последние версии)
- Opera (последние версии)
- Internet Explorer 10+

## Производительность

- **Optimized React**: Оптимизированные React компоненты
- **Efficient Rendering**: Эффективный рендеринг
- **Code Splitting**: Разделение кода
- **Lazy Loading**: Ленивая загрузка компонентов
- **Tree Shaking**: Удаление неиспользуемого кода

## Разработка

### Команды разработки
```bash
# Запуск в режиме разработки
npm start

# Сборка для продакшена
npm run build

# Тестирование
npm test

# Eject (не рекомендуется)
npm run eject
```

### Структура компонентов
```jsx
// Пример структуры компонента
import React from 'react';
import PropTypes from 'prop-types';

const MyComponent = ({ title, children }) => {
  return (
    <div className="my-component">
      <h2>{title}</h2>
      {children}
    </div>
  );
};

MyComponent.propTypes = {
  title: PropTypes.string.isRequired,
  children: PropTypes.node
};

export default MyComponent;
```

## Развертывание

### Продакшн сборка
```bash
# Сборка для продакшена
npm run build

# Загрузите содержимое папки build на ваш хостинг
```

### GitHub Pages
```bash
# Сборка
npm run build

# Развертывание
git add build -f
git commit -m "Deploy to GitHub Pages"
git subtree push --prefix build origin gh-pages
```

## Вклад в проект

Мы приветствуем ваш вклад! Для участия:

1. **Fork и clone** репозитория Purple React Admin
2. **Установите зависимости**: `npm install`
3. **Запустите проект**: `npm start`
4. **Внесите изменения** и создайте pull request

## Лицензия

Purple Admin React распространяется под лицензией MIT. Вы можете свободно скачивать, использовать, делиться и творчески перерабатывать его.

## Поддержка

- **BootstrapDash**: https://www.bootstrapdash.com/
- **Demo**: https://www.bootstrapdash.com/demo/purple-react-free/template/demo_1/preview/dashboard
- **GitHub**: Основной репозиторий проекта
- **Documentation**: Документация в папке documentation/
- **Issues**: Отчеты об ошибках и предложения

## Версия

Текущая версия: 1.0.0

## Автор

BootstrapDash - https://www.bootstrapdash.com/

## Особенности Purple React

- **React Based**: Построен на React
- **Bootstrap Integration**: Интеграция с Bootstrap
- **Material Design**: Иконки Material Design
- **Chart.js Ready**: Готовность к использованию Chart.js
- **Responsive**: Полностью адаптивный дизайн
- **Modern UI**: Современный пользовательский интерфейс
- **Well Documented**: Хорошая документация
- **MIT License**: Свободная лицензия
