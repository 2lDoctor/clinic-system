# Clinic System Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a sellable clinic website system for physiotherapy/doctor practices, starting from a single understandable HTML page and expanding to multi-page site, patient portal, and admin dashboard — with every line of code explained line-by-line so the user understands what they own.

**Architecture:** Phase-based, single-file-first approach. Phase 0-1 use plain HTML5 + Tailwind CSS via CDN + vanilla JavaScript in one file. No build tools, no npm, no frameworks, no compilation. Later phases add multi-page HTML structure and client-side logic with vanilla JS. Each phase produces a working, browser-openable deliverable before the next begins. Nothing touches any existing clinic website.

**Tech Stack:** HTML5, Tailwind CSS (CDN script, no install), vanilla JavaScript (no modules, no build step), browser DevTools for verification.

**Spec:** This plan implements the clinic system design agreed in conversation: website first (not app), educational/line-by-line understanding, separate folder, do not touch existing clinic site, 3-5 hours/week constraint, sellable as fixed-price package to clinics.

---

## Global Constraints

- 3-5 hours/week total across build, learn, and sell.
- Every line of code must be explainable by the user; no unexplained copy-paste.
- No `npm install`, no build tools, no framework compilation, no package manager.
- Do not touch or modify any existing clinic website or its files.
- Build in a separate folder (`~/clinic-system/`) isolated from all other projects.
- Phase 1 must be a single HTML file openable directly in a browser (double-click to open).
- No mobile app / App Store / native code.
- Tailwind via CDN script only (no `tailwind.config.js`, no build step).
- JavaScript is vanilla, ES5-compatible syntax where possible, no `import`/`export`.

---

## Review Focus

These are the input classes or failure modes most likely to bite a person using this software, each pinned to the task that owns the code:

1. **User pastes code they cannot explain** → Pinned to every task via the "What this teaches you" line and the end-of-phase line-by-line review (Task 1.7).
2. **Browser does not render HTML correctly** → Pinned to each phase via "Open `index.html` in browser and verify" step.
3. **Tailwind class not applying** → Pinned to styling tasks via "Verify with browser inspector (right-click → Inspect)" step.
4. **JavaScript error breaks the page** → Pinned to JS tasks via "Open browser Console tab, confirm no red errors" step.
5. **Mobile layout broken on small screens** → Pinned to layout tasks via "Resize browser to 375px width, confirm layout stacks vertically" step.

---

## File Structure

Files created across all phases:

