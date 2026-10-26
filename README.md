<div align="center">

# ✦ StudySpark AI

### `your learning space, powered by AI.`

An AI-powered study workspace designed to make learning more interactive, organized, and personalized.

**Learn smarter. Stay organized. Track your progress.**

<br/>
</div>

---

## `01` / THE IDEA

Studying often means switching between notes, revision tools, quizzes, schedules, and productivity applications.

**StudySpark AI brings essential study tools together in one workspace.**

The project aims to combine AI-assisted learning with practical study-management features, helping students organize their learning materials, practise concepts, manage study sessions, and understand their progress.

Rather than treating studying as just reading and memorizing, StudySpark focuses on a more interactive learning experience.

---

## `02` / INSIDE THE WORKSPACE

### ◈ AI-Assisted Learning

Get AI-generated learning assistance to help understand concepts and work with study materials.

### ◈ Study Materials

Organize learning resources and access study content through a dedicated workspace.

### ◈ Quizzes

Practise concepts through quizzes and use the results to identify areas that need more attention.

### ◈ Flashcards

Support active recall and revision with flashcard-based learning.

### ◈ Personalized Recommendations

Explore recommendations intended to make study sessions more relevant to your learning needs.

### ◈ Progress Tracking

Monitor study sessions, tasks, goals, and learning activity through a dedicated progress-tracking experience.

### ◈ Study Music

Access a dedicated music workspace designed to accompany focused study sessions, including music discovery and Spotify integration.

---

## `03` / THE EXPERIENCE

```text
       YOUR LEARNING MATERIALS
                  │
                  ▼
       ┌─────────────────────┐
       │   STUDYSPARK AI     │
       │                     │
       │  Learn & Understand │
       │  Practise & Revise  │
       │  Plan & Organize    │
       └──────────┬──────────┘
                  │
         ┌────────┼────────┐
         ▼        ▼        ▼
      QUIZZES  FLASHCARDS  STUDY
                          SESSIONS
         │        │        │
         └────────┼────────┘
                  ▼
          PROGRESS TRACKING
                  │
                  ▼
        A MORE ORGANIZED WAY
             TO LEARN
```

The goal is to connect learning activities with study organization and progress tracking in one consistent experience.

---

## `04` / TECHNOLOGY

StudySpark combines a web-based interface with a Python backend and AI integrations.

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| UI | CSS, React components |
| Backend | Python, Flask |
| AI integration | Groq API |
| API communication | HTTP / REST-style endpoints |
| Music integration | Spotify Web API and Web Playback SDK |
| Additional music discovery | iTunes Search API |
| Development | Git, GitHub, npm, Python virtual environments |

*The table describes the project's known technology stack; individual integrations may require environment configuration.*

---

## `05` / PROJECT STRUCTURE

```text
Major-Project/
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── ...
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   ├── App.tsx
│   │   └── ...
│   ├── package.json
│   └── ...
│
└── README.md
```

This is a simplified overview. The exact structure may differ from the current repository.

---

## `06` / GETTING STARTED

### Prerequisites

Install the following before running the application:

- Python
- Node.js and npm
- Git
- A Groq API key for AI functionality
- Spotify developer credentials if using Spotify integration

### 1. Clone the repository

```bash
git clone https://github.com/gurxleenkaur/Major-Project.git
cd Major-Project
```

### 2. Configure the backend

Create and activate a Python virtual environment.

**Windows:**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the backend dependencies:

```powershell
cd backend
pip install -r requirements.txt
```

Create a `.env` file in the backend directory and configure the required environment variables.

For example:

```env
GROQ_API_KEY=your_groq_api_key
```

Make sure the backend reads the same environment-variable name and loads the `.env` file correctly.

Start the backend:

```powershell
python -m flask --app main run --host 127.0.0.1 --port 5000 --debug
```

The local backend should be available at:

`http://127.0.0.1:5000`

### 3. Configure the frontend

Open a second terminal and navigate to the frontend directory:

```bash
cd frontend
npm install
```

Start the frontend:

```bash
npm run dev
```

Vite will display the local development URL in your terminal, typically:

`http://localhost:5173`

Open that address in your browser.

- GET / — health check
- POST /api/study — summary, quiz, flashcards, and weak-topic recommendations
- POST /api/upload-pdf — extracts selectable PDF text (10 MB maximum)
---

## `07` / CONFIGURATION & SECURITY

Some integrations require API keys or developer credentials.

Keep the following in mind:

- Store API keys in environment variables.
- Never commit `.env` files containing real credentials.
- Keep `.venv/`, `node_modules/`, build outputs, and local secrets out of Git.
- Use a `.env.example` file to document the required variable names without exposing their values.
- Configure frontend and backend URLs appropriately for deployment.
- Validate authentication and authorization on the backend.
- Never expose private API keys in frontend code.

---

## `08` / DEVELOPMENT ROADMAP

StudySpark is an evolving project. Potential areas for continued development include:

- Improving AI-assisted learning workflows.
- Making quiz and flashcard generation more useful.
- Expanding study progress analytics.
- Improving task and study-session management.
- Refining music recommendations and queue behaviour.
- Improving authentication and application security.
- Strengthening API reliability and error handling.
- Enhancing accessibility and responsive design.
- Improving deployment configuration and documentation.

---

## `09` / WHY THIS PROJECT?

StudySpark explores how AI and software engineering can work together to improve everyday learning.

The project brings together frontend development, backend APIs, AI integrations, external services, and productivity-focused functionality.

It also provides an opportunity to explore the practical challenges of building a complete application: integration, debugging, state management, configuration, and deployment.

**The focus is not just on building individual features, but on making them work together as one application.**

---

<div align="center">

## BUILT TO MAKE STUDYING FEEL MORE ORGANIZED.

**StudySpark AI**

*Learn something. Build something. Improve something.*

<br/>


</div>

## Progress Tracker module (integrated)

The LifeWise Progress Tracker is available as a separate *Progress Tracker* navigation tab immediately below *Prediction History*.

### Included features
- Neon-glass study dashboard and weekly focus-performance bars
- Adjustable Pomodoro focus timer with sound cues
- Study task creation, completion, and deletion
- Recent study sessions, daily focus summary, and configurable weekly goal

### Backend
The existing Flask application registers progress_tracker_routes.py as a blueprint. Tracker data uses a separate local SQLite database (backend/progress_tracker.db) and does not reuse or modify the StudySpark authentication/prediction database.

### Run on Windows
1. Start the backend using the existing backend environment and project instructions:
   cd backend
   python -m flask --app main run --host 127.0.0.1 --port 5000 --debug
2. In a second terminal:
   cd frontend
   npm install
   npm run dev
3. Sign in to StudySpark and select *Progress Tracker* in the sidebar.

The local tracker database is created automatically the first time the backend starts. Do not commit .env, local databases, virtual environments, or node_modules.
