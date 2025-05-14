# 🧠 AI One-Pager Generator — Project Wiki

## 📌 Overview

This project is an AI-powered one-pager generator that:

* Takes a natural-language prompt
* Infers layout structure
* Applies Tailwind CSS styling
* Outputs a fully styled HTML file

It supports:

* Local development with Makefile
* File-based prompts (`prompt.txt`)
* Flask-based interactive UI
* Docker-based static and web previews
* Live reload using a file watcher

---

## 🗓️ Project Timeline

### 🧩 Day 1 – Local MVP Setup

**Goal:** Get a basic system running end-to-end

* Set up Python environment and folder structure
* Created `main.py` with first version of prompt → HTML
* Output written to `data/output.html` (raw HTML)

➡️ *Purpose: Prove the pipeline works. Focus on content, not design.*

---

### 🎨 Day 2 – Prompt-to-HTML Flow + Basic Rendering

**Goal:** Structure and view the output in a browser

* Added `layout_engine.py` to infer sections (e.g., `hero`, `grid`)
* Created `style_engine.py` using Tailwind + BeautifulSoup
* Moved output to `frontend/output.html`
* Set up Makefile commands: `generate-page`, `serve-frontend`

➡️ *Purpose: Add styling and layout logic so output looks like a real page.*

---

### 🧱 Day 3 – Prompt File, Flask UI, Docker Support

**Goal:** Expand flexibility and deployability

* Created `prompt.txt` and `make generate-from-file`
* Built Flask app (`app.py`) for form-based prompt input
* Added `/preview` route to show output in browser
* Dockerized with `Dockerfile.web` + `docker-compose.web.yml`
* Volume-mounted `./frontend` for file sync
* Injected prompt content into the rendered HTML

➡️ *Purpose: Improve usability for devs and non-devs. Add Docker and UI.*

---

## ✅ Features Completed

### 🔁 Prompt-to-HTML Engine

* Accepts prompt from CLI or file
* Infers layout structure (e.g., `hero`, `grid-3`)
* Applies Tailwind utility classes using BeautifulSoup

### 📅 Day 3 Achievements (Today)

* Implemented `generate-from-file` workflow using `prompt.txt`
* Verified prompt flow using CLI and Makefile
* Fixed `main.py` to use the actual prompt content in HTML output
* Set correct output path to `frontend/output.html`
* Added `print()` debug line to trace prompt usage
* Confirmed `output.html` updates after each generation

### 📄 File-Based Prompt Flow

* `prompt.txt` input
* `make generate-from-file` target
* Output: `frontend/output.html`

### 🌐 Flask UI (Interactive Prompt Submission)

* Form served at `/`
* Outputs to `frontend/output.html`
* Preview at `/preview`
* Fully containerized with Docker Compose

### 🐳 Docker Setup

* `Dockerfile.web` — Flask app on port 5000
* `docker-compose.web.yml` — runs interactive UI
* Volume mount: `./frontend:/app/frontend`

### ⚙️ Dev Tooling

* `Makefile` includes:

  * `generate-page`
  * `generate-from-file`
  * `serve-frontend`
  * `watch` (live rebuild from `prompt.txt`)

---

## 🗂️ Folder Structure

```
project-root/
├── app.py                  # Flask UI (root-level)
├── prompt.txt              # Used in file-based generation
├── frontend/output.html    # Final rendered one-pager
├── backend/
│   ├── main.py             # Orchestrates layout, styling, output
│   ├── layout_engine.py    # Infers layout tokens from prompt
│   ├── style_engine.py     # Applies Tailwind classes
├── Dockerfile.web          # Flask-based container
├── docker-compose.web.yml # Docker Compose for Flask app
├── Makefile                # Dev workflows
```

---

## 🧪 Test Checklist

### Local:

```bash
make generate-from-file
make serve-frontend
make preview-page
```

### Flask UI:

```bash
docker-compose -f docker-compose.web.yml up --build
# Visit http://localhost:5000
```

### Manual:

```bash
echo "hero with 2 cards and a CTA" > prompt.txt
./venv/bin/python -m backend.main "$(cat prompt.txt)"
```

---

## 📌 Next Ideas

* Theming engine (e.g., `theme: dark`, `theme: pastel`)
* Section recognition: testimonials, features, pricing
* Save multiple versions under `/output/{slug}.html`
* Auto-generate meta tags & Open Graph tags
* Export to Markdown, DOCX, or PDF