| File | Responsibility | Phase |
|------|---------------|-------|
| `index.html` | Single-page clinic website: nav, hero, services, about, contact, footer | 0-1 |
| `css/style.css` | Small custom CSS overrides (only what Tailwind can't express cleanly) | 2+ |
| `js/app.js` | Shared vanilla JavaScript (mobile nav toggle, form handling) | 2+ |
| `about.html` | Standalone About page (team, story, credentials) | 2 |
| `services.html` | Standalone Services page (detailed treatment list) | 2 |
| `contact.html` | Standalone Contact page (form, address, phone, map placeholder) | 2 |
| `portal.html` | Patient login + dashboard placeholder | 3 |
| `admin.html` | Clinic staff dashboard placeholder | 4 |
| `docs/superpowers/plans/2026-12-30-clinic-system.md` | This plan | 0 |

---

## Phase 0: Project Setup & Hello World

**Goal:** Create the project folder and a single HTML file that opens in a browser and shows text. Establish the "double-click to open" workflow.

**Deliverables:**
- `~/clinic-system/index.html` — contains only `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>`, and the text "Hello, Clinic System"

**Hours:** 1 hour (fits in one 3-5 hour week session)

**Exit criteria:**
- File exists at `~/clinic-system/index.html`
- Double-clicking `index.html` opens in default browser
- Browser shows "Hello, Clinic System"
- User can point to each HTML tag and say what it does

---

## Phase 1: Single-Page Clinic Website

**Goal:** Build a complete, professional one-page clinic website inspired by Inspire Physio Clinic — navigation, hero, services, about, contact, footer — all in `index.html`.

**Deliverables:**
- `index.html` — full single-page site with Tailwind styling via CDN
- Every tag, class, and attribute explained to the user

**Hours:** 8-12 hours (spread across 2-4 weeks at 3-5 hrs/week)

**Exit criteria:**
- Page opens in browser and shows all six sections
- Responsive: looks fine on desktop and when browser is resized to 375px width
- User can explain what `<nav>`, `<section>`, `<form>`, `class="..."`, and `href="#"` do
- No console errors
- User signs off on Phase 1 before Phase 2 begins

---

### Task 0.1: Create project folder and Hello World HTML

**Files:**
- Create: `~/clinic-system/index.html`

**Interfaces:**
- Consumes: nothing (first task)
- Produces: `index.html` with valid HTML5 skeleton

- [ ] **Step 1: Write the failing verification**

Open `~/clinic-system/index.html` in browser. Expected: file does not exist yet, or shows blank/old content.

- [ ] **Step 2: Create `index.html` with HTML5 skeleton**

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Clinic System</title>
  </head>
  <body>
    <h1>Hello, Clinic System</h1>
  </body>
</html>
```

- [ ] **Step 3: Verify in browser**

Double-click `index.html`. Expected: browser tab shows "Clinic System", page shows "Hello, Clinic System" as a heading.

- [ ] **Step 4: Explain line-by-line**

Walk through `<!DOCTYPE html>`, `<html>`, `<head>`, `<meta>`, `<title>`, `<body>`, `<h1>`. User should be able to say what each one does in their own words.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "phase 0: hello world html skeleton"
```

*(Skip git commit if no repo initialized yet — user preference.)*

**What this teaches you:** The basic structure of every HTML page. `<!DOCTYPE html>` tells the browser this is HTML5. `<html>` wraps everything. `<head>` holds metadata (not visible on page). `<body>` holds visible content. `<h1>` is the main page heading.

---

### Task 1.1: Add Tailwind CSS via CDN

**Files:**
- Modify: `~/clinic-system/index.html`

**Interfaces:**
- Consumes: `index.html` from Task 0.1
- Produces: `index.html` with Tailwind CSS loaded from CDN

- [ ] **Step 1: Add Tailwind script to `<head>`**

Insert inside `<head>`:

```html
<script src="https://cdn.tailwindcss.com"></script>
```

- [ ] **Step 2: Add a Tailwind class to verify it loads**

Change `<h1>Hello, Clinic System</h1>` to:

```html
<h1 class="text-6xl font-bold text-blue-600">Hello, Clinic System</h1>
```

- [ ] **Step 3: Verify in browser with inspector**

Double-click `index.html`. Right-click the heading → Inspect. Expected: heading is very large (6xl), bold, blue. If not, Tailwind CDN did not load (check internet connection).

**What this teaches you:** Tailwind CSS is a library of pre-made styles. `class="text-6xl font-bold text-blue-600"` means: extra-extra-large text, bold weight, blue color. The `<script>` tag downloads Tailwind so the browser knows what those classes mean.

---

### Task 1.2: Add navigation bar

**Files:**
- Modify: `~/clinic-system/index.html`

**Interfaces:**
- Consumes: `index.html` from Task 1.1
- Produces: `index.html` with a `<nav>` at the top containing links

- [ ] **Step 1: Add `<nav>` after `<body>` opens**

```html
<nav class="bg-white shadow p-4">
  <div class="max-w-7xl mx-auto flex justify-between items-center">
    <div class="text-xl font-bold text-blue-700">ClinicName</div>
    <div class="space-x-6">
      <a href="#" class="text-gray-600 hover:text-blue-600">Home</a>
      <a href="#" class="text-gray-600 hover:text-blue-600">Services</a>
      <a href="#" class="text-gray-600 hover:text-blue-600">About</a>
      <a href="#" class="text-gray-600 hover:text-blue-600">Contact</a>
    </div>
  </div>
</nav>
```

- [ ] **Step 2: Verify in browser**

Double-click `index.html`. Expected: navigation bar at top with clinic name on left and four links on right. Links change color on hover.

- [ ] **Step 3: Explain line-by-line**

User explains: `<nav>` (navigation landmark), `<a>` (anchor/link), `href="#"` (link goes nowhere yet — placeholder), `class="bg-white shadow p-4"` (white background, drop shadow, padding), `flex justify-between` (layout: space items apart).

**What this teaches you:** Semantic HTML (`<nav>` means "this is navigation") and how links work (`href` = hyperlink reference). Tailwind classes stack: multiple classes separated by spaces.

---

### Task 1.3: Add hero section

**Files:**
- Modify: `~/clinic-system/index.html`

**Interfaces:**
- Consumes: `index.html` from Task 1.2
- Produces: `index.html` with hero section below nav

- [ ] **Step 1: Add hero section after `</nav>`**

```html
<section class="py-20 bg-blue-50 text-center">
  <div class="max-w-7xl mx-auto px-4">
    <h2 class="text-4xl font-bold text-gray-900 mb-4">Move Better. Feel Better.</h2>
    <p class="text-lg text-gray-600 mb-8">Physiotherapy and rehabilitation for active recovery.</p>
    <a href="#contact" class="bg-blue-600 text-white px-6 py-3 rounded hover:bg-blue-700">Book Appointment</a>
  </div>
</section>
```

- [ ] **Step 2: Verify in browser**

Double-click `index.html`. Expected: large centered heading, paragraph below it, blue button below paragraph. Button changes to darker blue on hover.

- [ ] **Step 3: Explain line-by-line**

User explains: `<section>` (groups related content), `py-20` (vertical padding), `bg-blue-50` (very light blue background), `text-center` (center text), `max-w-7xl mx-auto` (constrained width, centered horizontally), `mb-4` (margin bottom), `rounded` (rounded corners).

**What this teaches you:** `<section>` groups thematically related content. `href="#contact"` is an anchor link that jumps down the page to the contact section. `mb` = margin-bottom, `p` = padding, `bg` = background color.

---

### Task 1.4: Add services section

**Files:**
- Modify: `~/clinic-system/index.html`

**Interfaces:**
- Consumes: `index.html` from Task 1.3
- Produces: `index.html` with services grid

- [ ] **Step 1: Add services section after hero**

```html
<section class="py-20">
  <div class="max-w-7xl mx-auto px-4">
    <h3 class="text-3xl font-bold text-gray-900 text-center mb-12">Our Services</h3>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
      <div class="p-6 border rounded-lg bg-white">
        <h4 class="text-xl font-bold mb-2">Sports Injury</h4>
        <p class="text-gray-600">Recovery for sprains, strains, and athletic injuries.</p>
      </div>
      <div class="p-6 border rounded-lg bg-white">
        <h4 class="text-xl font-bold mb-2">Back Pain</h4>
        <p class="text-gray-600">Treatment for lower back and neck pain.</p>
      </div>
      <div class="p-6 border rounded-lg bg-white">
        <h4 class="text-xl font-bold mb-2">Post-Surgery</h4>
        <p class="text-gray-600">Rehabilitation after orthopedic surgery.</p>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Verify in browser**

Double-click `index.html`. Expected: three service cards. On wide browser: side by side. On narrow browser (375px): stacked vertically.

- [ ] **Step 3: Verify mobile layout**

Resize browser to ~375px width. Expected: cards stack, not squashed side-by-side.

**What this teaches you:** `<div>` is a generic container. `grid` creates a grid layout. `grid-cols-1 md:grid-cols-3` means one column on mobile, three columns on medium screens and up. `gap-8` is space between cards. `border rounded-lg` adds a border and rounded corners.

---

### Task 1.5: Add about section

**Files:**
- Modify: `~/clinic-system/index.html`

**Interfaces:**
- Consumes: `index.html` from Task 1.4
- Produces: `index.html` with about section

- [ ] **Step 1: Add about section after services**

```html
<section class="py-20 bg-gray-50">
  <div class="max-w-7xl mx-auto px-4">
    <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
      <div>
        <h3 class="text-3xl font-bold text-gray-900 mb-4">Why Choose Us?</h3>
        <p class="text-gray-600 mb-4">Experienced physiotherapists dedicated to your recovery.</p>
        <p class="text-gray-600 mb-4">Book your first session and take the first step toward feeling better.</p>
      </div>
      <div class="h-64 bg-blue-200 rounded-lg flex items-center justify-center">
        <span class="text-blue-700 font-medium">Clinic photo / video placeholder</span>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Verify in browser**

Double-click `index.html`. Expected: two-column layout on desktop (text left, placeholder box right), stacked on mobile.

- [ ] **Step 3: Explain line-by-line**

User explains: `bg-gray-50` (light gray background), `items-center` (vertical centering in grid), `h-64` (fixed height 16rem), `flex items-center justify-center` (center content inside the placeholder box).

**What this teaches you:** Two-column layout with responsive collapse. `items-center` aligns children vertically. Placeholder content (the blue box) stands in for an image until we add real images later.

---

### Task 1.6: Add contact section with form

**Files:**
- Modify: `~/clinic-system/index.html`

**Interfaces:**
- Consumes: `index.html` from Task 1.5
- Produces: `index.html` with contact section and `<form>`

- [ ] **Step 1: Add contact section after about**

```html
<section id="contact" class="py-20">
  <div class="max-w-7xl mx-auto px-4">
    <h3 class="text-3xl font-bold text-gray-900 text-center mb-12">Get in Touch</h3>
    <form class="max-w-lg mx-auto space-y-4" action="#" method="POST">
      <div>
        <label for="name" class="block text-gray-700 font-medium">Full Name</label>
        <input type="text" id="name" name="name" required class="w-full border p-2 rounded" />
      </div>
      <div>
        <label for="email" class="block text-gray-700 font-medium">Email</label>
        <input type="email" id="email" name="email" required class="w-full border p-2 rounded" />
      </div>
      <div>
        <label for="message" class="block text-gray-700 font-medium">Message</label>
        <textarea id="message" name="message" rows="4" required class="w-full border p-2 rounded"></textarea>
      </div>
      <button type="submit" class="bg-blue-600 text-white px-6 py-3 rounded hover:bg-blue-700">Send Message</button>
    </form>
  </div>
</section>
```

- [ ] **Step 2: Verify in browser**

Double-click `index.html`. Expected: form with name, email, message fields and submit button. Required fields show browser validation if submitted empty.

- [ ] **Step 3: Explain line-by-line**

User explains: `<form>` (collects user input), `<label>` (describes field), `<input>` (single-line input), `<textarea>` (multi-line input), `required` (browser won't submit if empty), `type="email"` (browser validates email format), `action="#"` (form submits to nowhere yet — placeholder).

**What this teaches you:** Forms collect user data. `label` connects text to input via `for`/`id` matching. `required` is built-in browser validation. `action` and `method` define where form data goes (we leave them as placeholders for now).

---

### Task 1.7: Add footer

**Files:**
- Modify: `~/clinic-system/index.html`

**Interfaces:**
- Consumes: `index.html` from Task 1.6
- Produces: `index.html` with footer, completing Phase 1

- [ ] **Step 1: Add footer before `</body>`**

```html
<footer class="py-8 bg-gray-900 text-white text-center">
  <p class="text-gray-400">&copy; 2026 Clinic System. All rights reserved.</p>
</footer>
```

- [ ] **Step 2: Verify full page**

Double-click `index.html`. Expected: page shows nav, hero, services, about, contact, footer in order. Footer is dark with white text at bottom.

- [ ] **Step 3: Phase 1 line-by-line review**

Go through the entire `index.html` top to bottom. User explains each tag, class, and attribute in their own words. Any line the user cannot explain gets rewritten or simplified until they can.

- [ ] **Step 4: User sign-off**

User confirms: "I understand every line of this file. I am ready for Phase 2."

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "phase 1: single-page clinic website complete"
```

**What this teaches you:** `<footer>` is a landmark for page closing info. `&copy;` is the HTML entity for © symbol. The page is now a complete, deployable single-file website.

---

## Phase 2: Multi-Page Website

**Goal:** Split the single page into separate HTML pages (About, Services, Contact) with shared navigation. Introduce a minimal shared CSS file if needed.

**Deliverables:**
- `about.html`, `services.html`, `contact.html`
- `css/style.css` (optional, minimal)
- `js/app.js` (optional, mobile menu toggle)

**Hours:** 6-10 hours

**Exit criteria:**
- All pages link to each other via `<a href="...">`
- Each page opens independently in browser
- Navigation highlights current page (manual class or simple JS)
- User still understands every line in each file

---

## Phase 3: Patient Portal (Login + Dashboard Placeholder)

**Goal:** Add patient-facing area: login page, dashboard placeholder where patients would view appointments and records.

**Deliverables:**
- `portal.html` — login form + dashboard view (toggle via vanilla JS)
- Client-side only (no backend, localStorage demo if appropriate)

**Hours:** 8-12 hours

**Exit criteria:**
- Login form with email/password fields
- Dashboard shows "Welcome, [Name]" after mock login
- Logout returns to login
- No real authentication (demo only — clearly labeled)

---

## Phase 4: Admin Dashboard (Clinic Staff)

**Goal:** Add staff-facing area: view appointments, manage patient list, basic invoice view.

**Deliverables:**
- `admin.html` — dashboard with tables/lists
- Print-friendly invoice via `window.print()` or basic CSS print styles

**Hours:** 8-12 hours

**Exit criteria:**
- Staff can see list of patients (mock data)
- "Print invoice" button works in browser
- User understands every line

---

## Phase 5: Packaging & Selling

**Goal:** Turn the codebase into a sellable package for clinics: branding instructions, content replacement guide, pricing, delivery process.

**Deliverables:**
- `SELLING.md` — how to sell the package to clinics
- `CUSTOMIZE.md` — how a clinic changes colors, logo, text
- Price list: £3,500–£6,000 one-time setup
- Demo link or file you can show a clinic owner

**Hours:** 4-6 hours

**Exit criteria:**
- You can open `index.html` on your laptop and show a clinic owner
- You know what to charge and how to deliver
- £100k path: 17-29 clinics at £3,500-£6,000 each

---

## Milestones & Success Metrics

| Milestone | Target | Success Metric |
|-----------|--------|----------------|
| Phase 0 complete | Week 1 | `index.html` opens in browser |
| Phase 1 complete | Weeks 2-4 | Single-page site signed off by user |
| Phase 2 complete | Weeks 5-7 | Multi-page site navigable |
| First clinic demo | Week 8+ | Show `index.html` to one clinic owner |
| First sale | Month 3+ | One clinic pays £3,500+ |

---

## Verification Before Each Phase Transition

Before moving from Phase N to Phase N+1:
1. All files in Phase N open in browser without errors.
2. User can explain every line of code in Phase N files.
3. Browser Console tab shows no red errors.
4. Page renders correctly at 375px width (mobile) and 1024px width (desktop).
5. User explicitly says "I'm ready for the next phase."

---

## Self-Review

**1. Spec coverage:** Every requirement (website first, no touch existing site, line-by-line understanding, 3-5 hrs/week, no build tools, separate folder, sellable package) maps to a phase or constraint above. No gaps.

**2. Step scan:** Every task has unambiguous steps with checkable results (open browser, verify layout, explain line). No step says "handle edge cases" or "add appropriate validation" without specificity.

**3. Type consistency:** HTML5 is not typed, but class names and IDs are consistent across tasks (e.g., `bg-blue-600`, `max-w-7xl`, `id="contact"`).

**4. Review Focus:** All five failure modes are pinned to specific tasks with verification steps.

**5. Proportion:** Plan is ~2x the length of the design doc — appropriate for a multi-phase build plan, not a transcript of code. No function bodies beyond what Tailwind/HTML require.

---

**Plan complete and saved to `docs/superpowers/plans/2026-12-30-clinic-system.md`.**

Please review the plan. Does it capture what you want?

**Execution approach:** For this plan I recommend **Native** (I implement every task myself in this session), because the tasks are tightly sequential (each phase depends on the previous one's HTML structure) and the user wants to understand every line — having me explain each step directly works better than handing off to subagents.

**Does the plan capture what you want, and should we start with Phase 0, Task 0.1?**
