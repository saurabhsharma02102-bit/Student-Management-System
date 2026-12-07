node_modules/
.env[package.json](https://github.com/user-attachments/files/35968006/package.json)
{
  "name": "student-management-system",
  "version": "1.0.0",
  "description": "Full-stack Student Management System using Node.js, Express and MongoDB",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "bcryptjs": "^2.4.3",
    "dotenv": "^16.4.5",
    "express": "^4.21.2",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^8.9.5"
  },
  "devDependencies": {
    "nodemon": "^3.1.9"
  }
[README.md](https://github.com/user-attachments/files/35968036/README.md)
# Student Management System

A full-stack project using Node.js, Express, MongoDB, Mongoose and plain HTML/CSS/JavaScript.

## Features
- Register and login
- Password hashing with bcrypt
- JWT-protected student APIs
- Add, view, search, update and delete student records
- Each account can access only its own student records

## Requirements
- Node.js (LTS recommended)
- MongoDB Community Server running locally, OR a MongoDB Atlas connection string

## Setup
1. Extract the ZIP and open a terminal inside the `StudentManagementSystem` folder.
2. Run `npm install`.
3. Copy `.env.example` to a new file named `.env`.
4. In `.env`, set `MONGODB_URI` and replace `JWT_SECRET` with a long random secret.
5. Start MongoDB if you are using a local database.
6. Run `npm run dev` (or `npm start`).
7. Open `http://localhost:5000` in your browser.
8. Register an account, then add student records.

## API endpoints
| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/auth/register | Register |
| POST | /api/auth/login | Login |
| GET | /api/students | List own students |
| POST | /api/students | Add student |
| GET | /api/students/:id | Get one student |
| PUT | /api/students/:id | Update student |
| DELETE | /api/students/:id | Delete student |

Student endpoints require `Authorization: Bearer YOUR_TOKEN`.
[server.js](https://github.com/user-attachments/files/35968091/server.js)

## Important
- Never share your `.env` file or JWT secret.
- This is a lear


ning/college project starter. Before public deployment, add production-grade rate limiting, stricter validation, HTTPS, secure cookie-based token storage and monitoring.
