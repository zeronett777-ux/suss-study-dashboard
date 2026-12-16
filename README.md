# SUSS Command Centre (Unofficial)

![Version](https://img.shields.io/badge/release-v0.8.3-2c5ea8)
![GitHub Downloads](https://img.shields.io/github/downloads/zeronett777-ux/suss-study-dashboard/total?label=GitHub%20downloads&color=0e7490)
![Platform](https://img.shields.io/badge/browser-Chrome%20%26%20Edge%20(MV3)-1f7a4c)
![Privacy](https://img.shields.io/badge/privacy-100%25%20local%20%26%20read--only-b45d09)
![Licence](https://img.shields.io/badge/licence-Personal%20SUSS%20Use%20Only-646057)

**A centralised, real-time academic Command Centre rendered locally on your own desktop or laptop — built for SUSS Undergraduate and Postgraduate students.**

**[Try Live Interactive Demo](https://suss-command-centre-mockup.prototype-01.workers.dev/)** · **[Download v0.8.3 for Chrome & Edge (.zip)](https://github.com/zeronett777-ux/suss-study-dashboard/releases/latest)** · **[60-Second Setup](#install-in-60-seconds-auto-populates-from-your-logins)** · **[Privacy & Legal](#is-this-safe-30-second-trust-check)**

---

## Why I built this

Every semester at SUSS means bouncing across at least four places just to stay on top of coursework: **Canvas** for deadlines and TMA/GBA scores, **eServices** for credit units, academic progression, course offers, exam seats, and GPA, **SUSSConnect** for campus advisories, and your own **Google / Apple / Outlook calendar** to check for work or family clashes.

This extension pulls everything your own browser logins can already see into **one centralised dashboard rendered right on your own laptop or desktop** — so you can open one tab and immediately know what is due next, where your GPA stands, which modules run over the next 3 years, and whether anything clashes with your schedule.

---

## Is this safe? (30-second trust check)

Before loading any unpacked browser extension, you should be skeptical. Here is the exact security model:

| Question | Answer |
|---|---|
| **Does it ask for my SUSS password?** | **No.** It uses the browser sessions you are already signed into. |
| **Does any data leave my computer?** | **No.** Zero external servers, zero databases, zero analytics, zero trackers. Everything lives in your browser's local `chrome.storage.local`. |
| **Does it read or store my NRIC, Student PI, or full name?** | **No.** eServices identity fields are skipped by the parser, and Canvas `/users/self` is only used to verify your login session (neither your name nor user ID is stored). |
| **Can it submit work, confirm/drop courses, or pay fees?** | **No.** Every request is strictly read-only `GET`. It never clicks Submit, Confirm, Drop, or Pay. |
| **How can I verify zero data leaves my laptop?** | Open Chrome/Edge DevTools (`Network` tab) anytime: every request goes strictly via read-only `GET` to `canvas.suss.edu.sg`, `sims1.suss.edu.sg`, and `sussconnect.suss.edu.sg` — zero external servers, zero analytics, zero telemetry. |

> *Unofficial community tool — not affiliated with or endorsed by Singapore University of Social Sciences (SUSS). Provided strictly "AS IS" under the [Personal SUSS Student Use Licence (All Rights Reserved)](LICENSE) and [Terms of Use & Legal Disclaimer](TERMS.md) (Singapore law). All data stays 100% on your own device; please always check and verify against the actual data on official SUSS Canvas and eServices portals, as the author is not liable for any discrepancies, errors, missed deadlines/exams, course offer/registration issues, device data exposure, or losses to the maximum extent permitted by law. Read [TERMS.md](TERMS.md) and [PRIVACY.md](PRIVACY.md) before installing.*

---

## Screenshots & Themes (Sanitised Demo)

*All screenshots below use generic placeholder modules with personal scores, GPA, and degree progress omitted.*

| Theme & Feature | Preview |
|---|---|
| **Overview — Warm Paper (Light)**<br>Hero Command Bar, Quick Search (`/`), Portal Strip, Live Countdowns, KPI Tiles | ![Overview Warm Paper](docs/screenshots/01-overview-warm-paper.png) |
| **Dark Mode + Front Floating Bubbles & Lighting Panel**<br>Front-elevated lighting popover (`z-index: 10015`) + click-through `Bubbles (Front)` & 9 lighting presets | ![Dark Mode Sunset Aurora](docs/screenshots/02-dark-aurora-lighting-panel.png) |
| **Course Command Cards — Deep Ocean Breathing FX**<br>Active semester courses with tutorial groups, Canvas score badges, exam seats, and Clash alerts | ![Course Command Cards](docs/screenshots/03-overview-ocean-course-cards.png) |
| **3-Year Academic Progression Roadmap — Chroma Rainbow Wave**<br>Filterable `2027–2029` `Available (EVE)` modules and graduation CU breakdown | ![Modules Roadmap](docs/screenshots/04-modules-suss-navy-roadmap.png) |
| **Interactive GPA What-If Simulator — Midnight Slate Dark**<br>Test expected grades & P/F conversions to preview Projected SGPA, CGPA, and Honours band | ![GPA What-If Simulator](docs/screenshots/05-grades-slate-gpa-simulator.png) |
| **Unified Calendar & Clash Finder — Sage + Edge Matrix FX**<br>Merges SUSS exams/deadlines with Google, Apple & Outlook calendars and flags overlapping times | ![Calendar Clash Finder](docs/screenshots/06-calendar-sage-clash-finder.png) |

---

## What this dashboard tracks for you

### 1. Real-time semester command (`Overview` & `Attention`)
- **Works for Undergrad & Postgrad:** Automatically detects your programme level from eServices and adapts the header (**SUSS Undergraduate Command Centre** or **SUSS Postgraduate Command Centre**).
- **This Semester Course Cards:** Rolls up each active course into one card with your **tutorial/resit group** (`T01`, `T02`, `R01`), **released Canvas scores** (colour-coded), **exam date & seat**, and **missing submission alerts**, with direct 1-click links into Canvas.
- **Live Countdown Spotlight:** Highlights urgent open actions alongside day countdowns to upcoming exams, deadlines, SUSS events, and **official exam results release dates** auto-parsed from eServices.
- **Priority Action List (`Attention`):** Ranks every open, late, or missing item by priority with exact sign-in links, plus SUSSConnect notices tagged for relevance (`Yes: <COURSE>`, `Likely`, `General`).
- **Clickable KPI Tiles & Live Tab Badges:** Click CU Cleared, CGPA, In-Progress Courses, or Attention counts to jump straight to that filtered view.

### 2. Degree progression & 3-year module planning (`Modules` & `Journey`)
- **Interactive Remaining Modules & Graduation CGPA Planner:** Auto-builds a balanced, fastest, or ultra-light multi-semester schedule from `StudentAcademicProgression.aspx`, and lets you **pin modules to specific future semesters**, **add unassigned Free/Minor/Major Electives**, and assign **target grades or planned P/F shields** to preview your **Projected Final Graduation CGPA & Honours Classification** live.
- **3-Year Progression Roadmap (`StudentAcademicProgression.aspx`):** Displays every course across UCORE, Major, and Minor requirements with presentation semesters (`Jan` / `Jul` across the next 3 years) and 1-click filters (`All`, `Available (EVE)`, `In-Progress`, `Passed`) so you can plan future semesters without hunting through tables.
- **Credit Unit & Subsidy Tracking:** Visual progress bar across Cleared, In-Progress, and Still-to-Clear CUs, plus remaining candidature and Government Subsidy (GS) window.
- **eCourse Registration & Offer Confirmation:** Reads your requested courses for next semester (`CourseRegistrationMain.aspx`) and monitors `ECourseOfferConfirmRequest.aspx` (flagging open confirmation deadlines, or cleanly displaying when the confirmation window is closed).
- **Degree Journey & Private Notes:** Semester-by-semester timeline from intake to estimated finish, plus local study notes saved on your machine.

### 3. Course score calculator, P/F conversion & Optimum CGPA Optimiser (`Grades`)
- **Course Score & Exam / ECA Target Calculator:** Auto-imports released Canvas marks into weighted **OCAS + OES** components, checks SUSS's dual `>= 40%` pass gates (`OCAS >= 40%` and `OES >= 40%`), and computes the **exact Exam / ECA score (`/100`) needed** for `A+`, `A`, `A-`, `B+`, `B`, `B-`, `C+`, or minimum pass `D`, with 1-click push into the P/F Optimiser.
- **Pass/Fail (P/F) Conversion & Exact Optimum CGPA Optimiser:** Tracks your remaining **SUSS Core** and **Non-Core** P/F credit-unit quotas (auto-detected for PT Basic `15+15`, PT Honours `20+20`, FT Honours `40+10`, Law `15`, or custom caps) and runs an exact knapsack fractional solver (`✨ Optimise P/F for Max CGPA` or `Shield Band — Save Quota`) to find the globally optimal P/F combination and exact marginal CGPA impact of every course.
- **Official SUSS & External Scholarships Directory (`Scholarships`):** Covers all 7 categories of scholarships, sponsorships, and study awards tenable at SUSS (Core SUSS Merit, Donor-Sponsored, HomeTeamNS / SAFRA / NTUC Sponsorships, School of Law, Postgraduate & PhD Research, External Government / Sector awards such as MHA, NCSS & ECDA, and Means-Tested Full-Tuition Aid) — matched live against your current and P/F-optimised CGPA, with verified official source hyperlinks on every entry.
- **GPA Trend Chart:** Interactive semester GPA bar + cumulative GPA line chart on SUSS's full `0.00–5.00` scale with Honours reference bands (`4.50`, `4.00`, `3.50`, `3.00`).
- **All Scores in One Place:** Released eServices exam results (or the official results release date) alongside every released Canvas TMA, GBA, PCT, and RJ score.

### 4. Unified calendar & clash finder (`Calendar`)
- **Everything on One Calendar:** Combines eServices exams, Canvas deadlines & classes, SUSSConnect events, exam results release dates, and your own **Google, Apple (iCloud/Mac), or Outlook calendars** (via private `.ics` links or `.ics` file imports).
- **Automatic Clash Finder:** Detects overlapping timed events over the next 60 days and flags imminent clashes (especially exam clashes) inside your Attention list.

### 5. Kinetic UI, instant search, themes & mail digest
- **Smooth 60fps Motion & Quick Themes:** Spring-gliding pill navigation, animated KPI count-ups, self-drawing GPA trend curves, pointer-tracked card spotlights, 1-click **Light / Dark / Auto** header toggle, and 9 customisable front & ambient lighting presets (**Floating Bubbles (Front)**, **Mesh Silk**, **Cosmic Nebula**, **Sunset Aurora**, **Ocean Breathing**, **Chroma Wave**, **Neon Swirl**, **Night Starlight**, **Razer Edge**) with selectable `In front` / `Behind cards` layer depth — all automatically respecting OS `prefers-reduced-motion`.
- **Study Mode, Zen Focus & Countdown Timer:** One-click `Study Mode` in the header opens a Pomodoro / Deep Study / Custom countdown ring (`25m`, `50m`, `5m`, `15m`, or `1–180m`), live browser-tab timer, gentle Web Audio chime, distraction-free `Zen focus` toggle, local scratchpad, and a live `Dd HHh MMm SSs` countdown to your next SUSS exam or deadline.
- **Global Quick Search (`/` or `Cmd+K`):** Press `/` anywhere in the dashboard to search across courses, Canvas scores, the 3-year roadmap, announcements, SUSSConnect posts, and inbox threads.
- **Quick-Launch SUSS Portal Strip:** One-click shortcuts to `Canvas`, `eServices`, `Progression`, `Course Offer`, `Results`, and `SUSSConnect`.
- **SUSS Mail Digest (`SUSS email`):** Categorises Canvas inbox conversations and notifications by topic with unread bars, a 12-month bar chart, and keyword search.
- **1-Click In-Extension Auto-Update from GitHub:** Months after installing, click **`✨ Update & Auto-Load`** in the header or under `Sources and settings` — the extension fetches the SHA-256-verified update bundle directly from GitHub, installs it into your linked unpacked extension folder, auto-reloads Chrome while **retaining 100% of your cached scores, P/F selections, module plan, calendars, and notes**, and opens a **Post-Update Verification Checklist** prompting you to review all cached data against official SUSS portals.
- **Portable Offline Backup & AI Study Brief:** Exports a self-contained offline `SUSS-Dashboard.html` + `suss-calendar.ics` into your OneDrive or Downloads folder, and drafts a PII-free planning prompt for Microsoft 365 Copilot (SUSS account) or any study assistant.

---

## Install in 60 seconds (auto-populates from your logins)

1. Download **`suss-command-centre-v0.8.3.zip`** from [**Releases**](https://github.com/zeronett777-ux/suss-study-dashboard/releases/latest) and unzip it.
2. Open `chrome://extensions` (Chrome) or `edge://extensions` (Edge) and turn on **Developer mode** (top-right).
3. Click **Load unpacked** and select the unzipped `suss-study-dashboard` folder (the one containing `manifest.json`).
4. The **Welcome** guide opens automatically (or click the extension icon anytime):
   - Click **Open remaining login pages** and sign in to **Canvas**, **eServices**, and **SUSSConnect** in the same browser.
   - Each row turns green automatically — as soon as all 3 are signed in, the extension **immediately pulls your data** and opens your populated Command Centre. *(No extra setup clicks needed; OneDrive backup folder is optional.)*

> **Tip:** Pin the extension to your browser toolbar. It refreshes in the background automatically (default: every 60 minutes) and sends desktop reminders before upcoming deadlines and exams. Click **Compute all** anytime for an immediate refresh.

*(Browsers only allow 1-click installs without Developer mode via their official extension stores; see [STORE.md](STORE.md) for store-publishing notes.)*

---

## How it works locally

```text
Your existing browser logins (Canvas · eServices · SUSSConnect)
        │
        ▼  Background service worker (hourly, or click "Compute all")
           Strictly read-only GET requests, spaced 400 ms apart
        │
  ┌─────┴──────────────────────────┬────────────────────────────┐
  ▼                                ▼                            ▼
Canvas REST API (JSON)    eServices Pages (HTML)        SUSSConnect (JSON)
                          └─► Local Offscreen Parser
        │                          │                            │
        └──────────────────────────┴────────────────────────────┘
                                   ▼
         chrome.storage.local (stays on your desktop/laptop only)
                                   │
                                   ▼
           SUSS Command Centre Tab + Optional Offline HTML / .ics
```

### Exact read-only sources

| Portal | Endpoints / Pages Read |
|---|---|
| **Canvas** (`canvas.suss.edu.sg`) | `/api/v1/users/self`, `/courses`, `/planner/items` (assignments, quizzes & due discussions), `/courses/:id/students/submissions`, `/announcements`, `/calendar_events`, `/conversations`, `/users/self/activity_stream`, `/conversations/unread_count` |
| **eServices** (`sims1.suss.edu.sg`) | Student Portal (`default.aspx`), Student Academic Progression (`StudentAcademicProgression.aspx`), eCourse Offer Confirmation (`ECourseOfferConfirmRequest.aspx`), Student Academic Profile (`ViewAcademicProfile.aspx`), Course Timetable (`CourseTimetableMain.aspx`), Personalised Exam Timetable (`StuPersonalizedTimetable.aspx`), View Exam Results (`ViewExamResults.aspx`), eCourse Registration (`CourseRegistrationMain.aspx`) |
| **SUSSConnect** (`sussconnect.suss.edu.sg`) | SUSS Students topic news, upcoming events, unread notification count |
| **My Calendars** *(Optional)* | Private `.ics` / `webcal://` links you approve one host at a time, or local `.ics` file imports |

### Deliberately excluded & upcoming
- **Learnova *(Planned)*:** Not included yet as the author does not currently have access to Learnova; the extension will be updated with a Learnova segment once access is available.
- **Fees / ePayment:** Hands off to a payment gateway with your student ID, so it is never read — the Fees tile links straight to ePayment instead.
- **SUSS Outlook mailbox:** Requires a Microsoft Graph OAuth app approved by SUSS IT; the **SUSS email** tab summarises Canvas inbox/notifications and links straight to Outlook on the web.

---

## Troubleshooting & contributing

- **Portal shows red (`log in`):** Open that portal in a normal tab in the same browser, make sure your page loads, keep the tab open, and press **Compute all**.
- **Spot a layout change or parser bug?** Open **Sources and settings -> Connection details -> Copy details** (contains no cookies or passwords) and open a GitHub Issue or Pull Request.

```text
Release bundle (suss-command-centre-v0.8.3.zip):
  manifest.json               Manifest V3 extension manifest (v0.8.3, PI: W2410538)
  LICENSE / TERMS.md          All-Rights-Reserved Personal SUSS Student Use Licence & SG-law Terms
  PRIVACY.md                  Local-only zero-server Privacy Notice
  icons/                      Extension toolbar icons (16, 32, 48, 128 px)
  src/
    sw.js                     Bundled read-only background sync & reminder worker
    offscreen.{html,js}       Local MV3 DOM parser for eServices pages
    dashboard.{html,css,js}   Command Centre UI, Quick Search, Course Cards & GPA Simulator
    fx.js                     Front-layer Floating Bubbles & 9 ambient lighting presets
    welcome.{html,css,js}     Guided 3-step portal sign-in & auto-populate flow
    saver.js                  Optional local OneDrive / Downloads snapshot writer
```

## Author, Legal & Non-Commercial Disclaimer

Created by **SUSS Student (PI: `W2410538`)**.  
All Rights Reserved under the **[Personal SUSS Student Use Licence](LICENSE)** — see [TERMS.md](TERMS.md) (Terms of Use, PDPA 2012 Local-Only Notice & UCTA 1977 Limitation of Liability, governed by Singapore law) and [PRIVACY.md](PRIVACY.md).

> **Non-Commercial Student-Community Disclaimer:** This extension is a free, strictly non-commercial initiative designed solely to help fellow SUSS students better manage their coursework, deadlines, CGPA planning, and study–work–family balance. **Strictly not for commercial purposes — do not sell, monetise, bundle into paid services, or redistribute this extension (or any part of it) for monetary gain.**

- **Zero developer liability for local data breaches:** All academic records render exclusively inside your own browser on your own laptop or desktop. The developer runs zero servers and never receives, stores, or controls any user data.
- **No warranty & verify official portals:** Provided "as is" free of charge; always confirm official graduation, exam, registration, offer confirmation, P/F, scholarship, and fee records directly on SUSS eServices and Canvas.
- **Never post personal data in GitHub Issues:** Do not attach `suss-data.json`, cookies, passwords, NRIC/FIN, or Student PI when reporting bugs.


---

**Institutional cooperation:** Built in good faith by a current SUSS student (`PI: W2410538`) as a local, read-only, strictly non-commercial personal study organiser (zero university emblems, gentle 400 ms request spacing, >=30 min background interval). Should SUSS IT or Administration wish to request any modification, rate-limit change, or withdrawal, please open a GitHub Issue referencing `PI: W2410538` and it will be actioned promptly.
