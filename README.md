# Safora-Safer-Paths-Stronger-Support


Personal safety companion inspired by the [Medo.ai SafeGuard app](https://app-bes22vbwadq9.appmedo.com): SOS alerts, fake incoming calls, live location sharing, and emergency contacts.

## Project structure

```
Safora/
├── backend/                 # Node.js + Express + Prisma API
│   ├── prisma/schema.prisma
│   └── src/
│       ├── config/        # Environment
│       ├── middleware/    # Auth, errors
│       ├── routes/        # REST endpoints
│       ├── services/      # Business logic
│       └── validators/    # Zod schemas
└── frontend/              # React + Vite + Tailwind UI
    └── src/
        ├── pages/         # Landing, auth, features
        ├── components/
        └── context/       # Auth state
```

## Features

| Feature | Description |
|---------|-------------|
| **SOS Alert** | One-tap alert with optional GPS; notifies all emergency contacts |
| **Fake Call** | Full-screen incoming call UI with presets |
| **Location Share** | Share live coords with selected contacts for 15–120 min |
| **Emergency Contacts** | CRUD for trusted contacts |
| **Auth** | Register, sign in, JWT sessions |
| **Unsafe Area Reporting** | Community reports of unsafe locations |
| **Route Rating** | Rate sample routes; auto-calculated safety scores |
| **Safe Routes** | Routes ranked by highest safety percentage |

## Quick start

### Backend

```bash
cd backend
cp .env.example .env
npm install
npm run db:generate
npm run db:push
npm run dev
```

API runs at `http://localhost:4000`.

### Frontend

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

App runs at `http://localhost:5173`.

## API overview

| Method | Endpoint | Auth |
|--------|----------|------|
| POST | `/api/auth/register` | No |
| POST | `/api/auth/login` | No |
| GET | `/api/auth/me` | Yes |
| GET/POST/PATCH/DELETE | `/api/contacts` | Yes |
| POST | `/api/sos/trigger` | Yes |
| POST | `/api/sos/:id/resolve` | Yes |
| POST | `/api/location/share` | Yes |
| GET | `/api/location/active` | Yes |
| POST | `/api/fake-call/start` | Yes |
| POST | `/api/unsafe-areas` | Yes |
| GET | `/api/unsafe-areas` | Yes |
| GET | `/api/routes` | Yes |
| GET | `/api/routes/recommendations` | Yes |
| POST | `/api/routes/:id/rate` | Yes |

### Database migration (new models)

After pulling changes that add `UnsafeAreaReport`, `Route`, and `RouteRating`:

```bash
cd backend
npm run db:generate
npm run db:push
```

Restart the API server. Sample routes are seeded automatically on first `/api/routes` request.

## Production notes

- Replace SQLite with PostgreSQL by changing `provider` in `prisma/schema.prisma` and `DATABASE_URL`.
- Wire real SMS/email (Twilio, SendGrid) in `sos.service.ts` where contacts are notified.
- Set a strong `JWT_SECRET` and HTTPS in production.

## License

MIT
