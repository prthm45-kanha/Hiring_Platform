# 🚀 Pick Your Hire — Full-Stack Hiring & Referral Platform

[![React](https://img.shields.io/badge/React-19.x-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7.x-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-5.x-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_8-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![ImageKit](https://img.shields.io/badge/Cloud_Storage-ImageKit-0055FF)](https://imagekit.io/)
[![License](https://img.shields.io/badge/License-ISC-blue.svg)](LICENSE)

**Pick Your Hire** is a modern, end-to-end employee referral and talent acquisition platform built with the MERN stack. It streamlines the recruitment lifecycle by connecting **Referrers**, **Job Seekers / Candidates**, **Recruiters**, and **Admins** into a single cohesive, role-driven ecosystem.

---

## 📑 Table of Contents

- [Overview & Workflow](#-overview--workflow)
- [Key Features by Role](#-key-features-by-role)
- [Tech Stack](#-tech-stack)
- [System Architecture](#-system-architecture)
- [Project Directory Structure](#-project-directory-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [1. Clone Repository](#1-clone-repository)
  - [2. Backend Setup](#2-backend-setup)
  - [3. Frontend Setup](#3-frontend-setup)
- [Environment Variables](#-environment-variables)
- [API Reference](#-api-reference)
  - [Authentication Endpoints](#authentication-api-auth)
  - [Referral Endpoints](#referral-api-referral)
  - [Recruiter Action Endpoints](#recruiter-decisions-api-recruiter)
- [Database Models](#-database-models)
- [Deployment](#-deployment)
- [Contributing & License](#-contributing--license)

---

## 🔄 Overview & Workflow

Traditional referral systems suffer from dropped handoffs, outdated status feedback, and lost resumes. **Pick Your Hire** eliminates friction through an automated verification pipeline:

```mermaid
sequenceDiagram
    autonumber
    actor Referrer as 👥 Referrer
    participant System as ⚙️ Backend & DB
    participant Mail as ✉️ Nodemailer Service
    actor Candidate as 🎓 Candidate (Seeker)
    actor Recruiter as 💼 Recruiter

    Referrer->>System: Submit referral with candidate details & PDF resume
    System->>System: Check duplicates & upload resume to ImageKit
    System->>Mail: Generate secure token & send invite email
    Mail-->>Candidate: Verification / Registration link
    Candidate->>System: Verify token, complete skills & update experience
    System->>System: Mark referral status as "verified"
    Recruiter->>System: Filter candidates by skill & min experience
    Recruiter->>System: Submit review decision (Shortlist / Reject / Hold) + Notes
    Candidate->>System: Track real-time status in Seeker Dashboard
```

---

## ✨ Key Features by Role

### 1. 👥 Referrers
- **Candidate Submission**: Add candidate details (name, email, contact, current company, experience, LinkedIn profile, and resume upload).
- **Automated Cloud Storage**: PDF resumes are processed with Multer and securely stored on ImageKit with cloud URL generation.
- **Duplicate Prevention**: Safeguards prevent duplicate referrals matching existing email or phone records.
- **Referral Tracker**: View all submitted candidates and monitor verification and recruitment progression.

### 2. 🎓 Candidates (Job Seekers)
- **Token-Secured Invitations**: One-click verification and onboarding emails with 24-hour expiring tokens.
- **Profile Completion**: Add core skills, current company, experience level, and optionally re-upload/update resumes.
- **Seeker Dashboard**: Live tracker showing who referred them, submission dates, resume access, and current status (`pending`, `verified`, `shortlisted`, `rejected`, `hold`).

### 3. 💼 Recruiters
- **Verified Candidate Pipeline**: View candidates who have confirmed their details.
- **Dynamic Skill & Experience Filtering**: Query candidates by specific tech stacks and minimum years of experience.
- **Decisive Action Center**: Shortlist, reject, or put candidates on hold with personalized feedback notes.
- **My Actions Tracker**: History of past candidate reviews and decisions.

### 4. 🔐 Authentication & Security
- **Dual Authentication**: Standard Email/Password login + Passwordless One-Time Password (OTP) verification via email.
- **JWT Authorization**: Stateless JSON Web Tokens sent via `Authorization: Bearer <token>` headers.
- **Password Security**: Strong hashing with `bcryptjs`.
- **Role-Based Access Control (RBAC)**: Enforced via Express middlewares (`protect`, `recruiterOnly`) and client route guards.

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: [React 19](https://react.dev/)
- **Build Tool**: [Vite 7](https://vitejs.dev/)
- **Routing**: [React Router v7](https://reactrouter.com/)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/)
- **HTTP Client**: [Axios](https://axios-http.com/) with request interceptors for automated JWT injection
- **Notifications**: [React Toastify](https://fkhadra.github.io/react-toastify/) & [React Hot Toast](https://react-hot-toast.com/)

### Backend
- **Runtime**: [Node.js](https://nodejs.org/) (ES Modules)
- **Framework**: [Express 5](https://expressjs.com/)
- **Database**: [MongoDB](https://www.mongodb.com/) with [Mongoose 8](https://mongoosejs.com/) ODM
- **File Uploads**: [Multer](https://github.com/expressjs/multer) & [ImageKit Node SDK](https://imagekit.io/)
- **Mailing Service**: [Nodemailer](https://nodemailer.com/) (Gmail SMTP integration)
- **Security**: [JSON Web Token (JWT)](https://jwt.io/), [bcryptjs](https://github.com/dcodeIO/bcrypt.js), [CORS](https://github.com/expressjs/cors)

---

## 🏛️ System Architecture

```
├── client/                      # React Frontend (Vite + Tailwind v4)
│   ├── src/
│   │   ├── assets/              # Icons, logos, and UI assets
│   │   ├── components/          # Reusable UI components & dialogs
│   │   │   ├── Recruiter/       # Recruiter table components
│   │   │   ├── Referrer/        # Referrer table components
│   │   │   └── Seeker/          # Seeker application components
│   │   ├── context/             # AppContext (global state, auth & API actions)
│   │   └── pages/               # Main route views
│   │       ├── Admin/           # Admin views
│   │       ├── Recruiter/       # Recruiter dashboard, candidate filtering & decisions
│   │       ├── Referrer/        # Referral submission & tracking
│   │       └── Seeker/          # Onboarding, profile completion & status dashboard
│   ├── index.html
│   └── vite.config.js
│
├── server/                      # Express Backend REST API
│   ├── configs/                 # DB (Mongoose) & ImageKit initialization
│   ├── controllers/             # Business logic (Auth, Referral, Recruiter Decision)
│   ├── middlewares/             # JWT auth & role protection, Multer upload
│   ├── models/                  # Mongoose Schemas (User, Referral, RecruiterAction)
│   ├── routes/                  # Express route routers
│   ├── services/                # Nodemailer email services (OTP & referral invitations)
│   ├── utils/                   # Token generators & helpers
│   └── server.js                # App entry point
```

---

## 🚀 Getting Started

### Prerequisites

Ensure you have installed:
- [Node.js](https://nodejs.org/) (v18.x or later recommended)
- [MongoDB](https://www.mongodb.com/) (Local instance or MongoDB Atlas cluster URI)
- [ImageKit](https://imagekit.io/) Account (Free tier available)
- Gmail account with an [App Password](https://support.google.com/accounts/answer/185833) (or SMTP server)

---

### 1. Clone Repository

```bash
git clone https://github.com/prthm45-kanha/Hiring_Platform.git
cd Hiring_Platform
```

---

### 2. Backend Setup

1. Navigate to the server directory:
   ```bash
   cd server
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create your `.env` configuration file:
   ```bash
   cp .env.example .env
   ```

4. Populate the `.env` variables with your credentials (see [Environment Variables](#backend-serverenv) below).

5. Start the development server:
   ```bash
   npm start
   ```
   *The backend will boot up on `http://localhost:5000`.*

---

### 3. Frontend Setup

1. Open a new terminal and navigate to the client directory:
   ```bash
   cd client
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create your `.env` configuration file:
   ```bash
   cp .env.example .env
   ```

4. Verify that `VITE_BACKEND_URL` points to your backend instance:
   ```env
   VITE_BACKEND_URL=http://localhost:5000
   ```

5. Start the Vite development server:
   ```bash
   npm run dev
   ```
   *The client app will launch at `http://localhost:5173`.*

---

## 🔑 Environment Variables

### Backend (`server/.env`)

| Variable | Description | Example |
| :--- | :--- | :--- |
| `PORT` | Port for Express server | `5000` |
| `MONGODB_URI` | MongoDB connection string | `mongodb+srv://user:pass@cluster.mongodb.net/hiring` |
| `JWT_SECRET` | Secret key for signing JWT tokens | `supersecretjwtkey123` |
| `IMAGEKIT_PUBLIC_KEY` | Public key from ImageKit dashboard | `public_xxxxxxxxxxx` |
| `IMAGEKIT_PRIVATE_KEY`| Private key from ImageKit dashboard | `private_xxxxxxxxxx` |
| `IMAGEKIT_URL_ENDPOINT`| ImageKit endpoint URL | `https://ik.imagekit.io/your_id` |
| `EMAIL_USER` | Email address used for sending mail | `your_email@gmail.com` |
| `EMAIL_PASS` | Gmail App Password (16 characters) | `abcd efgh ijkl mnop` |
| `FRONTEND_URL` | Frontend URL for email verification links | `http://localhost:5173` |

### Frontend (`client/.env`)

| Variable | Description | Example |
| :--- | :--- | :--- |
| `VITE_BACKEND_URL` | Base URL of the backend API | `http://localhost:5000` |

---

## 📡 API Reference

### Authentication (`/api/auth`)

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/signup` | Register a new user (`name`, `email`, `password`, `role`, optional `token`) | No |
| `POST` | `/api/auth/login` | Authenticate existing user with email and password | No |
| `POST` | `/api/auth/send-otp` | Generate and send a 6-digit login OTP to email | No |
| `POST` | `/api/auth/verify-otp` | Verify OTP code and receive JWT session token | No |

---

### Referral (`/api/referral`)

| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/referral/submitReferal` | Submit candidate with resume file (multipart/form-data) | Bearer Token (Referrer) |
| `GET` | `/api/referral/all` | List all referrals | Bearer Token |
| `GET` | `/api/referral/verify/:token` | Validate candidate verification token from email | Public |
| `GET` | `/api/referral/details/:token` | Fetch referral info for onboarding completion | Public |
| `POST` | `/api/referral/complete/:token`| Complete profile (`skills`, `experience`, `currComp`, optional resume) | Public |
| `GET` | `/api/referral/filter` | Filter verified candidates by `skill` and `experience` | Bearer Token (Recruiter Only) |
| `PUT` | `/api/referral/status/:id` | Update referral status (`pending`, `verified`, `shortlisted`, etc.) | Bearer Token (Recruiter Only) |
| `GET` | `/api/referral/my-referrals` | Fetch candidate's own referral applications | Bearer Token (Seeker Only) |

---

### Recruiter Decisions (`/api/recruiter`)

| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/recruiter/action/:referralId` | Record or update decision (`shortlisted`, `rejected`, `hold`) with review notes | Bearer Token (Recruiter Only) |
| `GET` | `/api/recruiter/my-actions` | Retrieve historical decisions made by the authenticated recruiter | Bearer Token (Recruiter Only) |

---

## 🗄️ Database Models

### User Schema (`server/models/User.js`)
```javascript
{
  name: String,
  email: { type: String, unique: true },
  password: String, // Hashed via bcrypt
  role: {
    type: String,
    enum: ["Seeker", "Recruiter", "Referer", "Admin"]
  },
  otp: String,
  otpExpiry: Date,
  timestamps: true
}
```

### Referral Schema (`server/models/Referral.js`)
```javascript
{
  referrerId: { type: ObjectId, ref: "User" },
  candidateId: { type: ObjectId, ref: "User" },
  name: String,
  email: String,
  contact: String,
  experience: Number,
  currComp: String,
  linkedin: String,
  resumeUrl: String,
  skills: [String],
  verificationToken: String,
  tokenExpiry: Date,
  status: {
    type: String,
    enum: ["pending", "verified", "shortlisted", "rejected", "hold"],
    default: "pending"
  },
  timestamps: true
}
```

### RecruiterAction Schema (`server/models/RecruiterAction.js`)
```javascript
{
  recruiterId: { type: ObjectId, ref: "User", required: true },
  referralId: { type: ObjectId, ref: "Referral", required: true },
  decision: {
    type: String,
    enum: ["shortlisted", "rejected", "hold"],
    required: true
  },
  note: String,
  timestamps: true
}
```

---

## ☁️ Deployment

The repository is configured for effortless deployment on [Vercel](https://vercel.com/):

### Server (`server/vercel.json`)
Serverless configuration with `@vercel/node` routing all requests to `server.js`:
```json
{
  "version": 2,
  "builds": [{ "src": "server.js", "use": "@vercel/node" }],
  "routes": [{ "src": "/(.*)", "dest": "server.js" }]
}
```

### Client (`client/vercel.json`)
Configured with SPA client-side rewrite rules:
```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/" }]
}
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [ISC License](LICENSE).
