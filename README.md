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

<!-- audit-2026-12-16:start -->
## 🔎 Состояние репозитория (аудит 16.12.2026)

| Параметр | Значение |
|---|---|
| Статус | Рабочий проект (публичный): единый календарь в стиле Apple с двусторонней синхронизацией Google Calendar, Apple Calendar (CalDAV) и Notion, повторяющиеся события, push-уведомления, печать A3/A4, киоск-режим для Raspberry Pi |
| Стек | TypeScript/React (87), TypeScript (55), SQL (3) |
| Объём | 195 файлов, ~24852 строк кода |
| CI | GitHub Actions не настроены. |

### Исправлено в рамках ревью

- Проверено: `pnpm install --frozen-lockfile`, `tsc --noEmit` и сборка проходят без ошибок.

### Известные проблемы и рекомендации

- Ansible-шаблоны (`*.j2`) для развёртывания на Raspberry Pi — проверьте, что в инвентаре нет паролей в открытом виде (в репозитории не найдены).
- На GitHub нет тегов (topics).

### Переменные окружения

Переменные, которые читает код (найдены автоматически; значения — в `.env`, в репозиторий не коммитить):

- **BUILT**: `BUILT_IN_FORGE_API_KEY`, `BUILT_IN_FORGE_API_URL`
- **CALENDAR**: `CALENDAR_URL`
- **DATABASE**: `DATABASE_URL`
- **JWT**: `JWT_SECRET`
- **NODE**: `NODE_ENV`
- **OAUTH**: `OAUTH_SERVER_URL`
- **OPENWEATHER**: `OPENWEATHER_API_KEY`
- **OWNER**: `OWNER_OPEN_ID`
- **PORT**: `PORT`
- **VITE**: `VITE_APP_ID`, `VITE_FRONTEND_FORGE_API_KEY`, `VITE_FRONTEND_FORGE_API_URL`, `VITE_OAUTH_PORTAL_URL`

<!-- audit-2026-12-16:end -->
