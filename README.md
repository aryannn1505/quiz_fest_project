# Quiz Fest

A quiz app with a React frontend and a Spring Boot REST API backed by MySQL.

**Status:** work in progress. The frontend pages are not yet connected to the backend.

## Features

- Frontend screens for login, browsing, taking a timed quiz, results and admin
- API for login and token-protected quiz endpoints
- Random questions by topic and difficulty

## Tech Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui
- **Backend:** Java 17, Spring Boot 3.2, Spring Data JPA
- **Database:** MySQL

## Run the Backend

1. Create the database:
   ```sql
   CREATE DATABASE quizdb;
   ```
2. Set your MySQL username and password in `quiz-backend/src/main/resources/application.properties`.
3. Start the API on http://localhost:8080:
   ```bash
   cd quiz-backend
   mvn spring-boot:run
   ```
4. After the first start creates the tables, run `src/main/resources/data.sql` in MySQL once to add sample questions.

## Run the Frontend

```bash
cd quiz-frontend
npm install
npm run dev -- --port 5173
```

Open http://localhost:5173.

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/auth/login` | Log in and get a token |
| GET | `/api/quiz/topics` | List topics |
| GET | `/api/quiz/random?topic=math&difficulty=easy&count=10` | Get random questions |

Send the token as `Authorization: Bearer <token>`.

## Limitations

- Passwords are stored as plain text (demo only)
- No registration or admin API
- Frontend and backend still need to be connected, including CORS setup
