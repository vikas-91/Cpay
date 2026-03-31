# 🎓 CAMPUS PAY — Closed Loop Payment System

> A production-grade fintech mobile application for college campuses.
> Students receive virtual wallet credits from the admin and spend only with authorized campus vendors.

---

## 📐 System Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                     CAMPUS PAY ECOSYSTEM                       │
│                                                                │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────────┐   │
│  │  Student App │   │  Vendor App  │   │  Admin Dashboard │   │
│  │ (React Native)│  │(React Native)│   │    (React Web)   │   │
│  └──────┬───────┘   └──────┬───────┘   └────────┬─────────┘   │
│         │                  │                     │             │
│         └──────────────────┼─────────────────────┘             │
│                            │                                   │
│                   ┌────────▼─────────┐                         │
│                   │   REST API        │                         │
│                   │  Node.js/Express  │                         │
│                   │   (JWT Secured)   │                         │
│                   └────────┬─────────┘                         │
│                            │                                   │
│          ┌─────────────────┼──────────────────┐                │
│          │                 │                  │                │
│   ┌──────▼──────┐  ┌───────▼──────┐  ┌───────▼──────┐        │
│   │ PostgreSQL  │  │    Redis     │  │   Socket.IO  │        │
│   │  (Primary)  │  │   (Cache +   │  │ (Real-time   │        │
│   │             │  │   Sessions)  │  │  Payments)   │        │
│   └─────────────┘  └──────────────┘  └──────────────┘        │
└────────────────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
campus-pay/
├── backend/                   # Node.js Express API Server
│   ├── src/
│   │   ├── config/            # DB, Redis, constants
│   │   ├── models/            # Sequelize ORM models
│   │   ├── controllers/       # Business logic handlers
│   │   ├── routes/            # API route definitions
│   │   ├── middleware/        # Auth, rate-limit, validation
│   │   ├── services/          # Wallet, Payment, QR, Fraud, AI
│   │   └── utils/             # Encryption, JWT, Helpers
│   ├── database/
│   │   ├── schema.sql         # PostgreSQL schema
│   │   └── seeds/             # Seed data
│   └── server.js
│
├── student-app/               # React Native Student App
│   └── src/
│       ├── navigation/        # Stack & Tab navigators
│       ├── screens/           # All screen components
│       ├── components/        # Reusable UI components
│       ├── services/          # API, Auth, Storage
│       ├── store/             # Redux Toolkit state
│       └── theme/             # Colors, Typography, Spacing
│
├── vendor-app/                # React Native Vendor App
│   └── src/
│       ├── screens/           # Vendor-specific screens
│       └── components/
│
├── admin-dashboard/           # React Web Admin Panel
│   └── src/
│       ├── pages/             # Dashboard, Students, Vendors...
│       ├── components/        # Charts, Tables, Cards
│       └── services/          # API services
│
├── docker-compose.yml         # Container orchestration
└── README.md
```

---

## 🗄️ Database Schema Overview

| Table              | Description                              |
|--------------------|------------------------------------------|
| `users`            | Students, Vendors, Admins                |
| `wallets`          | One wallet per student                   |
| `transactions`     | All payment records                      |
| `vendors`          | Vendor profiles + QR tokens              |
| `add_money_requests` | Student funding requests              |
| `fraud_alerts`     | AI-detected suspicious activity          |
| `qr_tokens`        | Short-lived encrypted QR sessions        |
| `wallet_credits`   | Admin bulk credit history                |
| `notifications`    | Push notification log                    |

---

## 🔐 Security Architecture

```
QR PAYMENT SECURITY FLOW
═══════════════════════════════════════════════════

1. Vendor App requests QR from server
   └─► Server generates:
       {vendorId, timestamp, nonce, signature}
       └─► AES-256-CBC encrypted payload
       └─► Short-lived token (5 min TTL)
       └─► Stored in Redis

