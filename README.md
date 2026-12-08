# MediSlot — Clinic Appointment Booking System (Set B)

## Project Overview
MediSlot is a clinic appointment booking backend built with **Node.js**, **Express.js**, **MongoDB**, and **Mongoose**. It provides JWT-based authentication, role-based access control (`patient`, `doctor`, `admin`), doctor availability management, and appointment booking with server-side fee calculation, slot conflict prevention, and status transitions.

## Backend Folder Structure
```text
backend/
  middleware/
    authGuard.js
    authorize.js
    errorHandler.js
    requestLogger.js
    validateAppointment.js
  models/
    Appointment.js
    Doctor.js
    User.js
  routes/
    appointmentRoutes.js
    authRoutes.js
    doctorRoutes.js
  .env.example
  package.json
  seed.js
  server.js
```

## Installation & Startup
```bash
cd backend
npm install
```

Start the server:
```bash
npm start
# or
node server.js
```

## MongoDB Configuration & Seed Instructions
1. Ensure MongoDB is running locally (or provide a MongoDB Atlas connection string).
2. Create `backend/.env` based on `backend/.env.example`.
3. Run the seed script to insert sample doctors (including an unavailable doctor) and a default doctor user:
```bash
cd backend
npm run seed
```

## Example Environment Variables (`backend/.env.example`)
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/medislot
JWT_SECRET=your_super_secret_jwt_key_here
```

## API Endpoints (`/api/v1`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| POST | `/api/v1/auth/register` | Public | Register a new patient account |
| POST | `/api/v1/auth/login` | Public | Authenticate user and return JWT |
| GET | `/api/v1/doctors` | Public | List all doctors with fees and availability |
| PATCH | `/api/v1/doctors/:id` | Doctor | Toggle a doctor's `isAvailable` status |
| POST | `/api/v1/appointments` | Patient | Book a new appointment (server calculates fee) |
| GET | `/api/v1/appointments/my` | Patient | Get logged-in patient's appointments (newest first) |
| PATCH | `/api/v1/appointments/:id/cancel` | Owner only | Cancel a `booked` appointment |
| PATCH | `/api/v1/appointments/:id/status` | Doctor | Advance appointment status (`booked` → `checked-in` → `in-consultation` → `completed`) |

## Richardson Maturity Model
This API is at **Level 2** of the Richardson Maturity Model. It uses distinct resource-oriented URIs (`/doctors`, `/appointments`) and appropriate HTTP verbs (`GET`, `POST`, `PATCH`) with standard HTTP status codes (`200`, `201`, `400`, `401`, `403`, `404`, `409`, `500`), without implementing HATEOAS hypermedia links (Level 3).
