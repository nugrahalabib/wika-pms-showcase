<!-- Showcase repository: the product is real and in use, its source code is private. -->

<a href="https://dashpro.epccwika.tech"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img src="assets/banner-light.svg" width="100%" alt="Project Monitoring System. A rebuild in progress to track project progress for the EPCC Division, replacing an Excel dashboard."></picture></a>

<p align="center"><a href="https://dashpro.epccwika.tech"><b>Open dashpro.epccwika.tech</b></a> · <a href="https://github.com/nugrahalabib">More of my work</a> · <a href="https://nugrahalabib.com">nugrahalabib.com</a> · <a href="mailto:nugrahalabib@gmail.com">Email</a></p>

<p align="center"><a href="#the-business">The business</a> · <a href="#product-tour">Product tour</a> · <a href="#for-developers">For developers</a></p>

## Overview

The Project Monitoring System is a web application for the EPCC Division of PT Wijaya Karya. It is being rebuilt to monitor project progress. Today the division relies on an Excel dashboard and an older app that few people filled in.

This is a project in progress, and this page says so. The foundation is built: secure sign-in, account and access administration, a security audit trail, projects with members and calendars, settings, a work-type catalogue with a formula data layer, a background worker, an email queue and a design system.

Planned, not built yet: plan against actual progress per work breakdown item, daily and monthly reports with verification, and dashboards for project teams and leadership.

