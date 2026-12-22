# Publishing to the browser stores

Students can only install with one click from an official store. Everything else needs Developer mode. This file holds what the store submissions need.

**Before submitting:** get SUSS's written OK for automated, read-only access to Learnova, Canvas, eServices and SUSSConnect, and confirm the listing may use the SUSS name. Store reviewers can ask about this, and SUSS IT may have rules on unofficial tools.

## Where

| Store | Account | Cost |
|---|---|---|
| Microsoft Edge Add-ons | Partner Center developer account | No registration fee (at time of writing) |
| Chrome Web Store | Chrome Web Store developer account | One-time registration fee |

For Chrome Web Store and Microsoft Edge Add-ons submissions, zip the **contents** of `suss-study-dashboard/` so `manifest.json` sits at the archive root (`cd suss-study-dashboard && zip -r ../suss-command-centre-store.zip manifest.json LICENSE PRIVACY.md TERMS.md icons src`). Keep the same store zip for both stores. *(GitHub Releases ships a wrapped `suss-study-dashboard/` folder inside the zip so students can unzip cleanly for Load unpacked.)*

## Listing text

**Name:** SUSS Command Centre (Unofficial)

**Short description:** Local read-only Command Centre for SUSS UG & PG students: Learnova, Canvas, eServices, <= 7-Yr Gantt planner, GPA/P/F & .ics calendars.

**Description:**
A human-centric, local, read-only academic dashboard rendered inside your own Chrome or Edge browser for SUSS Undergraduate and Postgraduate students. Sign in to SUSS Learnova (D2L Brightspace), Canvas, eServices, and SUSSConnect as usual — the 3-Step Guided Onboarding detects your sessions, streams live read-only crawl progress, and populates your Today triage view, Dual-LMS Course Files & Study Units Metadata Explorer (direct official portal links only; never downloads or converts copyrighted courseware), Interactive Academic Journey <= 7-Year Gantt Chart & Current-Semester Execution Gantt, Remaining Modules Graduation Planner, OCAS + OES Target Score Calculator, Pass/Fail & Jul 2027 Retroactive P/F CGPA Optimiser, Non-CU Graduation Milestones, Scholarships Directory, and Unified Calendar with 60-Day Clash Detection.

Read-only: never submits, confirms, drops, registers, or pays for anything. Private: uses your existing browser logins, never asks for passwords, skips NRIC/PI/full name, and sends zero data to any server. Created by SUSS Student (PI: W2410538). Unofficial and not affiliated with or endorsed by Singapore University of Social Sciences.

**Category:** Productivity (or Education)

## Single purpose

Show a student their own SUSS academic information and calendars in one local dashboard.

## Permission justifications

| Permission | Justification |
|---|---|
| Host access to learnova.suss.edu.sg, canvas.suss.edu.sg, sims1.suss.edu.sg, sussconnect.suss.edu.sg | Read the signed-in student's own data from these four SUSS portals with read-only requests. |
| Optional host access (any https site) | Asked one site at a time, only when the student adds a personal .ics calendar link. |
| storage | Keep the dashboard data and settings on the device. |
| alarms | Refresh the dashboard on a schedule. |
| offscreen | Parse eServices HTML pages; background workers can't parse HTML. |
| scripting | Fallback: repeat a request from inside an open tab of the same SUSS portal when the browser strips its login from extension requests. |
| downloads | Save the offline dashboard files to Downloads when the student chooses that. |
| notifications | Remind the student before deadlines and exams. |

**Remote code:** none. All code ships in the package.

**Data use disclosure:** handles the user's academic records and calendar data for the extension's single purpose only, stored locally, not sold, not transferred, not used for anything else. Privacy policy: [PRIVACY.md](PRIVACY.md) (publish it at a public URL, for example GitHub Pages, and link it in the listing).

## Assets to prepare

- Icon 128 x 128 (in `icons/`)
- At least one screenshot at 1280 x 800: Overview, Calendar with clashes, Journey
- Small promo tile 440 x 280 (Chrome Web Store)

## After publishing

Updates: bump `version` in `manifest.json`, zip, upload. Stores review each update.
