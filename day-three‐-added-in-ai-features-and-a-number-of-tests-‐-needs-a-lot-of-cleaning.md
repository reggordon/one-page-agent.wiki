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
