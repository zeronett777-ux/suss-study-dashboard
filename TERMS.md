# Terms of Use, Legal Disclaimer & Limitation of Liability

**Effective date: 16 December 2026 (v0.8.2)**  
**Project:** SUSS Command Centre (Unofficial)  
**Author:** SUSS Student (PI: `W2410538`)  
**Licence:** [All Rights Reserved — Personal SUSS Student Use Only](LICENSE)

By ticking the mandatory first-run acceptance box, downloading, installing, loading, or using **SUSS Command Centre (Unofficial)** ("the Extension") or its interactive preview, you form a binding legal agreement under the **Electronic Transactions Act 2010 (2020 Rev Ed) of Singapore (ss 11–15)** and confirm that you have read, understood, and agree to these Terms of Use, the [Personal SUSS Student Use Licence](LICENSE), and the [Privacy Notice](PRIVACY.md). If you do not agree, do not tick acceptance, do not use the Extension, and uninstall it immediately.

---

## 1. Local-Only Architecture & Mandatory Clickwrap Gate

1. **Mandatory Clickwrap Consent Before Execution:** In the Extension, all portal connection checks and background/manual data syncs remain strictly disabled in code until you affirmatively tick acceptance of these Terms on your own device (`consent.accepted = true` recorded locally in `chrome.storage.local`).
2. **100% Client-Side Execution:** All parsing, rendering, GPA calculations, calendar merging, clash detection, search indexing, and optional offline HTML/JSON/ICS exports execute strictly inside your own desktop or laptop browser (`chrome.storage.local`, `localStorage`, and `IndexedDB`).
3. **Zero Developer Infrastructure:** The Author operates **no servers, no databases, no APIs, no cloud storage, no analytics, no telemetry, and no tracking endpoints** connected to this Extension. You can verify this directly at any time via your browser's DevTools `Network` inspector.
4. **Strictly Read-Only, Origin-Pinned & Rate-Limited Access:** Every portal request is hard-pinned in code (`ALLOWED_ORIGINS`) to `https://canvas.suss.edu.sg`, `https://sims1.suss.edu.sg`, and `https://sussconnect.suss.edu.sg` via read-only HTTP `GET` requests spaced by at least `400 ms` (with a minimum `30-minute` background interval and `15-second` manual cooldown) authenticated solely by your browser's own existing login session. The Extension never asks for, reads, copies, exports, or transmits your password or session cookies, never performs `POST`/`PUT`/`PATCH`/`DELETE` write actions, never stores response body snippets in diagnostics, and skips your NRIC/FIN, Student PI, full name, and Canvas numeric user ID.
5. **Optional User-Initiated External Actions:** Data only leaves your browser if **you** explicitly choose to:
   - add an external `.ics` / `webcal://` calendar feed (fetched directly by your browser from that host with `credentials: "omit"` after you grant per-origin permission);
   - save offline snapshots into a cloud-synced folder (such as your own Microsoft OneDrive), governed solely by your agreement with that cloud provider; or
   - copy the locally generated **Ask Copilot** text brief and manually paste it into Microsoft Copilot or another tool.

---

## 2. Personal Data Protection Act 2012 (Singapore) — Data Breach Responsibility

1. **No Possession or Control by the Author:** Under the **Personal Data Protection Act 2012 (2020 Rev Ed) ("PDPA")**, the Author does not collect, receive, store, process, possess, or control any user's personal data and is neither an "organisation" collecting user data nor a "data intermediary" (PDPA s 2(1), s 24) for any user or institution.
2. **Sole User Responsibility for Device & Local Data Security:** Because all fetched academic data and exported files (`SUSS-Dashboard.html`, `suss-data.json`, `suss-calendar.ics`) reside exclusively on your own laptop, desktop, browser profile, or personal cloud folder, **you are solely responsible** for:
   - only installing the Extension on your own personal, password-protected, malware-free computer (never on shared, workplace, library, or public machines);
   - running **Sources and settings → Delete everything** and signing out of all portals before disposing of, lending, or servicing your device;
   - safeguarding any exported offline files, OneDrive sharing settings, and private iCal links; and
   - **never** posting personal data, NRIC/FIN numbers, Student PI numbers, grades, session cookies, passwords, or `suss-data.json` files in public GitHub Issues, Reddit threads, or any forum.
