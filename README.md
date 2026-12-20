# StudyPulse — Smart Study Planner

A browser-based personal study tracker that turns daily study logs into clear weekly progress, subject analytics, and automatic revision alerts—with no login or backend server required.

## Live Demo
🔗 **Try the app here:** https://rajarampal505-glitch.github.io/study-planners-/

## Features Implemented
- **F1 — Add & Validate Entry:** Log study sessions with date, subject, optional topic, minutes studied, and a 1–5 confidence rating. Rejects blank fields, invalid/future dates, and non-positive numbers.
- **F2 — Saved History:** All sessions are stored locally in the browser using `localStorage` and displayed newest first. Data persists across page refreshes.
- **F3 — Edit & Delete:** Edit or remove any saved session at any time; dashboard totals, charts, progress bars, and alerts update immediately.
- **F4 — Filter & Search:** Search sessions by keyword (subject or topic), filter by subject, or filter by a custom date range.
- **F5 — Goal & Dashboard:** Tracks total hours studied over the rolling last 7 days (today + past 6 days), displays a proportional subject time chart, identifies the weakest subject by lowest average confidence, and tracks progress toward an editable weekly study-hours goal.
- **F6 — Smart Alerts:** Automatically warns when a subject hasn't been studied for 3+ days and calculates how many hours short (or ahead) you are of your weekly target.

### Bonus Features
- **Focus Sprint Timer:** Built-in 25-minute Pomodoro timer that can pre-fill elapsed minutes directly into the Log Session form.
- **Study Coach:** Highlights your lowest-confidence subject and suggests a focused review session.
- **Responsive Multi-Page Navigation:** Dedicated Home, Dashboard, Log Session, and History views with a desktop top bar and mobile bottom navigation bar.

## Tools & Technologies Used
- **Languages:** HTML5, CSS3, Vanilla JavaScript (single-file architecture, zero external libraries)
- **Storage:** Browser `localStorage` (with safe fallback)
- **Code Editor:** TrebEdit (Android)
- **Hosting:** GitHub Pages
- **AI Tools Used:** Google Gemini (used for code generation, debugging, and UI design)

## How to Run Locally
1. Download `index.html` from this repository.
2. Open `index.html` in any modern web browser (Chrome, Edge, Safari, or Firefox) on a laptop or phone.
