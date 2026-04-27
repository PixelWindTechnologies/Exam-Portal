# 🎓 SecureAssess — Online Assessment Platform

A full-stack secure online assessment platform built with React, Node.js, Express, and MongoDB.

---

## 📁 Project Structure

```
assessment-platform/
├── backend/          # Node.js + Express API
│   ├── controllers/  # Business logic
│   ├── middleware/   # JWT auth middleware
│   ├── models/       # Mongoose models
│   ├── routes/       # API routes
│   ├── data/         # 100 questions bank
│   ├── .env.example  # Environment variables template
│   └── server.js     # Entry point
│
└── frontend/         # React application
    ├── public/
    └── src/
        ├── pages/    # RegisterPage, LoginPage, DashboardPage, ExamPage, ResultPage, AdminPage
        ├── context/  # AuthContext
        ├── utils/    # API utility (axios)
        └── styles/   # Global CSS
```

---

## ⚙️ Setup Instructions

### Prerequisites
- Node.js v16+
- MongoDB (local or MongoDB Atlas)

---

### 🔧 Backend Setup

```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your MongoDB URI and JWT secret
npm run dev     # development
npm start       # production
```

**Backend runs on:** http://localhost:5000

---

### 🖥 Frontend Setup

```bash
cd frontend
npm install
npm start
```

**Frontend runs on:** http://localhost:3000

---

## 🔐 Environment Variables (backend/.env)

| Variable      | Description                  | Default                         |
|---------------|------------------------------|---------------------------------|
| PORT          | Server port                  | 5000                            |
| MONGODB_URI   | MongoDB connection string    | mongodb://localhost:27017/...   |
| JWT_SECRET    | JWT signing secret           | (set a strong secret)           |
| JWT_EXPIRE    | Token expiry duration        | 2h                              |
| FRONTEND_URL  | Frontend URL for CORS        | http://localhost:3000           |

---

## 👤 Creating an Admin Account

After starting the backend, you can manually set a user's role to 'admin' in MongoDB:

```javascript
// In MongoDB shell or Compass
db.users.updateOne(
  { email: "admin@example.com" },
  { $set: { role: "admin" } }
)
```

---

## 🎯 Exam Configuration

| Setting          | Value                        |
|------------------|------------------------------|
| Duration         | **40 Minutes**               |
| Pass Mark        | **65 / 100**                 |
| Total Questions  | 100 (HTML, CSS, JS, React)   |
| Max Warnings     | 3 (then auto-terminate)      |
| Randomization    | Unique order per student     |

---

## 🚫 Anti-Cheat Features

| Feature               | Frontend                        | Backend                              |
|-----------------------|--------------------------------|--------------------------------------|
| Tab switch detection  | visibilitychange event          | Reports logged in DB                 |
| Window blur detection | blur event                      | Counts tracked per user              |
| Fullscreen enforcement| requestFullscreen + exit alert  | Warning count                        |
| Right-click disabled  | contextmenu event blocked       | —                                    |
| Copy/Paste blocked    | copy/paste/cut events blocked   | —                                    |
| Keyboard shortcuts    | keydown blocked (Ctrl+C, F12…)  | —                                    |
| Auto-terminate        | After 3 warnings                | Validates & marks as 'terminated'    |
| Auto-submit on timer  | setInterval countdown           | Backend validates submission time    |

---

## 📡 API Endpoints

### Auth
- `POST /api/auth/register` — Register student
- `POST /api/auth/login` — Login
- `GET  /api/auth/me` — Get current user

### Exam (Protected)
- `GET  /api/exam/start` — Get randomized questions + remaining time
- `POST /api/exam/submit` — Submit answers
- `POST /api/exam/anti-cheat/report` — Report cheat event
- `GET  /api/exam/result` — Get student's result

### Admin (Protected + Admin only)
- `GET /api/admin/results` — All results (ranked by score)
- `GET /api/admin/shortlist` — Students who passed (65+)
- `GET /api/admin/stats` — Dashboard statistics
