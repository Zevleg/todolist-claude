# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A full-stack Todo List application with JWT authentication, built with FastAPI backend and Streamlit frontend. The application uses a JSON file-based database for simplicity.

## Running the Application

### Backend (FastAPI)
```bash
cd backend
python main.py
```
Or using uvicorn directly:
```bash
cd backend
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```
Backend runs on http://localhost:8000

### Frontend (Streamlit)
```bash
cd frontend
streamlit run main.py
```
Frontend runs on http://localhost:8501

### Initial Setup
1. Create and activate a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. Install all dependencies from the root directory:
```bash
pip install -r requirements.txt
```

## Architecture

### Backend Structure
The backend is split into router modules that are combined in `backend/main.py`:

- **api_user.py**: User authentication router
  - Handles registration, login, and profile retrieval
  - Uses bcrypt for password hashing
  - Generates JWT tokens (30-minute expiry)
  - Exports `verify_token()` dependency used by todo endpoints
  - Secret key is hardcoded (line 16) - change for production

- **api_todo.py**: Todo CRUD operations router
  - All endpoints require JWT authentication via `verify_token()` dependency
  - Filters todos by authenticated user's ID
  - Enforces ownership checks for update/delete operations

- **Database**: JSON file at `../db/db.json`
  - Structure: `{"users": {user_id: {...}}, "todos": {todo_id: {...}}}`
  - Users indexed by UUID, todos indexed by UUID
  - Both routers have their own `load_db()` and `save_db()` functions (duplicated code)
  - File path is relative to backend directory
  - Auto-creates empty database structure if file doesn't exist

### Frontend Structure
The frontend is modular with separate screen components:

- **main.py**: App entry point and session state management
  - Initializes `authenticated`, `token`, and `user_email` in session state
  - Routes between authentication screen and main app
  - Provides sidebar navigation for Todo List and Profile pages

- **api_client.py**: All HTTP communication with backend
  - Base URL: `http://localhost:8000`
  - Stores JWT token in `st.session_state.token`
  - Automatically adds Authorization header to authenticated requests
  - Functions: `login_user()`, `register_user()`, `get_todos()`, `create_todo()`, `update_todo()`, `delete_todo()`, `get_user_profile()`

- **auth_screen.py**: Login and registration UI
- **todo_screen.py**: Todo list management UI
- **profile_screen.py**: User profile and statistics UI

### Key Integration Points

1. **Authentication Flow**: Frontend calls `api_client.login_user()` → Backend `/login` returns JWT → Token stored in session state → Used in Authorization header for all subsequent requests

2. **User Identification**: Backend identifies users by email (from JWT payload), then looks up user_id in database to filter/authorize todo operations

3. **Database Path**: Backend uses relative path `../db/db.json` from the backend directory. The db folder is at root level.

## API Endpoints

### Authentication
- `POST /register` - Register new user
- `POST /login` - Login (returns JWT token)
- `GET /profile` - Get current user profile (requires auth)

### Todos (all require auth)
- `GET /todos` - Get all todos for current user
- `POST /todos` - Create new todo
- `GET /todos/{todo_id}` - Get specific todo
- `PUT /todos/{todo_id}` - Update todo
- `DELETE /todos/{todo_id}` - Delete todo

## Common Issues

### Backend not running
If frontend shows "Connection error. Make sure the API is running", ensure:
1. Backend is running on port 8000
2. Navigate to backend directory before running: `cd backend`
3. Check if port 8000 is already in use

### Database path issues
The backend uses relative path `../db/db.json`. This assumes:
- Backend is run from the `backend/` directory
- The `db/` folder exists at the root level
- If database doesn't exist, it will be created automatically with empty structure

### Token expiration
JWT tokens expire after 30 minutes (configurable in `api_user.py:18`). Users need to re-login after expiration.
