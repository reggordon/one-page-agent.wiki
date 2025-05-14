Here’s your **Day 4 Wiki entry**, including a clear explanation of what was done, why we're cleaning up the file structure, and what this sets us up for.

---

# 📚 AI Website Builder – Day 4 Summary

## ✅ Goals for Day 4

* Implement a live editing experience using structured content blocks
* Add a preview pane with real-time rendering
* Allow toggling between edit/view modes
* Clean up the project structure to prepare for AI prompt integration

---

## 🚀 What We Accomplished

### 1. **Integrated Editor.js**

* Replaced basic `contenteditable` with **Editor.js**
* Each website section is now a structured block editor
* Real-time updates are rendered into a preview pane as formatted HTML

### 2. **Live Preview + Sync**

* JavaScript converts Editor.js block content into HTML on the fly
* Preview pane is updated instantly
* Updated content is sent to the Flask backend via `/update`
* On page load, saved state is restored via `/state`

### 3. **Edit/View Mode Toggle**

* Added a "Switch to View Mode" button to hide the editor
* Supports lightweight toggling for client demos or publishing modes

### 4. **Visual Styling (Minimal Theming)**

* Refined typography, spacing, layout
* Clean grid-based layout and aesthetic polish
* Moved all CSS to `static/css/styles.css` for maintainability

---

## 🧹 Why We’re Tidying Up

As we approach **Day 5: AI prompt-to-site generation**, we:

* **Removed unnecessary boilerplate** (e.g., old `contenteditable` scaffolding)
* **Archived unused Docker and Makefile tools** in a `/devtools/` folder
* **Minimized the repo** to core components:

  * `app.py`
  * `templates/index.html`
  * `static/css/styles.css`

> **Reason:** Simplicity. This makes it easier to introduce AI generation logic without wading through clutter or dead configs. Less friction = faster progress.

---

## 🗃️ Archived (for future use)

Moved to `/devtools/`:

* `Dockerfile`
* `.dockerignore`
* `Makefile`
* Any `.env` or infra setup files

These can be restored when we move to:

* Cloud deployment
* Multi-dev collaboration
* CI/CD or container builds



