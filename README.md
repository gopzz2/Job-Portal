 AI – Smart Job Portal

A full-stack intermediate project scaffold:
- React + Vite frontend
- Java 17 + Spring Boot REST backend
- MySQL persistence
- JWT authentication (candidate/admin roles)
- Job CRUD, search, applications, status tracking
- Resume upload endpoint
- AI resume analysis, job-match scoring and interview-question generation (optional LLM API integration)

## Requirements
- JDK 17+
- Maven 3.9+
- Node.js 18+
- MySQL 8+

## 1. Database
Create a database:
```sql
CREATE DATABASE hirehub;
```
Update `backend/src/main/resources/application.properties` with your MySQL username/password.

## 2. Backend
```bat
cd backend
mvn spring-boot:run
```
Backend runs at `http://localhost:8080`.

The first registered user is a normal candidate. To create an admin, register normally and update the user's role in MySQL:
```sql
UPDATE users SET role='ADMIN' WHERE email='admin@example.com';
```

## 3. Frontend
Open a second terminal:
```bat
cd frontend
npm install
npm run dev
```
Open the URL printed by Vite (normally `http://localhost:5173`).

## 4. Optional AI integration
Copy `backend/.env.example` guidance into your environment and set:
- `OPENAI_API_KEY` to your own API key
- `OPENAI_MODEL` to a model available to your account

The AI endpoints have a useful local fallback when no API key is configured. Never commit API keys.

## Main API routes
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/jobs`
- `GET /api/jobs/{id}`
- `POST /api/jobs` (ADMIN)
- `PUT /api/jobs/{id}` (ADMIN)
- `DELETE /api/jobs/{id}` (ADMIN)
- `POST /api/applications/{jobId}`
- `GET /api/applications/mine`
- `PATCH /api/applications/{id}/status` (ADMIN)
- `POST /api/resumes/analyze`
- `POST /api/ai/match/{jobId}`
- `POST /api/ai/interview-questions`

## Notes
This is a learning project starter with working CRUD/authentication patterns. Run it locally and test each flow. Configure a real LLM API key for provider-backed AI output. File storage is local under `uploads/`; use cloud storage for production. Before public deployment, add rate limiting, stronger validation, virus scanning, email verification, refresh-token rotation and production secrets management.
