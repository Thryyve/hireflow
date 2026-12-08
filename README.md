# HireFlow

> A full-stack applicant tracking and job board platform built with the MERN stack — enabling companies to manage hiring pipelines and candidates to discover and track opportunities in real time.

[![License: ISC](https://img.shields.io/badge/License-ISC-blue?style=flat-square)](./LICENSE)
[![React](https://img.shields.io/badge/React-19.2-61dafb?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![Express](https://img.shields.io/badge/Express-4.18-000000?style=flat-square&logo=express)](https://expressjs.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47a248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38bdf8?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)

**Live Demo:** [job-portal-six-opal.vercel.app](https://job-portal-six-opal.vercel.app)  
**Backend API:** [job-portal-backend-iewu.onrender.com](https://job-portal-backend-iewu.onrender.com)

---

## Table of Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Architecture & Data Flow](#architecture--data-flow)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)
- [Engineering Trade-offs & Roadmap](#engineering-trade-offs--roadmap)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Overview

HireFlow connects companies and job seekers through role-segregated portals backed by a RESTful API:

- **Companies (`CompanyDashboard`)** can publish job listings with structured requirements, inspect applicant pools per role, and advance candidates across a four-stage ATS workflow (`applied` → `reviewed` → `shortlisted` → `rejected`).
- **Candidates (`CandidateDashboard`)** can browse active openings, filter by title or location, apply with duplicate-submission protection, and monitor real-time status updates from a single view.
- **Security & Session Integrity:** Stateless JWT authentication (`7d` expiry) paired with server-side `protect` and `requireRole` middleware ensures companies can only modify their own job postings and applicant statuses.

---

## Screenshots

| Company Dashboard | Candidate Dashboard |
| :---: | :---: |
| ![Company Dashboard](./docs/company-demo.png) | ![Candidate Dashboard](./docs/candidate-demo.png) |

---

## Key Features

- **Role-Based Access Control (RBAC):** Separate `company` and `candidate` workflows enforced both in React conditional rendering (`App.js`) and Express route guards (`authMiddleware.js`).
- **Session Hydration & Validation:** On page reload, `AuthContext` validates cached tokens against `GET /api/auth/me`, automatically clearing expired/invalid `401` sessions while gracefully tolerating transient network failures.
- **Company ATS Pipeline Management:** Create and delete job postings, expand applicant lists per job, and update application statuses with ownership verification (`job.company === req.user.userId`).
- **Candidate Job Discovery & Tracking:** Instant client-side search across job titles and locations, one-click applications with duplicate prevention, and live status badges.
- **Strict Environment & CORS Guards:** Backend explicitly fails fast in production if `CLIENT_URL` is missing, locking cross-origin requests to the deployed frontend origin.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19.2, React Context API, Tailwind CSS 3.4, PostCSS |
| **Backend** | Node.js, Express 4.18, Mongoose 9.6 |
| **Authentication** | JSON Web Tokens (`jsonwebtoken`), `bcryptjs` |
| **Database** | MongoDB Atlas |
| **Hosting** | Vercel (Frontend), Render (Backend) |

---

## Architecture & Data Flow

```text
┌─────────────────────┐         HTTPS / JSON          ┌──────────────────────────┐
│   React SPA Client  │ ────────────────────────────▶ │   Express REST API       │
│  (AuthContext + UI) │   Authorization: Bearer JWT   │  (protect + requireRole) │
└─────────────────────┘ ◀──────────────────────────── └──────────────────────────┘
                                                                   │
                                                                   ▼
                                                      ┌──────────────────────────┐
                                                      │      MongoDB Atlas       │
                                                      │  Users · Jobs · Apps     │
                                                      └──────────────────────────┘
```

### Schema Relationships

- **`User`:** Stores `name`, unique `email`, `bcrypt`-hashed `password`, and `role` (`company` | `candidate`).
- **`Job`:** References `company` (`ObjectId` → `User`), storing `title`, `description`, `location`, `salary`, `requirements` (`[String]`), and `jobType` (`full-time` | `part-time` | `internship`).
- **`Application`:** Junction model referencing both `job` (`ObjectId` → `Job`) and `candidate` (`ObjectId` → `User`), tracking `coverLetter` and pipeline `status` (`applied` | `reviewed` | `shortlisted` | `rejected`).

---

## Project Structure

```text
hireflow/
├── client/                          # React frontend (Create React App + Tailwind)
│   ├── public/
│   │   └── index.html
│   └── src/
│       ├── api.js                   # Centralized REACT_APP_API_URL resolver
│       ├── App.js                   # Top-level navigation & role-based view routing
│       ├── context/
│       │   └── AuthContext.js       # Persistent JWT state & /api/auth/me validation
│       └── pages/
│           ├── Login.js             # User authentication form
│           ├── Register.js          # Account creation with role selector
│           ├── CompanyDashboard.js  # Job creation, deletion & applicant ATS controls
│           └── CandidateDashboard.js# Job search, apply actions & status tracker
├── server/                          # Express REST API
│   ├── config/
│   │   └── db.js                    # Mongoose connection handler
│   ├── controllers/
│   │   ├── authController.js        # Register, login, and current-user profile
│   │   ├── jobController.js         # CRUD operations & ownership checks for jobs
│   │   └── applicationController.js # Duplicate-safe apply & ATS status transitions
│   ├── middleware/
│   │   └── authMiddleware.js        # JWT verification & role authorization
│   ├── models/
│   │   ├── User.js
│   │   ├── Job.js
│   │   └── Application.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── jobRoutes.js
│   │   └── applicationRoutes.js
│   └── index.js                     # Express initialization, CORS & route mounting
└── LICENSE
```

---

## Getting Started

### Prerequisites

- **Node.js** `v20.x` or higher
- **npm** `v9.x` or higher
- **MongoDB** (Local instance or [MongoDB Atlas](https://www.mongodb.com/atlas) URI)

### 1. Clone the Repository

```bash
git clone https://github.com/Thryyve/hireflow.git
cd hireflow
```

### 2. Configure & Run the Backend

```bash
cd server
npm install
cp .env.example .env
```

Update `server/.env` with your credentials:

```env
MONGO_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/hireflow
JWT_SECRET=your_super_secret_jwt_key
PORT=8000
CLIENT_URL=http://localhost:3000
```

Start the development server:

```bash
npm run dev
```

### 3. Configure & Run the Frontend

Open a separate terminal:

```bash
cd client
npm install
cp .env.example .env
```

Update `client/.env`:

```env
REACT_APP_API_URL=http://localhost:8000
```

Start the React development server:

```bash
npm start
```

The app will run at `http://localhost:3000` and communicate with the API at `http://localhost:8000`.

### Environment Variables Reference

| Variable | Location | Required | Description |
| :--- | :--- | :---: | :--- |
| `MONGO_URI` | `server/.env` | Yes | MongoDB connection string |
| `JWT_SECRET` | `server/.env` | Yes | Secret key used to sign and verify JWTs |
| `PORT` | `server/.env` | No | API server port (defaults to `8000`) |
| `CLIENT_URL` | `server/.env` | Yes (Prod) | Allowed origin for CORS requests |
| `REACT_APP_API_URL` | `client/.env` | Yes (Prod) | Base URL of the backend API |

---

## API Reference

Protected endpoints require the header: `Authorization: Bearer <token>`.

### Authentication (`/api/auth`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/auth/register` | Public | Register a new `company` or `candidate` account |
| `POST` | `/api/auth/login` | Public | Authenticate credentials and return JWT + user profile |
| `GET` | `/api/auth/me` | Any Role | Retrieve authenticated user profile |

<details>
<summary><strong>Sample Payload — POST /api/auth/login</strong></summary>

**Request**
```json
{
  "email": "recruiter@acme.com",
  "password": "securePassword123"
}
```

**Response (`200 OK`)**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "665f1a2b3c4d5e6f7a8b9c0d",
    "name": "Acme Corp",
    "email": "recruiter@acme.com",
    "role": "company"
  }
}
```
</details>

### Jobs (`/api/jobs`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/jobs` | Public | Fetch all job listings populated with company `name` & `email` |
| `POST` | `/api/jobs/post` | `company` | Create a new job posting |
| `GET` | `/api/jobs/company` | `company` | List jobs created by the authenticated company |
| `DELETE` | `/api/jobs/:id` | `company` | Delete a job owned by the authenticated company |

### Applications (`/api/applications`)

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/applications/:id/apply` | `candidate` | Submit an application to job `:id` (blocks duplicates) |
| `GET` | `/api/applications/my-applications` | `candidate` | List all applications submitted by the current candidate |
| `GET` | `/api/applications/job/:id` | `company` | Retrieve all applicants for job `:id` (owner only) |
| `PUT` | `/api/applications/:id/status` | `company` | Update application `:id` status (`applied`, `reviewed`, `shortlisted`, `rejected`) |

---

## Engineering Trade-offs & Roadmap

- **Database-Level Uniqueness:** Duplicate applications are currently prevented via a controller query (`Application.findOne({ job, candidate })`). Adding a compound unique index (`{ job: 1, candidate: 1 }, { unique: true }`) in Mongoose will guarantee race-condition safety under concurrent requests.
- **Token Storage Strategy:** JWTs are currently stored in `localStorage` via `AuthContext` for straightforward cross-domain deployment between Vercel and Render. Migrating to `HttpOnly`, `SameSite=None; Secure` cookies would further harden against XSS.
- **Server-Side Search & Pagination:** Job filtering currently executes client-side in `CandidateDashboard`. Moving search queries and cursor/offset pagination to `GET /api/jobs` will keep response payloads fast as job volume scales.
- **Automated Test Suite:** End-to-end API integration tests (Supertest + MongoDB Memory Server) and React Testing Library component tests are planned next.

---

## Deployment

### Frontend (Vercel)
1. Import the repository into Vercel and set the **Root Directory** to `client`.
2. Configure `REACT_APP_API_URL` to point to your deployed backend URL.

### Backend (Render)
1. Create a new **Web Service** in Render with the **Root Directory** set to `server`.
2. Set the start command to `npm start` and configure `MONGO_URI`, `JWT_SECRET`, `PORT`, and `CLIENT_URL`.

---

## Contributing

Contributions are welcome! To propose a change:

1. Fork the repository and create a feature branch (`git checkout -b feat/your-feature`).
2. Commit your changes using clear, descriptive messages.
3. Open a Pull Request detailing the motivation and testing steps.

---

## License

This project is licensed under the **ISC License** — see the [LICENSE](./LICENSE) file for details.

---

## Author

**Aayam Sinha**  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/aayam-sinha/)
[![Email](https://img.shields.io/badge/Email-Contact-ea4335?style=flat-square&logo=gmail)](mailto:sinhaaayam12@email.com)