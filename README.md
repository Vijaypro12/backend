# PromptStudio – Backend

An AI-powered prompt optimization and scoring platform built with **Python, FastAPI, and Supabase**. The backend provides RESTful APIs for prompt management, AI-powered optimization, prompt evaluation, authentication, and user-specific prompt storage.

## 🚀 Live Application

- **Frontend:** https://promptstudio-tawny.vercel.app/optimizer
- **Backend API:** https://promptstudio-backend.onrender.com
- **API Documentation:** https://promptstudio-backend.onrender.com/docs

## ✨ Features

### 1. Authentication
- User signup and login.
- Token-based authentication.
- Current user profile retrieval.
- Logout functionality.
- Protected API endpoints.

### 2. Prompt Management
- Create, retrieve, update, and delete prompts.
- Search and filter prompts.
- Paginated prompt retrieval.
- Organize prompts using collections.
- Manage favorite prompts.

### 3. AI Prompt Optimizer
- Analyze existing prompts.
- Generate improved and structured prompts.
- Enhance clarity, context, constraints, and deliverables.
- Support different AI models and prompt categories.

### 4. Prompt Scorer
- Evaluate prompt quality.
- Generate an overall prompt score.
- Provide actionable improvement suggestions.
- Analyze clarity, specificity, context, structure, constraints, and output format.

### 5. Prompt Version Management
- Maintain prompt version history.
- Retrieve previous versions.
- Delete unwanted versions.

### 6. Prompt Sharing
- Generate shareable prompt links.
- Retrieve shared prompts.
- Revoke prompt sharing.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| Supabase | Database and authentication integration |
| PostgreSQL | Relational database |
| Pydantic | Data validation and schemas |
| SQLAlchemy | Database ORM where applicable |
| AI / LLM integration | Prompt optimization and scoring |
| Uvicorn | ASGI server |
| Git & GitHub | Version control |
| Render | Backend deployment |

## 📁 Project Structure

```text
PromptStudio-Backend/
│
├── app/
│   ├── api/
│   │   ├── auth.py
│   │   └── prompts.py
│   │
│   ├── auth/
│   │   └── dependencies.py
│   │
│   ├── database/
│   │   └── client.py
│   │
│   ├── middleware/
│   │
│   ├── models/
│   │
│   ├── schemas/
│   │
│   ├── services/
│   │
│   ├── utils/
│   │
│   ├── config.py
│   └── main.py
│
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

*The structure above represents the intended backend organization; retain or adjust filenames to match your actual repository.*

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10+
- Git
- Supabase account
- AI provider API credentials

### 1. Clone the repository

```bash
git clone YOUR_BACKEND_REPOSITORY_URL
cd PromptStudio-Backend
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root.

```env
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key

AI_API_KEY=your_ai_provider_api_key

FRONTEND_URL=http://localhost:5173
```

Use the actual environment variable names expected by your application. Never commit real API keys or credentials to GitHub.

### 5. Run the application

```bash
uvicorn app.main:app --reload
```

The backend will run at:

```text
http://127.0.0.1:8000
```

### 6. Access API documentation

FastAPI Swagger UI:

```text
http://127.0.0.1:8000/docs
```

ReDoc:

```text
http://127.0.0.1:8000/redoc
```

## 🔗 API Endpoints

Base URL:

```text
/api
```

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/signup` | Register a user |
| POST | `/auth/login` | Authenticate a user |
| GET | `/auth/me` | Retrieve current user |
| POST | `/auth/logout` | Logout |

### Prompt Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/prompts` | Create a prompt |
| GET | `/prompts` | Retrieve prompts |
| GET | `/prompts/{prompt_id}` | Retrieve a specific prompt |
| PUT | `/prompts/{prompt_id}` | Update a prompt |
| DELETE | `/prompts/{prompt_id}` | Delete a prompt |
| GET | `/prompts/favorites` | Retrieve favorites |
| PUT | `/prompts/{prompt_id}/favorite` | Toggle favorite |
| GET | `/prompts/search` | Search prompts |

### AI Features

| Method | Endpoint | Description |
|---|---|---|
| POST | `/prompts/{prompt_id}/optimize` | Optimize a prompt |
| POST | `/prompts/{prompt_id}/score` | Evaluate prompt quality |

### Sharing

| Method | Endpoint | Description |
|---|---|---|
| POST | `/prompts/{prompt_id}/share` | Generate a share link |
| GET | `/prompts/share/{share_slug}` | Retrieve shared prompt |
| DELETE | `/prompts/shared/{prompt_id}` | Revoke sharing |

*Check the live Swagger documentation for the complete route list, including version and collection endpoints.*

## 🔐 Security

- Token-based authentication for protected endpoints.
- User-specific access control.
- Supabase Row Level Security (RLS).
- Environment-based secret management.
- CORS configuration for frontend communication.
- Input validation using Pydantic schemas.

## 🌐 Deployment

The backend is deployed on **Render**.

Deployment configuration:

```bash
uvicorn app.main:app --host 0.0.0.0 --port $PORT
```

Configure environment variables in the Render dashboard before deployment.

The frontend communicates with the backend through its deployed API URL.

## 🎯 Project Objective

PromptStudio aims to simplify prompt engineering by helping users create, optimize, evaluate, and manage effective AI prompts through a centralized platform.

The backend is designed with modular services, reusable API components, authentication, and database integration to support scalable application development.

## 👨‍💻 Author

**Vijay**

- GitHub: https://github.com/Vijaypro12
- LinkedIn: https://linkedin.com/in/vijaypro

---

**PromptStudio – Optimize. Score. Save. Share.** 🚀
