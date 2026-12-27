<h1 align="center">🔧 Library of Hardwares</h1>

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white) ![Express](https://img.shields.io/badge/Express-5.2.1-000000?logo=express&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

A role-based hardware inventory management system designed for educational institutions to streamline the borrowing and tracking of electronic components and equipment for students and faculty.

Live Demo: https://lohamrita.vercel.app

<h2 align="center">Key Features</h2>

Role-based access · Hardware inventory · Equipment requests · Approvals and returns · Dashboard analytics · Responsive UI

<h2 align="center">Tech Stack</h2>

Frontend:
- HTML5
- CSS3 (29.9% of codebase)
- JavaScript Vanilla (64.6% of codebase)

Backend:
- Runtime: Node.js (Express 5.2.1)
- Database: PostgreSQL (pg 8.19.0)
- Authentication: JWT (jsonwebtoken 9.0.3) + Bcrypt (6.0.0)
- Middleware: CORS, dotenv
- Development: Nodemon (3.1.14)

<h2 align="center">🚀 Getting Started</h2>

### Prerequisites
- Node.js (v18+)
- PostgreSQL database
- npm or yarn

### Installation

Clone the repository with `git clone https://github.com/Rohan7511/Library-Of-Hardwares.git`, then run `cd Library-Of-Hardwares`.

#### Backend setup

From the repository root:
Run `cd backend` followed by `npm install`.

Create `backend/.env` with `PORT=5000`, `DATABASE_URL=postgresql://user:password@localhost:5432/hardware_lib`, `JWT_SECRET=your_jwt_secret_key`, and `NODE_ENV=development`. Replace the placeholders with your local values.

Start the backend with `npm run dev` for auto-reload or `npm start` for production. The API runs at http://localhost:5000.

#### Frontend setup

From the repository root, open `frontend/index.html`, or run `cd frontend` then `python -m http.server 8000`. Alternatively, use `npx http-server` or `start.bat` on Windows. Navigate to http://localhost:8000 or the port chosen by your server.

<h2 align="center">👥 Developed By</h2>

- Gubba Rohan
- Ananta Aditya
- Bhashyam Sree Darshan

Institution: Amrita Vishwa Vidyapeetham