| | |
| --- | --- |
| **Status** | In development at [dashpro.epccwika.tech](https://dashpro.epccwika.tech) |
| **Role** | Designed, built and led by Nugraha Labib Mujaddid, IT Specialist at the EPCC Division of PT Wijaya Karya (Persero) Tbk. |
| **Period** | Since Nov 2026 |
| **Source** | Private. This repository presents the product; the code is not published. |

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/features-dark.svg"><img src="assets/features-light.svg" width="100%" alt="What Project Monitoring System does: Secure sign-in, Accounts and access, Projects and calendars, Catalogue and formula layer, Worker and email queue, Quality tooling, Planned: plan vs actual, Planned: reports."></picture>

## The business

DashPro (Project Monitoring System) is a web application for the EPCC Division of PT Wijaya Karya (WIKA) to follow the main work items of every project: plan against actual per work breakdown item, daily and monthly field reports with verification, and progress numbers that division leadership can trust. It is a rebuild in progress, designed, built and led by Nugraha Labib Mujaddid, IT Specialist at the EPCC Division. It replaces an Excel and Power Pivot dashboard and an earlier web app that was hardly filled in. The foundation runs today: secure sign-in, account and access administration, audit trails, projects with members and working calendars, division reference data, a formula engine, a background worker and a design system. Baseline, daily reports, verification and dashboards are specified and planned for the next releases.

### The problem

The division does not try to watch every activity of a project. It watches about five main work items per project, such as piling, concrete, steel structure, piping and girders. Until now those numbers lived in one Excel workbook with a Power Pivot model. Field progress reached Project Control in batches, one person pasted it into a table, refreshed the model and set slicers and timelines one by one. Along that path there was no formal verification, no delay reason, no photo, no change history and no view across projects.

The logic sat in 31 hand-written DAX measures, with a different productivity formula for each of nine work types, and several formulas did not compute what their names promised. Leadership could not fully trust the dashboard.

An earlier web app tried to replace the workbook but was hardly filled in. It was built around data tables rather than people's daily work: a field reporter without an extra role was refused at the first step, one report took a four-step wizard per work item, there were no photos and no notifications, and the approval chain and generic roles did not match how the division actually works. Everyone could see every project.

Two kinds of value were never harvested. Dated delay reasons, photos and weather are the evidence a contractor needs when it claims a time extension from the owner, and real productivity across projects is what estimators need to price the next tender realistically. Both stayed scattered or were never recorded.

The study that opened the rebuild concluded that both generations failed on adoption, trust in numbers and organisational fit, not on technology. DashPro is designed around those three points: reporting must be easier than not reporting, every number must have one tested definition, and roles must follow how the division really works.

### Who uses it

| Role | What they do with it |
| --- | --- |
| **Field executor (Pelaksana)** | Planned: reports the day's volume, manpower, hours, equipment and photos from a phone, with a reason when below plan, even without signal. Built today: account, PIN, and a no-OTP mode an Admin can set for field accounts. |
| **Project Control (PC)** | The data hub of a project. Built: manages members and the working calendar. Planned: builds the baseline, verifies daily reports and submits monthly progress at the project's own cut-off. |
| **Project Manager (MP)** | Exactly one per project on any date. Sees the whole project today; planned to approve the baseline at level one and review monthly reports. |
| **Observer (Pengamat)** | Read access to a whole project without write rights, for people who follow a project but do not report on it. |
| **Division Coordinator (Koordinator)** | Creates projects and appoints the MP and PC, owns division reference data (reason categories, holidays, new-project defaults) and work-type templates, and is planned to give final baseline approval. |
| **Leadership (Pimpinan)** | Reads every real project. Project dashboards with an S-curve, the division portfolio and a presentation mode are planned. |
| **Admin** | Manages accounts, devices, access requests, the security trail and the help contact. An Admin sees no project data and cannot change their own account through the Admin area. |

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/before-after-dark.svg"><img src="assets/before-after-light.svg" width="100%" alt="Before and after: One workbook owner pastes field data and refreshes Power Pivot becomes Each role enters and checks its own data in the app (projects, members and calendars built; reports planned); Productivity formulas hidden inside the workbook model becomes Formulas stored as versioned trees with derived units, checked by golden tests in a pure package; Generic roles, everyone sees every project becomes Division roles plus project roles, with project scope enforced by row level security in PostgreSQL; No record of who changed what becomes Append-only audit and security trails written in the same transaction as the change; Cut-off forced to the calendar month becomes Cut-off rule, tolerance, radius and working calendar stored per project; Delay reasons missing or typed freely becomes 31 reason categories in 9 groups, to be required when actual falls below plan; Password only, no control over devices becomes Google or password, then a device code by email and a personal PIN, with Admin control of devices."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/journey-dark.svg"><img src="assets/journey-light.svg" width="100%" alt="How work flows: Create project, Set up the team, Set the calendar, Baseline, Daily report, Verify, Monthly progress, Read and decide."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/value-dark.svg"><img src="assets/value-light.svg" width="100%" alt="What it changes: 9 planned releases in the first horizon, R1.0 to R1.8; 31 delay reason categories in 9 groups, loaded as reference data; 9 and 21 default work-type templates and productivity outputs in the formula engine; 514 regencies and cities (38 provinces) in the project location reference; 7:1 minimum contrast for body text in the design system; 30 to 50 active users in the division today, as estimated in the study."></picture>

### Model and status

DashPro is an internal product of the EPCC Division, not sold. Status: in development. Work started in November 2026 and followed a fixed order: study of the old workbook and app, comparison research, product requirements, build-ready specifications, then code.

The first horizon is split into nine releases that follow the dependency chain: access foundation and release path, projects and people with the catalogue and formula engine, baseline, daily reports on the phone, verification and dashboards, monthly reports and portfolio, pilot readiness, a two-week pilot on one project, then expansion. Every release goes to production behind feature switches; until pilot readiness, production is used only by the developer, the Coordinator and future pilot PCs inside a practice project.

What exists now covers the access foundation (R1.0) and the project, people, reference-data and engine parts of R1.1. The catalogue and formula screens, baseline, daily reports, verification and dashboards are next, in that order.

The pilot decision is written down in advance: continue if yesterday's report completeness, the product's north-star measure, reaches 75% in the second week and every golden test passes; change course between 50% and 75%; stop if it stays below 50% for two weeks or an official number is wrong and cannot be fixed within two working days. Excel is retired project by project when that project starts on DashPro, without a parallel run.

## Product tour

### 1. Sign-in and device check

Everyone enters through one gate. Google is the main path; email and password stay available for accounts without Google. A new device must prove itself with a 6-digit code sent by email, and the user can trust the device for 90 days.

- Google sign-in or email and password on one card, with links to About, Privacy and Terms
- Device code: 6 digits, valid 10 minutes, single use, resend after 60 seconds
- Codes are stored only as a hash and bound to the browser through a hashed device cookie
- Help codes issued by an Admin as a way back in when email is not available
- Unknown Google accounts become access requests instead of an error

<img src="assets/screens/01-sign-in.jpg" width="100%" alt="Sign-in card with Google first and email and password folded below.">

<sub>Sign-in card with Google first and email and password folded below.</sub>

<p><img src="assets/screens/02-sign-in-password.jpg" width="49%" alt="Email and password form for a demo account on a .test address."> <img src="assets/screens/03-device-code.jpg" width="49%" alt="Device code step: masked address, 10-minute validity and the 90-day trust option."></p>

<sub>Left: Email and password form for a demo account on a .test address. · Right: Device code step: masked address, 10-minute validity and the 90-day trust option.</sub>

<p><img src="assets/screens/04-code-email-mailpit.jpg" width="100%" alt="The code email as caught by the local Mailpit; the code itself is blurred."></p>

<sub>The code email as caught by the local Mailpit; the code itself is blurred.</sub>

### 2. PIN, lock screen and privacy notice

After the first code, each person creates a 6-digit PIN. The PIN unlocks the app after a short idle time and confirms sensitive Admin actions. The privacy notice appears once per version before any page is shown.

- PIN of 6 digits, not sequential and not all the same digit, entered on a large keypad
- Screen locks after 6 minutes without activity; the PIN opens it again
- Five wrong PINs revoke the device, so the next sign-in needs a new email code
- Sessions end 12 hours after sign-in, even with activity
- Privacy notice in five short blocks: what data, what for, how long, your rights, contact

<img src="assets/screens/05-create-pin.jpg" width="100%" alt="Creating the PIN on first sign-in.">

<sub>Creating the PIN on first sign-in.</sub>

<p><img src="assets/screens/06-lock-screen-pin.jpg" width="49%" alt="Lock screen after idle time, with forgotten PIN and Admin help code links."> <img src="assets/screens/07-privacy-notice.jpg" width="49%" alt="Privacy notice shown once per version inside the app shell."></p>

<sub>Left: Lock screen after idle time, with forgotten PIN and Admin help code links. · Right: Privacy notice shown once per version inside the app shell.</sub>

### 3. Account administration

Admins create and manage accounts without touching project data. Every action on another account asks for a reason and a PIN confirmation, and is written to the audit and security trails.

- Account list with search, division role and status filters, last sign-in and active project count shown as a number only
- Account detail with identity, roles, security and devices tabs
- Add account with division roles, an optional one-time temporary password and a no-OTP switch for field accounts
- Deactivate, reactivate, reset password, sign out all devices and revoke one device
- The last Admin and the last Coordinator cannot be removed

<img src="assets/screens/08-admin-accounts.jpg" width="100%" alt="Accounts list with demo and sample accounts on .test addresses.">

<sub>Accounts list with demo and sample accounts on .test addresses.</sub>

<p><img src="assets/screens/09-admin-account-detail.jpg" width="49%" alt="Account detail for the demo Coordinator, with tabs for roles, security and devices."> <img src="assets/screens/10-admin-add-account.jpg" width="49%" alt="Add account sheet with division roles, temporary password and no-OTP option."></p>

<sub>Left: Account detail for the demo Coordinator, with tabs for roles, security and devices. · Right: Add account sheet with division roles, temporary password and no-OTP option.</sub>

### 4. Access requests and security trail

People who sign in with an unknown Google account land in a waiting list that the Admin can turn into an account or reject. The security trail lists every sign-in, code, PIN and account change with counters on top.

- Waiting, approved and rejected tabs with first and last attempt and count
- Create Account opens the account form straight from the request
- Counters for failed sign-ins, rate limits and failed code emails in the last 24 hours
- Filters by account, event, result and date range
- Full IP addresses only on this Admin screen; elsewhere they are masked

<img src="assets/screens/11-access-requests.jpg" width="100%" alt="Access requests waiting for an Admin decision (fictional .test requests).">

<sub>Access requests waiting for an Admin decision (fictional .test requests).</sub>

<p><img src="assets/screens/12-security-trail.jpg" width="100%" alt="Security trail of the demo sign-ins made for these screenshots."></p>

<sub>Security trail of the demo sign-ins made for these screenshots.</sub>

### 5. Projects

The Coordinator creates a project and appoints its MP and PC in one step. A new project always starts in Preparation; reports open only after the first baseline is approved.

- Project list scoped to the user, with status, MP, location, contract period and time zone
- Regency picker over 514 regencies and cities; the time zone (WIB, WITA, WIT) follows the regency
- Similar-name check while typing and a confirmation step on save
- Default calendar, cut-off rule, thresholds and radius copied from division defaults at creation
- Project detail with identity, people, location and contract; dashboard charts are planned

<img src="assets/screens/13-project-list.jpg" width="100%" alt="Project list with the four synthetic demo projects.">

<sub>Project list with the four synthetic demo projects.</sub>

<p><img src="assets/screens/14-create-project.jpg" width="49%" alt="Create Project sheet with a similar-name warning against an existing demo project."> <img src="assets/screens/15-new-project.jpg" width="49%" alt="The new project in Preparation status, with MP and PC appointed."></p>

<sub>Left: Create Project sheet with a similar-name warning against an existing demo project. · Right: The new project in Preparation status, with MP and PC appointed.</sub>

### 6. Members and separation of duties

Project roles are memberships with dates, not permanent flags. The server reads the roster from the database to decide who may approve what, and explains a refusal by naming who is entitled instead.

- Roles per project: MP, PC, field executor and observer, each with active from and until dates
- Exactly one MP per project on any date, enforced by a database exclusion constraint
- Separation of duties: a sender never verifies their own report, a baseline author never approves it
- Combined roles allowed with a warning, for example MP and PC, which moves approvals up to the Coordinator
- A side panel states the duty rules that apply to the current team

<img src="assets/screens/16-project-members.jpg" width="100%" alt="Members of a demo project grouped by role, with the separation-of-duty panel.">

<sub>Members of a demo project grouped by role, with the separation-of-duty panel.</sub>

### 7. Working calendars and holidays

Every project has its own working calendar because sites work different days and hours. National holidays and collective leave come from one division list based on the official decree, and each project decides whether to follow collective leave.

- Weekly pattern with hours and shifts per day, versioned by start date
- Dated exceptions: extra project holidays or extra working days, cancellable with a reason
- Priority: exception, then holiday, then the weekly pattern in force on that day
- Holidays for 2026 and 2027 with the decree reference, loaded as reference data
- The calendar is the base for planned daily targets and on-time reporting

<img src="assets/screens/17-work-calendar.jpg" width="100%" alt="Project calendar for a demo project in WITA, with the weekly pattern on the right.">

<sub>Project calendar for a demo project in WITA, with the weekly pattern on the right.</sub>

<p><img src="assets/screens/18-holidays.jpg" width="100%" alt="Division holiday list for 2026 with the official decree reference."></p>

<sub>Division holiday list for 2026 with the official decree reference.</sub>

### 8. Division settings and reference data

Settings that shape every project live in one hub. The Coordinator owns the domain settings; the Admin sees them read-only and owns the technical ones.

- Reason categories: 31 categories in 9 groups, each with example, typical responsible party and evidence asked
- The starting list is marked as a proposal until the Coordinator confirms it
- New-project defaults: weekly hours and shifts, cut-off rule, status tolerance, critical thresholds, photo rules
- Defaults apply only to projects created afterwards, never to existing ones
- Help contact shown on the sign-in page, refusal pages and security emails

<img src="assets/screens/19-settings-hub.jpg" width="100%" alt="Settings hub as seen by the Admin: domain cards read-only, technical card editable.">

<sub>Settings hub as seen by the Admin: domain cards read-only, technical card editable.</sub>

<p><img src="assets/screens/20-reason-categories.jpg" width="49%" alt="Two-level delay reason categories with example and evidence columns."> <img src="assets/screens/21-new-project-defaults.jpg" width="49%" alt="Defaults for new projects: calendar, cut-off and status thresholds."></p>

<sub>Left: Two-level delay reason categories with example and evidence columns. · Right: Defaults for new projects: calendar, cut-off and status thresholds.</sub>

### 9. Notifications and email

People are told when something concerns them. In-app notices and emails are written in the same transaction as the action that caused them, and the worker sends the emails.

- Bell and notifications page with All, Unread and Important tabs
- Invitation email when someone is appointed to a project, sent once per person per project
- Security emails for sign-in from a new device and for Admin changes to an account
- Email queue with priorities and a daily quota; codes are sent directly and counted against the same quota
- Phone layout with bottom navigation for the people who work on site

<img src="assets/screens/22-invitation-email-mailpit.jpg" width="100%" alt="Invitation email for the PC of the new demo project, caught by the local Mailpit.">

<sub>Invitation email for the PC of the new demo project, caught by the local Mailpit.</sub>

<p><img src="assets/screens/23-phone-notifications.jpg" width="49%" alt="The same appointment as an in-app notice on a 390 px phone screen."> <img src="assets/screens/24-phone-projects.jpg" width="49%" alt="Project list on the phone, with the bottom navigation for the PC role."></p>

<sub>Left: The same appointment as an in-app notice on a 390 px phone screen. · Right: Project list on the phone, with the bottom navigation for the PC role.</sub>

### 10. Design system

All screens are built from one component package with measured tokens. A gallery shows every component in every state for QA. An audit of the running version produced 18 findings and a second visual direction, which is defined as a reference kit and is being applied.

- Tokens in one file with machine-checked contrast ratios; body text at least 7:1
- Status always as icon, text and colour; offline reports are never shown in red
- Screen text only from one dictionary per module, without dashes or middle dots
- Touch targets of 44 px and 17 px inputs on touch screens
- Version 2 direction: five screen promises, three type families with fixed jobs, a home page that starts from today's work

<img src="assets/screens/25-component-gallery.jpg" width="100%" alt="Component gallery (development only): brand marks, queue badges, banners and project header.">

<sub>Component gallery (development only): brand marks, queue badges, banners and project header.</sub>

### 11. Planned: field reporting, verification and dashboards

These modules are specified but not built. The figures below are design references from the design kit, drawn with synthetic data, to show the intended screens. They are not screenshots of working software.

- Planned: a field executor sees today's work items with one button per card and reports on one screen
- Planned: reports saved on the phone without signal and sent when signal returns
- Planned: PC verification list with flags for unusual values, below-plan items and photos taken outside the project radius
- Planned: project dashboard with progress against plan in points, S-curve and on-time reporting
- Planned: division portfolio and presentation mode for leadership meetings

<img src="assets/screens/26-design-ref-field-today.jpg" width="100%" alt="Design reference, not built: field executor's day, report form and offline state on a phone.">

<sub>Design reference, not built: field executor's day, report form and offline state on a phone.</sub>

<p><img src="assets/screens/27-design-ref-verification.jpg" width="49%" alt="Design reference, not built: PC verification list with a flagged report."> <img src="assets/screens/28-design-ref-project-dashboard.jpg" width="49%" alt="Design reference, not built: project dashboard with S-curve and work items."></p>

<sub>Left: Design reference, not built: PC verification list with a flagged report. · Right: Design reference, not built: project dashboard with S-curve and work items.</sub>

## For developers

### Architecture

DashPro is a pnpm monorepo in TypeScript. apps/web is a Next.js 16 App Router application with Server Actions, Route Handlers and Auth.js. apps/pekerja is a separate Node.js worker for all background work. packages/inti holds pure rules (time, decimal numbers, results, access decisions, screen text, contracts, navigation and the formula engine), packages/db holds the Prisma 7 schema split per module, SQL migrations and the single data-access gate, packages/ui holds tokens and components, packages/kanal holds the SMTP sender and the email queue, and packages/uji holds the test database guard, a fake clock and Mailpit helpers. tools/ holds convention guards, a permission and route generator, a document checker and the local CI runner.

The layers are strict. packages/inti has no I/O: no database, no Date.now, no Intl, no random numbers, so the same functions run in the browser, on the server, in the worker and in tests. packages/db is the only place that talks to PostgreSQL. apps/web stays thin and never runs a scheduler; anything periodic lives in the worker.

Only packages/db/src/akses.ts imports the Prisma client and the pg adapter. Application code calls denganAkses(ctx, fn) with a required context; the gate opens a transaction and sets per-transaction settings (account, request id, source, project scope, Admin and Coordinator flags) that row level security policies and write triggers read. A write that does not come through the gate is rejected by the database, and without gate context the app role reads zero rows from every protected table.

Rights have three layers: division roles on the account, project roles as dated memberships, and per-account module levels that can only narrow. One pure function, periksaHak, makes every decision for pages, Server Actions, Route Handlers and the menu. Facts are read from the database on every request, never from the session token, so a role change applies without signing out. The permission catalogue and the route map are generated from the specification tables, and guard tests derive expected 200, 307, 403 and 404 answers per route and profile from the same matrix.

The formula engine lives in packages/inti. A productivity formula is stored as a versioned JSON tree in two levels (daily parameters, then period aggregates such as SUM or AVG). The engine parses typed formulas with error positions, supports a block composer with undo, derives the unit of the result, writes a readable sentence, and evaluates with decimal.js. Nine default work types with 21 outputs ship as reference data; screens for the catalogue are planned.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg"><img src="assets/architecture-light.svg" width="100%" alt="How Project Monitoring System is built."></picture>

### Data model

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/data-model-dark.svg"><img src="assets/data-model-light.svg" width="100%" alt="Data model: Account and division role, Device and code, Access request, Project, Project member, Working calendar, Holiday, Reason category, Work type and template version, Worker task, Notification and outbound email, Audit and security trails."></picture>

### Key flows

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-1-dark.svg"><img src="assets/flow-1-light.svg" width="100%" alt="First sign-in on a new device: The user picks Google, or opens the email and password form; password failures are counted per email and source. Then The server creates a pending device row, commits a hashed 6-digit code and only then sends the email over SMTP; if the email cannot be sent, the code is cancelled. Then The user enters the code; the device becomes trusted (optionally for 90 days) and its token is rotated. Then On first sign-in the user creates a 6-digit PIN. Then The privacy notice appears once per version; accepting it writes a record and a security trail entry in one transaction. Then The app shell loads with a menu built from rights read from the database."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-2-dark.svg"><img src="assets/flow-2-light.svg" width="100%" alt="Coordinator creates a project: The Coordinator fills code, name, owner, regency, contract dates, MP and PC; the time zone is filled from the regency. Then A similar-name check runs while typing; on save, a close match needs an explicit confirmation. Then One transaction claims an idempotency key, inserts the project in Preparation status, its default calendar, cut-off rule, thresholds and radius, and the MP and PC memberships. Then The same transaction writes the audit trail, the in-app notifications and the queued invitation emails. Then After commit a pg_notify signal fires, and the worker sends the invitations in its next 15-second round."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-3-dark.svg"><img src="assets/flow-3-light.svg" width="100%" alt="Worker sends queued email: Every 15 seconds the worker returns stale claims whose lease has expired. Then It claims ready rows with FOR UPDATE SKIP LOCKED, so two workers never take the same row, and checks the daily quota under a transaction lock. Then Before sending it marks the row as sending and uses the attempt counter as a claim token. Then The SMTP result marks the row sent, schedules a retry after 1, 5 or 15 minutes, or marks it failed after the fourth attempt. Then Every 60 seconds the worker writes a heartbeat; the Admin shell shows a banner when the worker has been silent too long."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-4-dark.svg"><img src="assets/flow-4-light.svg" width="100%" alt="Admin changes another account: The Server Action loads the Admin session and checks the operation against the target account; acting on one's own account is refused. Then The reason (10 to 500 characters) is validated with exact screen messages. Then The Admin confirms with their PIN; the fifth wrong PIN revokes this device and ends the session. Then One transaction takes the division-role lock and the target account row lock, rechecks the last Admin and last Coordinator, writes the change, the audit and security trail entries, and queues a security email. Then A temporary password or help code is shown once in the answer and never stored in clear."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-5-dark.svg"><img src="assets/flow-5-light.svg" width="100%" alt="Publishing a formula template (data layer built, screens planned): A Coordinator saves a draft; drafts may still contain formula errors. Then The engine parses each output formula into a tree, derives its unit and a readable sentence, and reports errors with positions. Then On publish the rules run in TypeScript: exactly one volume parameter in first place, at most 10 others, 1 to 8 outputs, one highlighted output and no formula errors. Then A database trigger checks the same rules again, assigns the version number and content fingerprint, and marks the previous published version as deprecated. Then Published versions are frozen and are the ones used for official evaluation."></picture>

### Security

- Sign-in by Google or email and password, then a 6-digit device code by email (10 minutes, single use) and a personal 6-digit PIN; trusted devices are remembered for 90 days.
- Codes and PINs are stored only as hashes, and the code is bound to the browser through a hashed device cookie.
- The screen locks after 6 minutes without activity, sessions end 12 hours after sign-in, and sign-out closes the session on the server.
- Code emails are limited to one per 60 seconds, 5 per hour and 20 per day per account, and password failures are limited per email and source.
- Rights are read from the database on every request, never from the session token.
- Row level security is enabled and forced on project tables, and the app connects with a role that has data rights only, without migration rights.
- Admin actions on another account need a reason and a PIN confirmation; nobody can change their own roles through the Admin area, and an Admin sees no project data.
- Audit and security trails are append-only for every role, refuse secrets such as hashes, codes and PINs, and show full IP addresses only on the Admin security screen.
- Cookies use the __Host- prefix and the Secure flag over HTTPS, a per-request nonce Content Security Policy is being rolled out with a report endpoint, and Nginx limits Server Action posts per address.
- The sign-in flow went through a security review and was hardened afterwards.

### Quality

- Guard tests enforce the conventions: database imports only through the gate, a pure rules package, at most 600 lines per code or SQL file, screen text only from the dictionary, registries in sync, and new migrations newer than main.
- Unit tests run on node:test through tsx; integration tests rebuild a dedicated test database from zero, require an empty migrate diff and check every table for context triggers, row level security and the absence of float or zone-less timestamp columns.
- Golden tests check the formula engine against worked examples taken from the study of the Excel workbook.
- Playwright end to end tests run in Chromium and WebKit at 390, 1024 and 1440 px, with an axe WCAG 2.2 AA check and a layout checker (no horizontal overflow, 44 px touch targets, 17 px inputs, a single h1).
- A contrast checker recomputes every token ratio; the version 2 design kit checks 179 colour pairs in both themes.
- A document checker keeps the requirements and specifications consistent and scans them for secrets.
- CI runs as four jobs on the developer laptop (checks, migration and integration, build, end to end); the summary is posted on the pull request before a squash merge, and the release script refuses commits without it.

### Deployment and operations

One company VPS behind Nginx and Cloudflare. PM2 runs two processes: the web app on a loopback port and the worker. Docker is used only locally, for PostgreSQL 18 and the Mailpit mail catcher.

A release starts from the laptop through an SSH key limited to one forced command, which only accepts a commit that is already on main.

The deploy script takes a shared lock, builds in a new release folder, backs up and migrates the database, loads system reference data, swaps a symlink, restarts PM2 and checks health; an unhealthy release rolls back automatically, and a manual rollback takes under a minute.

Backups are kept on the server and as encrypted copies off the server, with a restore drill in the backup routine.

There is no staging server: QA runs on a local production build with synthetic data, followed by a smoke test in a practice project after release.

A heartbeat endpoint and a cron job email the team when the worker stops.

### Decisions

| Decision | Why |
| --- | --- |
| Follow the HC Platform environment | The division already runs HC Platform with Google sign-in, device codes, PIN, email, a worker and a release path. Reusing the pattern lets a small team move fast and keeps users on a login they know. |
| TypeScript monorepo with a pure rules package | Formulas, access decisions, dates and screen text live in packages/inti without I/O, so the browser, server, worker and tests share one definition of every number and rule. |
| Separate worker on PostgreSQL, no Redis | Row locks with SKIP LOCKED and idempotency keys are enough for one division's volume and avoid running another service. |
| Decimal numbers, never floats | Progress and productivity are official numbers. decimal.js and canonical strings avoid rounding drift, and a test fails if any table gets a float column. |
| Row level security from the first migration | Project scope is enforced inside the database, so a missed check in application code cannot show another project's data. |
| Indonesian screen text from one dictionary per module | Users are non-technical and many are over 40. One dictionary keeps wording consistent and lets guard tests check it. |
| One file per module in every registry | Permissions, text, operations, navigation, schema files and timestamped migrations are split per module, so parallel work meets only at one import line. |
| Specify before coding | The earlier generations failed on fit, not technology, so the rebuild went through study, research, requirements and build-ready specifications before the first line of product code. |

### Built with

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg"><img src="assets/stack-light.svg" width="100%" alt="Project Monitoring System stack."></picture>

### Engineering highlights

- All database access goes through one data-access gate, and the app role has data rights only, without migration rights.
- The worker claims jobs with row locking and idempotent tickets, so a job is not sent twice.
- Progress and productivity rules live in a pure TypeScript package with no framework dependency.
- Guard tests enforce project conventions, and a document checker scans for secrets before a release.
- The sign-in flow went through a security review and was hardened afterwards.

---

<sub>Built by [Nugraha Labib Mujaddid](https://github.com/nugrahalabib). This page describes a private codebase; questions about the product or a demo are welcome at [nugrahalabib@gmail.com](mailto:nugrahalabib@gmail.com).</sub>

## Related

- [HC Platform for WIKA EPCC](https://github.com/nugrahalabib/wika-hc-platform-showcase)
- [Q-NEXUS for WIKA EPCC](https://github.com/nugrahalabib/wika-q-nexus-showcase)
- [Spead AI Pro for WIKA EPCC](https://github.com/nugrahalabib/spead-pro-wika-showcase)
- [All my work on GitHub](https://github.com/nugrahalabib)
