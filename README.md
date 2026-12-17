# SharePlate

SharePlate is a full-stack food redistribution platform that helps move surplus food from donors to people and organizations that need it. Restaurants, caterers, households, NGOs, and volunteers can coordinate donations, claims, pickups, deliveries, and community impact from one platform.

## What SharePlate provides

- Donors can create and manage surplus-food donations.
- NGOs can discover nearby donations and claim food for distribution.
- Volunteers can coordinate pickups and deliveries.
- Interactive map-based food discovery using Leaflet.
- Role-based access control for donors, NGOs, volunteers, and administrators.
- JWT authentication with password hashing and protected API routes.
- Donation status tracking from availability through delivery.
- Image uploads through Cloudinary when configured.
- Email notifications through SMTP when configured.
- Redis-backed caching and real-time events through Socket.IO.
- PostgreSQL/PostGIS storage for application and location data.
- Dashboards for donation history, notifications, impact, support, and administration.
- English, Hindi, and Tamil interface translations.

## Technology stack

### Frontend

- React 18 and TypeScript
- Vite
- React Router
- Zustand
- Tailwind CSS
- Leaflet and React Leaflet
- Axios
- Socket.IO client
- Vitest, Testing Library, and Playwright

### Backend

- NestJS and TypeScript
- PostgreSQL with TypeORM
- PostGIS for geospatial data
- Redis caching
- Passport JWT authentication
- Socket.IO gateways
- Swagger/OpenAPI documentation
- Jest and Supertest

## Repository structure

```text
SharePlate/
├── backend/                 NestJS API, authentication, services, entities, and tests
│   ├── src/
│   └── test/
├── frontend/                React/Vite web application and browser tests
│   ├── src/
│   └── e2e/
├── shared/                  Shared TypeScript DTOs and types
├── images/                  Application images and visual assets
├── scripts/                 Database and test utility scripts
├── docker-compose.yml       Local PostgreSQL, Redis, backend, and frontend services
├── .env.example             Local environment variable template
└── package.json             Root development commands
```

## Requirements

Install the following before starting local development:

- Node.js 20 or newer
- npm
- Docker Desktop and Docker Compose (recommended)

## Quick start with Docker

1. Clone the repository and enter the project directory:

   ```bash
   git clone https://github.com/Yash-Kunal/SharePlate.git
   cd SharePlate
   ```

2. Create your local environment file:

   ```bash
   copy .env.example .env
   ```

   On macOS or Linux, use `cp .env.example .env` instead.

3. Set a strong local `JWT_SECRET` in `.env`. Configure Cloudinary and SMTP only if those features are required.

4. Start the complete development stack:

   ```bash
   docker compose up --build
   ```

5. Open the applications:

   - Frontend: http://localhost:5173
   - Backend: http://localhost:3000
   - Swagger API documentation: http://localhost:3000/api
   - pgAdmin: http://localhost:5050

Stop the stack with:

```bash
docker compose down
```

To remove the local database volume as well, use `docker compose down -v`. This permanently removes local PostgreSQL data.

## Manual development setup

### Backend

```bash
cd backend
npm install
npm run start:dev
```

The backend listens on port `3000` by default. It requires PostgreSQL and Redis to be running and configured through the root `.env` file.

### Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

The Vite development server listens on port `5173` by default. Set `VITE_API_URL=http://localhost:3000` when using a separately running backend.

## Environment configuration

Copy `.env.example` to `.env` and adjust values for your environment. Important variables include:

| Variable | Purpose |
| --- | --- |
| `DATABASE_HOST` | PostgreSQL host, usually `postgres` in Docker or `localhost` locally |
| `DATABASE_PORT` | PostgreSQL port |
| `POSTGRES_USER` | Database username |
| `POSTGRES_PASSWORD` | Database password |
| `POSTGRES_DB` | Database name |
| `REDIS_HOST` | Redis host |
| `REDIS_PORT` | Redis port |
| `JWT_SECRET` | Secret used to sign authentication tokens |
| `PORT` | Backend HTTP port, default `3000` |
| `FRONTEND_URL` | Allowed frontend origin, default `http://localhost:5173` |
| `SUPER_ADMIN_EMAIL` | Email used when seeding the first administrator |
| `SUPER_ADMIN_PASSWORD` | Password used when seeding the first administrator |
| `VITE_API_URL` | Backend URL consumed by the frontend |
| `CLOUDINARY_*` | Optional image-upload configuration |
| `SMTP_*` | Optional email-delivery configuration |

Never commit `.env`, production credentials, API keys, private keys, or real user data. The repository ignores local environment files by default.

## User roles

- **Donor**: publishes surplus food, manages donation details, and tracks delivery status.
- **NGO**: searches for available donations, claims food, and manages distribution workflows.
- **Volunteer**: coordinates pickups, deliveries, and delivery status updates.
- **Administrator**: manages users, verification, support tickets, flagged donations, and platform operations.

## API overview

The NestJS API is organized around these resource areas:

- `/auth` — registration, login, profile, and authentication flows
- `/donations` — create, discover, claim, update, and track donations
- `/notifications` — user notifications
- `/feedback` — donation feedback and ratings
- `/admin` — administrator operations
- `/support/tickets` — support ticket workflows

Interactive API documentation is available at `/api` when the backend is running. Protected endpoints require a JWT bearer token:

```http
Authorization: Bearer <token>
```

## Available commands

### Root

```bash
npm test                 # Run backend and frontend test suites
npm run test:backend     # Run backend tests
npm run test:frontend    # Run frontend tests
npm run test:e2e         # Run frontend browser tests
```

### Backend

```bash
npm run build            # Compile the NestJS application
npm run start:dev        # Start with hot reload
npm test                 # Run Jest tests
npm run test:cov         # Run tests with coverage
npm run test:e2e         # Run backend end-to-end tests
npm run lint             # Run ESLint fixes
```

### Frontend

```bash
npm run dev              # Start Vite development server
npm run build            # Type-check and create production build
npm run preview          # Preview production build
npm run test:run         # Run Vitest tests once
npm run test:coverage    # Run frontend tests with coverage
npm run test:e2e         # Run Playwright tests
npm run lint             # Run ESLint
```

## Testing notes

Backend unit and integration tests are located in `backend/src` and use Jest. Backend end-to-end tests are located in `backend/test`.

Frontend unit tests are located under `frontend/src` and use Vitest with Testing Library. Browser-level workflows are under `frontend/e2e` and use Playwright.

For reliable end-to-end testing, make sure the backend, frontend, PostgreSQL, Redis, and seeded test users are available. Test credentials should be supplied through environment variables rather than committed to source control.

## Security and deployment

- Use a unique, randomly generated `JWT_SECRET` in every environment.
- Replace all local default passwords before deploying.
- Store production secrets in the hosting provider’s secret manager.
- Restrict `FRONTEND_URL` to trusted origins.
- Use TLS for production API, database, Redis, SMTP, and Cloudinary connections where applicable.
- Do not expose pgAdmin publicly without authentication and network restrictions.
- Review CORS, rate limiting, logging, backups, and database migrations before production launch.

The Docker Compose file is intended for development and local integration. Production deployments should use managed databases and secret storage appropriate for the hosting environment.

## Contributing

1. Create a feature branch.
2. Make focused changes with tests where appropriate.
3. Run the relevant build, lint, and test commands.
4. Keep secrets and generated output out of commits.
5. Open a pull request with a clear description of the change.

## License

No project license is currently declared. Add a license file before distributing SharePlate outside the project team.
