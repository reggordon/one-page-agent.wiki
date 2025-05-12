OnePager Dev Environment – Local Setup Guide

Project Structure:

onepager-agent/
├── backend/         # Flask API (Python)
├── frontend/        # index.html, script.js
├── requirements.txt # Python dependencies
├── Makefile         # Local dev commands

---

1. First-Time Setup (One Time Only)

Run:
make setup

This will:

* Create a Python virtual environment
* Install Flask and Flask-CORS
* Freeze dependencies into requirements.txt

---

2. Run the Project (Local Mode)

Option A: Start backend and frontend separately:
make run-backend      # Flask API at [http://localhost:5000/](http://localhost:5000)
make serve-frontend   # UI at [http://localhost:3000/](http://localhost:3000)

Option B: Restart everything cleanly:
make restart

This will:

* Kill anything running on ports 5000 or 3000
* Launch both backend and frontend in the background

---

3. Stop Everything at End of Day

Run:
make stop

This will:

* Kill any processes on ports 5000 and 3000
* Ensure no port conflicts the next day

---

4. Reset the Environment (Optional)

Run:
make clean

This will:

* Stop any running servers
* Delete your virtual environment completely

---

Tips:

* Always use the Makefile — don’t run python manually
* If ports are stuck tomorrow, just run: make stop
* If you’re switching to Docker later, use: docker compose down