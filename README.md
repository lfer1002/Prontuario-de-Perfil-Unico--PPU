# PPU Prototype - Minimal Fullstack

Conteúdo:
- backend/: FastAPI prototype (app/main.py)
- lab_sim/: Python script to simulate a laboratory sending an Observation
- frontend/: React skeleton (App.jsx)
- docker-compose.yml: quick dev compose (backend + frontend)
- data/: SQLite DB volume (created at runtime)

## Run backend locally (no Docker)
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r backend/requirements.txt
uvicorn backend.app.main:app --reload --port 8000 --host 0.0.0.0
```

## Run lab simulator
```bash
python3 lab_sim/lab_sim.py
```

## Notes
- This is a minimal prototype to demonstrate flows (register patient, ingest observation, list observations).
- WebAuthn and real biometric flows are simulated; production requires proper implementation.
- To push to GitHub, create a new repo and follow the git commands below (example).
