Render Python (no Docker):
- Build: pip install -r requirements.txt
- Start Command: gunicorn -w 2 -k gthread -b 0.0.0.0:$PORT app:app
- Env Vars: ADMIN_PASSWORD, SECRET_KEY
- Files must be at repo root (no extra nesting)
