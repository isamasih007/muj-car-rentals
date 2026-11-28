# MUJ Car Rentals

A full-stack car rental platform with role-based dashboards, booking management, discounts, PostgreSQL persistence, and a hybrid machine-learning recommendation service.

## Features

- Browse, search, and filter available cars
- View car details and create hourly or daily bookings
- Student registration and NextAuth credential authentication
- Personalized and similar-car recommendations
- Admin tools for cars, users, bookings, and discount rates
- PostgreSQL storage managed through Prisma
- Responsive interface built with Next.js and Tailwind CSS

## Tech Stack

| Area | Technology |
|---|---|
| Web application | Next.js 16, React 19, TypeScript |
| Styling | Tailwind CSS 4, Radix UI, Framer Motion |
| Authentication | NextAuth.js |
| Database | PostgreSQL, Prisma 6 |
| Recommendations | Python, FastAPI, scikit-learn |
| Deployment | Vercel, Render/Railway, Neon/Supabase |

## Project Structure

```text
muj-car-rentals-main/
├── app/                 # Pages, layouts, and API routes
├── components/          # Shared UI and feature components
├── hooks/               # Client data and authentication hooks
├── lib/                 # Prisma, auth, pricing, and API utilities
├── prisma/schema.prisma # Database schema
├── scripts/             # Database setup and migration scripts
├── ml-service/          # FastAPI recommendation microservice
└── public/              # Static assets
```

## Prerequisites

- Node.js 18 or later
- pnpm, npm, or yarn
- PostgreSQL database
- Python 3.10 or later (for ML recommendations)

## Local Setup

### 1. Install the web application

From this directory:

```bash
npm install
```

Using pnpm is also supported:

```bash
pnpm install
```

### 2. Configure environment variables

Create `.env` in the project root:

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE"
NEXTAUTH_SECRET="replace-with-a-long-random-secret"
NEXTAUTH_URL="http://localhost:3000"
NEXT_PUBLIC_ML_API_URL="http://localhost:8000"
NEXT_PUBLIC_API_URL=""
DEFAULT_DISCOUNT="10"
```

Generate a suitable NextAuth secret on PowerShell:

```powershell
[Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
```

### 3. Initialize the database

```bash
npm run db:generate
npm run db:push
npm run migrate-data
```

Alternatively, run the project setup script:

```bash
npm run setup
```

You can inspect records with Prisma Studio:

```bash
npm run db:studio
```

### 4. Start the web application

```bash
npm run dev
```

Open <http://localhost:3000>.

### 5. Start the ML service

In a second terminal:

```bash
cd ml-service
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python scripts/train_real_data.py
uvicorn api.main:app --reload --port 8000
```

The ML API will be available at <http://localhost:8000>, with interactive documentation at <http://localhost:8000/docs>.

## Default Accounts

The migration scripts create demo accounts. Change or remove these before publishing a production deployment.

| Role | Email | Password |
|---|---|---|
| Admin | `admin@muj.manipal.edu` | `admin123` |
| Student | `student@muj.manipal.edu` | `user123` |

Student accounts are normally expected to use a `@jaipur.manipal.edu` email address.

## Available Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create a production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run the configured Next.js lint task |
| `npm run db:generate` | Generate the Prisma client |
| `npm run db:push` | Synchronize the database schema |
| `npm run db:studio` | Open Prisma Studio |
| `npm run migrate-data` | Seed cars and demo users |
| `npm run setup` | Run the complete setup script |

## API Overview

### Next.js routes

- `POST /api/auth/register` — register a user
- `GET|POST /api/cars` — list or create cars
- `GET|PUT|DELETE /api/cars/[id]` — manage a car
- `GET|POST /api/bookings` — list or create bookings
- `GET|POST /api/discount` — read or update the discount
- `GET|POST /api/admin/*` — admin operations

### Recommendation routes

- `GET /health` — service health
- `GET /recommend/similar/{car_id}` — find similar vehicles
- `POST /recommend` — get personalized recommendations

Example recommendation request:

```json
{
  "user_id": "user-id",
  "car_id": "optional-current-car-id",
  "top_n": 5
}
```

## Production Deployment

### Web application

Deploy the repository to Vercel and configure:

```env
DATABASE_URL="postgresql://..."
NEXTAUTH_SECRET="a-production-secret"
NEXTAUTH_URL="https://your-domain"
NEXT_PUBLIC_ML_API_URL="https://your-ml-service"
DEFAULT_DISCOUNT="10"
```

Before deployment, create or update the production schema and seed data:

```bash
npm run db:generate
npm run db:push
npm run migrate-data
npm run build
```

### ML service

Deploy the `ml-service` directory as a Docker web service. The included Dockerfile installs dependencies and trains the models during the image build.

Set `FRONTEND_URL` to the deployed frontend origin, for example:

```env
FRONTEND_URL="https://your-domain"
PORT=8000
```

See `DEPLOYMENT.md` for a Vercel, Render, Neon, and Supabase-oriented deployment walkthrough.

## Database Notes

The Prisma schema uses a PostgreSQL database and defines:

- `User` — credentials, role, MUJ ID, and official-email state
- `Car` — vehicle details, category, pricing, availability, and owner
- `Booking` — rental period, quantity, discount, price, status, and customer
- `Role` — `user` or `admin`
- `BookingStatus` — `Pending`, `Accepted`, or `Cancelled`

## Security Checklist

- Replace all demo credentials before production use
- Store secrets only in environment variables
- Use a strong random `NEXTAUTH_SECRET`
- Restrict database access to trusted hosts
- Configure the ML service CORS origin explicitly
- Use HTTPS for both deployed services

## Troubleshooting

- **Database connection fails:** verify `DATABASE_URL`, network access, and Prisma schema synchronization.
- **Prisma client is missing:** run `npm run db:generate`.
- **ML recommendations do not load:** confirm the FastAPI server is running and `NEXT_PUBLIC_ML_API_URL` is correct.
- **CORS errors:** set `FRONTEND_URL` on the ML service to the exact frontend origin.
- **Login fails:** confirm the database account exists and student email domains match the configured policy.

## Additional Documentation

- `QUICK-START.md` — concise setup commands
- `README-BACKEND.md` — backend and API details
- `REGISTRATION-FEATURES.md` — registration behavior
- `DEPLOYMENT.md` — production deployment guide
- `ml-service/README.md` — recommendation-service documentation
