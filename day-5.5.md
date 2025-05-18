## Day 5.5 — Enhancement Wiki Summary

### 🔧 Objective

Finalize export quality and layout flexibility before AI integration in Day 6.

---

### ✅ Completed Steps

#### 1. Multi-site Support

* Implemented `?site=name` parameter to load/save separate JSON files
* Enabled multi-tab editing for different sites
* Each site remembers its own content, CSS, and framework

#### 2. Custom CSS Per Site

* Custom styles stored and restored for each site
* Saved with other site data (`css` field in JSON)

#### 3. Scoped Preview Styling

* Wrapped preview in `.site-preview-root` for isolation
* Prevented CSS from leaking into UI or controls

#### 4. View Mode Toggle

* Added split view, editor-only, preview-only, and mobile preview modes
* Switched using a dropdown with `view-*` body classes

#### 5. Export Polish

* ZIP download renamed to match site (e.g., `landing.zip`)
* Only images actually used in content are included
* Auto-generates `manifest.json` with metadata and file list

#### 6. Responsive Image Styling

* CSS applied for max-width (80vw), centered display
* Compatible with both live preview and exported site

---

Ready for Day 6: AI block generation, prompt injection, and intelligent scaffolding.
