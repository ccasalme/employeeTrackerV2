# 🎯 Project Overview

Reimagining the classic command-line Employee Tracker as a modern, accessible web application.
Built for HR administrators with no coding knowledge, the app provides a visually intuitive UI to manage departments, roles, and employees through a secure, animated dashboard experience.

## ✅ Acceptance Criteria
1. Authentication Flow

- GIVEN a user navigates to the Employee Tracker web app
- WHEN they access the login page
- THEN they can securely log in using email and password credentials
- AND authentication tokens are stored securely (httpOnly cookies or JWT-based session)

2. Welcome Animation

- GIVEN the HR Admin has successfully logged in
- WHEN the dashboard loads
- THEN a modal popup appears with the following animated message:

```“Welcome to Employee Tracker, HR Admin. Ready to make some changes?”```

- The popup should include smooth entrance animation (Framer Motion or GSAP) and respect prefers-reduced-motion.

3. User Interface (Non-Technical UX)

- GIVEN the user is authenticated
- WHEN they interact with the app
- THEN all CRUD (Create, Read, Update, Delete) operations are accessible through buttons, dropdowns, and modal forms — no code or command-line input required.

## 🧩 Functional Requirements
### Action	Trigger	Expected Result
- View all departments	Click “Departments” in sidebar or nav	Render a formatted, sortable table showing department IDs and names
- View all roles	Select “Roles”	Display a table showing job title, role ID, department name, and salary
- View all employees	Select “Employees”	Display a comprehensive table with employee ID, first/last name, title, department, salary, and manager name
- Add a department	Click “Add Department” button	Modal prompts for department name → Inserts record into DB → Refreshes table
- Add a role	Click “Add Role”	Modal prompts for role name, salary, and department → Inserts into DB
- Add an employee	Click “Add Employee”	Modal prompts for first name, last name, role, and manager → Inserts into DB
- Update employee role	Click “Edit” beside an employee	Modal prompts for new role → Updates record in DB and refreshes table

  ## 💫 UX and Animation Enhancements
- Smooth modal and table transitions using Framer Motion.
- Soft depth and lighting to mimic a “Stripe Presence” aesthetic.
- PRM-safe WebGL background (Flowfield experiment) in the landing and dashboard screens.
- Light/Dark mode toggle synced to OS preference.

## 🔒 Technical Additions
- Layer	Stack
- Frontend	React + TypeScript + Vite + Tailwind + Framer Motion + Radix UI
- Backend	Python (FastAPI) + PostgreSQL + SQLAlchemy + Alembic
- Auth	JWT / OAuth2 with password flow, stored as httpOnly cookies
- Security	bcrypt password hashing, input validation (Pydantic + Zod), rate limiting
- Deployment	Frontend → Vercel; API → Fly.io or Render; DB → Neon / Supabase
  
  ## 🧠 Future Enhancements
  - Role-based access control (RBAC) for HR, Manager, and Employee views
  - Bulk import/export via CSV
  - Analytics dashboard (department budgets, salary distribution)
  - Audit log with timestamps for compliance
