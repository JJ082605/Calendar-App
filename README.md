<div align="center">

# Calendar App

**A personal calendar with a React frontend, a Flask API and per-user sign-in.**

![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Clerk](https://img.shields.io/badge/Clerk-6C47FF?style=for-the-badge&logo=clerk&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white)

</div>

---

This is a calendar app I built to manage my own schedule. It started as a Python command-line tool and grew into a web app: a React + Vite frontend talks to a Flask REST API, users sign in with Clerk, and each user's events are stored separately in PostgreSQL (or in a local JSON file during development). The twist is **locked days**: mark an event as "solid" and nothing else can be booked on that date.

## ✨ Features

| | |
|---|---|
| 🗓️ **Four views** | Day, Week, Month and Year |
| ✏️ **Event editing** | Create, edit and delete events in a modal form |
| 🎨 **Colours** | Give each event its own colour |
| ⏰ **All-day or timed** | Mark an event as all-day or give it a start and end time |
| 🔒 **Locked days** | A "solid" event blocks any other event on the same date |
| ⚠️ **Overlap warning** | Warns when a new event starts at the same time as an existing one |
| 🔍 **Search** | Filter events by keyword from the toolbar |
| 📅 **Mini calendar** | Click any date in the sidebar to jump to it |
| 🌙 **Dark mode** | Toggle with the moon/sun icon; the choice is saved in the browser |
| ⌨️ **Shortcuts** | `←` / `→` to move, `T` to jump to today |
| 📱 **PWA** | Installable from the browser on desktop and mobile |
| 👤 **Sign-in** | Clerk authentication; each user sees only their own events |
| 🖥️ **Desktop build** | Electron wrapper with a tray icon (macOS and Windows build scripts) |

## ⚙️ How it works

```
 React + Vite (frontend/)                Flask API (Src/api.py)
 ┌──────────────────────┐   /api/*    ┌─────────────────────────┐
 │ Day/Week/Month/Year  │ ──────────▶ │ auth.py  Clerk JWT check│
 │ EventModal, Sidebar  │  Bearer JWT │ System.py locked/overlap│
 │ Clerk <SignIn/>      │ ◀────────── │ Event.py  CRUD          │
 └──────────────────────┘    JSON     └───────────┬─────────────┘
                                                  │
                          DATABASE_URL set? ──────┤
                                 yes │            │ no
                                     ▼            ▼
                        PostgreSQL (db.py)   Data/events.json
```

- **Auth:** `auth.py` verifies the Clerk JWT against `CLERK_JWKS_URL`. If that variable is not set (local dev), every request is treated as the user `"local"`.
- **Storage:** `Event.py` uses PostgreSQL through `db.py` when `DATABASE_URL` is set. The table is created on first use and rows are keyed by Clerk user ID. Without it, events go to `Data/events.json`, which all requests share.
- **Rules:** `System.py` checks for a locked event on a date and for start-time overlaps before a new event is saved.
- **JSON sync:** the toolbar `↓` / `↑` buttons call `sync.py`, which runs `git pull --rebase` or commits and pushes `Data/events.json`. This is a manual way to sync the JSON file through GitHub.

### API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Shows which env vars are set and whether the DB is reachable |
| GET | `/api/events` | All events for the current user, sorted by date and time |
| POST | `/api/events` | Create an event (`409` if the date is locked) |
| PUT | `/api/events/<idx>` | Update an event by its sorted index |
| DELETE | `/api/events/<idx>` | Delete an event by its sorted index |
| GET | `/api/check-solid?date=` | Is there a locked event on this date? |
| GET | `/api/check-overlap?date=&stime=` | Does this start time clash? |
| POST | `/api/sync/pull` | Pull the latest `events.json` from GitHub |
| POST | `/api/sync/push` | Commit and push `events.json` to GitHub |

The event endpoints need a Clerk JWT in `Authorization: Bearer <token>` when `CLERK_JWKS_URL` is set.

Event shape:

```json
{
  "date":   "2026-06-15",
  "stime":  "09:00",
  "etime":  "10:00",
  "event":  "Team standup",
  "solid":  false,
  "color":  "blue",
  "allday": false
}
```

## 🚀 Getting started

**Requirements:** Python 3.10+, Node.js 18+. A [Clerk](https://clerk.com) app is only needed if you want sign-in locally.

### 1. Backend

```bash
pip install -r requirements.txt
python Src/api.py          # runs on http://localhost:5001
```

Optional backend settings (in your shell or a `.env` file):

```
CLERK_JWKS_URL=    # leave empty to skip auth (all requests become user "local")
DATABASE_URL=      # leave empty to use Data/events.json instead of Postgres
ALLOWED_ORIGINS=   # comma-separated CORS origins, defaults to *
```

### 2. Frontend

Create `frontend/.env.local`:

```
VITE_CLERK_PUBLISHABLE_KEY=pk_test_...   # from the Clerk dashboard → API Keys
VITE_API_URL=                            # leave empty; Vite proxies /api to localhost:5001
```

Then:

```bash
cd frontend
npm install
npm run dev                # runs on http://localhost:5173
```

`start.sh` starts both at once (it expects a Python virtualenv in `venv/`).

### Other scripts (in `frontend/`)

| Command | What it does |
|---------|--------------|
| `npm run build` | Production build into `frontend/dist` |
| `npm run lint` | ESLint |
| `npm run electron:dev` | Vite + Electron desktop window |
| `npm run electron:dist:mac` / `electron:dist:win` | Desktop installers (dmg / nsis) |
| `npm run cap:prepare` | Build and sync for Capacitor (iOS) |

### Tests

```bash
pytest Tests/
```

### Command-line version

The original CLI still works with the JSON file:

```bash
python Src/Main.py
```

## ☁️ Deploying

**Backend (Render):** `render.yaml` and `Procfile` run `gunicorn --chdir Src api:app`. Set `DATABASE_URL`, `CLERK_JWKS_URL` and `ALLOWED_ORIGINS` in the Render dashboard. Render's filesystem is not persistent, so use PostgreSQL there, not the JSON file.

**Frontend (Vercel):** set the root directory to `frontend` and the output directory to `dist`, and set `VITE_CLERK_PUBLISHABLE_KEY` and `VITE_API_URL` (your Render backend URL).

## 📁 Project layout

```
.
├── Data/
│   └── events.json           # JSON event store for local dev
├── Src/
│   ├── api.py                # Flask REST API
│   ├── auth.py               # Clerk JWT verification
│   ├── db.py                 # PostgreSQL storage (used when DATABASE_URL is set)
│   ├── Event.py              # Event model and CRUD; picks DB or JSON
│   ├── System.py             # Locked-day and overlap checks
│   ├── sync.py               # git pull/push for Data/events.json
│   └── Main.py               # Original command-line interface
├── Tests/
│   └── test_system_event.py  # pytest suite
├── frontend/
│   ├── electron/             # Electron main + preload scripts
│   ├── public/               # favicon and icons
│   ├── src/
│   │   ├── App.jsx           # Root component: state, toolbar, view switching
│   │   ├── main.jsx          # ClerkProvider setup
│   │   ├── api.js            # Axios calls to the Flask API
│   │   ├── components/       # DayView, WeekView, MonthView, YearView,
│   │   │                     # EventModal, EventPopover, MiniCalendar, Sidebar
│   │   └── utils/            # Colour and date helpers
│   ├── capacitor.config.json # Capacitor (iOS) config
│   ├── vite.config.js        # Vite, PWA manifest and /api dev proxy
│   └── package.json
├── Procfile                  # gunicorn start command
├── render.yaml               # Render service definition
├── requirements.txt          # Python dependencies
└── start.sh                  # Starts API and frontend together
```