3. **Zero Liability for Local or Third-Party Breaches:** To the maximum extent permitted by law, the Author shall not be liable for any unauthorised access, data leakage, data loss, device compromise, malware infection, browser defect, cloud-sync exposure, or third-party portal outage occurring on your device, browser, cloud storage, or external service.

---

## 3. Authorised Use, Computer Misuse Act 1993 & Institutional Policies

1. **Own Account Only:** You may use the Extension solely to view **your own** personal academic records through your own legitimately authenticated SUSS student account. You must not use, modify, or repurpose the Extension to access another person's account or data, circumvent security measures, scrape bulk data, or impair university systems (**Computer Misuse Act 1993 (2020 Rev Ed), ss 3–7**).
2. **Institutional Acceptable Use:** You are solely responsible for ensuring your use complies with Singapore University of Social Sciences ("SUSS") IT Acceptable Use Policies, Student Code of Conduct, and the terms of Canvas (Instructure), Microsoft, Google, and Apple. If SUSS IT or any portal operator restricts or prohibits browser-extension access, you must immediately cease use and uninstall the Extension.

---

## 4. No Affiliation, Institutional Cooperation & Copyright Protection

1. **Unofficial Student Project:** This Extension is an independent personal study organiser created by a SUSS Student (PI: `W2410538`). It is **not** affiliated with, endorsed by, sponsored by, authorised by, or officially connected with **Singapore University of Social Sciences (SUSS)**, Instructure (Canvas), Microsoft, Google, or Apple. No university logos or emblems are used.
2. **Nominative Fair Use:** University, portal, and product names belong to their respective owners and are used purely nominatively to identify portal compatibility (**Trade Marks Act 1998**).
3. **Good-Faith Institutional Cooperation:** Built in good faith to help fellow SUSS students organise coursework locally. Should SUSS IT, Administration, or Legal wish to request any modification, rate-limit change, renaming, or withdrawal, please open an issue at `https://github.com/zeronett777-ux/suss-study-dashboard/issues` referencing `PI: W2410538` and the request will be honoured promptly.
4. **Copyright, Moral Rights & Anti-Cloning Lock:** Copyright (c) 2026 SUSS Student (PI: `W2410538`). All rights reserved under the **Copyright Act 2021 (Singapore)**, with moral rights of authorship expressly asserted under Part 7 (ss 371–376). Copying, forking, mirroring, redistributing, modifying, rebranding, or removing/altering the `PI: W2410538` attribution or cryptographic `SHA-256` integrity seal is strictly prohibited and automatically locks Extension execution.
5. **Strictly Non-Commercial Student-Community Purpose & Prohibition on Monetary Gain:** This Extension is designed and shared **free of charge solely to help fellow SUSS students better manage their academic workload, deadlines, CGPA planning, and study–work–family balance**. It is **strictly not for commercial purposes**. You must **not** sell, license, rent, charge fees for, monetise, bundle with paid tutoring/assignment/consulting services, or redistribute this Extension (or any derivative, export, or component thereof) for monetary or commercial gain.

---

## 5. Mandatory Verification Against Actual Official Data & Negation of Duty of Care (*Hedley Byrne* / *Spandeck*)

