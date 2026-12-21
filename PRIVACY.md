# Privacy & Local-Only Data Notice

**Last updated: 21 December 2026 (v1.0.2)**

SUSS Command Centre (Unofficial) is a 100% local, client-side browser extension that processes and displays all academic information inside your own desktop or laptop browser. See also [TERMS.md](TERMS.md) for general Terms of Use and disclaimers.

## Zero Developer Servers

- **No Data Collection:** The developer operates **no servers, backend APIs, databases, analytics, or telemetry**. No personal or academic data is ever transmitted to the developer.
- **Read-Only Browser Requests:** All requests to SUSS portals are read-only HTTP `GET` requests (`manifest.json` enforces `script-src 'self'; object-src 'self'` with zero remote scripts).
- **Device Security:** Because all cached data and exported files stay on your own computer (or in a personal cloud folder like OneDrive if you choose one), safeguarding your computer, browser profile, exported files, and private `.ics` calendar links is your responsibility. Do not use the extension on a shared or public computer without clicking **Delete everything** afterwards, and never attach `suss-data.json`, grades, Student IDs, or cookies to public GitHub Issues.

## What the Extension Reads

When you complete **Guided Onboarding**, press **Refresh All**, or a scheduled sync runs, your browser performs read-only requests using your existing active sessions:

- **SUSS Learnova (Brightspace)** (`learnova.suss.edu.sg`): dynamic API version discovery (`/d2l/api/versions/`), session check (`/d2l/api/lp/{lp}/users/whoami` — your name and numeric identifier are not stored), active enrolled course offerings (`/enrollments/myenrollments/`), gradebook weights and released marks (`/grades/`, `/grades/values/myGradeValues/`), dropbox assignment and quiz deadlines (`/dropbox/folders/`, `/quizzes/`), Content TOC study units, folders, and files (`/content/toc`), course announcements (`/news/`), discussion forums (`/discussions/forums/`), and calendar events (`/calendar/events/myEvents/`).
- **Canvas** (`canvas.suss.edu.sg`): login check (`/api/v1/users/self` — your name and numeric ID are not stored), active courses, all course folders and file listings (`/folders`, `/files`), study unit modules (`/modules?include[]=items`), assignment groups and weights (`/assignment_groups`), assignment/quiz deadlines, released marks, discussions, announcements, calendar events, inbox thread summaries, and notification counts.
- **eServices** (`sims1.suss.edu.sg`): Student Portal login check, Academic Progression roadmap, eCourse Offer Confirmation status, Academic Profile (programme track, CU totals, GPA history), Course Timetable, Personalised Exam Timetable, Exam Results / release date notice, and eCourse Registration requests. Personal identity fields (full name, NRIC/FIN, Student ID) are skipped and not stored.
- **SUSSConnect** (`sussconnect.suss.edu.sg`): all subscribed topic folders, campus news, upcoming student events, and unread notification count.
- **SUSS Outlook *(optional browser-tab sync)*:** when you click **Enable & Sign in** for Outlook (`outlook.cloud.microsoft` / `outlook.office.com` / `outlook.office365.com`) and keep a signed-in tab open, the extension reads mail folder names/counts, recent message headers/previews, calendar appointments, Sticky Notes, and Microsoft To-Do tasks inside that tab and stores only sanitised metadata in `chrome.storage.local` (zero passwords, cookies, or bearer tokens ever leave the Outlook tab).
- **Personal Calendars *(optional)*:** `.ics` / `webcal://` links or local `.ics` files you explicitly add (fetched without cookies from the host you approve).
- **GitHub Release Updates *(anonymous)*:** checks `api.github.com` / `raw.githubusercontent.com` (`zeronett777-ux/suss-study-dashboard`) without cookies to check for new versions, show public release download counts, and verify `SHA-256` file hashes during 1-click auto-updates while preserving your local `chrome.storage.local` cache.

The extension never asks for, reads, copies, or stores your passwords or session cookies.

## Where Data Is Stored

- **Inside your browser:** `chrome.storage.local`, `localStorage`, and `IndexedDB` on your computer (including cached portal snapshots, score calculator weights, P/F simulation picks, module plans, scholarship shortlists, calendar feed settings, and study notes).
- **Optional local exports:** `SUSS-Dashboard.html`, `suss-calendar.ics`, `suss-data.json`, and `README.txt` inside Downloads or a folder you select, plus optional JSON backups when you click **Backup Data (.json)**.
- **Does Not Replace Official Records:** Local cached data can lag behind live portal changes or misinterpret layout updates — always verify directly against official SUSS portals (see [TERMS.md](TERMS.md)).

## Optional Copilot Study Brief

Clicking **Ask Copilot** generates a plain-text study summary locally in a dialog (omitting your name and ID). Nothing leaves your browser unless you copy and paste that text into an assistant yourself.

## Your Controls

- Toggle individual portal connectors on or off in **Sources and settings**.
- Export or back up local data anytime (private `.ics` feed URLs are redacted from `Export data (JSON)`).
- Click **Delete everything** to clear all extension-stored data from your browser, or uninstall the extension to remove browser storage completely.
