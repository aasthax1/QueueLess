# QueueLess 🚀
### Smart Real-Time Virtual Queue Management Platform

<p align="center">
  <strong>Skip the line. Track your turn. Save your time.</strong>
</p>

<p align="center">
  A full-stack virtual queue management system that enables customers to join queues digitally, track live positions and estimated waiting times, and receive real-time notifications while staff manage operations through dedicated dashboards.
</p>

---

## 📌 Overview

Waiting in long physical queues without knowing when your turn will arrive is frustrating for customers and difficult for service providers to manage.

**QueueLess** solves this problem by transforming traditional physical queues into intelligent digital queues.

Customers can join a service queue remotely, receive a unique daily token, monitor their live position, and get notified when their turn approaches. Staff can manage customer flow through a real-time dashboard, while administrators gain operational insights through analytics and performance metrics.

Designed for clinics, hospitals, banks, universities, government offices, and other service centres, QueueLess aims to make queue management faster, smarter, and more transparent.

## ✨ Key Features

### 👤 Customer Experience
- Secure registration, login, and logout.
- Browse available services and their current queue status.
- Join queues digitally and receive unique daily tokens.
- Track live queue position and people ahead.
- View dynamically calculated estimated waiting times.
- Receive real-time turn-approaching and called notifications.
- Cancel active tickets.
- Access previous tickets and visit history.
- Support for priority queues and appointment scheduling.

### 🧑‍💼 Staff Dashboard
- Role-protected staff access.
- View waiting, called, serving, and skipped tickets.
- Call the next customer.
- Start and complete service operations.
- Skip customers who do not arrive.
- Recall previously skipped tickets.
- Monitor active service counters.
- View live queue updates and grace-period countdowns.

### 📊 Admin Dashboard
- Create, update, and manage services.
- Open, close, activate, or deactivate queues.
- Configure service duration, queue capacity, and active counters.
- Create and manage staff accounts.
- Monitor queue performance and service activity.
- View tickets served, average waiting time, and no-show rates.
- Analyze hourly service throughput.
- Compare predicted and actual waiting times.
- Access AI-powered operational summaries.

### 📺 Public Display Board
- Dedicated display route for each service.
- Live currently-serving token information.
- Next-up customer tokens.
- Counter information.
- Real-time updates through Socket.IO.
- Full-screen layout suitable for TV displays and kiosks.

### ⚡ Real-Time Queue Management
- Live queue position and status updates.
- Automatic daily token generation.
- Dynamic ETA calculations using historical service durations.
- Automatic handling of customers who miss their turn.
- In-app and browser notifications.
- Notification deduplication.
- Real-time synchronization across customer and staff dashboards.

---

## 🏗️ System Architecture

QueueLess follows a modular full-stack architecture with React on the frontend, Node.js and Express on the backend, and PostgreSQL as the primary database.

```text
              CUSTOMER / STAFF / ADMIN
                         |
                         v
                React + TypeScript
                         |
              REST API + Socket.IO
                         |
                         v
              Node.js + Express API
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Auth       Queue Logic   Analytics
             |           |           |
             +-----------+-----------+
                         |
                         v
                    PostgreSQL
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Tickets    Audit Logs   Notifications

              Background Jobs
              ETA Calculations
              No-show Handling
```

### Architecture Principles

- REST APIs handle all data-changing operations.
- Socket.IO delivers real-time updates and notifications.
- PostgreSQL acts as the single source of truth.
- Database transactions protect critical queue operations.
- Role-based authorization protects restricted functionality.
- Shared TypeScript types and validation improve consistency across the application.

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| Styling | Tailwind CSS, Motion, Lucide Icons |
| Routing | React Router |
| Data Management | TanStack Query, Axios |
| Real-Time | Socket.IO Client, Socket.IO |
| Backend | Node.js, Express.js, TypeScript |
| Validation | Zod |
| Authentication | JWT, bcryptjs, HTTP-only cookies |
| Database | PostgreSQL 16 |
| Database Layer | Prisma schema, SQL migrations, PostgreSQL transactions |
| Charts | Recharts |
| AI Integration | Google Gemini via `@google/genai` |
| Background Jobs | node-cron |
| Security | Helmet, express-rate-limit |
| Logging | Pino |
| Testing | Vitest, Supertest, socket.io-client |
| Load Testing | Artillery, k6 |
| DevOps | Docker, Docker Compose |
| CI/CD | GitHub Actions |

---

## 🧠 Backend Engineering Highlights

QueueLess focuses on solving practical backend engineering challenges rather than simply implementing CRUD operations.

### 1. Atomic Daily Token Generation

Every customer receives a unique token for their selected service and queue date.

PostgreSQL atomic upserts ensure that simultaneous join requests cannot generate duplicate ticket numbers.

```sql
INSERT INTO daily_counters (service_id, queue_date, last_number)
VALUES ($1, $2, 1)
ON CONFLICT (service_id, queue_date)
DO UPDATE
SET last_number = daily_counters.last_number + 1
RETURNING last_number;
```

### 2. Concurrent Queue Processing

Multiple staff members may attempt to call the next customer simultaneously.

PostgreSQL row-level locking with `FOR UPDATE SKIP LOCKED` prevents two staff members from claiming the same waiting ticket.

### 3. Idempotent Queue Joining

Repeated join requests from the same customer do not create multiple active tickets for the same service.

Database constraints enforce this rule.

### 4. Dynamic ETA Calculation

Estimated waiting times are calculated using historical service durations.

The system uses a rolling average of recently completed tickets, with a configured default duration as a fallback.

ETA accuracy can be evaluated using Mean Absolute Error (MAE), comparing predicted and actual waiting times.

### 5. Automatic No-Show Handling

Background jobs periodically check called tickets.

