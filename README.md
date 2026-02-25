# AME--SCHOOL-MANAGMENT-SYSTEM
# AME School Management System

A complete starter School Management System with:

- Authentication (admin login)
- Dashboard metrics
- Student management
- Teacher management
- Class management
- Enrollments
- Attendance tracking
- Grade results (total, average, rank)
- Fee management and payment tracking
- Academic staff payroll management

## Full Documentation

See `SYSTEM_DOCUMENTATION.md` for complete system documentation (architecture, setup, modules, role access, API catalog, and payroll tax rules).
See `DEPLOYMENT.md` for production and Windows local network deployment steps.

## Tech Stack

- Node.js
- Express.js
- Vanilla HTML/CSS/JavaScript frontend
- JSON file persistence (in `data/`)

## Quick Start

1. Install dependencies

```bash
npm install
```

2. Start the system

```bash
npm start
```

3. Open browser

```text
http://localhost:4000
```

## Default Login

- Email: `admin@ame-school.com`
- Password: `admin123`

## Project Structure

```text
.
├── data/
├── public/
│   ├── app.js
│   ├── index.html
│   └── styles.css
├── src/
│   ├── server.js
│   └── storage.js
└── package.json
```

## API Highlights

- `POST /api/auth/login`
- `GET /api/dashboard/stats`
- `GET/POST/PUT/DELETE /api/students`
- `GET/POST/DELETE /api/teachers`
- `GET/POST/DELETE /api/classes`
- `GET/POST /api/enrollments`
- `GET/POST /api/attendance`
- `GET/POST /api/results`
- `GET/POST /api/fees`
- `POST /api/fees/:id/pay`
- `GET/POST /api/payroll`
- `POST /api/payroll/:id/pay`
- `GET /api/payroll/report`

## Notes

- Data is persisted in JSON files under `data/`.
- This is production-ready as a base architecture, but you should add proper JWT auth, hashed passwords, and role-based permissions before deployment.
