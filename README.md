# Calendar Dashboard

A unified calendar application with Apple Design aesthetics, featuring bidirectional synchronization with Google Calendar, Apple Calendar (CalDAV), and Notion. Includes support for recurring events, push notifications, and print functionality in A3/A4 formats.

## Features

| Feature | Description |
|---------|-------------|
| **Unified Calendar View** | Month, week, and day views with seamless navigation |
| **Multi-Platform Sync** | Bidirectional synchronization with Google, Apple, and Notion calendars |
| **Recurring Events** | Full RRULE support for daily, weekly, monthly, and yearly patterns |
| **Smart Search** | Real-time search with filters by source, date range, and keywords |
| **Push Notifications** | Browser notifications with customizable reminder times |
| **Print Support** | Export calendars to A3 and A4 formats with optimized layouts |
| **Kiosk Mode** | Designed for Raspberry Pi deployment as a wall-mounted display |

## Technology Stack

The application is built using modern web technologies:

| Layer | Technology |
|-------|------------|
| Frontend | React 19, Tailwind CSS 4, shadcn/ui |
| Backend | Express 4, tRPC 11 |
| Database | MySQL/TiDB with Drizzle ORM |
| Authentication | Manus OAuth |
| Build Tool | Vite 7 |

## Quick Start

### Prerequisites

Before installation, ensure you have the following installed:

- Node.js 22.x or later
- pnpm 10.x or later
- MySQL 8.x or TiDB database

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/njrty/calendar-dashboard.git
cd calendar-dashboard
pnpm install
```

### Environment Configuration

Create a `.env` file in the project root with the following variables:

```env
DATABASE_URL=mysql://user:password@host:3306/database
JWT_SECRET=your-jwt-secret
VITE_APP_ID=your-app-id
```

### Database Setup

Push the database schema:

```bash
pnpm db:push
```

### Development Server

Start the development server:

```bash
pnpm dev
```

The application will be available at `http://localhost:3000`.

### Production Build

Build for production:

```bash
pnpm build
pnpm start
```

## Project Structure

```
calendar-dashboard/
├── client/                 # Frontend React application
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   │   └── calendar/   # Calendar-specific components
│   │   ├── pages/          # Page components
│   │   ├── contexts/       # React contexts
│   │   ├── hooks/          # Custom hooks
│   │   └── lib/            # Utilities and tRPC client
│   └── public/             # Static assets
├── server/                 # Backend Express/tRPC server
│   ├── services/           # External service integrations
│   │   ├── googleCalendar.ts
│   │   ├── appleCalendar.ts
│   │   ├── notionCalendar.ts
│   │   └── syncEngine.ts
│   ├── db.ts               # Database queries
│   └── routers.ts          # tRPC procedures
├── drizzle/                # Database schema and migrations
├── shared/                 # Shared types and utilities
└── docs/                   # Documentation
```

## Calendar Integrations

### Google Calendar

Google Calendar integration uses OAuth2 for authentication. To configure:

1. Create a project in Google Cloud Console
2. Enable Google Calendar API
3. Create OAuth2 credentials
4. Add credentials in Sync Settings

### Apple Calendar (CalDAV)

Apple Calendar uses CalDAV protocol. To connect:

1. Generate an app-specific password at appleid.apple.com
2. Enter your Apple ID and app-specific password in Sync Settings
3. Select calendars to synchronize

### Notion

Notion integration requires an internal integration token:

1. Create an integration at notion.so/my-integrations
2. Share your calendar database with the integration
3. Enter the integration token and database ID in Sync Settings

## Kiosk Mode

The application includes a kiosk mode optimized for Raspberry Pi deployment. See the [Raspberry Pi Setup Guide](docs/raspberry-pi-setup.md) for detailed instructions.

## API Reference

See [API Documentation](docs/api-reference.md) for detailed endpoint information.

## Testing

Run the test suite:

```bash
pnpm test
```

