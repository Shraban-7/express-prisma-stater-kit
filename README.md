# Express + TypeScript + Prisma + PostgreSQL (Local) Starter Kit

A minimal, production-ready starter for building REST APIs with Express, TypeScript, and Prisma ORM, connected to a local PostgreSQL database.

## Stack

- **Express** — web framework
- **TypeScript** — type safety
- **Prisma** — ORM / migrations / type-safe queries
- **PostgreSQL** — local database
- **Zod** — request validation
- **Helmet / CORS / Morgan** — security & logging basics

## Project Structure

```
express-ts-prisma-starter/
├── prisma/
│   └── schema.prisma        # Database schema (sample User model)
├── src/
│   ├── controllers/
│   │   └── user.controller.ts
│   ├── routes/
│   │   └── user.routes.ts
│   ├── middlewares/
│   │   └── errorHandler.ts
│   ├── lib/
│   │   └── prisma.ts        # Prisma client singleton
│   ├── app.ts                # Express app config
│   └── index.ts              # Server entry point
├── .env.example
├── .gitignore
├── package.json
└── tsconfig.json
```

## Prerequisites

1. **Node.js** 18+
2. **PostgreSQL** installed and running locally
   - macOS: `brew install postgresql@16 && brew services start postgresql@16`
   - Ubuntu: `sudo apt install postgresql postgresql-contrib`
   - Or use Docker: `docker run --name local-pg -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres:16`

## Setup

### 1. Install dependencies
```bash
npm install
```

### 2. Create your local database
```bash
psql -U postgres -c "CREATE DATABASE express_prisma_db;"
```
(Skip this if using the Docker command above — just make sure the DB name matches your `.env`.)

### 3. Configure environment variables
```bash
cp .env.example .env
```
Edit `.env` and set `DATABASE_URL` to match your local Postgres credentials:
```
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/express_prisma_db?schema=public"
```

### 4. Run Prisma migration (creates tables from schema.prisma)
```bash
npm run prisma:migrate
```
This will prompt for a migration name (e.g. `init`) and generates the Prisma Client automatically.

### 5. Start the dev server
```bash
npm run dev
```
Server runs at `http://localhost:4000` (or the `PORT` you set in `.env`).

## API Endpoints (sample User resource)

| Method | Endpoint          | Description       |
|--------|-------------------|--------------------|
| GET    | `/health`         | Health check       |
| GET    | `/api/users`      | List all users     |
| GET    | `/api/users/:id`  | Get user by ID     |
| POST   | `/api/users`      | Create a user      |
| PUT    | `/api/users/:id`  | Update a user      |
| DELETE | `/api/users/:id`  | Delete a user      |

### Example: create a user
```bash
curl -X POST http://localhost:4000/api/users \
  -H "Content-Type: application/json" \
  -d '{"email":"jane@example.com","name":"Jane Doe"}'
```

## Useful Scripts

| Command                  | Description                              |
|---------------------------|-------------------------------------------|
| `npm run dev`             | Start dev server with hot reload          |
| `npm run build`           | Compile TypeScript to `dist/`             |
| `npm start`               | Run compiled production build             |
| `npm run prisma:generate` | Regenerate Prisma Client                  |
| `npm run prisma:migrate`  | Create & apply a new migration (dev)      |
| `npm run prisma:deploy`   | Apply migrations (production)             |
| `npm run prisma:studio`   | Open Prisma Studio (visual DB browser)    |

## Extending This Starter

- Add new models in `prisma/schema.prisma`, then run `npm run prisma:migrate`.
- Follow the `controllers/` + `routes/` pattern for new resources.
- Add auth middleware (e.g. JWT) in `src/middlewares/`.
- Add a `.env` validation layer (e.g. with `zod`) in `src/lib/env.ts` if desired.

## License

MIT
