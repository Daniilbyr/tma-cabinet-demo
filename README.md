# Telegram Mini App — личный кабинет

Клиентское демо кабинета внутри Telegram на React и TypeScript. Показывает загрузку данных, настройки и взаимодействие с элементами интерфейса Telegram.

## Возможности

- Экран кабинета с состояниями загрузки, ошибки и повторной попытки.
- Экран настроек и навигация между экранами.
- Работа с MainButton и BackButton.
- Обновление интерфейса при смене темы и размера окна Telegram.
- Локальная имитация окружения Telegram и данных API.

## Структура

| Каталог | Назначение |
| --- | --- |
| `src/app` | Провайдеры, маршруты и корневой layout |
| `src/features` | Экраны кабинета и настроек |
| `src/entities` | Модель пользователя |
| `src/widgets` | Навигация и элементы Telegram |
| `src/shared` | Общие компоненты, API-заглушка и утилиты |

## Стек

React, TypeScript, Vite, SCSS Modules, TanStack Query, React Router, Telegram Web Apps SDK, Vitest.

## Запуск

```bash
npm install
npm run dev
```

## Проверки

```bash
npm run test
npm run lint
npm run build
```

Данные API в этом проекте имитируются. Демо предназначено для просмотра клиентских сценариев.
