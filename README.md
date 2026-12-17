# 🚀 EchoDrop – Scheduled Messaging Platform

EchoDrop is a **full-stack web application** that allows users to schedule and send messages automatically using third-party services like **Twilio** and **Email APIs**.
It is built with a **modern Angular frontend** and a **Node.js + Express backend**, following real-world project architecture and security practices.

🔹 Designed to demonstrate **real-world full-stack development**, authentication, API integration, and task scheduling.

> 🆕 This is the first version. The improved, deployed version with Telegram reminders, templates and an admin console is **[EchoDrop v2](https://github.com/parthpatel23/EchoDrop-v2)**.

---

## 🧠 Problem Statement

Many users need to send reminders, alerts, or important messages at a **specific future time** without manual effort.
EchoDrop solves this by providing a **secure, automated scheduled messaging system** with authentication and third-party API integration.

---

## ✨ Features

- 🔐 **User authentication (JWT + Google)**
  - Email/password registration and login (passwords hashed with bcrypt)
  - "Continue with Google" sign-in via Passport.js
  - Protected routes on both backend and Angular frontend

- ⏰ **Schedule messages for future delivery**
  - Store scheduled messages in MongoDB with platform, recipient, content, and time
  - Support for different channels: Email, SMS, WhatsApp

- 📩 **Multi-channel delivery**
  - **Email via Gmail API (OAuth2)**  
    - Uses the Gmail API with OAuth2 to send emails from a linked Google account
  - **SMS & WhatsApp via Twilio (Trial / Sandbox Mode)**  
    - Real integration with Twilio SDK  
    - Messages are successfully sent to Twilio‑verified / sandbox numbers  
    - See “Limitations” below for details

- 🧑‍💻 **User-friendly dashboard (Angular)**
  - Login / signup screens
  - Dashboard with quick links and a "Link Google Account" option for email sending
  - Schedule form: recipient, platform, subject, message and date/time
  - **My Messages** list with status filters (Pending, Sent, Failed, Cancelled)
  - Edit or cancel pending messages and view each message's delivery logs

- 🌐 **RESTful API architecture**
  - Clean separation between frontend (Angular SPA) and backend (Express API)
  - JWT-based auth middleware to protect API routes

- 🔒 **Secure backend configuration**
  - Sensitive credentials in `.env` (not committed)
  - Separate config for auth, services (Gmail, Twilio), and scheduler

---

## ⏱ Scheduling Logic

Messages are stored with scheduled timestamps in MongoDB using models like `ScheduledMessage` and `Drop`.

A backend job (see `backend/scheduler.js`, using `node-cron`) runs every minute and:

1. Finds pending messages whose scheduled time is due.
2. Determines the correct platform (`email`, `sms`, or `whatsapp`).
3. Calls the unified `sendMessage` service (`backend/src/services/sendMessage.js`), which:
   - For **email**: uses the Gmail API with per-user OAuth2 refresh tokens.
   - For **SMS**: uses the Twilio SMS API.
   - For **WhatsApp**: uses Twilio’s WhatsApp API (sandbox).

The job then updates the message’s status and logs a `MessageLog` entry for auditing.

---

## 🛠 Tech Stack

### Frontend

* Angular
* TypeScript
* HTML5, CSS3

### Backend

* Node.js
* Express.js
* MongoDB
* JWT Authentication

### APIs & Tools

* **Gmail API (OAuth2)** – Email delivery via Google
* **Twilio API** – SMS & WhatsApp (trial / sandbox mode)
* Passport.js (Google sign-in)
* node-cron (scheduler)
* Bootstrap
* Git & GitHub

---

## 📁 Project Structure

```text
EchoDrop/
├── backend/                     # Node.js + Express backend
│   ├── src/
│   │   ├── config/
│   │   │   └── passport.js      # Authentication configuration
│   │   │
│   │   ├── middleware/
│   │   │   └── auth.js          # Authentication middleware
│   │   │
│   │   ├── models/              # Database models
│   │   │   ├── User.js
│   │   │   ├── Drop.js
│   │   │   ├── MessageLog.js
│   │   │   ├── ScheduledMessage.js
│   │   │   └── list-users.js
│   │   │
│   │   ├── routes/              # API routes
│   │   │   ├── auth.js
│   │   │   ├── messages.js      # Create, list, update, cancel, logs
│   │   │   └── messageRoutes.js  # Direct SMS test route
│   │   │
│   │   ├── services/
│   │   │   └── sendMessage.js   # Email / SMS delivery logic
│   │   │
│   │   ├── utils/
│   │   │   └── twilio.js        # Twilio helper
│   │   │
│   │   └── index.js             # Backend entry point
│   │
│   ├── server.js                # Server bootstrap
│   ├── scheduler.js             # Message scheduling logic
│   ├── generate-token.js        # Token generation utility
│   ├── package.json
│   └── package-lock.json
│
├── frontend-angular/             # Angular frontend
│   ├── public/
│   │   ├── EchoDrop.ico
│   │   └── favicon.ico
│   ├── src/
│   │   ├── app/
│   │   │   ├── auth/             # Login & signup components
│   │   │   ├── dashboard/        # Dashboard UI
│   │   │   ├── messages/
│   │   │   │   ├── messages-list/
│   │   │   │   └── schedule-message/
│   │   │   ├── navbar/
│   │   │   ├── guards/
│   │   │   │   └── auth.guard.ts
│   │   │   ├── services/
│   │   │   │   └── auth.service.ts
│   │   │   ├── app.config.ts
│   │   │   ├── app.routes.ts
│   │   │   ├── app.ts
│   │   │   └── auth.interceptor.ts   # Adds the JWT to API requests
│   │   │
│   │   ├── main.ts
│   │   ├── server.ts            # Angular SSR server
│   │   ├── index.html
│   │   └── styles.scss
│   │
│   ├── angular.json
│   ├── tsconfig.json
│   ├── tsconfig.app.json
│   ├── tsconfig.spec.json
│   ├── package.json
│   └── package-lock.json
│
├── .gitignore
├── LICENSE
├── package-lock.json
├── package.json
└── README.md

```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/parthpatel23/EchoDrop.git
cd EchoDrop
```

---

### 2️⃣ Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in `backend/` (you can copy `backend/.env.example`):

```env
PORT=5000
MONGO_URI=your_mongodb_url
JWT_SECRET=your_secret_key

# Gmail OAuth2 (used for sending email via Gmail API)
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret
GOOGLE_REFRESH_TOKEN=optional_global_refresh_token
GOOGLE_REDIRECT_URI=your_redirect_url

# Twilio (trial / sandbox)
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_SMS_PHONE=your_twilio_sms_number           # e.g. +1xxxxxxxxxx
TWILIO_WHATSAPP_PHONE=your_twilio_whatsapp_number # e.g. +1xxxxxxxxxx (sandbox)
```

Run backend:

```bash
npm start
```

The backend server runs at:

```text
http://localhost:5000
```

---

### 3️⃣ Frontend Setup

⚠️ Make sure the backend server is running before starting the frontend.

```bash
cd frontend-angular
npm install
ng serve
```

Open in browser:

```text
http://localhost:4200
```

---

## 🖼 Screenshots

> Captured from a local run with demo data.

### Login Page
<img width="1600" alt="Login page" src="screenshots/login.png" />

### Dashboard
<img width="1600" alt="Dashboard" src="screenshots/dashboard.png" />

### Schedule Message
<img width="1600" alt="Schedule a message" src="screenshots/schedule.png" />

### My Messages
<img width="1600" alt="Scheduled messages list" src="screenshots/messages.png" />

---

## 🔒 Environment Variables

Sensitive credentials are managed using `.env` files and are not committed to the repository.

📌 A `.env.example` file is provided to help contributors configure the project safely.

You must configure:
* MONGO_URI – MongoDB connection string
* JWT_SECRET – secret for signing JWT tokens
* Gmail OAuth credentials for email sending
* Twilio account credentials and phone numbers

---

## 📌 Current Limitations

Because EchoDrop is built using free / trial services:
- Twilio (SMS & WhatsApp)
  - The Twilio account is in trial / sandbox mode.
  - SMS messages are only delivered to phone numbers verified in the Twilio console.
  - WhatsApp messages are only delivered to numbers that have joined the Twilio sandbox.
  - This is a restriction of Twilio trial, not of the EchoDrop code.

- Email via Gmail
  - Requires correct Gmail OAuth2 configuration.
  - For per-user sending, each user must link their Google account to provide a refresh token.

In a production deployment with upgraded accounts, the same code can send to any valid user email/phone numbers.

---

## 📚 What I Learned

* Implementing JWT-based authentication and protecting routes
* Integrating third-party APIs (Gmail, Twilio) securely
* Structuring an Express backend with routes, services, models and middleware
* Handling scheduled background tasks and delayed message delivery
* Building an Angular SPA that talks to a REST API
* Managing environment variables and application security in a full-stack project

---

## 🚀 Future Improvements

* 📱 Mobile responsiveness and improved UI/UX
* 📊 Message delivery analytics & dashboards
* 🔔 Push notifications (e.g. Web Push / FCM)
* 💬 Additional free channels (e.g. Telegram bot integration) — done in [EchoDrop v2](https://github.com/parthpatel23/EchoDrop-v2)
* 🧪 Unit & integration tests for both backend and frontend
* 🌍 Deployment — done in [EchoDrop v2](https://github.com/parthpatel23/EchoDrop-v2) (Firebase Hosting + Render)

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Submit a Pull Request

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**Parth Patel**
* 🎓 Bachelor of Computer Applications (BCA)
* 🔗 GitHub: [https://github.com/parthpatel23](https://github.com/parthpatel23)
