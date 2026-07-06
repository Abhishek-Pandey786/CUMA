# CUMA (Christ University Multilingual AI Assistant)

An integrated academic assistant platform offering multilingual voice/text interactions and document translation via Gemini AI, coupled with a full-stack dashboard for user and session management.

![React](https://img.shields.io/badge/React-19.0-blue?logo=react&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-4.x-lightgrey?logo=express&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-18+-green?logo=node.js&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-blue?logo=mysql&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.x-red?logo=streamlit&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-1.5_Pro-blue?logo=google&logoColor=white)

## Project Overview

CUMA is an academic assistant platform tailored for Christ University, serving administrators, faculty, and students. The system integrates a Node/Express backend with a React frontend and multiple Streamlit AI services to provide document translation, voice-to-text querying, and multilingual support. It features a role-based dashboard for user management, course tracking, and session analytics, supporting 3 distinct roles (Admin, Faculty, Student) across 20 REST API endpoints. 

## Architecture Diagram

```mermaid
graph TD
    A[React Frontend] -->|REST API| B[Express Backend]
    B --> C[(MySQL Database)]
    A -->|Redirect/Launch| D[Streamlit AI Assistant]
    A -->|Redirect/Launch| E[Streamlit PDF Translator]
    D -->|Speech-to-Text| F[SpeechRecognition]
    D -->|Text-to-Speech| G[gTTS]
    D -->|Prompting| H[Gemini-1.5-Pro API]
    E -->|Chunked Translation| H
    E -->|OCR| I[Tesseract / PyPDF2]
```

## Key Features

- **Multilingual AI Assistant** — Integrates Google's Gemini-1.5-Pro API with `SpeechRecognition` and `gTTS` to provide a voice-and-text academic assistant capable of multi-language interactions.
- **Document Translation Pipeline** — Processes PDF uploads using `PyPDF2` and OCR (`pytesseract`), chunks text, and translates concurrently using `ThreadPoolExecutor` (max 3 workers) via the Gemini API, maintaining document structure.
- **Role-Based Access Control (RBAC)** — Secure authentication (JWT) for three distinct roles (Admin, Faculty, Student) with dedicated dashboards, registration flows, and permissions.
- **Session Tracking & Analytics** — Monitors user login/logout events via a `/api/track-logout` endpoint and calculates session durations, exposing metrics like peak activity hours and average engagement via a custom MySQL `user_sessions` schema.
- **Course Management System** — Enables faculty to register, update, and manage course offerings with JSON-serialized subject and language preferences stored in the `faculty_courses` table.

## Tech Stack

| Category | Technology |
|----------|------------|
| Frontend | React 19, Material UI, Styled Components, Framer Motion, Chart.js |
| Backend | Node.js, Express.js, JWT, Nodemailer |
| Database | MySQL (mysql2 driver) |
| AI / ML | Streamlit, Google Gemini-1.5-Pro, PyPDF2, pytesseract, langdetect, SpeechRecognition, gTTS |

## Project Structure

```text
CUMA/
├── backend/
│   ├── server.js            # Express API server, routes, and DB queries
│   └── package.json         # Node dependencies (express, mysql2, jsonwebtoken, nodemailer)
├── frontend/
│   ├── src/                 # React source code (components, pages, context)
│   └── package.json         # React dependencies (MUI, Chart.js, framer-motion)
└── Multilingual-AI-Assistant-main/
    ├── app.py               # Streamlit voice/text AI assistant
    ├── pdf_translator_app.py# Streamlit PDF translation service
    ├── src/helper.py        # Wrapper for Gemini API, STT, and TTS logic
    └── requirements.txt     # Python dependencies (streamlit, google-generativeai, pytesseract, gTTS)
```

## API Reference

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/admin/login` | Admin login, returns JWT token | No |
| POST | `/api/students/register` | Registers a new student | No |
| POST | `/api/students/login` | Student login, returns JWT token | No |
| POST | `/api/faculty/register` | Registers new faculty | No |
| POST | `/api/faculty/login` | Faculty login, returns JWT token | No |
| GET | `/api/admin/dashboard-stats` | Retrieves user counts and AI request statistics | Yes |
| GET | `/api/users` | Lists all registered students and faculty | Yes |
| DELETE | `/api/users/:role/:id` | Deletes a user based on role and ID | Yes |
| POST | `/api/track-logout` | Tracks user logout and calculates session duration | Yes |
| GET | `/api/activity-stats` | Returns average session length, total sessions, and peak hours | Yes |
| GET | `/api/active-users` | Returns a sorted list of the most active students and faculty | Yes |
| PUT | `/api/faculty/update` | Updates faculty profile details (name, dept, password) | Yes |
| POST | `/launch-assistant` | Programmatically spawns the Streamlit subprocess (`app.py`) | Yes |
| GET | `/api/faculty/courses/:facultyId` | Retrieves courses managed by a specific faculty member | Yes |
| POST | `/api/faculty/courses` | Adds a new course offering | Yes |
| PUT | `/api/faculty/courses/:courseId` | Updates an existing course offering | Yes |
| DELETE | `/api/faculty/courses/:courseId` | Removes a course | Yes |
| POST | `/api/forgot-password` | Generates and emails a 6-digit verification code via nodemailer | No |
| POST | `/api/verify-code` | Verifies reset code and issues a short-lived reset token | No |
| POST | `/api/reset-password` | Resets user password using the verified token | No |

## Database Schema

| Table | Key Columns | Description / Relationships |
|-------|-------------|-----------------------------|
| `admins` | `id`, `email`, `password` | Administrative credentials |
| `students` | `id`, `studentId`, `fullName`, `email`, `password`, `created_at` | Student records |
| `faculty` | `id`, `fullName`, `email`, `password`, `department`, `created_at` | Faculty records |
| `user_sessions` | `id`, `user_id`, `user_role`, `login_time`, `logout_time`, `session_duration` | Tracks engagement metrics |
| `faculty_courses` | `id`, `faculty_id` (FK), `course_code`, `course_name`, `subjects`, `student_languages` | Courses managed by faculty |
| `verification_codes` | `id`, `user_id`, `email`, `user_type`, `code`, `expires_at`, `used` | Password reset OTPs |
| `ai_stats` | `id`, `total_responses` | Global counter for AI queries |

## AI / ML Service Pipeline

- **Task**: Multilingual Document Translation & Academic Query Resolution
- **Input Features**: PDF Documents (Text/Images), Voice Audio, Text
- **Models / Services Integrated**:
  - Text Generation & Translation: **Google Gemini-1.5-Pro API**
  - Speech-to-Text: **Google Speech Recognition**
  - Text-to-Speech: **Google Text-to-Speech (gTTS)**
  - OCR Engine: **Tesseract** via `pytesseract`
- **Pipeline Implementation**:
  - The PDF Translator utilizes chunk-based processing (`1000` characters/chunk).
  - Employs `concurrent.futures.ThreadPoolExecutor` (max 3 workers) for parallel translation API calls.
  - Implements an exponential backoff strategy (`@backoff.on_exception`) for resilient API integration.
  - Auto-detects document language via `langdetect` by sampling text at three intervals (start, middle, end) to optimize translation accuracy.

## Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `GOOGLE_API_KEY` | Authentication key for Google Gemini API services | `AIzaSyB...` |

## Getting Started

### Prerequisites
- Node.js (v18+)
- Python (v3.9+)
- MySQL Server (v8.0+)
- Tesseract OCR (installed and added to PATH)

### Installation
1. Clone the repository.
2. Initialize the backend:
   ```bash
   cd backend
   npm install
   ```
3. Initialize the frontend:
   ```bash
   cd ../frontend
   npm install
   ```
4. Initialize the AI Services:
   ```bash
   cd ../Multilingual-AI-Assistant-main
   pip install -r requirements.txt
   ```
   Add a `.env` file in the `Multilingual-AI-Assistant-main` directory with your `GOOGLE_API_KEY`.

### Running Locally
1. Start MySQL and ensure the database `cuma_db` is created.
2. Start the backend server:
   ```bash
   cd backend
   node server.js
   ```
3. Start the React frontend:
   ```bash
   cd frontend
   npm start
   ```
4. The Streamlit AI assistant is launched programmatically via the backend `/launch-assistant` endpoint. To run the PDF translator manually:
   ```bash
   cd Multilingual-AI-Assistant-main
   streamlit run pdf_translator_app.py
   ```

## Known Limitations

- The Streamlit application (`app.py`) is spawned as a child process via `child_process.exec` on Windows, which can lead to orphaned zombie processes if the Node server crashes.
- Email configuration (`nodemailer`) uses hardcoded app-specific passwords directly in `server.js` instead of utilizing environment variables.
- Database credentials (username, password) are currently hardcoded in the source code.
- User passwords are stored in plaintext in the MySQL database; no hashing mechanism is implemented.
- In-memory process tracking for the Streamlit app limits the application to a single-server deployment pattern, reducing horizontal scalability.
- Default text-to-speech engine (`gTTS`) operates synchronously and outputs to disk (`speech_<timestamp>.mp3`), which requires cleanup routines to prevent storage bloat.

## Future Improvements

- Migrate hardcoded email secrets and database credentials to a `.env` configuration file.
- Implement password hashing (e.g., bcrypt) before storing credentials in the database.
- Containerize the application (Docker/Docker Compose) for consistent deployment and dependency management.
- Decouple the Streamlit services into independent microservices accessible via REST/WebSocket rather than spawning local subprocesses.
- Add unit tests with Jest for React components and supertest for Express endpoints.

## Author

Built for Christ University as a Multilingual AI Assistant.