The project includes 54 tests covering:
- Calendar CRUD operations
- Synchronization engine
- Recurrence rule parsing
- Search and filtering
- Notification system

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please read our contributing guidelines before submitting pull requests.

## Support

For issues and feature requests, please use the GitHub issue tracker.

<!-- KANEO-PROCESS-DOCS:START -->

## Управляемая документация проекта и процессов

**Проект:** Calendar Dashboard  
**Kaneo ID:** `of6lhbjiw0hub0q0z9hzz3lb`  
**Slug:** `CAL`  
**Текущий repository:** `calendar-dashboard`  
**Документационная ветка:** `kaneo-processes`  
**Количество этапов:** 8  
**Статус задач:** `To Do`

> Этот раздел синхронизирован с карточкой проекта и уникальными процессными задачами Kaneo. Рабочая default branch не изменяется; обновляется только документационная ветка.

### Назначение и контекст

Calendar Dashboard — это единый календарный дашборд с дизайном в стиле Apple, предназначенный для развертывания на Raspberry Pi в Kiosk Mode. Приложение предоставляет консолидированный вид событий, объединяя данные из Google Calendar, Apple Calendar (CalDAV) и Notion.

Система поддерживает двунаправленную синхронизацию с внешними провайдерами, обработку повторяющихся событий (RRULE) и умный поиск. Frontend реализован на React 19 с использованием Tailwind CSS 4 и shadcn/ui, backend — на Express 4 и tRPC 11.

Проект включает поддержку вывода на печать в форматах A3/A4 и браузерные push-уведомления. Хранение данных осуществляется в MySQL/TiDB через Drizzle ORM, а аутентификация базируется на Manus OAuth.

### Миссия

Обеспечить единый, эстетичный и надежный интерфейс календаря для аппаратных киосков на базе Raspberry Pi с бесшовной интеграцией популярных календарных провайдеров.

### Входит в scope

- Развертывание клиентской части на React 19
- Настройка backend-сервера на Express/tRPC
- Интеграция с Google Calendar API через OAuth2
- Интеграция с Apple Calendar по протоколу CalDAV
- Интеграция с базами данных Notion
- Реализация режима киоска (Kiosk Mode) для Raspberry Pi
- Поддержка печати календарей (A3/A4)

### Не входит в scope

- Разработка мобильных приложений (iOS/Android)
- Интеграция с Microsoft Outlook/Exchange
- Реализация собственного почтового клиента
- Поддержка других аппаратных платформ кроме Raspberry Pi

### Репозитории проекта

