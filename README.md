<!-- Showcase repository: the product is real and in use, its source code is private. -->

<a href="https://dashpro.epccwika.tech"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img src="assets/banner-light.svg" width="100%" alt="Project Monitoring System. A rebuild in progress to track project progress for the EPCC Division, replacing an Excel dashboard."></picture></a>

<p align="center"><a href="https://dashpro.epccwika.tech"><b>Open dashpro.epccwika.tech</b></a> · <a href="https://github.com/nugrahalabib">More of my work</a> · <a href="https://nugrahalabib.com">nugrahalabib.com</a> · <a href="mailto:nugrahalabib@gmail.com">Email</a></p>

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

<details>
<summary>Features as text</summary>

- **Secure sign-in.** Google or email and password, then a device one-time code and a PIN. Includes password change and an access request form.
- **Accounts and access.** Administrators manage accounts, devices and access requests, with a security audit trail of sign-in and admin events.
- **Projects and calendars.** Create projects with members and separation of duties, per-project working calendars and holidays, and a similar-name check.
- **Catalogue and formula layer.** A work-type catalogue with draft and publish, parameters and units, and a data layer for formula templates. No screen yet.
- **Worker and email queue.** A separate worker process claims jobs from PostgreSQL and sends email, without Redis or a message broker.
- **Quality tooling.** Convention guard tests, a document checker with secret scan, a local CI run and Playwright end to end tests.
- **Planned: plan vs actual.** Planned. Progress per work breakdown item, compared with the baseline, shown in dashboards for teams and leadership.
- **Planned: reports.** Planned. Daily and monthly reports with verification, delay reasons kept as evidence, and Excel import and export.

</details>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg"><img src="assets/architecture-light.svg" width="100%" alt="How Project Monitoring System is built. One company VPS behind Nginx and Cloudflare, run by PM2, released with a symlink swap and automatic rollback."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg"><img src="assets/stack-light.svg" width="100%" alt="Project Monitoring System stack: Frontend Next.js 16, React 19, TypeScript, Tailwind 4; Backend Server actions, Auth.js, Zod, Node.js worker; Data PostgreSQL 18, Prisma 7, Row level security, decimal.js; Ops pnpm workspaces, Nginx, PM2, Playwright."></picture>

## Engineering highlights

- All database access goes through one data-access gate, and the app role has data rights only, without migration rights.
- The worker claims jobs with row locking and idempotent tickets, so a job is not sent twice.
- Progress and productivity rules live in a pure TypeScript package with no framework dependency.
- Guard tests enforce project conventions, and a document checker scans for secrets before a release.
- The sign-in flow went through a security review and was hardened afterwards.

## Screens

<img src="assets/screens/screen-1.jpg" width="100%" alt="DashPro sign-in: Google, or email and password with device verification.">

<sub>DashPro sign-in: Google, or email and password with device verification.</sub>

---

<sub>Built by [Nugraha Labib Mujaddid](https://github.com/nugrahalabib). This page describes a private codebase; questions about the product or a demo are welcome at [nugrahalabib@gmail.com](mailto:nugrahalabib@gmail.com).</sub>
