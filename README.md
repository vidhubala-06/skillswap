<div align="center">

# 🔄 SkillSwap

### A peer-to-peer platform where people trade skills instead of money.

Teach what you know. Learn what you want. Get matched, swap, and grow together.

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev)
[![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![MySQL](https://img.shields.io/badge/MySQL-Raw_SQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com)
[![Socket.io](https://img.shields.io/badge/Socket.io-Realtime-010101?logo=socket.io&logoColor=white)](https://socket.io)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Deployed on Vercel](https://img.shields.io/badge/Frontend-Vercel-000000?logo=vercel&logoColor=white)](https://vercel.com)

**[🌐 Live Demo](YOUR_VERCEL_LINK_HERE)** · **[📄 Database Design](docs/SkillSwap-Database-Design.md)** · **[📑 Page Specification](docs/SkillSwap-Page-Specification.md)**

</div>

---

## 📖 About

**SkillSwap** is a full-stack web application that connects people who want to learn with people who can teach, in exchange for teaching something back. A user lists the skills they can **teach** and the skills they want to **learn**, proves their expertise through an AI-generated quiz, and gets matched with people whose skills complement their own.

From the first match to the final video session, the whole swap lifecycle happens inside the app: request, accept, chat, schedule, meet, complete.

## ✨ Features

### 🔐 Authentication & Security
- Email/password signup with **email verification** and **password reset** flow
- **JWT authentication** stored in **httpOnly cookies** (not accessible to JavaScript)
- Hashed passwords with **bcrypt**; refresh tokens stored as **SHA-256 hashes**
- **Rate limiting** on login, signup, and verification-resend endpoints
- Role-based access control (user / admin) with protected routes on both client and server

### 🎯 Skill Verification
- **AI-generated quizzes** powered by **Google Gemini**: a 30-question bank per skill, with response validation and automatic retries
- Randomized question selection per attempt, with a passing score required to verify a skill
- Scheduled cleanup of abandoned quiz sessions

### 🤝 Matching & Swaps
- **Two-way matching**: finds users who teach what you want to learn *and* want to learn what you teach
- Full **swap request lifecycle**: send → accept / reject / cancel → schedule → complete
- Pending requests **auto-expire after 7 days**; inactive swaps are **automatically released**
- Post-swap **cooldown system** (0–365 days) so users control how soon they can be re-requested for the same skill

### 💬 Real-Time Communication
- **Live chat** between matched users using **Socket.io**
- **In-app notifications** pushed instantly over WebSockets
- Built-in **video meeting rooms** via **JaaS (Jitsi as a Service)** for each scheduled session
- **Email reminders** before scheduled sessions (via Resend)

### 🖼️ Community Project Feed
- Users can share portfolio projects with up to **5 images** (Cloudinary uploads)
- Public user profiles, with a **report** option on every project

### 🛡️ Admin & Moderation Panel
- Dashboard with platform overview
- User management and detailed user view
- **Report queue** with actions: dismiss, warn, temporary ban, permanent ban
- Skill catalog management and review of user-suggested skills
- Project feed moderation

### ⚙️ Background Jobs (node-cron)
| Job | Schedule | Purpose |
|---|---|---|
| Session reminders | Every 5 minutes | Notify users before upcoming sessions |
| Request expiry | Daily, 00:00 | Cancel pending requests older than 7 days |
| Stale swap release | Daily, 01:00 | Close swaps with prolonged inactivity |
| Quiz cleanup | Daily, 02:00 | Remove abandoned quiz sessions |

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite, React Router 7, Tailwind CSS 4, Axios, Socket.io Client |
| **Backend** | Node.js, Express 5, Socket.io, node-cron, Multer |
| **Database** | MySQL with raw SQL via `mysql2` (no ORM), UUID primary keys |
| **Auth** | JWT, httpOnly cookies, bcrypt |
| **Integrations** | Google Gemini API, Cloudinary, Resend, JaaS (Jitsi) |
| **Deployment** | Vercel (frontend), Render (backend), Aiven (MySQL) |

## 🏗️ Architecture

```mermaid
flowchart LR
    User(["👤 User<br/>Browser"])

    subgraph Vercel["☁️ Vercel · Frontend"]
        React["React 19 + Vite<br/>Tailwind CSS · React Router<br/>Axios · Socket.io Client"]
    end

    subgraph Render["⚙️ Render · Backend"]
        API["Express 5 REST API<br/>JWT httpOnly cookies<br/>Rate limiting · RBAC"]
        WS["Socket.io Server<br/>Live chat · Notifications"]
        CRON["node-cron Jobs<br/>Reminders · Request expiry<br/>Stale swaps · Quiz cleanup"]
    end

    DB[("🗄️ MySQL · Aiven<br/>Raw SQL via mysql2")]

    subgraph External["🔌 Third-Party Services"]
        Gemini["Google Gemini<br/>AI quiz questions"]
        Cloud["Cloudinary<br/>Image uploads"]
        Resend["Resend<br/>Transactional emails"]
        JaaS["JaaS (Jitsi)<br/>Video meetings"]
    end

    User --> React
    React -- "REST /api" --> API
    React <-- "WebSocket" --> WS
    API --> DB
    CRON --> DB
    CRON --> WS
    API --> Gemini
    API --> Cloud
    API --> Resend
    API --> JaaS
```

### 🔁 Swap Lifecycle

```mermaid
flowchart TD
    A["🔍 Find Match<br/>Two-way skill matching"] --> B["📨 Send Swap Request"]
    B --> C{"Recipient<br/>responds?"}
    C -- "Accepts" --> D["💬 Chat & Schedule Session"]
    C -- "Rejects / Cancelled" --> X["❌ Closed"]
    C -- "No reply in 7 days" --> X
    D --> E["🎥 Video Session via JaaS"]
    E --> F["✅ Mark Complete"]
    F --> G["⏳ Set Cooldown<br/>0 to 365 days"]
    D -. "Prolonged inactivity" .-> H["🔓 Auto-released"]
```

The backend follows a **modular structure**: every feature (auth, quiz, matching, swaps, chat, admin...) has its own `routes → controller → queries` layers, keeping business logic and SQL cleanly separated.

## 📁 Project Structure

```
skillswap/
├── client/                  # React frontend
│   └── src/
│       ├── components/      # Reusable UI (Navbar, modals, landing page sections)
│       ├── pages/           # Route-level pages (+ admin/ pages)
│       ├── context/         # Auth and navigation-lock context
│       └── hooks/           # useSocket, useScrollReveal, useCountUp
├── server/                  # Express backend
│   └── src/
│       ├── modules/         # auth, quiz, matching, swapRequests, chat, admin...
│       ├── jobs/            # Scheduled cron jobs
│       ├── middleware/      # Auth guard, rate limiters
│       ├── config/          # Gemini, Cloudinary, Resend, JaaS, Multer
│       ├── db/              # MySQL connection pool
│       └── socket.js        # Socket.io setup
└── docs/                    # Database design and page specification
```

## 🚀 Getting Started

### Prerequisites
- **Node.js** v18 or higher
- **MySQL** 8+ (local or hosted)
- API keys for: Google Gemini, Cloudinary, Resend, and JaaS

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/skillswap.git
cd skillswap
```

### 2. Set up the database
Create a MySQL database and run the table definitions from
[`docs/SkillSwap-Database-Design.md`](docs/SkillSwap-Database-Design.md).

### 3. Configure the backend
```bash
cd server
npm install
```
Create `server/.env`:
```env
NODE_ENV=development
PORT=5000
CLIENT_URL=http://localhost:5173

JWT_SECRET=your_long_random_secret

DB_HOST=localhost
DB_PORT=3306
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_NAME=skillswap

RESEND_API_KEY=your_resend_key
GEMINI_API_KEY=your_gemini_key

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_key
CLOUDINARY_API_SECRET=your_cloudinary_secret

JAAS_APP_ID=your_jaas_app_id
JAAS_API_KEY_ID=your_jaas_key_id
JAAS_PRIVATE_KEY=your_jaas_private_key
```
Start the server:
```bash
npm run dev
```
The API runs at `http://localhost:5000`. Health check: `GET /api/health`.

### 4. Configure the frontend
```bash
cd ../client
npm install
```
Create `client/.env`:
```env
VITE_API_URL=http://localhost:5000
```
Start the app:
```bash
npm run dev
```
Open **http://localhost:5173** 🎉

### 5. (Optional) Create an admin account
```bash
cd server
node src/seed-admin.js
```

## 🔌 API Overview

| Route prefix | Purpose |
|---|---|
| `/api/auth` | Signup, login, verification, password reset |
| `/api/profile` | Profile and dashboard data |
| `/api/skills` | Skill catalog and suggestions |
| `/api/quiz` | Quiz sessions, attempts, results |
| `/api/matches` | Two-way skill matching |
| `/api/swap-requests` | Swap lifecycle, scheduling, meeting rooms |
| `/api/skill-cooldowns` | Post-swap cooldown settings |
| `/api/chat` | Conversations and messages |
| `/api/notifications` | In-app notifications |
| `/api/feed` | Community project feed |
| `/api/reports` | User reporting |
| `/api/admin` | Moderation and management (admin only) |



## 👩‍💻 Author

**Vidhubala Gunasekaran Ananthan**
Final-year Computer Science & Engineering student, CIT Chennai

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)]([YOUR_LINKEDIN_URL](https://www.linkedin.com/in/vidhubala-gunasekaran-ananthan-63b7a3314/))
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?logo=github&logoColor=white)](https://github.com/vidhubala-06)

---

<div align="center">

⭐ If you like this project, consider giving it a star!

</div>