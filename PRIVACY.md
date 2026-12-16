# Privacy & Local-Only Data Notice

**Last updated: 16 December 2026 (v0.8.0)**

SUSS Command Centre (Unofficial) is a 100% local, client-side browser extension that renders all data strictly inside your own desktop or laptop browser. See also [TERMS.md](TERMS.md) for Terms of Use, Disclaimer of Warranties, and Singapore-law Limitation of Liability.

## Zero-Server Verification & PDPA 2012 (Singapore)

- **No Developer Collection or Possession:** The developer operates **no servers, no backend APIs, no databases, no analytics, and no telemetry**. Because no user data is ever transmitted to or held by the developer, the developer does not collect, process, possess, or control any user personal data and is not a "data intermediary" under the **Personal Data Protection Act 2012 (Singapore)** (PDPA s 2(1), s 24).
- **Strict Read-Only MV3 Boundaries:** Every request to SUSS portals is a read-only HTTP `GET` (`manifest.json` enforces `script-src 'self'; object-src 'self'` with zero third-party scripts or external assets).
- **Your Device & Breach Responsibility:** Because all data stays exclusively on your laptop/desktop (or any OneDrive/cloud folder you choose), securing your device, browser profile, exported files, and private `.ics` links is solely your responsibility. Never use the extension on a shared/public computer without running **Delete everything** afterwards, and **never** attach `suss-data.json`, cookies, NRIC/FIN, or Student PI to public GitHub Issues.

## What it accesses

When you press **Compute all**, or a scheduled background sync runs, the extension sends strictly read-only `GET` requests for **your own** data to three SUSS portals, using the logins already active in your browser:

- **Canvas** (`canvas.suss.edu.sg`): session check (`/api/v1/users/self` — your display name and user ID are never stored), active courses, real assignment/quiz deadlines, submission status and scores, course announcements, course calendar events, inbox conversations (subject, sender names, last message preview), and notification stream.
- **eServices** (`sims1.suss.edu.sg`): Student Portal session check (`default.aspx`), Academic Progression roadmap (`StudentAcademicProgression.aspx`), eCourse Offer Confirmation status (`ECourseOfferConfirmRequest.aspx`), Academic Profile (`ViewAcademicProfile.aspx`), Course Timetable (`CourseTimetableMain.aspx`), Personalised Exam Timetable (`StuPersonalizedTimetable.aspx`), Exam Results / official results release notice (`ViewExamResults.aspx`), and eCourse Registration requests (`CourseRegistrationMain.aspx`). Your NRIC/ID number, Student PI, and full name appear on these pages but are deliberately never read or stored.
- **SUSSConnect** (`sussconnect.suss.edu.sg`): news and upcoming events in the SUSS Students topic, and your unread notification count.
- **Your own calendars** *(optional, only if you add them)*: the private iCal (`.ics` / `webcal://`) links or `.ics` files you explicitly choose. Each link is fetched without cookies and only from the host you approve when adding it.
- **GitHub release updates** *(anonymous, zero user data)*: checks `api.github.com` / `raw.githubusercontent.com` (`zeronett777-ux/suss-study-dashboard`) without cookies to notify you of new releases and, when you click **Update & Auto-Load**, verifies SHA-256 hashes before writing updated extension files locally while preserving 100% of your cached `chrome.storage.local` data.

Your browser attaches your existing session to SUSS requests. The extension never asks for, reads, copies, exports, or stores your passwords, cookies, or login tokens.

## Where data is stored

- In `chrome.storage.local` inside your own browser profile on this computer (including any optional calendar links and local notes). Calendar links are never written into saved HTML snapshots.
- In a local **SUSS-Dashboard** folder (inside a folder you choose such as OneDrive, or in Downloads): `SUSS-Dashboard.html`, `suss-calendar.ics`, `suss-data.json`, and `README.txt`. If you save inside OneDrive, Microsoft syncs those files under your own account.
- **Interactive features:** Global Quick Search (`/` or `Cmd+K`), roadmap filters, and the **GPA What-If Simulator** run 100% locally in memory inside your browser tab.

Nothing is sent to the developer, analytics services, or any third-party server.

## Copilot planning brief

The **Ask Copilot** button only generates plain text locally inside a dialog. Nothing leaves your browser unless you copy and paste it into Copilot yourself. The generated text omits your name, NRIC/ID number, and Student PI.

## What is shared

Nothing. The extension contains no analytics, telemetry, advertising, remote scripts, or external API calls beyond the three SUSS portals and any calendar links you explicitly add.

## Your controls

- Toggle any portal on or off in **Sources and settings**.
- Export your stored local data as JSON anytime (private calendar `.ics` secret URLs are automatically redacted from the exported file).
- **Delete everything** wipes all stored dashboard data, calendar links, notes, and settings from the browser (previously exported local files remain until you delete them).
- Uninstalling the extension removes all browser-stored extension data.

## Contact

Open an issue on the project's GitHub repository (`https://github.com/zeronett777-ux/suss-study-dashboard`).
