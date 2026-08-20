<div align="center">

# 🚂 Rail Madad

### A Smart Railway Complaint Management System

**Report, track, and resolve railway complaints in real time — powered by automated staff alerting.**

![Status](https://img.shields.io/badge/status-Active-brightgreen) ![Node.js](https://img.shields.io/badge/Backend-Node.js-blue) ![Flutter](https://img.shields.io/badge/Mobile-Flutter-blueviolet) ![MongoDB](https://img.shields.io/badge/Database-MongoDB-green) ![License](https://img.shields.io/badge/license-ISC-orange)

</div>

---

## 📌 Overview

**Rail Madad** is a full-stack railway complaint management platform inspired by Indian Railways' official "Rail Madad" system. Passengers can log complaints directly from a mobile app and get them addressed by the correct railway staff department — **automatically notified over an automated IVR (voice) phone call or SMS** in Hindi.

The project is split into **two sub-projects**:

| Folder | Stack | Purpose |
| ------ | ----- | ------- |
| `Rail_Madad_Backend` | Node.js, Express, MongoDB | REST API — auth, complaints, staff assignment, Twilio voice alerts |
| `Android_app` | Flutter (Dart) | Cross-platform mobile application for passengers |

---

## 🧩 Features

### Backend (`Rail_Madad_Backend`)
- ✅ **Email OTP–based registration & verification** — users register with name, email, password, phone
- ✅ **Secure JWT authentication** with role-based payload (`user` / `admin`)
- ✅ **Complaint submission** across categories & sub-categories (`Cleanliness`, `Food & Catering`, `Ticketing`, `Safety & Security`, ...)
- ✅ **Automatic department routing** — each complaint is mapped to a railway department and matched to on-duty **staff** for that train
- ✅ **IVR voice call alerts (Hindi)** via Twilio to notify staff instantly on a new complaint
- ✅ **Automatic SMS fallback** when a voice call cannot be completed
- ✅ **Complaint tracking & status updates** with resolution-time metrics (including resolved-within-5-min detection)
- ✅ **Staff acknowledgment / call-hold / retry call** tracking fields built for future expansion

### Mobile App (`Android_app`)
- 🚪 Login & Signup screens
- 📱 OTP verification screen
- 🗂️ Complaint category & sub-category selection
- 📋 Complaint submission with train / coach / PNR details
- 📈 Complaint status screen
- 👤 User profile screen
- 📱 Fully cross-platform: Android, iOS, Windows, Linux and macOS

---

## 🛠️ Tech Stack

### Backend
| Technology | Purpose |
| --- | --- |
| Node.js + Express 5 | REST API framework |
| MongoDB (Mongoose) | Primary database & schema modelling |
| JsonWebToken (JWT) | Authentication & authorization |
| Bcrypt.js | Password hashing |
| Nodemailer | OTP email delivery |
| Twilio | Hindi IVR voice calls & SMS alerts |
| CORS / Cookie-Parser / Morgan / Dotenv | Middleware & configuration |

### Mobile App
| Technology | Purpose |
| --- | --- |
| Flutter (SDK 3.7) | Cross-platform UI framework |
| `http` package | API communication with backend |
| `shared_preferences` | Persistent local storage (tokens, prefs) |
| `workmanager` | Background / periodic tasks |

---

## 📁 Repository Structure

```
rail_backend/
├── Android_app/                 # Flutter mobile application
│   ├── lib/
│   │   ├── main.dart
│   │   └── screens/
│   │       ├── homescreen.dart
│   │       ├── loginscreen.dart
│   │       ├── signupscreen.dart
│   │       ├── otpverifactionscreen.dart
│   │       ├── complaincategeryscreen.dart
│   │       ├── complaintscreen.dart
│   │       ├── complainstatusscreen.dart
│   │       └── profilescreen.dart
│   ├── pubspec.yaml
│   └── assets/
│
└── Rail_Madad_Backend/          # Node.js REST API backend
    ├── index.js                 # Server entry point
    ├── routes/                  # Express route definitions
    │   ├── userroute.js
    │   ├── complaintroute.js
    │   ├── test.js              # IVR webhooks
    │   └── image.js             # Voice / call webhooks
    ├── api/                     # Controller / business logic
    │   ├── user.js              # register, verify OTP, login
    │   ├── complaint.js         # submit, status update, list
    │   └── imageapi.js          # IVR voice, response, call status
    ├── schemas/                 # Mongoose models
    │   ├── userschemas.js
    │   ├── complaintschema.js
    │   └── staffschema.js
    └── middleware/
        └── authMiddleware.js    # JWT auth guard
```

---
## 🚀 Getting Started

### Prerequisites
- Node.js (compatible runtime)
- MongoDB Atlas (or local MongoDB)
- Flutter SDK 3.7+ (only for the mobile app)
- A Twilio account (for voice / SMS features)

---

### 1) Backend Setup

```bash
# Navigate into the backend
cd Rail_Madad_Backend

# Install dependencies
npm install

# 2) Create a `.env` file and fill in your credentials
PORT=4000
MONGO_URL=mongodb://your-mongodb-url
JWT_TOKEN_SECRET=your-super-secret-key

SMTP_USER=your-gmail@gmail.com
SMTP_PASSWORD=your-gmail-app-password

TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_NUMBER=+1234567890
```

> **⚠️ Security tip:** The `.env` file must never be committed — it is already excluded via `.gitignore`.

#### Start the server
```bash
npm start          # production
npm run start-dev  # development (with nodemon hot-reload)
```

Server runs on `http://localhost:3000` (or the `PORT` value in `.env`).

---

### 2) Mobile App Setup (Flutter)

```bash
cd Android_app
flutter get
flutter run
```

Make sure your Flutter app points at the running backend IP / port.

---

## 🔌 API Endpoints

> Base URL: `http://localhost:3000`

### 🔐 Authentication

| Method | Endpoint | Body | Description |
| --- | --- | --- | --- |
| `POST` | `/api/railmadad/register` | `name`, `email`, `password`, `phone` | Register a new user & receive OTP by email |
| `POST` | `/api/railmadad/otp-veriyfy` | `email`, `otp` | Verify the OTP and receive a JWT token |
| `POST` | `/api/railmadad/login` | `email`, `password` | Login (OTP re-expires if account not yet verified) |

### ⚠️ Complaints

| Method | Endpoint | Body / Params | Description |
| --- | --- | --- | --- |
| `POST` | `/api/send/complainto/complaint/:userId` | `category`, `subCategory`, `details`, `trainNo`, `coachNo`, `pnrNumber` | Submit complaint & auto-notify staff |
| `GET` | `/api/send/complainto/getcomplaint` | – | Get the 10 most recent complaints |
| `PUT` | `/api/send/complainto/complaint/:complaintId/resolved` | `resolved` (boolean) | Mark resolved / calculate resolution time |

### 💬 Twilio Webhooks (IVR)

> Used by Twilio to deliver the automated voice call to staff.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/test/voice-handler/:complaintId` | Start the IVR call / handle voice prompt |
| `POST` | `/api/test/voice-response/:complaintId` | Collect the staff voice response |
| `POST` | `/api/test/call-status/:complaintId` | Receive the call status update |

---

## 🧠 How the Complaints Flow Works

```
Passenger submits complaint (App)
        │
        ▼
┌─────────────────────────────┐
│  Complaint stored in Mongo  │
│  └─ category mapped to dept │
│  └─ department routing      │
└─────────────────────────────┘
        │
        ▼
Find matching railway staff (by department + train)
        │
        ▼
Twilio automated Hindi voice call (or SMS fallback)
        │
        ▼
Staff responds → status updates → marked resolved
```

---

## 📝 Configuration Notes

- `JWT_TOKEN_SECRET` — must be a long, random string. **Change it in production**.
- OTP is valid for **10 minutes** and is cleared after successful verification.
- Twilio calls use `language="en-IN"` so staff hear a clear Hindi voice message.
- A `test` route exposes a `getstatus` endpoint for future expansion.

---

## 🤝 Contributing

1. Fork this repository.
2. `git checkout -b feature/awesome-feature`.
3. Commit your changes (`git commit -am 'Add awesome feature'`).
4. Push to the branch (`git push origin feature/awesome-feature`).
5. Open a Pull Request.

---

## 📃 License

Distributed under the **ISC** license. See `LICENSE` for more information.

---

<div align="center">

**Made with ❤️ for a better railway passenger experience** • Developed by **Tushar** 🚂

</div>