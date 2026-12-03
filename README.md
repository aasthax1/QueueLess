QueueLess — Smart Virtual Queue Management Platform
QueueLess is a full-stack virtual queue management platform that lets customers join physical service lines digitally from their smartphones, track their live queue position and estimated waiting time in real time, and receive timely alerts when their turn approaches.
Built for clinics, hospitals, banks, universities, government offices, and multi-counter service centres, QueueLess eliminates crowded waiting rooms, missed customer calls, and blind wait-time guesses while giving staff and administrators live operational control.
Problems Solved
Long physical lines & crowded waiting rooms: Customers claim a digital daily token (e.g., A-001) remotely and arrive just in time.
Wait-time uncertainty: Real-time queue position, people-ahead count, and rolling-average ETA calculations keep visitors informed.
Manual calling & missed turns: One-click staff calling, automatic grace-period countdowns, skip/recall workflows, and live TV display boards prevent bottlenecks.
Fragmented communication: Turn-approaching (≤ 3 ahead) and called notifications via in-app alerts, browser notifications, and configurable SMS/WhatsApp channels.
Zero performance visibility: Built-in analytics track hourly throughput, no-show rates, ETA prediction accuracy (MAE), and Gemini-powered operational summaries.
Screenshots
Add your screenshots inside a docs/screenshots/ folder (or replace the image paths below with your uploaded GitHub image URLs).
1. Customer Service Directory & Live Queue Status
![Image](docs/screenshots/home-services.png)
2. Customer Live Queue Pass & Notifications
![Image](docs/screenshots/my-tickets.png)
3. Staff Counter Desk
![Image](docs/screenshots/staff-desk.png)
4. Admin Analytics, AI Summary & Service Management
![Image](docs/screenshots/admin-console.png)
5. Public TV Display Board
![Image](docs/screenshots/display-board.png)
Core Features
Customer Experience
Secure registration, sign-in, and sign-out (JWT in HTTP-only cookies).
Browse active services with descriptions, counter availability, waiting counts, and live estimated wait times.
Join an open queue digitally (Standard or Priority tier) or schedule a future visit slot.
Receive an atomic daily token (e.g., A-001, reset daily in Asia/Kolkata timezone).
Track live position, number of people ahead, and dynamic ETA over Socket.IO.
Receive turn-approaching (≤ 3 ahead) and called notifications (in-app toasts, browser notifications, plus saved SMS/WhatsApp delivery preferences).
Cancel active passes and view complete visit history.
Staff Counter Desk
Role-protected login with assigned service selection.
Open or pause individual service counters.
View waiting queue, called tokens awaiting arrival (with live grace-period countdown), currently serving tokens (with live elapsed timer), and recently skipped tokens.
Atomic Call Next Customer (SELECT ... FOR UPDATE SKIP LOCKED in PostgreSQL), Start Service, Complete Service, Skip, and Recall.
Admin Console & Analytics
Full-service CRUD: create services, edit configuration (name, category, description, average duration, active counters, max capacity, grace period, priority/appointment toggles), and open/close or activate/deactivate queues.
Manage staff accounts, service assignments, and active status.
Live Recharts visualizations for hourly throughput (Joined, Completed, Skipped) and ETA Prediction vs. Actual Wait comparison.
KPI telemetry: Served Today, Total Served, Average Wait, Average Service Duration, No-Show %, and ETA Mean Absolute Error (MAE).
AI Operational Summary powered by the @google/genai SDK to surface bottlenecks, staffing balance, and actionable recommendations.
Public Display Board
Dedicated full-screen TV/kiosk board (/board/:serviceId) displaying Now Calling tokens, assigned counter labels, and Next Up waiting tokens in real time.
Tech Stack
Layer	Technologies
Frontend	React 19, TypeScript, Vite, Tailwind CSS, React Router, TanStack Query, Axios, Socket.IO Client, Recharts, Lucide Icons, Motion
Backend	Node.js, Express.js, TypeScript, Socket.IO, Zod, JWT (jsonwebtoken), bcryptjs, Helmet, express-rate-limit, Pino, node-cron, @google/genai
Database	PostgreSQL 16 (pg with transactions & row-level locking), Prisma schema & SQL migrations, JSONB metadata, automatic transactional local store fallback when DATABASE_URL is unset
Testing & Load	Vitest, Supertest, socket.io-client, Artillery (WebSockets), k6 (HTTP load)
DevOps & CI	Docker, Docker Compose (PostgreSQL 16 + Redis 7 + App), GitHub Actions CI
Project Structure
Text
├── server.ts                        # Express + Socket.IO + Vite/dist entrypoint
├── prisma/
│   ├── schema.prisma                # PostgreSQL data model
│   └── migrations/                  # Initial SQL migration (20261203000000_init)
├── src/
│   ├── shared/                      # Shared TypeScript types & domain enums
│   ├── server/
│   │   ├── app.ts                   # Express middleware, Helmet, rate limiting, routes
│   │   ├── routes/                  # auth, queue, staff, admin REST endpoints
│   │   ├── db/                      # PostgresRepository & LocalRepository
│   │   ├── realtime/                # Socket.IO rooms & event emitters
│   │   ├── jobs/                    # Cron jobs (grace expiry, appointment promotion)
│   │   ├── services/                # Notification & reminder services
│   │   └── utils/                   # ETA engine & timezone helpers
│   └── client/
│       ├── pages/                   # Services, MyTickets, StaffDashboard, AdminDashboard, Board, Auth
│       ├── components/              # TopNav, ToastShelf
│       ├── context/                 # AuthContext, SocketContext
│       └── lib/                     # Axios client & category color palettes
├── tests/
│   ├── unit/                        # ETA & timezone unit tests
│   └── integration/                 # API, RBAC, concurrency & Socket.IO tests
├── load-tests/                      # Artillery & k6 load test scripts
├── Dockerfile
├── docker-compose.yml
└── .github/workflows/ci.yml         # Automated typecheck, Postgres migration, test & build
Getting Started (Local Development)
Prerequisites
Node.js 22+
PostgreSQL 16 (optional for quick local preview — if DATABASE_URL is omitted, QueueLess automatically uses a transactional local store)
1. Clone & Install
Bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
npm install
2. Configure Environment
Copy .env.example to .env and fill in your values:
Bash
cp .env.example .env
Variable	Required	Description
PORT	No	Server port (defaults to 3000)
DATABASE_URL	Prod	PostgreSQL 16 connection string
JWT_SECRET	Prod	Strong secret (32+ chars) for signing auth cookies
GEMINI_API_KEY	Optional	Enables Admin AI Operational Summaries
APP_URL	Optional	Public origin URL for production deployment
ADMIN_BOOTSTRAP_PASSCODE	Optional	Protects initial administrator registration
REDIS_URL	Optional	Redis connection for Socket.IO horizontal scaling
TWILIO_* / VAPID_*	Optional	External SMS, WhatsApp, and Web Push credentials
3. Apply Database Schema (if using PostgreSQL)
Bash
psql "$DATABASE_URL" -f prisma/migrations/20261203000000_init/migration.sql
4. Run the Development Server
Bash
npm run dev
Open http://localhost:3000. Visit /auth on first launch to register the initial Admin account.
Docker & Self-Hosting
Run PostgreSQL 16, Redis 7, and the production QueueLess server together:
Bash
export JWT_SECRET="replace-with-a-strong-32-character-secret"
export GEMINI_API_KEY="your-gemini-api-key"
docker compose up -d --build
The PostgreSQL container automatically runs prisma/migrations/20261203000000_init/migration.sql on first initialization, and the app serves the built SPA and API on port 3000.
Testing & Verification
Bash
# Type check
npm run lint

# Run unit & API/Socket.IO integration tests
npm test

# Production build
npm run build
Load tests are available in load-tests/:
k6 HTTP load test: k6 run load-tests/k6-api.js
Artillery WebSocket test: npx artillery run load-tests/artillery-sockets.yml
Production Deployment (Render / Railway / Fly.io + Neon / Supabase)
Provision a PostgreSQL 16 database (e.g., Neon or Supabase) and execute prisma/migrations/20261203000000_init/migration.sql.
Deploy the repository to Render, Railway, or Fly.io using either:
Build: npm install && npm run build and Start: npm start
Or the included Dockerfile.
Set NODE_ENV=production, DATABASE_URL, JWT_SECRET, APP_URL, and GEMINI_API_KEY.
Point the platform health check to /api/health.
Open /auth after deployment to claim the initial Admin account.
License
Specify your preferred open-source license (such as MIT) in a LICENSE file before publishing.
