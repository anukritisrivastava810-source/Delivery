# synQ — Smarter Logistics. Seamless Flow.

A full-stack logistics intelligence platform built on the MERN stack.

## Project Structure

```
synq/
├── server/               # Node.js + Express backend
│   ├── models/           # Mongoose schemas
│   │   ├── User.js
│   │   ├── Truck.js
│   │   ├── Hub.js
│   │   └── Other.js      # HubLog, Partner, Region, StrategicEvent
│   ├── routes/           # Express route definitions
│   ├── controllers/      # Business logic
│   ├── middleware/
│   │   └── auth.js       # JWT verification
│   ├── seed.js           # Database seeder
│   ├── index.js          # Entry point
│   ├── .env              # Environment variables
│   └── package.json
│
└── client/               # React frontend
    └── src/
        ├── context/
        │   └── AuthContext.jsx   # JWT auth state
        ├── pages/
        │   ├── Login.jsx
        │   ├── Overview.jsx      # Module 1
        │   ├── Fleet.jsx         # Module 2
        │   ├── Hubs.jsx          # Module 3 (with modal)
        │   ├── Revenue.jsx       # Module 4 (Coming Soon)
        │   ├── Strategy.jsx      # Module 5
        │   └── Profile.jsx       # Module 6
        ├── components/
        │   └── Layout.jsx        # Sidebar + topbar shell
        ├── utils/
        │   └── api.js            # Axios instance + interceptors
        ├── App.jsx               # Router
        ├── index.jsx
        └── index.css             # Global design tokens + shared styles
```

## Prerequisites

- Node.js v18+
- MongoDB running locally (or MongoDB Atlas URI)

## Quick Start

### 1. Start MongoDB

```bash
mongod
# or use Atlas — update MONGO_URI in server/.env
```

### 2. Backend Setup

```bash
cd server
npm install

# Seed the database (creates user + all sample data)
npm run seed

# Start the server
npm run dev    # development (nodemon)
npm start      # production
```

Server runs on **http://localhost:5000**

### 3. Frontend Setup

```bash
cd client
npm install
npm start
```

Client runs on **http://localhost:3000** and proxies `/api` calls to the server.

## Login Credentials

| Name | Password |
|------|----------|
| Anukriti Srivastava | Cascade@123 |

## API Reference

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/login` | ❌ | Authenticate user, returns JWT |
| GET | `/api/overview` | ✅ | Aggregated logistics dashboard data |
| GET | `/api/trucks` | ✅ | All trucks with status |
| GET | `/api/hubs` | ✅ | All hubs with capacity |
| GET | `/api/hubs/:id` | ✅ | Hub details + delivery logs |
| GET | `/api/strategy` | ✅ | Upcoming strategic sales events |

All protected routes require `Authorization: Bearer <token>` header.

## Security Notes

- Passwords hashed with **bcrypt** (salt rounds: 12)
- Sessions managed with **JWT** (8h expiry)
- Input validated on both frontend and backend
- Rate limiting recommended for production (use `express-rate-limit`)

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, React Router v6, Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Auth | JWT + bcryptjs |
| Fonts | Syne, DM Sans, Space Mono |

## Future Enhancements

- Revenue Optimization module (AI-driven capacity monetization)
- Email / OTP login
- Role-based access (Admin / Company)
- OAuth (Google)
- Forgot password flow
- WebSocket real-time truck tracking