Customers who do not arrive within the configured grace period can automatically be marked as skipped, allowing the queue to progress.

### 6. Real-Time Event Management

Socket.IO broadcasts queue and ticket updates after successful database transactions.

REST APIs remain responsible for mutations, while Socket.IO provides real-time synchronization.

---

## 🗄️ Database Design

The application uses PostgreSQL with relational constraints, indexes, transactions, and JSONB metadata.

| Table | Purpose |
|---|---|
| `businesses` | Business and timezone information |
| `users` | Customer, staff, and admin accounts |
| `services` | Service configuration and queue settings |
| `daily_counters` | Daily token-number generation |
| `tickets` | Queue tickets and their lifecycle |
| `ticket_events` | Ticket activity and audit history |
| `notifications_sent` | Notification deduplication |

The database uses appropriate foreign keys, unique constraints, and indexes to maintain data integrity.

Queue dates are calculated using the business timezone, initially configured for `Asia/Kolkata`.

---

## 📂 Project Structure

```text
QueueLess/
│
├── prisma/
│   ├── schema.prisma
│   └── migrations/
│
├── src/
│   ├── shared/
│   │
│   ├── server/
│   │   ├── app.ts
│   │   ├── routes/
│   │   ├── db/
│   │   ├── realtime/
│   │   ├── jobs/
│   │   ├── services/
│   │   └── utils/
│   │
│   └── client/
│       ├── pages/
│       ├── components/
│       ├── context/
│       └── lib/
│
├── tests/
│   ├── unit/
│   └── integration/
│
├── load-tests/
│
├── Dockerfile
├── docker-compose.yml
├── server.ts
├── README.md
└── .github/
    └── workflows/
        └── ci.yml
```

---

## 🖥️ Application Screenshots

Add actual application screenshots to `docs/screenshots/` and update the image paths below.

| Customer Dashboard | Live Queue Tracking |
|---|---|
| ![Customer Dashboard](docs/screenshots/customer-dashboard.png) | ![Live Queue](docs/screenshots/live-queue.png) |

| Staff Dashboard | Admin Analytics |
|---|---|
| ![Staff Dashboard](docs/screenshots/staff-dashboard.png) | ![Admin Dashboard](docs/screenshots/admin-dashboard.png) |

| Public Display Board |
|---|
| ![Display Board](docs/screenshots/display-board.png) |

---

## ⚙️ Getting Started

### Prerequisites

- Node.js 22 or later
- npm
- PostgreSQL 16 (or Docker)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/aasthax1/QueueLess.git
cd QueueLess
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file using `.env.example` as a reference.

```env
PORT=3000
NODE_ENV=development

DATABASE_URL=your_postgresql_connection_string

JWT_SECRET=your_secure_jwt_secret

APP_URL=http://localhost:3000

GEMINI_API_KEY=your_gemini_api_key

ADMIN_BOOTSTRAP_PASSCODE=your_admin_passcode

REDIS_URL=your_redis_connection_string
```

Optional integrations should only be configured when their corresponding features are enabled.

### 4. Apply database migrations

For PostgreSQL:

```bash
psql "$DATABASE_URL" -f prisma/migrations/20261203000000_init/migration.sql
```

### 5. Start the development server

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

Visit `/auth` to access the authentication flow and initial administrator registration.

---

## 🐳 Docker Deployment

QueueLess includes Docker configuration for containerized deployment.

Start the application and its configured services:

```bash
docker compose up -d --build
```

The application is served on port `3000`.

Configure required secrets and environment variables before starting the production deployment.

---

## 🧪 Testing

Automated testing is used to verify application functionality, database behavior, and real-time communication.

Run the available checks:

```bash
# Type checking / linting
npm run lint

# Unit and integration tests
npm test

# Production build
npm run build
```

### Load Testing

**k6 – HTTP performance testing**

```bash
k6 run load-tests/k6-api.js
```

**Artillery – Socket.IO load testing**

```bash
npx artillery run load-tests/artillery-sockets.yml
```

Important scenarios include:

- Simultaneous queue joins.
- Duplicate ticket prevention.
- Concurrent staff call-next operations.
- Role-based access control.
- Ticket lifecycle validation.
- Real-time event delivery.
- API latency and error rates.

Performance results should be recorded from actual test executions.

---

## ☁️ Deployment

QueueLess can be deployed using:

**Application hosting**
- Render
- Railway
- Fly.io

**Managed PostgreSQL**
- Neon
- Supabase
- Railway PostgreSQL

The production deployment uses environment-based configuration, database migrations, and a production build.

Configure the health-check endpoint as:

```text
/api/health
```

GitHub Actions provides automated checks for code quality, database migrations, tests, and builds.

---

## 🔮 Future Enhancements

Potential improvements include:

- Redis-based Socket.IO scaling.
- Advanced multi-counter management.
- Appointment scheduling and slot management.
- Priority queue configuration.
- Web Push notifications.
- SMS and WhatsApp integrations.
- Advanced operational analytics.
- AI-powered service optimization.
- Multi-business onboarding and management.

---

## 🎯 Project Goals

QueueLess demonstrates practical experience in:

- Full-stack application development.
- REST API design and implementation.
- Authentication and role-based authorization.
- Relational database design.
- PostgreSQL transactions and concurrency control.
- Real-time communication using Socket.IO.
- Background job processing.
- Data-driven ETA calculations.
- Automated testing and load testing.
- Docker-based deployment and CI/CD.

---

## 👩‍💻 Author

**Aastha Das**

GitHub: [@aasthax1](https://github.com/aasthax1)

---

## 📄 License

Add an open-source license such as MIT by including a `LICENSE` file in the repository.

---

<p align="center">
  <strong>QueueLess — Making every wait smarter. 🚀</strong>
</p>