1. **Always Check and Verify Actual Data:** All figures, dates, and statuses rendered by the Extension — including Credit Unit (CU) totals, 3-Year Academic Progression roadmaps, eCourse Offer Confirmation statuses, GPA What-If Simulator projections, Honours/Postgraduate standing bands, exam dates/times/venues/seats, assignment deadlines, Canvas marks, email summaries, and calendar clash alerts — are unofficial automated parses that **can be incomplete, delayed, misparsed, or wrong** whenever portal HTML, timezones, or university rules change. **You must always check and verify every figure, deadline, exam schedule, seat, course registration, offer confirmation, fee, and graduation requirement directly against the actual official data on SUSS Canvas and eServices before acting or refraining from acting.**
2. **Express Negation of Assumption of Responsibility:** For the purposes of the law of tort in Singapore (including *Spandeck Engineering (S) Pte Ltd v Defence Science & Technology Agency* [2007] 4 SLR(R) 100 and *Hedley Byrne & Co Ltd v Heller & Partners Ltd* [1964] AC 465), the Author **expressly disclaims any voluntary assumption of responsibility**, special skill reliance, or legal proximity in respect of the accuracy, completeness, timeliness, or fitness of any output produced by the Extension. Any reliance you place on the Extension without verifying official SUSS portals is strictly at your own sole risk.

---

## 6. Disclaimer of Warranties, Exclusion of Liability & User Indemnity (Singapore Law)

1. **"As Is" Free Personal-Use Software:** To the fullest extent permitted by applicable law, the Extension and all documentation are provided **"AS IS"** and **"AS AVAILABLE"**, without warranty, representation, or condition of any kind, whether express, implied, or statutory — including implied warranties of merchantability, satisfactory quality, fitness for a particular purpose, accuracy, non-interruption, or non-infringement.
2. **Comprehensive Exclusion of Liability:** Subject to Clause 6.3 below and to the maximum extent permitted by Singapore law, the Author (`PI: W2410538`) shall have **zero liability** in contract, tort (including negligence and negligent misstatement), breach of statutory duty, restitution, or otherwise for any direct, indirect, incidental, special, exemplary, consequential, or pure economic loss or damage whatsoever — including without limitation any discrepancy or parsing error, missed assignment/quiz/TMA/GBA/ECA submission, missed examination or wrong venue/time, unconfirmed or dropped course offer, miscalculated GPA/CU/subsidy/graduation projection, account lock or disciplinary action, device or cloud data exposure, or loss of marks, degree standing, tuition, scholarships, or employment — arising out of or in connection with the Extension.
3. **Statutory Carve-Out & Reasonableness (Unfair Contract Terms Act 1977, Singapore):** Nothing in these Terms excludes or restricts liability for death or personal injury resulting from negligence (**Unfair Contract Terms Act 1977 ("UCTA"), s 2(1)**), fraud, or any other liability that cannot lawfully be excluded under Singapore law. Insofar as any term is subject to the requirement of reasonableness under **UCTA ss 2(2), 3, and 11 (and the Second Schedule)**, you expressly acknowledge that these exclusions are fair and reasonable because: (a) the Extension is provided completely **free of charge** by a fellow student with zero commercial gain; (b) official authoritative SUSS portals (`canvas.suss.edu.sg` and `sims1.suss.edu.sg`) remain freely and directly accessible to you at all times for verification; and (c) all execution occurs locally on your own hardware without Author oversight.
4. **User Indemnity:** You agree to indemnify and hold harmless the Author from and against any third-party claims, demands, liabilities, costs, or expenses resulting from your breach of these Terms, misuse of the Extension, violation of law (including the Computer Misuse Act 1993 or Copyright Act 2021), or publication of personal or confidential data.
5. **Severability:** If any provision (or part-provision) of these Terms is held invalid or unenforceable by a Singapore court, it shall be deemed modified to the minimum extent necessary to make it valid and enforceable, and the remaining provisions shall remain in full force and effect.

---

## 7. Governing Law & Exclusive Jurisdiction

These Terms of Use and any dispute or claim (including non-contractual disputes or claims) arising out of or in connection with them or the Extension are governed by and construed in accordance with the **laws of the Republic of Singapore**, and you irrevocably submit to the exclusive jurisdiction of the **courts of the Republic of Singapore**.
