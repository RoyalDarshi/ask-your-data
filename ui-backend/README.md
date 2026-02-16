# Ask Your Data (AYD) – Backend (Python)

Ask Your Data (AYD) Backend is the core API service that powers the chat-based BI platform.  
It manages chat sessions, request processing, and data persistence using SQLite (default) or PostgreSQL.

---

## 🧰 Required Software

Make sure you have the following installed:

- **Python** 3.9+
- **pip** (comes with Python)
- **Git** (latest stable)
- (Optional) **PostgreSQL** 13+ (only if using Postgres)

Check versions:

```bash
python --version
pip --version
git --version
psql --version   # optional
```

---

## 🚀 Tech Stack

- Python
- FastAPI / Flask (API server)
- SQLite (default)
- PostgreSQL (optional)

---

## 📦 Setup

Create a virtual environment (recommended):

```bash
python -m venv venv
source venv/bin/activate   # Linux / Mac
venv\Scripts\activate      # Windows
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Run (Development)

```bash
python session_chat_app.py
```

By default, the server runs on:

```
http://localhost:5000
```

---

## ⚙️ Environment Variables

Create a `.env` file in the backend root with the following keys:

```env
# Security (MUST be same for UI-Backend and Chatbot service)
SECRET_KEY=change_me_same_for_backend_and_chatbot
SECURITY_PASSWORD_SALT=10

# Server
PORT=5000

# Database (Optional)
# If not set, SQLite will be used by default
DATABASE_URI=postgresql://user:password@host:5432/dbname
```

> ⚠️ Important:
> `SECRET_KEY` must be the **same value** in both:
>
> - AYD Backend
> - Chatbot service
>
> This is required for secure token validation between services.

---

## ✨ Key Features

- Chat session management
- API endpoints for frontend integration
- Token-based security
- SQLite support by default
- Optional PostgreSQL support via `DATABASE_URI`

---

## 🔗 Dependencies

- **Database**
  - Default: SQLite (no config required)
  - Optional: PostgreSQL (via `DATABASE_URI`)

---

## 🛠️ Common Issues & Fixes

- **Port already in use**
  Change the `PORT` value in `.env`.

- **Postgres connection error**
  Verify `DATABASE_URI` format, credentials, and that PostgreSQL is running.

- **Environment variables not loading**
  Ensure `.env` is in the same directory as `session_chat_app.py` and that the app loads env variables.

---

## 📁 Project Structure (High Level)

```
backend/
  session_chat_app.py   # Main application entry
  requirements.txt     # Python dependencies
  .env                 # Local environment config (do not commit)
  .env.example         # Example config for team
```

---

## 🔐 Security Notes

- Never commit `.env` to Git
- Use a strong value for `SECRET_KEY`
- Use PostgreSQL for production deployments
- Use HTTPS in production

---

## 📌 Notes

- SQLite is recommended only for local development.
- For production, use PostgreSQL and run the service behind Nginx with HTTPS.
- Use a process manager (PM2 / systemd / Docker) for production stability.

---
