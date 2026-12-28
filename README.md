<div align="center">

# Capacitaciones SST

**A React + Supabase web app for workplace safety (SST) training: read the course PDF page by page, pass the quiz, and let admins track every attempt.**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=0B1220)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38BDF8?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%2B%20Postgres-3ECF8E?logo=supabase&logoColor=0B1220)
![UI language](https://img.shields.io/badge/UI-Spanish-f59e0b)

[Overview video](docs/media/capacitaciones-sst-overview.mp4) · [Architecture](#architecture) · [Quickstart](#quickstart) · [Routes](#routes-and-roles) · [Configuration](#configuration) · [Status](#status-and-limitations)

</div>

![](https://github.com/user-attachments/assets/9d117e75-0123-4936-b0d9-353f69af8f65)

*13-second overview · [repo-hosted MP4 backup](docs/media/capacitaciones-sst-overview.mp4) · [poster](docs/media/capacitaciones-sst-overview.png) · [rendering recipe](docs/media/src/) · attachment hosted in [issue #1](https://github.com/Samuel-Urrego/Capacitaciones-SST/issues/1)*

## What it is

**Capacitaciones SST** is a single-page React application for delivering a **Spanish-language workplace safety induction** (Seguridad y Salud en el Trabajo). Trainees sign in with email and password, read a PDF course as a page-flip book, then take a multiple-choice quiz loaded from a static JSON bank. Scores are stored in Supabase and shown on a results screen; administrators get a dashboard of every attempt, per-question answer details, an editable pass threshold, and a PDF export of the attempts report.

It is a **static frontend only** — there is no server code in this repository. Authentication, Postgres tables and access policies live in the Supabase project the app points at.

### The problem it solves

Safety inductions are often tracked on paper or in spreadsheets: nobody can prove an employee read the material or passed the quiz. This app turns the induction into a guided flow — course → quiz → recorded score — and gives the administrator a single view of who passed and at what threshold.

## Features

- 🎞️ **Flip-book course viewer** — `CoursePage` loads `/course.pdf` with `pdfjs-dist`, renders pages into `react-pageflip`, and stores `course_completed` in `localStorage` when the trainee reaches the end.
- 📝 **21-question quiz** — `QuizPage` reads `/questions.json` (question, options, `correctIndex`), scores answers in the browser and stores one `quiz_attempts` row plus one `quiz_answers` row per answered question.
- ⚙️ **Admin-configurable pass threshold** — `app_settings.pass_threshold` (row `id = 1`, default `70` when missing). Pass/fail is `percent >= threshold`.
- 📊 **Results screen** — animated ring chart of the score percentage, pass/fail state and the threshold used.
- 🛡️ **Role-guarded routes** — `RequireAuth` requires a Supabase session; `RequireAdmin` additionally requires `profiles.role === 'admin'` (non-admins are sent to `/course`, admins land on `/admin` after login).
- 🧾 **Admin dashboard** — totals for profiles and attempts, pass rate, attempts table, expandable per-question answers, threshold editing, and **PDF export** of attempts with `jsPDF` + `jspdf-autotable`.
- 📚 **Question bank viewer** — `/admin/questions` is a read-only admin page rendering the questions from `questions.json` with their correct answers.
- ✉️ **Email confirmation route** — `/auth/confirm` handles Supabase email confirmation links.
- 🎨 **Glassmorphism UI** — Tailwind CSS 4 utility classes with a shared `GlassBackground` and small `ui.jsx` component/icon set.

## Architecture

![Capacitaciones SST architecture](docs/architecture.svg)

Data flow in one paragraph: `App.jsx` wraps every route in `AuthProvider` (`src/lib/auth.jsx`), which listens to `supabase.auth.onAuthStateChange`, keeps the session user, and loads the user's row from `profiles`. Pages call the shared Supabase client (`src/lib/supabaseClient.js`) directly through PostgREST: the login pages call Auth, `QuizPage` reads `app_settings` and inserts into `quiz_attempts` / `quiz_answers`, and `AdminPage` reads `profiles`, `quiz_attempts`, `quiz_answers` and `app_settings` and updates the threshold. `CoursePage` and `AdminQuestionsPage` only need static files under `public/`.

### Supabase tables used by the code

The repository contains **no SQL migrations**; these columns are inferred from the queries in `src/pages`:

| Table / API | Columns referenced in code |
|---|---|
| `auth` (Supabase Auth) | `signUp`, `signInWithPassword`, `signOut`, `getSession`, `onAuthStateChange`, email confirmation |
| `profiles` | `id`, `role` (`'admin'` or regular user) — loaded with `select('*')` |
| `quiz_attempts` | `id`, `user_id`, `score`, `total`, `percent`, `passed` |
| `quiz_answers` | `attempt_id`, `question_id`, `selected_option`, `correct` |
| `app_settings` | `id` (`1`), `pass_threshold`, `updated_at` |

> `quiz_attempts.user_id` references `auth.users`, not `profiles`, so the admin page fetches attempts and profiles separately and joins them in JavaScript. The comment in `AdminPage.jsx` explains this explicitly.

## Quickstart

### Prerequisites

- Node.js 24 (pinned in `.node-version`) and `pnpm` (lockfile: `pnpm-lock.yaml`)
- A Supabase project with the tables above and email/password auth enabled

### 1. Install

```bash
git clone https://github.com/Samuel-Urrego/Capacitaciones-SST
cd Capacitaciones-SST
pnpm install --frozen-lockfile
```

### 2. Configure environment variables

Create a `.env` file at the repository root (`.env` is gitignored; `.env.example` lists the names):

```dotenv
VITE_SUPABASE_URL=https://<your-project-ref>.supabase.co
VITE_SUPABASE_ANON_KEY=<your-supabase-anon-key>
```

In Vite, `VITE_*` variables are **inlined into the client bundle at build time**. The anon key is designed to be public; protect your data with Row Level Security in Supabase.

### 3. Run locally

```bash
pnpm dev        # Vite dev server (default http://localhost:5173)
pnpm build      # production bundle in dist/
pnpm preview    # serve the production build locally
pnpm lint       # ESLint 9
```

To sign in as an administrator, create a user through the app (or the Supabase dashboard) and set `profiles.role = 'admin'` for that user.

## Routes and roles

| Route | Page | Access |
|---|---|---|
| `/` | `LandingPage` | Public — introduction and link to start training |
| `/login` | `LoginPage` | Public — sign in / sign up |
| `/auth/confirm` | `ConfirmEmailPage` | Public — handles email confirmation |
| `/course` | `CoursePage` | Signed-in user — PDF flip-book, marks course complete |
| `/quiz` | `QuizPage` | Signed-in user — redirects to `/course` until `course_completed` is set |
| `/results` | `ResultsPage` | Signed-in user — reads score from router state |
| `/admin` | `AdminPage` | `profiles.role === 'admin'` |
| `/admin/questions` | `AdminQuestionsPage` | `profiles.role === 'admin'` |

## Configuration

| Variable | Where | Notes |
|---|---|---|
| `VITE_SUPABASE_URL` | `.env` | Supabase project URL used by `src/lib/supabaseClient.js` |
| `VITE_SUPABASE_ANON_KEY` | `.env` | Supabase anon (publishable) key |
| `pass_threshold` | Supabase table `app_settings` (`id = 1`) | Pass percentage; default `70` if the row is missing; editable from `/admin` |

No other secrets or runtime configuration exist in the repository. Course content lives in `public/course.pdf`, the question bank in `public/questions.json`.

## Project structure

```text
Capacitaciones-SST/
├── public/
│   ├── course.pdf            # Training material shown by CoursePage
│   ├── questions.json        # 21 questions: id, question, options, correctIndex
│   └── favicon.png
├── src/
│   ├── App.jsx               # Routes, RequireAuth, RequireAdmin, lazy pages
│   ├── main.jsx              # React entry
│   ├── index.css             # Tailwind CSS 4 import + theme tokens
│   ├── components/
│   │   ├── GlassBackground.jsx
│   │   └── ui.jsx            # Card, Button, Input, Pill, icons
│   ├── lib/
│   │   ├── auth.jsx          # AuthProvider / useAuth (Supabase sessions + profile)
│   │   └── supabaseClient.js # createClient(VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY)
│   └── pages/                # Landing, Login, ConfirmEmail, Course, Quiz, Results, Admin, AdminQuestions
├── docs/
│   ├── architecture.svg      # Diagram shown above
│   └── media/                # Overview video, poster, rendering recipe
├── vercel.json               # SPA rewrite: /(.*) → /index.html
├── vite.config.js            # React + Tailwind plugins; ignores .vs/ and .atl/
├── eslint.config.js
└── package.json              # pnpm scripts: dev, build, lint, preview
```

## Testing & verification

There is **no automated test suite** in this repository. Verification comes from the build and linter, both run locally during this README pass:

| Command | Result |
|---|---|
| `pnpm install --frozen-lockfile` | Installed from `pnpm-lock.yaml` with pnpm 10.11.1 (Node 26.13.0; `.node-version` pins 24) |
| `pnpm build` | ✅ Built successfully in ~21 s — Vite reports a chunk-size warning (`CoursePage` chunk ≈ 529 kB, `index` ≈ 459 kB, `AdminPage` ≈ 430 kB) |
| `pnpm lint` | ✅ 0 errors, 1 warning — `react-refresh/only-export-components` in `src/lib/auth.jsx` (file exports both `AuthProvider` and `useAuth`) |

The built app was **not** exercised end-to-end against a live Supabase project in that pass (no test credentials were used), so login, quiz submission and admin queries are verified by code inspection only.

## Deployment

The app builds to static files (`dist/`) and is configured for Vercel:

- `vercel.json` rewrites every path to `/index.html`, so deep links such as `/admin/questions` work on refresh.
- Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in the Vercel project environment before building.
- Any static host with an SPA fallback works the same way.

## Status and limitations

- **No tests, no CI, no `LICENSE` file** in the repository.
- **No SQL migrations or RLS policies** are included. You must create the tables, enable RLS, and grant the anon role only the access it needs; otherwise your data is only as protected as your Supabase defaults.
- `public/questions.json` ships with `correctIndex` for every question and is served to the browser — **answers are visible to any trainee** who opens the file or DevTools, and scoring happens client-side. This is suitable for a training record, not for high-stakes proctored exams.
- `/admin/questions` is read-only: editing questions still means editing `public/questions.json` and redeploying.
- `course_completed` and the results screen state live in `localStorage` / router state, not in Supabase, so clearing storage resets them.
- The UI copy and question bank are in Spanish; there is no internationalization layer.

## License

No license file is included in this repository. Treat the code and course material as all rights reserved by the author unless a license is added.
