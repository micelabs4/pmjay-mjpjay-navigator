# Ayushman Sahayak — PMJAY / MJPJAY Patient Guide

A mobile-first, single-page web app that helps patients at Indian government
hospitals understand **PMJAY (Ayushman Bharat)** and **MJPJAY** before they
arrive — so they know whether they're likely eligible, what to bring, and
what to expect at the help desk.

> **This is an unofficial, independent informational tool.** It is not
> affiliated with the Government of India, the National Health Authority, or
> the Government of Maharashtra. Always confirm eligibility and document
> requirements with the Ayushman Mitra / Arogya Mitra desk at the hospital.

---

## Features

- **Check Eligibility** — 5 quick questions → a clear ✅ / ⚠️ / ❌ result card.
- **Enrollment Guide** — pick what you need to do (new enrollment, add family
  member, newborn, update details) and get a document checklist you can
  download as a text file.
- **Visit Readiness** — a live checklist that tells you 🟢 *Ready for Visit*
  or 🟠 *Missing Items* as you tick things off.

Built for **first-time smartphone users and elderly patients**: large
touch targets, high-contrast colours, minimal typing (buttons/dropdowns
instead of free text), and clear, short language throughout.

---

## Project structure

```
.
├── index.html      # The entire application — HTML, CSS, and JS in one file
├── README.md        # This file
└── .gitignore
```

Everything — markup, styling (`<style>`), and logic (`<script>`) — lives in
`index.html`. There is no build step, no framework, and no dependencies.

---

## How to run it

**Option 1 — just open it**
Double-click `index.html`, or drag it into any browser. That's it.

**Option 2 — a local server (recommended for testing on a phone)**
Some browsers restrict certain features (like file downloads) when a page is
opened directly from disk. A simple local server avoids that:

```bash
# Python 3
python3 -m http.server 8000

# or Node.js
npx serve .
```

Then visit `http://localhost:8000` on your computer, or
`http://<your-computer's-LAN-IP>:8000` on a phone connected to the same Wi-Fi.

---

## How to customize the content

All content that a hospital, NGO, or state health agency might want to edit
lives in one place near the top of the `<script>` block in `index.html`:

| What to change                              | Where                                  |
|----------------------------------------------|-----------------------------------------|
| Enrollment document checklists                | `CHECKLIST_DATA` object                 |
| Visit-readiness checklist items               | `READINESS_ITEMS` array                 |
| Eligibility rules (what counts as eligible)   | `evaluateEligibility()` function        |
| Result card wording                           | `RESULT_CONTENT` object                 |
| Colours, spacing, type                        | CSS custom properties in `:root`        |
| Helpline numbers / footer text                | `<footer class="app-footer">` in HTML   |

The eligibility logic is written as a single pure function
(`evaluateEligibility(answers) → { status, missing, notes }`) specifically so
the rules can be updated, extended, or replaced without touching any of the
rendering/UI code.

---

## Adding a backend later (Supabase)

The MVP intentionally stores everything as local JavaScript objects — no
backend is required to run it. If checklists or eligibility rules need to be
managed centrally (e.g. by a state health department) instead of hard-coded,
the code is structured so Supabase can be dropped in without restructuring:

1. Add the Supabase JS client (`<script type="module">` + `supabase-js`, or a
   bundler if the project grows beyond a single file).
2. Initialize once: `const supabase = createClient(SUPABASE_URL, ANON_KEY)`.
3. Replace `CHECKLIST_DATA` with an async fetch from a `document_checklists`
   table, shaped to match the same keys.
4. Replace the body of `evaluateEligibility()` with a call to a Supabase
   table or Edge Function, keeping the same function signature so no UI code
   needs to change.
5. See the `SUPABASE INTEGRATION NOTES` comment block directly in
   `index.html` for the exact spots to change.

---

## Accessibility & design notes

- Colour palette follows a calm, high-contrast Government of India digital
  service style: primary blue `#1A5FB4`, green `#138808`, saffron `#FF9933`,
  on a white/light-grey background.
- All interactive controls are real `<button>`, `<input>`, `<select>`, and
  `<label>` elements (not styled `<div>`s), so they work with keyboards,
  screen readers, and browser autofill/validation.
- Touch targets are at least 48–56px tall throughout.
- Focus states are always visible (a saffron outline) for keyboard users.
- Dynamic results (eligibility outcome, readiness status) are announced to
  screen readers via `aria-live` regions.
- `prefers-reduced-motion` is respected.

---

## Disclaimer

Scheme rules, required documents, and helpline numbers can change over time
and may vary by state or category. This tool is meant to reduce confusion
and help patients prepare — it is **not** a substitute for official
verification. Please confirm details with hospital staff or the official
PMJAY / MJPJAY helplines before relying on any result shown here.
