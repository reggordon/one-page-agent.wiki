## AI Website Builder — Day 5 Wiki

**Date Completed:** Day 5 of Build

### Overview

Day 5 focused on transforming the editor into a fully usable and exportable live site builder. We completed backend and frontend support for editable CSS, live image uploads, content saving, and downloadable site packaging. This day laid the groundwork for customizable styling and AI-driven enhancements in future phases.

---

### ✅ Features Implemented

#### 1. **Editor Enhancements**

* Integrated Editor.js with essential tools:

  * `header`, `paragraph`, `list`, `image`, `quote`, `delimiter`
* Fixed Editor.js `list` tool issue by pinning to working version (`@1.7.0`)
* Editor saves content and renders it live in a preview pane

#### 2. **Image Uploads**

* Created `/uploadFile` Flask endpoint
* Users can upload images locally, stored in `static/uploads/`
* Image block now functional in Editor.js

#### 3. **Custom CSS Support**

* Added `<textarea id="customCss">` for user-defined styles
* CSS saved alongside blocks to `website_state.json`
* CSS is included in ZIP export as `style.css`
* Added a live `<style>` injector (`#live-style-preview`) for real-time CSS updates
* Toggle added to enable/disable live CSS preview
* Reset button implemented, loading default CSS from `styles.css` via `fetch()`

#### 4. **Save + Load**

* Autosave logic captures block content + CSS
* `/save` and `/load` endpoints updated to store and restore both

#### 5. **ZIP Download (Production Site Export)**

* Added `/downloadZip` route
* Renders blocks into `index.html` via `render_blocks_to_html()`
* Zips:

  * `index.html`
  * `style.css` (custom or default)
  * All uploaded image assets under `/assets/`
* Triggered via "Download Website (.zip)" button

#### 6. **Clear Canvas Feature**

* Implemented a "Clear Canvas" button
* Resets editor content to a blank paragraph block
* Clears preview pane and custom CSS
* Saves an empty JSON file via `/save`
* Fixed earlier issues caused by invalid paragraph data

---

### 🧠 Notes + Fixes

* CSS textarea must exist in DOM before access
* `editor.clear()` was replaced with `editor.render({ blocks: [...] })` for reliability
* CSS live preview was opt-in (toggle switch)
* Reset uses live-loaded default CSS from `styles.css`

---

### 🔜 Day 6 Preview

* Start integrating AI-generated block support
* Optional: add site metadata (title, favicon, themes)
* Introduce section/page support
* Begin layout presets or templates

---

**Checkpoint Saved**
Everything is functional: editing, preview, uploads, downloads, styling, persistence.
Ready to continue with Day 6 when you're back.
