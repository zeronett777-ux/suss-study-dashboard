# SUSS Command Centre (Unofficial)

![Release](https://img.shields.io/badge/release-v0.9.0-2c5ea8)
![GitHub Downloads](https://img.shields.io/github/downloads/zeronett777-ux/suss-study-dashboard/total?label=GitHub%20downloads&color=0e7490)
![Browser](https://img.shields.io/badge/browser-Chrome%20%26%20Edge%20(MV3)-1f7a4c)
![Privacy](https://img.shields.io/badge/data-100%25%20local%20%26%20read--only-b45d09)
![Purpose](https://img.shields.io/badge/purpose-non--commercial%20student%20tool-646057)

A local, read-only Chrome and Edge extension built for **SUSS Undergraduate and Postgraduate students** to automatically crawl and organise **Canvas course folders/files & study units**, **eServices academic progression & exam timetables**, **SUSSConnect topic folders**, and **browser-signed-in SUSS Outlook mail folders, appointments & notes** alongside score calculators, Pass/Fail simulations, remaining-module planning, scholarships, and calendar clash checks in one place on their own computer.

**[Live Interactive Demo](https://suss-command-centre-mockup.prototype-01.workers.dev/)** · **[Download Latest Release (.zip)](https://github.com/zeronett777-ux/suss-study-dashboard/releases/latest)** · **[Functions Available](#functions-available-in-this-extension)** · **[60-Second Install](#quick-install-60-seconds)** · **[Auto-Update](#1-click-auto-update-retains-cached-data)** · **[Privacy & Architecture](#how-it-works-locally)** · **[Disclaimer](#disclaimer--non-commercial-notice)**

---

## Overview

Managing a semester at SUSS typically requires checking several separate portals: **Canvas** for course folders, rubrics, past-year papers, slides, assignment deadlines, quizzes, and marks; **eServices** for academic progression, course offers, exam timetables, and GPA; **SUSSConnect** for student notices and events; **SUSS Outlook** for academic emails, Teams consultations, and Sticky Notes / To-Do tasks; and personal **Google, Apple, or Outlook calendars** to spot schedule clashes.

**SUSS Command Centre** guides you through signing in via your normal browser tabs once, automatically crawls your folders and portals to populate every section of the dashboard locally, and lets you re-crawl anytime in one click with **`Refresh All`** — with zero external developer servers, zero password prompts, and zero write actions.

---

## Functions Available in This Extension

### Quick Feature Matrix

| Tab / Area | Core Functions Available |
|---|---|
| **Overview** | Automatic UG / PG programme detection, active semester course cards (tutorial group, released Canvas marks, crawled file/unit counts, exam seat), live countdown spotlight, clickable KPI tiles, **`🧭 Onboarding Guide`**, and **`Refresh All`** button with live crawl progress bar |
| **Attention** | Priority queue of open, late, and missing coursework items, upcoming SUSS Outlook appointments & due To-Do tasks, flagged Outlook emails, imminent calendar clash warnings, and SUSSConnect notices tagged by course relevance |
| **Modules — Course Folders Explorer** | **Full Course Folders, Files & Study Units Explorer** auto-crawled across every active Canvas course (TMA/GBA/ECA briefs & rubrics, past-year exam papers, lecture slides, and study unit progress) with course chips, category filters, instant search, and **`🔄 Refresh Folders`** |
| **Modules — Remaining Planner** | 3-year progression roadmap (`Jan` / `Jul` runs), auto-paced semester planner (`Balanced`, `Fastest`, `Ultra-Light`), manual semester pinning, custom elective slots, and live **Projected Final Graduation CGPA** |
| **Grades — Score Calculator** | Weighted **OCAS + OES** course score calculator auto-seeded from official Canvas assignment groups & released marks, dual `>= 40%` pass-threshold check, and exact **Exam / ECA target score (`/100`)** needed for `A+` through `D` |
| **Grades — P/F & CGPA Optimiser** | Tracks remaining **SUSS Core** and **Non-Core** Pass/Fail credit-unit quotas and runs an exact mathematical solver to find the P/F combination that maximises CGPA or shields a target Honours band, plus GPA trend charts |
| **Scholarships** | Directory of **7 scholarship, sponsorship, and financial-aid categories** (18 programmes) matched against your current and P/F-optimised CGPA, with official source hyperlinks on every entry |
| **Calendar & Manual Timeline** | Unified calendar merging SUSS exams, deadlines, classes, **synced SUSS Outlook appointments/Teams meetings**, and SUSSConnect events with personal `.ics` feeds, plus the **Manual Timeline, Outlook Email & CCA Planner** *(community suggestion by `u/Feudal-Lords`)* and automatic **60-Day Clash Finder** |
| **Journey, Outlook Notes & Mail** | Intake-to-graduation semester timeline, local study notes, **Synced SUSS Outlook Sticky Notes & Microsoft To-Do Tasks**, **SUSS Email & Outlook** multi-folder browser sync (with clickable crawled Outlook folder filters), and SUSSConnect subscribed topic news & events |
| **Header Tools & Study Mode** | Global instant search (`/` or `Cmd+K`), Pomodoro / Deep Study timer (`Study Mode` + `Zen focus`), live `Days / Hours / Mins / Secs` exam countdown, Light/Dark themes, and 9 ambient lighting presets |
| **Sources & Settings** | **1-Click GitHub Auto-Update** (with live GitHub download counter, `SHA-256` verification, 100% cache retention, and post-update verification checklist), offline HTML/ICS export, JSON backup/restore, and optional Copilot planning brief |

---

### Detailed Function Breakdown

#### 1. Semester Overview & Priority Triage (`Overview` & `Attention`)
- **Undergraduate & Postgraduate Support:** Detects your programme track from eServices and adapts labels and progression views automatically.
- **Active Course Command Cards:** Groups each current module with its tutorial or resit group (`T01`, `T02`, `R01`), released Canvas assessment scores, exam date/time/venue/seat, and direct links into Canvas.
- **Live Countdowns & Results Release Dates:** Counts down to upcoming TMA/GBA/ECA deadlines, quizzes, exams, campus events, and official exam results release dates parsed from eServices.
- **Priority Attention List:** Ranks open, late, or unsubmitted items by urgency alongside relevant SUSSConnect announcements.

#### 2. Course Score & Exam / ECA Target Calculator (`Grades`)
- **Weighted OCAS + OES Breakdown:** Imports released Canvas marks automatically or lets you configure custom component weights (with quick presets for `50% OCAS + 50% Exam/ECA`, `60/40`, `30% TMA + 40% GBA + 30% ECA`, and `100% Continuous Assessment`).
- **SUSS Dual Pass-Threshold Check:** Flags whether both Continuous Assessment (`OCAS >= 40%`) and Exam/ECA (`OES >= 40%`) meet minimum component thresholds.
- **Target Exam / ECA Marks:** Calculates the exact mark (`/100`) required on remaining ungraded components to finish with `A+`, `A`, `A-`, `B+`, `B`, `B-`, `C+`, or `D`, and lets you push projected grades straight into the P/F Optimiser.

#### 3. Pass/Fail (P/F) Conversion & Optimum CGPA Optimiser (`Grades`)
- **Core & Non-Core Quota Tracking:** Supports SUSS P/F credit-unit buckets across Part-Time Basic (`15 Core + 15 Non-Core CU`), Part-Time Honours (`20 + 20 CU`), Full-Time Honours (`40 + 10 CU`), Pre-2023 / Law quotas, or custom CU caps.
- **Exact Optimum CGPA Solver:** Computes the marginal CGPA impact of every eligible module and recommends the exact P/F conversion set to either **maximise overall CGPA** or **shield a chosen Honours band while conserving P/F quota** for later semesters.
- **Visual GPA History & Full Score Tables:** Plots semester GPA bars against cumulative GPA (`0.00–5.00`) and consolidates released eServices exam results with Canvas coursework marks.

#### 4. Deep Course Folder Crawler & Remaining Modules Planner (`Modules` & `Journey`)
- **Course Folders, Files & Study Units Explorer:** Crawls all Canvas course folders (`/folders`), files (`/files`), study unit modules (`/modules?include[]=items`), official assignment groups/weights (`/assignment_groups`), and discussions (`/discussion_topics`), automatically classifying materials into **Assessments & Rubrics**, **Past-Year Papers & Revision**, **Slides & Study Guides**, and **Study Unit Modules** (and indexing every file in `/` global search).
- **Interactive Multi-Semester Planner:** Builds a suggested schedule (`Balanced`, `Fastest Realistic Finish`, or `Ultra-Light`) from your remaining requirements and `Jan` / `Jul` module presentation windows.
- **Custom Pinning, Electives & Final CGPA Forecast:** Pin modules to specific future semesters, add unassigned Free/Major/Minor electives, and set target letter grades or planned P/F shields to see your **Projected Final Graduation CGPA and Honours Band** update live.
- **3-Year Progression Roadmap & Course Offers:** Filter `StudentAcademicProgression.aspx` by `Available`, `In-Progress`, or `Passed`, monitor next-semester `eCourse Registration` requests and `eCourse Offer Confirmation` status, and track cleared/in-progress/remaining CUs and Government Subsidy windows.

#### 5. Scholarships, Sponsorships & Financial Aid Directory (`Scholarships`)
- **7 Categories Covered:** Includes SUSS Core Merit Scholarships, Donor-Sponsored Awards, SAFRA / HomeTeamNS / NTUC Sponsorships, School of Law Awards, Postgraduate & PhD Scholarships, External Government/Sector Scholarships (such as MHA, NCSS, and ECDA), and Tuition Aid / Bursaries.
- **Live CGPA Matching & Official Source Links:** Highlights awards matching your detected study track and current or P/F-optimised CGPA, supports bond-free and shortlist (`★`) filtering, and links directly to the official SUSS or external application page for every entry.

#### 6. Browser-Signed-In SUSS Outlook Sync, Unified Calendar & 60-Day Clash Finder (`Calendar`, `Journey` & `SUSS Email & Outlook`)
- **Automatic SUSS Outlook Sync (Mail Folders, Appointments & Notes):** Once you sign in to **SUSS Outlook** (`outlook.cloud.microsoft` / `outlook.office.com`) in a browser tab, clicking **`Refresh All`** automatically fetches your **Outlook mail folders & recent messages** (with per-folder filter chips under `SUSS Email & Outlook`), **calendar appointments & Teams meetings** (merged into `Overview`, `Calendar`, `Study Mode` live countdowns, `.ics` export, and the **60-Day Clash Finder**), and **Outlook Sticky Notes & Microsoft To-Do tasks** (under `Journey and notes`). No passwords, cookies, or OAuth tokens ever leave the Outlook tab.
- **Manual Timeline, Outlook Email & CCA Planner *(Community contribution: `u/Feudal-Lords`)*:** Log unscheduled tutor/capstone deadlines mentioned inside email bodies, SUSS CCA / Student Life commitments, and personal internal study milestones (for example, finishing a GBA draft 3 days early) directly into the timeline — automatically syncing them into **Overview Countdowns**, **Attention Priority**, the **60-Day Clash Finder**, **Study Mode live countdowns**, and **`.ics` calendar exports**.
- **Combined Academic & Personal Schedule:** Merges SUSS exams, Canvas assignment due dates, class sessions, SUSSConnect events, and manual timeline items with private `.ics` links or `.ics` file imports from Google Calendar, Apple Calendar, or Outlook.
- **Automatic Clash Detection:** Identifies overlapping timed events (including timed Outlook/CCA sessions) over the next 60 days so conflicts with classes, exams, work, and family stand out early.

#### 7. Study Mode, Global Search, Mail Digest & Visual Themes
- **Study Mode & Focus Timer:** Built-in Pomodoro / Deep Study countdown ring (`25m`, `50m`, `5m`, `15m`, or custom `1–180m`), browser-tab timer readout, optional completion chime, distraction-free `Zen focus`, scratchpad, and live second-by-second exam countdown.
- **Global Search (`/` or `Cmd+K`):** Jump directly to any module, score, roadmap row, scholarship, announcement, or inbox item.
- **Canvas Mail Digest & SUSSConnect:** Groups Canvas inbox threads and activity notifications by topic and monthly volume, alongside campus news and events.
- **Themes & Lighting:** One-click `Light / Dark / Auto` theme toggle plus 9 optional ambient and floating-bubble lighting presets (automatically honouring OS `prefers-reduced-motion`).

#### 8. 1-Click Auto-Update, Offline Snapshots & Local Study Brief (`Sources and settings`)
- **1-Click Auto-Update from GitHub:** Shows live community download counts from GitHub Releases before updating, verifies every file's `SHA-256` hash, reloads the extension in place while **retaining 100% of cached scores, P/F selections, module plans, notes, and calendars**, and prompts you with a post-update checklist to re-sync and review your data.
- **Portable Offline Copy & JSON Backup:** Saves an offline `SUSS-Dashboard.html` and `suss-calendar.ics` to Downloads or a chosen folder (such as OneDrive), plus full JSON settings/planner backup and restore.
- **Optional Copilot Study Brief:** Prepares a local, ID-free text summary of upcoming tasks that you can review and manually paste into Microsoft Copilot if desired.

---

## Repository & Extension Structure

```text
suss-study-dashboard/
├── manifest.json                 Chrome / Edge Manifest V3 configuration (ready for Load unpacked)
├── icons/                        Toolbar & notification icons (16, 32, 48, 128 px)
├── src/
│   ├── sw.js                     Read-only background sync, alarms & update checker
│   ├── offscreen.{html,js}       Local DOM parser for eServices HTML tables
│   ├── dashboard.{html,css,js}   Main dashboard UI, calculators, planners & search
│   ├── welcome.{html,css,js}     First-run 3-step portal login & setup guide
│   ├── saver.js                  Local snapshot writer & 1-click GitHub auto-updater
│   └── fx.js                     Optional ambient & floating-bubble lighting canvas
├── release/
│   └── update-bundle.json        SHA-256-verified bundle used by 1-Click Auto-Update
├── docs/screenshots/             Sanitised UI preview screenshots
├── README.md                     Extension overview, function guide & setup instructions
├── PRIVACY.md                    Local-only data & read-only architecture notice
├── TERMS.md                      General terms of use & accuracy/non-liability disclaimer
└── LICENSE                       Personal non-commercial student use licence
```

---

## Screenshots (Sanitised Sample Data)

*All previews below use synthetic placeholder modules and sample figures.*

| Feature & Short Summary | Preview |
|---|---|
| **1. Overview Command Centre & Study Mode Focus Timer**<br>Pulls Canvas, eServices, SUSSConnect, and personal calendars into one dashboard with a built-in Pomodoro / Deep Study timer, distraction-free Zen focus, and a live second-by-second exam/deadline countdown. | ![Overview & Study Mode](docs/screenshots/v085-01-overview-study-mode.png) |
| **2. Course Score & Exam / ECA Target Calculator (`Grades`)**<br>Imports released Canvas marks into weighted OCAS + OES components, checks SUSS's dual `>= 40%` pass thresholds, and computes the exact Exam / ECA score (`/100`) needed for `A+` down to `D`. | ![Course Score Calculator](docs/screenshots/v085-02-score-calculator.png) |
| **3. Pass/Fail (P/F) Conversion & Optimum CGPA Optimiser (`Grades`)**<br>Tracks remaining SUSS Core and Non-Core P/F credit-unit quotas and runs an exact solver to recommend which modules to convert for maximum CGPA (or to shield a target Honours band while saving quota). | ![Pass/Fail & CGPA Optimiser](docs/screenshots/v085-03-pf-cgpa-optimiser.png) |
| **4. Remaining Modules & Final Graduation CGPA Planner (`Modules`)**<br>Auto-schedules remaining CUs across future `Jan` / `Jul` presentation windows (`Balanced`, `Fastest`, or `Ultra-Light`), supports pinning semesters and custom electives, and forecasts your final Graduation CGPA live. | ![Remaining Modules Planner](docs/screenshots/v085-04-remaining-modules-planner.png) |
| **5. SUSS & External Scholarships Directory (`Scholarships`)**<br>Organises 18 scholarships, sponsorships (SAFRA / HomeTeamNS / NTUC), external awards (MHA / NCSS / ECDA), and bursaries across 7 categories — matched live against your current and P/F-optimised CGPA with official source links. | ![Scholarships Directory](docs/screenshots/v085-05-scholarships-directory.png) |
| **6. 1-Click GitHub Auto-Update (100% Cache Retention)**<br>Shows live community download counts from GitHub Releases, verifies all `SHA-256` file hashes, reloads the extension while preserving 100% of your cached scores/plans/notes, and prompts you to re-sync and verify. | ![1-Click GitHub Auto-Update](docs/screenshots/v085-06-github-auto-update.png) |
| **7. Manual Timeline, Outlook Email & CCA Planner (`Calendar` — suggested by `u/Feudal-Lords`)**<br>Log deadlines, supervisor/tutor sessions communicated via SUSS Outlook email, CCA commitments, and personal study milestones — automatically synced into Overview Countdowns, Attention Priority, Study Mode, `.ics` export, and the 60-Day Clash Finder. | ![Manual Timeline & CCA Planner](docs/screenshots/v086-07-manual-timeline-feudal-lords.png) |
| **8. Unified Calendar & 60-Day Clash Finder (`Calendar`)**<br>Merges SUSS exams, Canvas due dates, classes, and SUSSConnect events with private Google, Apple, or Outlook `.ics` feeds and automatically flags overlapping timed commitments. | ![Calendar Clash Finder](docs/screenshots/06-calendar-sage-clash-finder.png) |

---

## Community Acknowledgements

- **[`u/Feudal-Lords`](https://www.reddit.com/r/Suss/comments/1yac66a/comment/19thg2vvlgrsy/) (`r/Suss`):** Suggested the **Manual Timeline, Outlook Email & CCA Planner** so deadlines, meetings, and events communicated via SUSS Outlook email, CCAs, and personal study schedules sync directly into Overview Countdowns, Attention Priority, Study Mode, and the 60-Day Calendar Clash Finder.

---

## Quick Install & Guided Onboarding (60 Seconds)

1. Download **`suss-command-centre-v0.9.0.zip`** from [**GitHub Releases**](https://github.com/zeronett777-ux/suss-study-dashboard/releases/latest) *(or click the green **`<> Code` → `Download ZIP`** button at the top of this repository)* and unzip it to a permanent folder on your computer.
2. Open `chrome://extensions` (Chrome) or `edge://extensions` (Edge) and switch on **Developer mode** (top-right).
3. Click **Load unpacked** and select the unzipped folder directly (the folder containing `manifest.json`).
4. Follow the **3-Step Guided Onboarding** that opens automatically (or click **`🧭 Onboarding Guide`** in the dashboard header anytime):
   - **Step 1:** Tick the local-only read-only disclaimer confirmation box (and optionally click **Link Extension Folder** for 1-click GitHub auto-updates).
   - **Step 2:** Click **Open All 4 Sign-In Tabs** (or sign in individually) to **SUSS Canvas**, **SUSS eServices**, **SUSSConnect**, and **SUSS Outlook** (click **Enable & Sign in** once to allow read-only tab sync for Outlook, and keep the Outlook tab open). Each card turns green (**`Signed in ✓`**) automatically.
   - **Step 3:** Click **`🚀 Complete Onboarding & Start Full Crawl`** — the extension immediately crawls all your folders, courses, grades, Outlook mail folders, appointments, and notes with a live progress bar and populates your entire dashboard. Anytime later, press **`Refresh All`** in the header to re-crawl fresh data.

---

## 1-Click Auto-Update (Retains Cached Data)

When a new release is published on GitHub months later, you do not need to re-set your calculators, notes, or calendars:

1. Click **`✨ Update Ready — Auto-Load`** in the top bar (or open **Sources and settings → Update & Auto-Load from GitHub**).
2. A dialog displays the latest release notes and live GitHub community download count, confirms **100% cached data retention**, verifies all file `SHA-256` hashes from GitHub, writes the updated files into your linked unpacked extension folder, and reloads the extension automatically.
3. After reloading, a **Post-Update Verification Checklist** opens automatically so you can press **Re-Sync Portals & Verify Now** and double-check your retained cached information against official SUSS portals.

---

## How It Works Locally

```text
Existing Browser Sessions (Canvas · eServices · SUSSConnect)
        │
        ▼  Background service worker (scheduled sync or "Compute all")
           Read-only HTTP GET requests, spaced >= 400 ms apart
        │
  ┌─────┴──────────────────────────┬────────────────────────────┐
  ▼                                ▼                            ▼
Canvas API (JSON)         eServices Pages (HTML)        SUSSConnect (JSON)
                          └─► Local Offscreen Parser
        │                          │                            │
        └──────────────────────────┴────────────────────────────┘
                                   ▼
         chrome.storage.local (stored only on your own computer)
                                   ▼
          Dashboard UI + Optional Local HTML / .ics / JSON Backup
```

### Privacy & Read-Only Safeguards

| Question | How It Works |
|---|---|
| **Does it ask for my SUSS password?** | **No.** It reuses the active login sessions already open in your browser. |
| **Does any personal data leave my computer?** | **No.** There are no developer servers, databases, analytics, or telemetry. Everything stays in `chrome.storage.local` on your device (plus any local folder you explicitly choose for backups). |
| **Does it store my NRIC, Student PI, or full name?** | **No.** Personal identity fields on eServices and Canvas are skipped and not stored. |
| **Can it submit assignments, confirm/drop modules, or make payments?** | **No.** All portal requests are strictly read-only `GET` requests. |
| **How can I verify this myself?** | Open your browser's DevTools `Network` tab while syncing — requests only go to `canvas.suss.edu.sg`, `sims1.suss.edu.sg`, `sussconnect.suss.edu.sg`, GitHub Releases (for version checks), and any optional `.ics` calendar host you explicitly add. |

### Roadmap & Out of Scope
- **Learnova *(Planned — Next Semester)*:** Not included yet as my current modules are still on Canvas — my own modules will be moving onto Learnova next semester. Once my courses start on the platform and I can work with it first-hand (assuming the new portal supports standard read-only browser sessions), I plan to ship a Learnova update via the 1-click GitHub auto-updater so fellow students on Learnova modules can benefit as well.
- **Fees / ePayment:** Never read directly because it hands off to an external payment portal — the dashboard provides a direct shortcut link instead.

---

## Troubleshooting

- **A portal pill shows `Sign in`:** Click **`🧭 Onboarding Guide`** (or open that portal in a normal tab in the same browser, keep your signed-in SUSS Outlook tab open if syncing Outlook), and press **`Refresh All`**.
- **Reporting a layout change or bug:** Open **Sources and settings → Connection details → Copy details** (contains no cookies, passwords, or personal records) and open a [GitHub Issue](https://github.com/zeronett777-ux/suss-study-dashboard/issues). Never upload `suss-data.json`, grades, Student IDs, or session cookies to public issues.

---

## Disclaimer & Non-Commercial Notice

> [!CAUTION]
> <strong style="color:#dc2626">Check Official Sources — Does Not Replace Your Actual Information</strong>: This unofficial extension is a supplementary personal study aid and does not replace your actual official academic, exam, course offer, scholarship, or financial records. <strong style="color:#dc2626">Always check and verify every figure, deadline, exam schedule/seat, mark, P/F rule, and offer directly against the actual official source</strong> ([Canvas](https://canvas.suss.edu.sg/), [eServices](https://sims1.suss.edu.sg/EService/Student/default.aspx) & [suss.edu.sg](https://www.suss.edu.sg/)). Neither this extension nor the developer shall be held liable for any misinterpretation due to code/parsers/formulas, sync or caching lag between the extension and the actual source, portal changes, or reliance loss.

- **Always Check Actual Official Sources — Does Not Replace Official Information:** This extension is an unofficial, supplementary personal study aid and **does not replace your actual official academic, examination, course-offer, Pass/Fail, scholarship, or financial records**. Always check and verify every deadline, exam date/time/venue/seat, mark, calculation, P/F rule, module offer, and scholarship term directly against the actual official source (`Canvas`, `eServices`, `SUSSConnect`, and `suss.edu.sg`) before taking action.
- **Provided "As Is" — No Liability for Code Misinterpretation or Sync Lag:** Automated parsers, score/CGPA formulas, module projections, and cached local data can misinterpret information when code or portal layouts change, and may lag behind live updates between syncs or after session expiry. This extension is provided **"as is"** without warranty of any kind. Neither this extension nor the developer shall be held liable for any misinterpretation, calculation discrepancy, bug, sync or caching lag between the extension and the actual source, portal/policy changes, missed deadlines/exams/offers/applications, local device data exposure, or any resulting loss.
- **Strictly Non-Commercial Student-Community Project:** Built and shared free of charge solely to help fellow SUSS students better manage their studies, deadlines, CGPA planning, and study–work–family balance. **Not for commercial purposes — do not sell, monetise, bundle into paid services, or redistribute for monetary gain.**
- **Unofficial & Independent:** Not affiliated with, endorsed by, or sponsored by Singapore University of Social Sciences (SUSS). See [TERMS.md](TERMS.md), [PRIVACY.md](PRIVACY.md), and [LICENSE](LICENSE) for full details. Should SUSS IT or Administration request any adjustment or removal, please open a GitHub Issue and it will be actioned promptly.
