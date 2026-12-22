# SUSS Command Centre (Unofficial)

![Release](https://img.shields.io/badge/release-v1.1.2-1d5bbf)
![GitHub Downloads](https://img.shields.io/github/downloads/zeronett777-ux/suss-study-dashboard/total?label=GitHub%20downloads&color=0e7490)
![Browser](https://img.shields.io/badge/browser-Chrome%20%26%20Edge%20(MV3)-15803d)
![Privacy](https://img.shields.io/badge/data-100%25%20local%20%26%20read--only-b45309)
![Purpose](https://img.shields.io/badge/purpose-non--commercial%20student%20tool-4b5675)

A human-centric, local, read-only Chrome and Edge extension built for **SUSS Undergraduate and Postgraduate students** to unify **SUSS Learnova (`learnova.suss.edu.sg` — D2L Brightspace)**, **Canvas**, **eServices academic progression & exam timetables**, **SUSSConnect**, and **personal `.ics` calendars** alongside an interactive `≤ 7-Year` Academic Journey Gantt Chart, OCAS/OES target calculators, Pass/Fail & Jul 2027 retroactive P/F simulations, non-CU graduation milestones, remaining-module planning, scholarships, and 60-day clash detection on their own computer.

**[Live Interactive Demo](https://suss-command-centre-mockup.prototype-01.workers.dev/)** · **[Download Latest Release (.zip)](https://github.com/zeronett777-ux/suss-study-dashboard/releases/latest)** · **[Functions Available](#functions-available-in-this-extension)** · **[60-Second Install](#quick-install-60-seconds)** · **[Auto-Update](#1-click-auto-update-retains-cached-data)** · **[Privacy & Architecture](#how-it-works-locally)** · **[Disclaimer](#disclaimer--non-commercial-notice)**

---

## Overview

Managing a semester at SUSS typically requires checking several separate portals: **Learnova (Brightspace)** and **Canvas** for course folders, study units, rubrics, past-year papers, slides, assignment `23:55` deadlines, quizzes, and OCAS marks; **eServices** for academic progression, course offers, exam timetables, and GPA; **SUSSConnect** for student notices and events; and personal **Google, Apple, or Outlook `.ics` calendars** to spot schedule clashes.

**SUSS Command Centre** guides you through signing in via your normal browser tabs once, automatically crawls your folders and portals to populate every section of the dashboard locally, and lets you re-crawl anytime in one click with **`Refresh All`** — with zero external developer servers, zero password prompts, and zero write actions.

---

## Functions Available in This Extension

### Quick Feature Matrix

| Tab / Area | Core Functions Available |
|---|---|
| **Today (`Page 1`)** | Human-centric daily triage first: live SGT focus briefing strip, urgency-ordered KPI tiles (`Action needed` & `Active courses` first), **Do First · Priority Action Queue** + **Coming Up · Next 14 Days** above the fold, dual-LMS **Learnova + Canvas** semester module cards (with OCAS marks, 1-click `📁 Files` & `🎯 Target Calc`), degree progression bar, and **`Refresh All`** |
| **Action** | Full priority queue of open, late, and missing coursework (`23:55` cutoffs), **Learnova & Canvas** course announcements, upcoming exams & course offers, manual timeline items, imminent schedule clashes, and SUSSConnect notices |
| **Schedule** | Month & day calendar view first, automatic **60-Day Clash Detector**, **Manual Timeline, Email & CCA Planner** *(community suggestion by `u/Feudal-Lords`)*, and unified dates table across Learnova, Canvas, eServices, SUSSConnect & personal `.ics` feeds |
| **Grades & P/F** | Quick-jump bar to (1) **OCAS + OES Target Calculator** auto-seeded from Learnova Brightspace gradebook & Canvas assignment groups, (2) **P/F & CGPA Optimiser** with **Jul 2027 Retroactive P/F** full-transcript preview, and (3) GPA charts & released marks |
| **Modules & Files** | **Learnova & Canvas Course Files & Study Units Metadata Explorer** (with `All Portals` / `Learnova` / `Canvas` filters — indexes folder metadata & opens official SUSS portal links directly without downloading or exporting copyrighted courseware), **Graduation & eCR Semester Planner** (`Balanced`, `Fastest`, `Ultra-Light` + live 7-Year Semester CU Gantt Strip & Projected Final CGPA), and 3-year progression roadmap |
| **Journey** | **Interactive Academic Journey Gantt Chart (`≤ 7-Year` Horizon)** across cleared, active, and planned modules (with `4–8 Yr` candidature ceiling selector, retirement & single-intake locks, `Current Semester 16-Week Execution Gantt`, and 1-click standalone `.html` / `.csv` exports), **Non-CU Graduation Milestones Checklist** (`CE`, `OE / NIE351`, `WA`, `SDE101`, `ETB`, `Grad Audit`), and local study notes |
| **Scholarships** | Directory of **7 scholarship, sponsorship, and financial-aid categories** (18 programmes) matched against your current and P/F-optimised CGPA, with official source hyperlinks on every entry |
| **LMS Inbox & Campus News** | **Canvas Inbox & Dual-LMS Course Alerts** (with category breakdown & monthly digest) plus **SUSSConnect** subscribed topic news & campus events |
| **Header Tools & Study Mode** | Global instant search (`/`), Pomodoro / Deep Study timer (`Study Mode` + `Zen focus`), live `Days / Hours / Mins / Secs` exam countdown, refreshing Light/Dark themes, and 9 ambient lighting presets |
| **Setup** | **1-Click GitHub Auto-Update** (live GitHub download counter, `SHA-256` verification, 100% cache retention, post-update verification checklist), Learnova/Canvas/eServices/SUSSConnect toggles, personal `.ics` calendar feeds, offline HTML/ICS export, and JSON backup/restore |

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
- **Course Folders, Files & Study Units Metadata Explorer:** Indexes Learnova Content TOC (`/content/toc`) and Canvas course folders (`/folders`), file listings (`/files`), study unit modules (`/modules?include[]=items`), official assignment groups/weights (`/assignment_groups`), and discussions (`/discussion_topics`), classifying titles into **Assessments & Rubrics**, **Past-Year Papers & Revision**, **Slides & Readings**, and **Study Unit Modules** (searchable via `/` and opening directly on official SUSS portals — zero copyrighted courseware files or textbooks are downloaded or exported).
- **Interactive Multi-Semester Planner:** Builds a suggested schedule (`Balanced`, `Fastest Realistic Finish`, or `Ultra-Light`) from your remaining requirements and `Jan` / `Jul` module presentation windows.
- **Custom Pinning, Electives & Final CGPA Forecast:** Pin modules to specific future semesters, add unassigned Free/Major/Minor electives, and set target letter grades or planned P/F shields to see your **Projected Final Graduation CGPA and Honours Band** update live.
- **3-Year Progression Roadmap & Course Offers:** Filter `StudentAcademicProgression.aspx` by `Available`, `In-Progress`, or `Passed`, monitor next-semester `eCourse Registration` requests and `eCourse Offer Confirmation` status, and track cleared/in-progress/remaining CUs and Government Subsidy windows.

#### 5. Scholarships, Sponsorships & Financial Aid Directory (`Scholarships`)
- **7 Categories Covered:** Includes SUSS Core Merit Scholarships, Donor-Sponsored Awards, SAFRA / HomeTeamNS / NTUC Sponsorships, School of Law Awards, Postgraduate & PhD Scholarships, External Government/Sector Scholarships (such as MHA, NCSS, and ECDA), and Tuition Aid / Bursaries.
- **Live CGPA Matching & Official Source Links:** Highlights awards matching your detected study track and current or P/F-optimised CGPA, supports bond-free and shortlist (`★`) filtering, and links directly to the official SUSS or external application page for every entry.

#### 6. Unified Calendar, Manual Timeline & 60-Day Clash Finder (`Schedule` & `LMS Inbox`)
- **Manual Timeline, Email & CCA Planner *(Community contribution: `u/Feudal-Lords`)*:** Log unscheduled tutor/capstone deadlines communicated via email, SUSS CCA / Student Life commitments, and personal internal study milestones (for example, finishing a GBA draft 3 days early) directly into the timeline — automatically syncing them into **Today Countdowns**, **Action Priority**, the **60-Day Clash Detector**, **Study Mode live countdowns**, and **`.ics` calendar exports**.
- **Combined Academic & Personal Schedule:** Merges SUSS exams, Learnova & Canvas assignment due dates, class sessions, SUSSConnect events, and manual timeline items with private `.ics` links or `.ics` file imports from Google Calendar, Apple Calendar, or Outlook Calendar.
- **Automatic Clash Detection:** Identifies overlapping timed events (including timed CCA/consultation sessions and `.ics` calendar blocks) over the next 60 days so conflicts with classes, exams, work, and family stand out early.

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
│   ├── connectors/               Read-only connectors: learnova.js, canvas.js, eservices.js, sussconnect.js, calendars.js
│   ├── parsers/                  Local HTML table parsers (eservices-parse.js)
│   ├── sw.js                     Read-only background sync, alarms & GitHub update checker
│   ├── offscreen.{html,js}       Local DOM parser for eServices HTML tables
│   ├── dashboard.{html,css,js}   Main dashboard UI, <= 7-Yr Gantt chart, calculators, planner & search
│   ├── welcome.{html,css,js}     First-run 3-step portal login & verbose crawl onboarding guide
│   ├── saver.js                  Local snapshot writer & SHA-256 1-click GitHub auto-updater
│   └── fx.js                     Optional ambient & floating-bubble lighting canvas
├── release/
│   └── update-bundle.json        SHA-256-verified bundle used by 1-Click Auto-Update
├── docs/screenshots/             Sanitised zero-PII UI preview screenshots (v1.1.2)
├── README.md                     Extension overview, function guide & setup instructions
├── PRIVACY.md                    Local-only data & read-only architecture notice
├── TERMS.md                      General terms of use & accuracy/non-liability disclaimer
└── LICENSE                       Personal non-commercial student use licence
```

---

## Screenshots (Sanitised Sample Data — `v1.1.2`)

*All previews below use synthetic `DEMO-UG` placeholder modules with zero personal scores or identity data.*

| Feature & Short Summary | Preview |
|---|---|
| **1. Human-Centric `Today` Page with Dual-LMS Learnova (Brightspace) + Canvas Sync**<br>Unifies Learnova, Canvas, eServices, SUSSConnect, and personal `.ics` calendars into one local daily triage page with a live SGT briefing, Priority Action Queue, Next 14 Days schedule, and active course cards. | ![Today Page — Learnova & Canvas](docs/screenshots/v112-01-today-learnova-canvas.png) |
| **2. Interactive Academic Journey Gantt Chart (`≤ 7-Year` Horizon · `Journey` Tab)**<br>Maps every cleared, active, and planned module from intake to graduation against a configurable `4.0 – 8.0 Year` ceiling (default `≤ 7.0 Years / 14 semesters`) across `Balanced`, `Fastest`, and `Ultra-Light` tracks, with hatched contingency buffer semesters, retiring/single-intake locks (`▲`), and 1-click standalone `.html` & `.csv` exports. | ![7-Year Academic Journey Gantt Chart](docs/screenshots/v110-02-7yr-academic-gantt.png) |
| **3. Current-Semester Execution Gantt & Non-CU Graduation Milestones (`Journey` Tab)**<br>Plots active semester courses alongside synced `23:55` Learnova/Canvas `TMA`, `GBA`, `ECA`, and quiz deadlines plus `eServices` exam pins, right above a local checklist for compulsory non-credit requirements (`CE`, `OE / NIE351`, `WA`, `SDE101`, `ETB`). | ![Current-Semester Execution Gantt & Milestones](docs/screenshots/v110-03-semester-gantt-milestones.png) |
| **4. Learnova & Canvas Course Files & Study Units Metadata Explorer (`Modules & Files`)**<br>Indexes folder trees, assessment rubric links, past-year paper listings, lecture slide links, and study units across both Learnova and Canvas (strictly metadata & direct official SUSS portal links — never downloads, converts, or exports copyrighted courseware). | ![Course Files & Study Units Metadata Explorer](docs/screenshots/v111-04-course-folders-explorer.png) |
| **5. Guided 3-Step Onboarding & Verbose Live Crawl Activity Console**<br>Streams real-time read-only `GET` telemetry across all 4 core SUSS portals (`[LEARNOVA]`, `[CANVAS]`, `[ESERVICES]`, `[SUSSCONNECT]`) with live discovered-item counters (`Courses`, `Files & Units`, `Deadlines & Exams`, `Marks`, `Inbox & Notices`). | ![Guided Onboarding & Verbose Crawl Console](docs/screenshots/v112-05-verbose-crawl-console.png) |
| **6. Pass/Fail (P/F) & Optimum CGPA Optimiser with Jul 2027 Retroactive P/F Preview (`Grades & P/F`)**<br>Tracks Core and Non-Core P/F credit-unit quotas, models full-transcript retroactive P/F scenarios alongside OCAS + OES target Exam/ECA score calculations, and solves the optimal P/F set to protect your Honours band. | ![Pass/Fail Optimiser & Jul 2027 Retroactive Preview](docs/screenshots/v110-06-pf-retroactive-jul2027.png) |
| **7. Remaining Modules Graduation Planner + Live 7-Year CU & Buffer Mini-Gantt (`Modules & Files`)**<br>Auto-schedules remaining CUs across `Jan` / `Jul` presentation windows, supports custom semester pins and open electives, displays a live 14-semester CU burn-up strip, and forecasts Projected Final Graduation CGPA. | ![Graduation Planner & Mini-Gantt Strip](docs/screenshots/v110-07-planner-mini-gantt.png) |
| **8. Manual Timeline, Email & CCA Planner (`Schedule` — suggested by `u/Feudal-Lords`)**<br>Log deadlines, supervisor/tutor sessions communicated via email, CCA commitments, and personal internal study milestones — automatically synced into Countdowns, Action Priority, Study Mode, `.ics` export, and the 60-Day Clash Finder. | ![Manual Timeline & CCA Planner](docs/screenshots/v086-07-manual-timeline-feudal-lords.png) |

---

## Community Threads & Acknowledgements (`r/Suss`)

- **Original `r/Suss` Launch & Feedback Thread:** [Built a free 1-click SUSS study dashboard for laptop/desktop](https://www.reddit.com/r/Suss/comments/1yac66a/built_a_free_1click_suss_study_dashboard_for/)
- **`v1.1.2` `r/Suss` Update & Changelog Thread:** [Update (v1.1.2): Learnova (Brightspace) support, 7-year Academic Journey Gantt chart & Jul 2027 P/F Simulator](https://www.reddit.com/r/Suss/comments/1yqtaur/update_v110_on_the_free_1click_suss_study/)
- **[`u/Feudal-Lords`](https://www.reddit.com/r/Suss/comments/1yac66a/comment/19thg2vvlgrsy/) (`r/Suss`):** Suggested the **Manual Timeline, Email & CCA Planner** so deadlines, meetings, and events communicated via email, CCAs, and personal study schedules sync directly into Overview Countdowns, Attention Priority, Study Mode, and the 60-Day Calendar Clash Finder.

---

## Quick Install & Guided Onboarding (60 Seconds)

1. Download **`suss-command-centre-v1.1.2.zip`** from [**GitHub Releases**](https://github.com/zeronett777-ux/suss-study-dashboard/releases/latest) *(or click the green **`<> Code` → `Download ZIP`** button at the top of this repository)* and unzip it to a permanent folder on your computer.
2. Open `chrome://extensions` (Chrome) or `edge://extensions` (Edge) and switch on **Developer mode** (top-right).
3. Click **Load unpacked** and select the unzipped folder directly (the folder containing `manifest.json`).
4. Follow the **3-Step Guided Onboarding** that opens automatically (or click **`🧭 Onboarding Guide`** in the dashboard header anytime):
   - **Step 1:** Tick the local-only read-only disclaimer confirmation box (and optionally click **Link Extension Folder** for 1-click GitHub auto-updates).
   - **Step 2:** Click **Open All 4 Sign-In Tabs** (or sign in individually) to **SUSS Learnova**, **SUSS Canvas**, **SUSS eServices**, and **SUSSConnect**. Each card turns green (**`Signed in ✓`**) automatically.
   - **Step 3:** Click **`🚀 Complete Onboarding & Start Full Crawl`** — the extension immediately crawls all your folders, courses, grades, deadlines, and notices with a live verbose progress console and populates your entire dashboard. Anytime later, press **`Refresh All`** in the header to re-crawl fresh data.

---

## 1-Click Auto-Update (Retains Cached Data)

When a new release is published on GitHub months later, you do not need to re-set your calculators, notes, or calendars:

1. Click **`✨ Update Ready — Auto-Load`** in the top bar (or open **Sources and settings → Update & Auto-Load from GitHub**).
2. A dialog displays the latest release notes and live GitHub community download count, confirms **100% cached data retention**, verifies all file `SHA-256` hashes from GitHub, writes the updated files into your linked unpacked extension folder, and reloads the extension automatically.
3. After reloading, a **Post-Update Verification Checklist** opens automatically so you can press **Re-Sync Portals & Verify Now** and double-check your retained cached information against official SUSS portals.

---

## How It Works Locally

```text
Existing Browser Sessions (Learnova · Canvas · eServices · SUSSConnect) + Optional Personal .ics Feeds
        │
        ▼  Background service worker (scheduled sync or "Refresh All")
           Read-only HTTP GET requests, spaced >= 320 ms apart
        │
  ┌─────┴──────────────────────┬──────────────────────────┬──────────────────────────┐
  ▼                            ▼                          ▼                          ▼
Learnova & Canvas APIs       eServices Pages (HTML)     SUSSConnect (JSON)     Optional .ics Feeds
(Brightspace + Canvas)       └─► Offscreen Parser                              (Fetched cookie-free)
        │                            │                          │                          │
        └────────────────────────────┴──────────────────────────┴──────────────────────────┘
                                                 ▼
                       chrome.storage.local (stored only on your own computer)
                                                 ▼
           Dashboard UI + <= 7-Yr Gantt (.html/.csv) + Local HTML/.ics/JSON Schedule Backup
```

### Privacy & Read-Only Safeguards

| Question | How It Works |
|---|---|
| **Does it ask for my SUSS password?** | **No.** It reuses the active login sessions already open in your browser. |
| **Does any personal data leave my computer?** | **No.** There are no developer servers, databases, analytics, or telemetry. Everything stays in `chrome.storage.local` on your device (plus any local folder you explicitly choose for exports/backups). |
| **Does it store my NRIC, Student PI, or full name?** | **No.** Personal identity fields on Learnova, Canvas, and eServices are skipped and not stored. |
| **Can it submit assignments, confirm/drop modules, or make payments?** | **No.** All portal requests are strictly read-only `GET` requests. |
| **How can I verify this myself?** | Open your browser's DevTools `Network` tab while syncing — requests only go to `learnova.suss.edu.sg`, `canvas.suss.edu.sg`, `sims1.suss.edu.sg`, `sussconnect.suss.edu.sg`, GitHub Releases (for anonymous version checks), and any optional `.ics` calendar host you explicitly approve. |

### Roadmap & Out of Scope
- **Learnova (`learnova.suss.edu.sg` — D2L Brightspace):** **Live in `v1.1.2`!** Full read-only Brightspace metadata sync (courses, folder/unit links, OCAS gradebook, dropbox `23:55` cutoffs, quizzes, announcements, and verbose crawl telemetry) alongside Canvas.
- **Academic Journey `≤ 7-Year` Gantt Chart:** **Live in `v1.1.2`!** Interactive module-by-module Gantt roadmap + 16-week current-semester execution Gantt + standalone personal schedule `.html`/`.csv` exports.
- **Copyrighted Courseware & Digital Textbooks:** **Strictly Out of Scope.** The extension never downloads, scrapes, converts, or exports copyrighted SUSS textbooks, study books, slides, or exam papers — it indexes titles and opens official SUSS portal links only.
- **Fees / ePayment:** Never read directly because it hands off to an external payment portal — the dashboard provides a direct shortcut link instead.

---

## Troubleshooting

- **A portal pill shows `Sign in`:** Click **`🧭 Onboarding Guide`** (or open that SUSS portal in a normal tab in the same browser and sign in), then press **`Refresh All`**.
- **Reporting a layout change or bug:** Open **Sources and settings → Connection details → Copy details** (contains no cookies, passwords, or personal records) and open a [GitHub Issue](https://github.com/zeronett777-ux/suss-study-dashboard/issues). Never upload `suss-data.json`, grades, Student IDs, or session cookies to public issues.

---

## Disclaimer & Non-Commercial Notice

> [!CAUTION]
> <strong style="color:#dc2626">Check Official Sources — Does Not Replace Your Actual Information</strong>: This unofficial extension is a supplementary personal study aid and does not replace your actual official academic, exam, course offer, scholarship, or financial records. <strong style="color:#dc2626">Always check and verify every figure, deadline, exam schedule/seat, mark, P/F rule, Gantt timeline, and offer directly against the actual official source</strong> ([Learnova](https://learnova.suss.edu.sg/d2l/login), [Canvas](https://canvas.suss.edu.sg/), [eServices](https://sims1.suss.edu.sg/EService/Student/default.aspx) & [suss.edu.sg](https://www.suss.edu.sg/)). Neither this extension nor the developer shall be held liable for any misinterpretation due to code/parsers/formulas, sync or caching lag between the extension and the actual source, portal changes, or reliance loss.

- **Always Check Actual Official Sources — Does Not Replace Official Information:** This extension is an unofficial, supplementary personal study aid and **does not replace your actual official academic, examination, course-offer, Pass/Fail, scholarship, or financial records**. Always check and verify every deadline, exam date/time/venue/seat, mark, calculation, P/F rule, module offer, Gantt projection, and scholarship term directly against the actual official source (`Learnova`, `Canvas`, `eServices`, `SUSSConnect`, and `suss.edu.sg`) before taking action.
- **Provided "As Is" — No Liability for Code Misinterpretation or Sync Lag:** Automated parsers, score/CGPA formulas, module projections, and cached local data can misinterpret information when code or portal layouts change, and may lag behind live updates between syncs or after session expiry. This extension is provided **"as is"** without warranty of any kind. Neither this extension nor the developer shall be held liable for any misinterpretation, calculation discrepancy, bug, sync or caching lag between the extension and the actual source, portal/policy changes, missed deadlines/exams/offers/applications, local device data exposure, or any resulting loss.
- **Respect for SUSS & Publisher Copyright:** All SUSS textbooks, digital study books, lecture slides, past-year papers, and course files remain the intellectual property of SUSS and its licensors under the Singapore Copyright Act 2021. This extension strictly displays metadata and official portal hyperlinks for your own enrolled modules and never downloads, converts, or exports copyrighted courseware.
- **Strictly Non-Commercial Student-Community Project:** Built and shared free of charge solely to help fellow SUSS students better manage their studies, deadlines, CGPA planning, and study–work–family balance. **Not for commercial purposes — do not sell, monetise, bundle into paid services, or redistribute for monetary gain.**
- **Unofficial & Independent:** Not affiliated with, endorsed by, or sponsored by Singapore University of Social Sciences (SUSS). See [TERMS.md](TERMS.md), [PRIVACY.md](PRIVACY.md), and [LICENSE](LICENSE) for full details. Should SUSS IT or Administration request any adjustment or removal, please open a GitHub Issue and it will be actioned promptly.
