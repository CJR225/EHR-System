# EHR System

An electronic health record app for nursing simulation labs, built for Quinnipiac University's nursing program as a senior capstone project.

Instructors assign a simulated patient to each lab section. Students sign in, open that patient's chart and practice documenting care.

![Patient demographics page with a sidebar for each part of the chart and a banner showing the patient's key details](ehr.png)

**Contents:** [Features](#features) · [Tech stack](#tech-stack) · [Run it locally](#run-it-locally) · [Project structure](#project-structure) · [Known limitations](#known-limitations) · [Team](#team)

## Features

### Lab sections

Instructors see every section with its student roster and choose which patient each section works on.

![Sections page listing two sections, their instructors and students, with controls to assign a patient](ehr2.png)

### Patient chart

The chart covers what a nurse would document during a shift:

- Demographics, history and allergies
- Medication reconciliation and the medication administration record (MAR)
- Orders, notes and lab values
- Vital signs, intake and output, and activities of daily living
- Wounds, drains, IVs and lines

### Instructor and student roles

- Instructors decide when each order becomes visible to students, so a scenario can unfold during the lab. Open order screens refresh every second.
- Only instructors get the controls to edit medication reconciliation.
- Students register themselves with a section ID. Passwords are hashed with bcrypt.

<img src="ehr3.png" alt="Student sign-up form with fields for username, password, name and section ID" width="560" />

## Tech stack

| Part | Built with |
| --- | --- |
| Frontend | React 18, React Router, Bootstrap, MUI, Axios |
| Backend | Node.js, Express, Passport, Sequelize |
| Database | CockroachDB |

## Run it locally

You need [Node.js](https://nodejs.org/) (tested with version 22) and a CockroachDB database that already contains the app's tables. See [Known limitations](#known-limitations) for why an empty database won't work.

**1. Get the code**

```bash
git clone https://github.com/CJR225/EHR-System.git
cd EHR-System
```

**2. Add your database connection**

Create a file named `.env` in the `backend` folder:

```bash
DATABASE_URL=postgresql://USER:PASSWORD@HOST:26257/DATABASE?sslmode=verify-full
```

Git ignores this file. Never commit it.

**3. Start the backend**

```bash
cd backend
npm install
npm start
```

The API runs at `http://localhost:3001`.

**4. Start the frontend** in a second terminal, from the project folder

```bash
cd frontend
npm install
npm start
```

The app opens at `http://localhost:3000`.

**5. Create an instructor and a section**

The sign-up form is for students only, so add the first instructor and section through the API:

```bash
curl -X POST http://localhost:3001/auth/signup-instructor \
  -H "Content-Type: application/json" \
  -d '{"instructor_id": 1, "username": "Instructor1", "password": "choose-a-password"}'

curl -X POST http://localhost:3001/patients/add-section \
  -H "Content-Type: application/json" \
  -d '{"instructor_id": 1, "section_id": 101}'
```

Students can then register with section ID `101`. Usernames need a capital letter and a number. Passwords also need one of `!@#$%^&*`.

## Project structure

```
backend/
  server.js             Express app, database connection and route setup
  config/passport/      Sign-up and sign-in rules for students and instructors
  models/               Sequelize model for each table
  routes/               API routes, one file per part of the chart
frontend/src/
  App.js                Page routes
  components/           Sign-in, sections and patient chart screens
  contexts/             Signed-in user and role
```

## Known limitations

- **Simulated patients only.** Role checks happen in the interface, not in the API, so this isn't suitable for real health records.
- **No setup from an empty database.** A mismatched table name in the models stops the app from creating its own tables.
- **Local addresses are fixed.** The frontend calls `http://localhost:3001` directly, so deploying it means changing those addresses.
- **The patient dashboard is one large component** and should be split up.

## Team

Chris Rocco, Matt Nova and Billy Siri. Quinnipiac University, 2024.