- **calendar-dashboard**: [Forgejo](https://git.nodkeys.com/ilea/calendar-dashboard) · [GitHub](https://github.com/sileade/calendar-dashboard) · [Process branch](https://git.nodkeys.com/ilea/calendar-dashboard/src/branch/kaneo-processes/README.md)

### Компоненты

| Компонент | Роль | Подтверждение/проверка |
|---|---|---|
| Frontend Application | Пользовательский интерфейс и отображение календаря | client/ директория в репозитории calendar-dashboard |
| Backend Server | Обработка API-запросов и логика синхронизации | server/ директория с Express/tRPC |
| Sync Engine | Двунаправленная синхронизация с внешними провайдерами | server/services/syncEngine.ts |

### Зависимости

- Google Calendar API (OAuth2)
- Apple Calendar (CalDAV access)
- Notion API (Integration token)
- MySQL 8.x или TiDB
- Manus OAuth для аутентификации
- Среда выполнения Node.js 22.x

### Карта процесса

| № | Код | Этап | Приоритет | Контрольная точка |
|---:|---|---|---|---|
| 1 | `[CAL-P01]` | Calendar Dashboard — Верификация конфигурации базы данных MySQL/TiDB и Drizzle ORM | `high` | [CAL-P01-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Верификация конфигурации базы данных MySQL/TiDB и Drizzle ORM»: Схема базы данных успешно развернута без ошибок миграции. |
| 2 | `[CAL-P02]` | Calendar Dashboard — Настройка и проверка аутентификации через Manus OAuth | `high` | [CAL-P02-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Настройка и проверка аутентификации через Manus OAuth»: Успешная авторизация тестового пользователя и получение валидного JWT. |
| 3 | `[CAL-P03]` | Calendar Dashboard — Тестирование движка двунаправленной синхронизации (Sync Engine) | `urgent` | [CAL-P03-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Тестирование движка двунаправленной синхронизации (Sync Engine)»: События корректно синхронизируются в обе стороны без потери данных и дублирования. |
| 4 | `[CAL-P04]` | Calendar Dashboard — Проверка функции экспорта и печати календаря (A3/A4) | `medium` | [CAL-P04-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Проверка функции экспорта и печати календаря (A3/A4)»: Сгенерированные файлы экспорта имеют правильные пропорции и не содержат визуальных артефактов. |
| 5 | `[CAL-P05]` | Calendar Dashboard — Конфигурация и валидация Kiosk Mode для Raspberry Pi | `high` | [CAL-P05-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Конфигурация и валидация Kiosk Mode для Raspberry Pi»: Приложение работает в полноэкранном режиме на Raspberry Pi без утечек памяти. |
| 6 | `[CAL-P06]` | Calendar Dashboard — Тестирование системы push-уведомлений в браузере | `medium` | [CAL-P06-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Тестирование системы push-уведомлений в браузере»: Push-уведомление успешно отображается в операционной системе в заданное время. |
| 7 | `[CAL-P07]` | Calendar Dashboard — Подготовка production-сборки и деплой backend-сервисов | `high` | [CAL-P07-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Подготовка production-сборки и деплой backend-сервисов»: Backend-сервер доступен извне и корректно обрабатывает API-запросы. |
| 8 | `[CAL-P08]` | Calendar Dashboard — Финальное сквозное тестирование (End-to-End) и передача в эксплуатацию | `high` | [CAL-P08-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Финальное сквозное тестирование (End-to-End) и передача в эксплуатацию»: Все ключевые пользовательские сценарии успешно выполняются в production-окружении. |

### Детальные этапы

#### [CAL-P01] Calendar Dashboard — Верификация конфигурации базы данных MySQL/TiDB и Drizzle ORM

**Приоритет:** `high`

**Цель этапа**

Подтвердить корректность схемы БД и успешное выполнение миграций через Drizzle ORM.

**Входы и зависимости**

- Файл .env с DATABASE_URL
- Директория drizzle/ с миграциями
- Установленный MySQL 8.x или TiDB

**Шаги выполнения**

1. [CAL-P01-S01] Calendar Dashboard — этап «Calendar Dashboard — Верификация конфигурации базы данных MySQL/TiDB и Drizzle ORM»: Проверить наличие и корректность DATABASE_URL в конфигурации
2. [CAL-P01-S02] Calendar Dashboard — этап «Calendar Dashboard — Верификация конфигурации базы данных MySQL/TiDB и Drizzle ORM»: Выполнить команду pnpm db:push для применения схемы
3. [CAL-P01-S03] Calendar Dashboard — этап «Calendar Dashboard — Верификация конфигурации базы данных MySQL/TiDB и Drizzle ORM»: Проверить создание таблиц пользователей, событий и настроек синхронизации
4. [CAL-P01-S04] Calendar Dashboard — этап «Calendar Dashboard — Верификация конфигурации базы данных MySQL/TiDB и Drizzle ORM»: Выполнить тестовую запись и чтение через Drizzle ORM

**Контрольная точка**

[CAL-P01-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Верификация конфигурации базы данных MySQL/TiDB и Drizzle ORM»: Схема базы данных успешно развернута без ошибок миграции.

**Критерии приёмки**

- [CAL-P01-A01] Для результата «Calendar Dashboard — Верификация конфигурации базы данных MySQL/TiDB и Drizzle ORM»: Команда pnpm db:push выполняется без ошибок
- [CAL-P01-A02] Для результата «Calendar Dashboard — Верификация конфигурации базы данных MySQL/TiDB и Drizzle ORM»: Все необходимые таблицы присутствуют в БД
- [CAL-P01-A03] Для результата «Calendar Dashboard — Верификация конфигурации базы данных MySQL/TiDB и Drizzle ORM»: Тестовые данные успешно записываются и читаются

**Артефакты**

- Лог выполнения миграций
- Снимок структуры БД

**Риски и откат**

Риск: Ошибка применения схемы. Откат: Очистка БД и повторный запуск миграций с пустой базы.

#### [CAL-P02] Calendar Dashboard — Настройка и проверка аутентификации через Manus OAuth

**Приоритет:** `high`

**Цель этапа**

Обеспечить безопасный доступ к дашборду с использованием Manus OAuth.

**Входы и зависимости**

- Учетные данные Manus OAuth
- JWT_SECRET в .env
- Маршрутизатор аутентификации в server/routers.ts

**Шаги выполнения**

1. [CAL-P02-S01] Calendar Dashboard — этап «Calendar Dashboard — Настройка и проверка аутентификации через Manus OAuth»: Сконфигурировать параметры Manus OAuth в приложении
2. [CAL-P02-S02] Calendar Dashboard — этап «Calendar Dashboard — Настройка и проверка аутентификации через Manus OAuth»: Реализовать и проверить flow авторизации пользователя
3. [CAL-P02-S03] Calendar Dashboard — этап «Calendar Dashboard — Настройка и проверка аутентификации через Manus OAuth»: Убедиться в корректной генерации и валидации JWT токенов
4. [CAL-P02-S04] Calendar Dashboard — этап «Calendar Dashboard — Настройка и проверка аутентификации через Manus OAuth»: Проверить защиту приватных tRPC эндпоинтов

**Контрольная точка**

[CAL-P02-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Настройка и проверка аутентификации через Manus OAuth»: Успешная авторизация тестового пользователя и получение валидного JWT.

**Критерии приёмки**

- [CAL-P02-A01] Для результата «Calendar Dashboard — Настройка и проверка аутентификации через Manus OAuth»: Редирект на Manus OAuth работает корректно
- [CAL-P02-A02] Для результата «Calendar Dashboard — Настройка и проверка аутентификации через Manus OAuth»: После авторизации создается сессия пользователя
- [CAL-P02-A03] Для результата «Calendar Dashboard — Настройка и проверка аутентификации через Manus OAuth»: Неавторизованные запросы к tRPC отклоняются (401)

**Артефакты**

- Тестовый токен доступа
- Логи успешной авторизации

**Риски и откат**

Риск: Ошибка конфигурации OAuth. Откат: Временное отключение защиты маршрутов для отладки локально.

#### [CAL-P03] Calendar Dashboard — Тестирование движка двунаправленной синхронизации (Sync Engine)

**Приоритет:** `urgent`

**Цель этапа**

Проверить корректность работы SyncEngine с внешними провайдерами без дублирования событий.

**Входы и зависимости**

- server/services/syncEngine.ts
- Тестовые аккаунты Google, Apple (CalDAV) и Notion
- 54 существующих теста (pnpm test)

**Шаги выполнения**

1. [CAL-P03-S01] Calendar Dashboard — этап «Calendar Dashboard — Тестирование движка двунаправленной синхронизации (Sync Engine)»: Запустить существующий набор из 54 тестов
2. [CAL-P03-S02] Calendar Dashboard — этап «Calendar Dashboard — Тестирование движка двунаправленной синхронизации (Sync Engine)»: Настроить тестовые подключения к Google Calendar, Apple CalDAV и Notion
3. [CAL-P03-S03] Calendar Dashboard — этап «Calendar Dashboard — Тестирование движка двунаправленной синхронизации (Sync Engine)»: Создать тестовое событие в каждом источнике и проверить его появление в дашборде
4. [CAL-P03-S04] Calendar Dashboard — этап «Calendar Dashboard — Тестирование движка двунаправленной синхронизации (Sync Engine)»: Изменить событие в дашборде и проверить синхронизацию обратно в источник
5. [CAL-P03-S05] Calendar Dashboard — этап «Calendar Dashboard — Тестирование движка двунаправленной синхронизации (Sync Engine)»: Проверить обработку повторяющихся событий (RRULE)

**Контрольная точка**

[CAL-P03-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Тестирование движка двунаправленной синхронизации (Sync Engine)»: События корректно синхронизируются в обе стороны без потери данных и дублирования.

**Критерии приёмки**

- [CAL-P03-A01] Для результата «Calendar Dashboard — Тестирование движка двунаправленной синхронизации (Sync Engine)»: Все 54 теста успешно пройдены
- [CAL-P03-A02] Для результата «Calendar Dashboard — Тестирование движка двунаправленной синхронизации (Sync Engine)»: Событие из Google/Apple/Notion отображается в дашборде
- [CAL-P03-A03] Для результата «Calendar Dashboard — Тестирование движка двунаправленной синхронизации (Sync Engine)»: Изменение в дашборде отражается во внешнем календаре
- [CAL-P03-A04] Для результата «Calendar Dashboard — Тестирование движка двунаправленной синхронизации (Sync Engine)»: RRULE парсится и отображается корректно

**Артефакты**

- Отчет о прохождении тестов
- Логи SyncEngine для тестовых событий

**Риски и откат**

Риск: Дублирование событий при синхронизации. Откат: Сброс состояния синхронизации и очистка тестовых календарей.

#### [CAL-P04] Calendar Dashboard — Проверка функции экспорта и печати календаря (A3/A4)

**Приоритет:** `medium`

**Цель этапа**

Убедиться, что экспорт календаря генерирует корректные макеты для форматов A3 и A4.

**Входы и зависимости**

- Компоненты печати во frontend
- Тестовые данные с заполненным месяцем

**Шаги выполнения**

1. [CAL-P04-S01] Calendar Dashboard — этап «Calendar Dashboard — Проверка функции экспорта и печати календаря (A3/A4)»: Заполнить календарь тестовыми событиями различной длительности
2. [CAL-P04-S02] Calendar Dashboard — этап «Calendar Dashboard — Проверка функции экспорта и печати календаря (A3/A4)»: Инициировать экспорт в формат A4
3. [CAL-P04-S03] Calendar Dashboard — этап «Calendar Dashboard — Проверка функции экспорта и печати календаря (A3/A4)»: Инициировать экспорт в формат A3
4. [CAL-P04-S04] Calendar Dashboard — этап «Calendar Dashboard — Проверка функции экспорта и печати календаря (A3/A4)»: Проверить корректность верстки, обрезки текста и отображения сетки в экспортированных файлах

**Контрольная точка**

[CAL-P04-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Проверка функции экспорта и печати календаря (A3/A4)»: Сгенерированные файлы экспорта имеют правильные пропорции и не содержат визуальных артефактов.

**Критерии приёмки**

- [CAL-P04-A01] Для результата «Calendar Dashboard — Проверка функции экспорта и печати календаря (A3/A4)»: Экспорт в A4 работает без ошибок
- [CAL-P04-A02] Для результата «Calendar Dashboard — Проверка функции экспорта и печати календаря (A3/A4)»: Экспорт в A3 работает без ошибок
- [CAL-P04-A03] Для результата «Calendar Dashboard — Проверка функции экспорта и печати календаря (A3/A4)»: События корректно отображаются в сетке без наложений

**Артефакты**

- Тестовый PDF/изображение формата A4
- Тестовый PDF/изображение формата A3

**Риски и откат**

Риск: Искажение верстки при печати. Откат: Использование стандартного системного диалога печати браузера.

#### [CAL-P05] Calendar Dashboard — Конфигурация и валидация Kiosk Mode для Raspberry Pi

**Приоритет:** `high`

**Цель этапа**

Подготовить и проверить режим киоска для целевого аппаратного обеспечения.

**Входы и зависимости**

- docs/raspberry-pi-setup.md
- Frontend-приложение (client/)
- Устройство Raspberry Pi (или эмулятор)

**Шаги выполнения**

1. [CAL-P05-S01] Calendar Dashboard — этап «Calendar Dashboard — Конфигурация и валидация Kiosk Mode для Raspberry Pi»: Собрать production-версию frontend (pnpm build)
2. [CAL-P05-S02] Calendar Dashboard — этап «Calendar Dashboard — Конфигурация и валидация Kiosk Mode для Raspberry Pi»: Настроить браузер Chromium на Raspberry Pi в режиме --kiosk
3. [CAL-P05-S03] Calendar Dashboard — этап «Calendar Dashboard — Конфигурация и валидация Kiosk Mode для Raspberry Pi»: Проверить скрытие элементов управления ОС и браузера
4. [CAL-P05-S04] Calendar Dashboard — этап «Calendar Dashboard — Конфигурация и валидация Kiosk Mode для Raspberry Pi»: Протестировать производительность анимаций и навигации на слабом железе
5. [CAL-P05-S05] Calendar Dashboard — этап «Calendar Dashboard — Конфигурация и валидация Kiosk Mode для Raspberry Pi»: Проверить автоматическое восстановление после перезагрузки

**Контрольная точка**

[CAL-P05-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Конфигурация и валидация Kiosk Mode для Raspberry Pi»: Приложение работает в полноэкранном режиме на Raspberry Pi без утечек памяти.

**Критерии приёмки**

- [CAL-P05-A01] Для результата «Calendar Dashboard — Конфигурация и валидация Kiosk Mode для Raspberry Pi»: Приложение запускается в полноэкранном режиме
- [CAL-P05-A02] Для результата «Calendar Dashboard — Конфигурация и валидация Kiosk Mode для Raspberry Pi»: Элементы управления ОС недоступны
- [CAL-P05-A03] Для результата «Calendar Dashboard — Конфигурация и валидация Kiosk Mode для Raspberry Pi»: Производительность UI приемлема (без существенных лагов)
- [CAL-P05-A04] Для результата «Calendar Dashboard — Конфигурация и валидация Kiosk Mode для Raspberry Pi»: Автозапуск работает после перезагрузки устройства

**Артефакты**

- Скрипт автозапуска для Raspberry Pi
- Видео/фото демонстрации Kiosk Mode

**Риски и откат**

Риск: Недостаточная производительность Raspberry Pi. Откат: Отключение сложных анимаций в Kiosk Mode.

#### [CAL-P06] Calendar Dashboard — Тестирование системы push-уведомлений в браузере

**Приоритет:** `medium`

**Цель этапа**

Убедиться, что напоминания о событиях доставляются пользователю вовремя.

**Входы и зависимости**

- Service Worker для уведомлений
- Настройки напоминаний в событиях

**Шаги выполнения**

1. [CAL-P06-S01] Calendar Dashboard — этап «Calendar Dashboard — Тестирование системы push-уведомлений в браузере»: Запросить разрешение на показ уведомлений в браузере
2. [CAL-P06-S02] Calendar Dashboard — этап «Calendar Dashboard — Тестирование системы push-уведомлений в браузере»: Создать тестовое событие с напоминанием через 1 минуту
3. [CAL-P06-S03] Calendar Dashboard — этап «Calendar Dashboard — Тестирование системы push-уведомлений в браузере»: Дождаться срабатывания триггера уведомления
4. [CAL-P06-S04] Calendar Dashboard — этап «Calendar Dashboard — Тестирование системы push-уведомлений в браузере»: Проверить внешний вид и содержимое push-уведомления

**Контрольная точка**

[CAL-P06-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Тестирование системы push-уведомлений в браузере»: Push-уведомление успешно отображается в операционной системе в заданное время.

**Критерии приёмки**

- [CAL-P06-A01] Для результата «Calendar Dashboard — Тестирование системы push-уведомлений в браузере»: Разрешение на уведомления запрашивается корректно
- [CAL-P06-A02] Для результата «Calendar Dashboard — Тестирование системы push-уведомлений в браузере»: Уведомление приходит точно в срок
- [CAL-P06-A03] Для результата «Calendar Dashboard — Тестирование системы push-уведомлений в браузере»: Текст уведомления содержит название и время события

**Артефакты**

- Скриншот полученного уведомления

**Риски и откат**

Риск: Блокировка уведомлений браузером. Откат: Реализация fallback-уведомлений внутри самого UI приложения.

#### [CAL-P07] Calendar Dashboard — Подготовка production-сборки и деплой backend-сервисов

**Приоритет:** `high`

**Цель этапа**

Собрать и развернуть серверную часть приложения для обеспечения работы дашборда.

**Входы и зависимости**

- Исходный код server/
- Скрипты сборки в package.json
- Целевой сервер (Node.js 22.x)

**Шаги выполнения**

1. [CAL-P07-S01] Calendar Dashboard — этап «Calendar Dashboard — Подготовка production-сборки и деплой backend-сервисов»: Выполнить сборку backend-кода
2. [CAL-P07-S02] Calendar Dashboard — этап «Calendar Dashboard — Подготовка production-сборки и деплой backend-сервисов»: Настроить переменные окружения на production-сервере
3. [CAL-P07-S03] Calendar Dashboard — этап «Calendar Dashboard — Подготовка production-сборки и деплой backend-сервисов»: Запустить сервер с использованием PM2 или аналогичного менеджера процессов
4. [CAL-P07-S04] Calendar Dashboard — этап «Calendar Dashboard — Подготовка production-сборки и деплой backend-сервисов»: Настроить reverse proxy (Nginx/Caddy) для маршрутизации запросов
5. [CAL-P07-S05] Calendar Dashboard — этап «Calendar Dashboard — Подготовка production-сборки и деплой backend-сервисов»: Проверить доступность API через healthcheck

**Контрольная точка**

[CAL-P07-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Подготовка production-сборки и деплой backend-сервисов»: Backend-сервер доступен извне и корректно обрабатывает API-запросы.

**Критерии приёмки**

- [CAL-P07-A01] Для результата «Calendar Dashboard — Подготовка production-сборки и деплой backend-сервисов»: Процесс сервера работает стабильно (без падений)
- [CAL-P07-A02] Для результата «Calendar Dashboard — Подготовка production-сборки и деплой backend-сервисов»: Reverse proxy корректно проксирует запросы
- [CAL-P07-A03] Для результата «Calendar Dashboard — Подготовка production-сборки и деплой backend-сервисов»: Healthcheck endpoint возвращает статус 200

**Артефакты**

- Конфигурация PM2/Systemd
- Конфигурация Nginx/Caddy

**Риски и откат**

Риск: Ошибка запуска production-сборки. Откат: Возврат к предыдущей стабильной версии или запуск в режиме development для диагностики.

#### [CAL-P08] Calendar Dashboard — Финальное сквозное тестирование (End-to-End) и передача в эксплуатацию

**Приоритет:** `high`

**Цель этапа**

Подтвердить полную работоспособность системы в production-окружении перед финальным релизом.

**Входы и зависимости**

- Развернутый backend
- Развернутый frontend на Raspberry Pi
- Настроенные интеграции

**Шаги выполнения**

1. [CAL-P08-S01] Calendar Dashboard — этап «Calendar Dashboard — Финальное сквозное тестирование (End-to-End) и передача в эксплуатацию»: Провести полный цикл создания, изменения и удаления события через UI
2. [CAL-P08-S02] Calendar Dashboard — этап «Calendar Dashboard — Финальное сквозное тестирование (End-to-End) и передача в эксплуатацию»: Убедиться в синхронизации изменений со всеми подключенными провайдерами
3. [CAL-P08-S03] Calendar Dashboard — этап «Calendar Dashboard — Финальное сквозное тестирование (End-to-End) и передача в эксплуатацию»: Проверить корректность работы поиска и фильтрации
4. [CAL-P08-S04] Calendar Dashboard — этап «Calendar Dashboard — Финальное сквозное тестирование (End-to-End) и передача в эксплуатацию»: Сформировать финальный отчет о готовности системы
5. [CAL-P08-S05] Calendar Dashboard — этап «Calendar Dashboard — Финальное сквозное тестирование (End-to-End) и передача в эксплуатацию»: Передать инструкции по поддержке администраторам

**Контрольная точка**

[CAL-P08-C01] Calendar Dashboard — контроль результата «Calendar Dashboard — Финальное сквозное тестирование (End-to-End) и передача в эксплуатацию»: Все ключевые пользовательские сценарии успешно выполняются в production-окружении.

**Критерии приёмки**

- [CAL-P08-A01] Для результата «Calendar Dashboard — Финальное сквозное тестирование (End-to-End) и передача в эксплуатацию»: Сквозной сценарий работы с событием проходит без ошибок
- [CAL-P08-A02] Для результата «Calendar Dashboard — Финальное сквозное тестирование (End-to-End) и передача в эксплуатацию»: Поиск и фильтрация работают быстро и корректно
- [CAL-P08-A03] Для результата «Calendar Dashboard — Финальное сквозное тестирование (End-to-End) и передача в эксплуатацию»: Отчет о готовности подписан

**Артефакты**

- Отчет о сквозном тестировании
- Руководство администратора

**Риски и откат**

Риск: Выявление критического бага на финальном этапе. Откат: Отложенный релиз и возврат на этап исправления дефектов.

### Ключевые риски

| Риск | Влияние | Мера | Триггер отката |
|---|---|---|---|
| Ограничения rate limits внешних API (Google, Notion) | Задержки или сбои в синхронизации календарей | Реализация экспоненциальной задержки (exponential backoff) и кэширования | Превышение лимита запросов в течение 5 минут |
| Сбои питания или сети на Raspberry Pi | Отображение устаревших данных или белый экран | Оффлайн-режим с локальным кэшем и автоматический перезапуск | Потеря соединения более чем на 15 минут |
| Конфликты двунаправленной синхронизации | Дублирование или потеря событий при одновременном редактировании | Использование версионирования и стратегии last-write-wins | Обнаружение более 5 конфликтов синхронизации за цикл |

### Эксплуатационные контроли

| Контроль | Доказательство | Периодичность/триггер |
|---|---|---|
| Мониторинг статуса синхронизации | Логи SyncEngine | Каждые 15 минут |
| Проверка доступности Kiosk Mode | Healthcheck endpoint | Каждую минуту |
| Валидация токенов OAuth | Статус авторизации в БД | Ежедневно |

### Стратегия проверки

- Успешное прохождение 54 unit/integration тестов (pnpm test)
- Проверка двунаправленной синхронизации с тестовыми аккаунтами Google/Apple/Notion
- Тестирование Kiosk Mode на реальном устройстве Raspberry Pi
- Валидация экспорта календаря в PDF (A3/A4 форматы)

### Примечания к документации

- Сохранить текущую структуру README.md, включая таблицы Features и Technology Stack. Дополнить раздел Kiosk Mode актуальными инструкциями по настройке Raspberry Pi.

### Связи

- Kaneo: https://kaneo.nodkeys.com/project/of6lhbjiw0hub0q0z9hzz3lb
- Forgejo: https://git.nodkeys.com/ilea/calendar-dashboard
- GitHub: https://github.com/sileade/calendar-dashboard
- Git policy: двусторонняя fast-forward-only; force-push запрещён; divergence требует ручного merge.

<!-- KANEO-PROCESS-DOCS:END -->
