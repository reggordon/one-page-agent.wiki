# 🧠 AI Website Builder – Project Roadmap

## ✅ Completed Phases

### **Day 1: Local MVP Setup**

* Set up Python backend and virtual environment
* Created basic project structure
* Verified prompt-to-HTML generation locally

### **Day 2: Prompt-to-HTML Flow**

* Integrated HTML generation from user prompts
* Rendered website output in browser
* Confirmed support for sectioned layouts (hero, about, CTA, etc.)

### **Day 3: Flask Interactive Mode**

* Built `/generate` route to handle prompt input
* Added dynamic input from frontend → backend → rendered site
* Clean Flask-Docker setup for local development

---

## 🚧 Day 4: Editing & Live Preview (In Progress)

**Goals:**

* Implement content block editing (Editor.js, TipTap, or Quill)
* Add live preview pane (HTML updates in real time)
* Enable edit/view mode toggle
* Begin syncing frontend edits with backend structure

---

## 📅 Upcoming Phases

### **Day 5: State Management**

* Enable undo, redo, and history tracking
* Draft/version save and restore
* Store edits in JSON or Markdown structure

### **Day 6: Asset Support**

* Add support for images, banners, icons (from prompt or upload)
* Auto-generate `alt` text
* Differentiate image types (e.g., hero vs. inline)

### **Day 7: Export & Download**

* Save output as `.html`, `.pdf`, `.docx`
* Package and download full webpage as a `.zip`

### **Day 8: Theme & Styling System**

* Switchable themes (e.g., minimal, bold, modern)
* Inject CSS classes into generated HTML
* Support user-defined styles via prompt

### **Day 9–10: Agent Layer (Optional, Advanced)**

* Add autonomous agent to:

  * Refine unclear prompts
  * Propose layout/content changes
  * Learn and adapt from user edits

---

## 📌 Estimated Time Remaining

**\~5 to 7 focused working days**, depending on optional features (agent, export formats, multi-theme support).

---

Let me know if you’d like a version formatted for Notion, Confluence, or GitHub wiki.