2. Student scans QR
   └─► Payload decrypted on server
   └─► Token validated (TTL, signature)
   └─► Vendor verified as active
   └─► If scanned externally → "INVALID CODE"

3. Payment Execution
   └─► Atomic DB transaction (ACID)
   └─► Wallet debit with mutex lock
   └─► Real-time socket notification to vendor
   └─► Fraud check triggered async

FRAUD DETECTION TRIGGERS:
• Velocity: > 3 transactions in 10 minutes
• Amount: Transaction > 80% of daily limit
• Pattern: Repeated exact amounts
• Location: Multiple devices same account
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js v18+
- PostgreSQL 15+
- Redis 7+
- React Native CLI
- Android Studio / Xcode

### Backend Setup

```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your credentials
npm run migrate
npm run seed
npm run dev
```

### Student App Setup

```bash
cd student-app
npm install
npx react-native run-android
# or
npx react-native run-ios
```

### Vendor App Setup

```bash
cd vendor-app
npm install
npx react-native run-android
```

### Admin Dashboard Setup

```bash
cd admin-dashboard
npm install
npm start
```

### Docker (Full Stack)

```bash
docker-compose up -d
```

---

## 📱 Screen Flow

```
STUDENT APP
───────────
Splash → Login/Register → Home Dashboard
  Home → Wallet Details
  Home → Scan to Pay → Confirm Payment → Success Animation
  Home → Transaction History
  Home → Add Money Request
  Home → Profile

VENDOR APP
──────────
Login → Dashboard → Show QR → Receive Payment → Confirm
     → Transaction History
     → Daily Earnings

ADMIN DASHBOARD
───────────────
Login → Overview Dashboard
     → Student Management (load wallet, monitor)
     → Vendor Management (add, activate, remove)
     → Transaction Monitor (all transactions)
     → Analytics (spending patterns, charts)
     → Fraud Alerts
     → Reports Export
```

---

## 🤖 AI Features

| Feature              | Implementation                                |
|----------------------|-----------------------------------------------|
| Fraud Detection      | Rule-based + ML pattern recognition           |
| Spending Analytics   | Aggregation + trend prediction                |
| AI Chatbot           | OpenAI GPT integration (optional)             |
| Anomaly Detection    | Z-score based transaction analysis            |

---

## 📡 API Endpoints

| Method | Endpoint                         | Role    | Description              |
|--------|----------------------------------|---------|--------------------------|
| POST   | `/api/auth/register`             | Student | Register new student     |
| POST   | `/api/auth/login`                | All     | JWT login                |
| POST   | `/api/auth/forgot-password`      | All     | Password reset           |
| GET    | `/api/wallet/balance`            | Student | Get wallet balance       |
| POST   | `/api/payment/initiate`          | Student | Start payment            |
| POST   | `/api/payment/confirm`           | Student | Confirm + execute        |
| GET    | `/api/transactions`              | All     | Transaction history      |
| POST   | `/api/vendor/qr/generate`        | Vendor  | Generate QR code         |
| GET    | `/api/admin/students`            | Admin   | List all students        |
| POST   | `/api/admin/wallet/credit`       | Admin   | Load wallet balance      |
| GET    | `/api/admin/analytics`           | Admin   | Dashboard analytics      |
| GET    | `/api/admin/fraud-alerts`        | Admin   | Fraud detection alerts   |

---

## 🎨 Design System

- **Primary**: `#4A6CF7` (Blue)
- **Secondary**: `#7B61FF` (Purple)
- **Gradient**: `#4A6CF7` → `#7B61FF`
- **Background**: `#0D0F1C` (Dark) / `#F8F9FF` (Light)
- **Card**: Glassmorphism with `blur(20px)`
- **Typography**: Inter / SF Pro
- **Corner Radius**: 16px (cards), 12px (buttons)
- **Shadows**: `0 8px 32px rgba(74, 108, 247, 0.2)`
# Cpay
