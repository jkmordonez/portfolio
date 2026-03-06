# World-Class Portfolio — Jhomar Ordonez (FINAL)

A production-ready, fully animated portfolio landing page. Self-contained HTML file, CDN libraries only, target file size **< 4 MB**.

---

## Design Commitment

🎨 **CINEMATIC TYPOGRAPHIC COMMAND**

| Decision | Choice | Anti-Cliché |
|---|---|---|
| **Palette** | Charcoal `#0a0a0f` + Gold `#f59e0b` + Teal `#14b8a6` | No purple, no SaaS blue |
| **Hero Layout** | Massive stacked type (20vw+), portrait clips edge | Not left-text / right-image |
| **Geometry** | 0–2px sharp edges | Not rounded-md everywhere |
| **Motion** | Spring physics via GSAP, ScrollTrigger | Not just fade-in/opacity |
| **Grid** | Fragmented, broken alignment | Not bento grid |

---

## Technical Constraints

- **Libraries via CDN only** — no inline embedding. GSAP, tsParticles, ScrollTrigger
- **File size budget: < 4 MB** (HTML + inline SVGs + base64 thumbnails only)
- **All heavy images** served as `<img>` tags pointing to generated files in project folder
- **No build step** — pure HTML/CSS/JS, opens directly via `file://`

> **⚠️ WARNING:** The `#/edit` hash route is client-only. Anyone with the URL can attempt the password prompt. This is a known tradeoff for a static file — acknowledged and acceptable for a personal portfolio.

---

## Certifications Verified

The `Certification` folder contains **29 files** (mix of .jpg, .png, .pdf). Combined with the PORTFOLIO-INFO.md which lists **31 certifications**, some certs are multi-file PDFs. The section will display all 29 file assets with their names, grouped by category.

**PDF Fallback Spec:** Files detected as `.pdf` by extension (case-insensitive check) render as a styled cert card with: filename as the title, an inline SVG document icon, and a `"View PDF"` anchor link pointing to the file path. The card matches the visual design of image-based cert cards (dark background, gold border, category badge).

---

## AI Assets to Generate

### Images

| File | Section | Description |
|---|---|---|
| `hero_bg.jpg` | Hero | Dark cinematic tech cityscape, gold light rays |
| `about_accent.jpg` | About | Abstract circuit/code texture, dark teal tones |
| `exp_timeline_bg.jpg` | Experience | Dark diagonal geometry, amber accents |
| `contact_bg.jpg` | Contact | Dark minimal abstract, subtle grid lines |
| `divider_tech.jpg` | Section divider | Horizontal dark tech line art |
| `project_itsm.jpg` | Card 1 – NEW-COMPLETE-ITSM | Dark ITSM dashboard UI mockup |
| `project_rmm.jpg` | Card 2 – GuardianRMM | Network monitoring dark UI |
| `project_ad.jpg` | Card 3 – AD-Web | Directory services / LDAP dark UI |
| `project_kb.jpg` | Card 4 – KB Management | Google Sheets sync + AI, dark |
| `project_ai.jpg` | Cards 9–10 – AI Projects | Neural network / LLM visualization |
| `project_salon.jpg` | Cards 6–7 – Salon/POS | Luxury dark mobile app mockup |
| `project_finance.jpg` | Card 11 – Financial Tracker | Financial chart dark Electron UI |
| `project_infra.jpg` | Cards 13–14 – ITOM/QA | DevOps / Docker infrastructure |
| `project_misc.jpg` | Cards 5, 8, 12 – remaining | Abstract dark code / terminal |
| `footer_accent.jpg` | Footer | Minimal dark texture accent |

> Cards without a unique image use a CSS `linear-gradient` overlay with the card's accent color. All 14 cards are visually distinct via color-coded domain badges.

### Videos

> **📝 NOTE: Video generation is intentionally excluded.** All motion is achieved via GSAP, CSS keyframes, and tsParticles. No fallback video assets needed — do not attempt to generate video assets mid-build.
> - Hero = tsParticles canvas
> - Loading screen = CSS keyframe cinematic reveal
> - Section transitions = GSAP ScrollTrigger stagger

---

## Proposed Changes

### [NEW] `index.html` — `d:\Project 2026\GAS\New folder\New folder\Portfolio\portfolio2\index.html`

**Sections:**

1. **Loading Screen** — CSS-animated logo reveal (3s cinematic, auto-dismisses)
2. **Hero** — tsParticles interactive canvas bg, massive name type, typewriter tagline, dual CTAs, profile photo
3. **About Me** — Bio paragraph, skills grid (Frontend/Backend/Cloud/AI), AI disciplines naturally woven in
4. **Projects** — 14 featured cards (domain-grouped), 3D hover tilt, tech stack badges, live/demo links
5. **Certifications** — Visual gallery of all 29 cert assets, grouped by category (AI, Coursera, Security, Quality, IT)
6. **Experience & Education** — GSAP-animated vertical timeline from CV
7. **Contact** — Static form (email displayed), LinkedIn + GitHub placeholder links (editable via /edit)
8. **Footer** — Minimal with nav links

**Special Features:**

- Custom animated cursor (dot + trailing ring, desktop only, hidden on touch)
- Dark/Light mode with CSS variable swap and GSAP transition
- GSAP ScrollTrigger staggered reveals on ALL sections
- `prefers-reduced-motion` respected — **ALL GSAP animations** use `gsap.matchMedia()`. Reduced-motion users see instant reveal instead of scroll-triggered entrance.

**SEO:**
- Full meta tags, Open Graph, Twitter Card
- JSON-LD `Person` schema
- Semantic HTML5, proper heading hierarchy H1→H2→H3
- All images have `alt` attributes

---

### Admin Panel (`#/edit` hash route)

- **Password modal**: `Jion122120@@` (no username)
- **Inline editing**: `contenteditable` on all text, with a floating toolbar
- **Add/Remove projects**: `document.getElementById('project-template').cloneNode(true)` appended to projects grid. Template is a hidden `<div id="project-template">` matching the card structure exactly.
- **Upload certifications**: `<input type="file">` reads as base64 via `FileReader`, stored in localStorage and rendered as cert card
- **Export JSON**: Button exports all edits as `portfolio-data.json` download
- **Import JSON**: Button re-imports from a saved JSON file (drag-and-drop or file picker)
- **Save/Discard/Publish**: Save → localStorage, Discard → reload, Publish → triggers Export JSON
- **Section reorder**: Drag handles on each section wrapper

---

## Verification Plan

### Visual Checks (file:// in Chrome)
1. Loading screen animates and auto-clears after 3s
2. Hero: particles render, typewriter cycles, CTA buttons work
3. Scroll: each section enters with staggered GSAP animation
4. Dark/Light toggle: smooth theme transition
5. Projects: 3D hover tilt + tech badges
6. Certifications: all 29 assets display (PDFs show styled card with SVG doc icon + "View PDF" link, images render as thumbnails)
7. Contact: email + form visible
8. Mobile (DevTools): all sections stack correctly, cursor hidden

### Admin Panel Checks
1. Navigate to `index.html#/edit` → password modal appears
2. Enter `Jion122120@@` → CMS toolbar activates
3. Click any text → becomes editable inline
4. Export JSON → file downloads
5. Import JSON → edits restore from file
6. Add new project card → appears in Projects section
