# Edu-AI Core

Edu-AI Core is an adaptive learning platform that turns curated programming and computer science playlists into structured courses with AI tutoring, multilingual support, Bloom's Taxonomy assignments, notes, jobs, live sessions, mentors, and a learner dashboard.

The application is built as a full-stack web app with a React frontend, a FastAPI backend, MongoDB Atlas persistence, and Groq-powered AI responses.

## Features

- Curated course catalog with lessons, YouTube video embeds, categories, and course detail pages
- Groq-powered AI doubt solver with multilingual responses
- Course description translation through the backend AI helper
- Adaptive assignment generation based on Bloom's Taxonomy
- Assignment evaluation with promotion, stay, and demotion logic
- Lesson notes with optional PDF data storage
- Dashboard stats for notes, doubts, assignment attempts, courses, jobs, sessions, and mentors
- Curated jobs, live sessions, and mentor directory
- Responsive React UI styled with Tailwind CSS
- MongoDB Atlas storage for doubts, notes, and assignment attempts

## Tech Stack

### Frontend

- React 19
- React Router
- Axios
- Tailwind CSS
- Sonner notifications
- jsPDF
- Lucide React

### Backend

- FastAPI
- Uvicorn
- Motor / PyMongo
- MongoDB Atlas
- Groq SDK
- Pydantic
- python-dotenv
- certifi for MongoDB TLS certificate verification

## Project Structure

```txt
Education-ai/
├── backend/
│   ├── server.py          # FastAPI API routes, Groq integration, MongoDB client
│   ├── seed_data.py       # Static course, job, session, and mentor data
│   ├── requirements.txt   # Python dependencies
│   └── .env               # Backend environment variables
├── frontend/
│   ├── src/
│   │   ├── components/    # Layout, navigation, footer
│   │   ├── lib/api.js     # Axios API client
│   │   └── pages/         # Main application pages
│   ├── package.json       # Frontend dependencies and scripts
│   └── .env               # Frontend environment variables
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- Python 3.11 or newer
- MongoDB Atlas connection string
- Groq API key

## Environment Variables

Create `backend/.env`:

```env
MONGO_URL=mongodb+srv://<username>:<password>@<cluster-url>/<database>?retryWrites=true&w=majority
DB_NAME=edu_ai_core
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=llama-3.3-70b-versatile
CORS_ORIGINS=http://localhost:3000
```

Create `frontend/.env`:

```env
REACT_APP_BACKEND_URL=http://localhost:8000
```

If you run the backend on a different port, update `REACT_APP_BACKEND_URL` to match.

## Backend Setup

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn server:app --reload --host 0.0.0.0 --port 8000
```

The backend API will be available at:

```txt
http://localhost:8000/api
```

FastAPI docs are available at:

```txt
http://localhost:8000/docs
```

## Frontend Setup

In a second terminal:

```bash
cd frontend
npm install
npm start
```

The frontend will run at:

```txt
http://localhost:3000
```

## API Overview

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/` | API health and version |
| `GET` | `/api/courses` | List all courses |
| `GET` | `/api/courses/{course_id}` | Get course detail, optionally translated |
| `GET` | `/api/jobs` | List curated jobs |
| `GET` | `/api/jobs/{job_id}` | Get job detail |
| `GET` | `/api/sessions` | List live sessions |
| `GET` | `/api/sessions/{session_id}` | Get session detail |
| `GET` | `/api/mentors` | List mentors |
| `POST` | `/api/doubts/ask` | Ask the Groq-powered AI tutor |
| `POST` | `/api/translate` | Translate text |
| `POST` | `/api/assignment/generate` | Generate Bloom-level assignment questions |
| `POST` | `/api/assignment/evaluate` | Evaluate assignment answers |
| `POST` | `/api/notes` | Save a note |
| `GET` | `/api/notes` | List saved notes |
| `GET` | `/api/notes/{note_id}` | Get a note |
| `DELETE` | `/api/notes/{note_id}` | Delete a note |
| `GET` | `/api/dashboard/stats` | Fetch dashboard metrics |

## Data Persistence

MongoDB stores user-generated learning activity:

- `doubts`: saved AI tutor question and answer records
- `notes`: lesson notes and optional PDF data
- `assignment_attempts`: quiz scores, verdicts, and next Bloom level

Static platform content such as courses, jobs, sessions, and mentors is currently loaded from `backend/seed_data.py`.

## Groq Integration

The backend uses `AsyncGroq` in `backend/server.py` through a shared `groq_chat` helper. The default model is:

```txt
llama-3.3-70b-versatile
```

You can override it in `backend/.env`:

```env
GROQ_MODEL=your_preferred_groq_model
```

## Common Issues

### CORS Error From Browser

Make sure `backend/.env` includes the frontend origin:

```env
CORS_ORIGINS=http://localhost:3000
```

Then restart the backend.

### MongoDB SSL Certificate Error

The backend is configured to use `certifi`:

```python
AsyncIOMotorClient(mongo_url, tlsCAFile=certifi.where())
```

If the issue persists, reinstall backend dependencies:

```bash
pip install -r requirements.txt
```

### Groq API Errors

Check that `GROQ_API_KEY` is present in `backend/.env`, then restart the backend. If Groq returns a model error, verify `GROQ_MODEL` is a supported Groq chat model.

## Development Notes

- Restart the backend after changing `backend/.env`.
- Restart the frontend after changing `frontend/.env`.
- The frontend API base URL is configured in `frontend/src/lib/api.js`.
- The backend mounts all application routes under `/api`.
- Do not commit real `.env` files or API keys.

## License

This project is currently private/internal. Add a license before distributing or open-sourcing it.
