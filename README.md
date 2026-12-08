# Breakwaters Recruitment Platform (prototype)

> A student prototype of a recruitment management system, built with input from a South African recruitment agency. It was never put into production, but it is where the ideas behind [Tacit](https://keaganboucher.com/work/tacit/) started.

<p align="center">
  <img src="https://img.shields.io/badge/Status-Archived%20prototype-lightgrey" />
  <img src="https://img.shields.io/badge/Frontend-React-61DAFB?logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/Backend-Express-000000?logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/API-Node.js-339933?logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Storage-Cloudflare%20R2-F38020?logo=cloudflare&logoColor=white" />
  <img src="https://img.shields.io/badge/License-BSL--1.0-blue" />
  <img src="https://img.shields.io/github/last-commit/Keagan-Boucher/breakwaters-website" />
  <img src="https://img.shields.io/badge/Made%20in-South%20Africa-red" />
</p>

---

<p align="center">
  <img src="./documentation/mockups/Breakwaters-project-header.png" alt="Breakwaters Recruitment Platform header" width="100%">
</p>

## Contents

1. [Project status](#project-status)
2. [About the project](#about-the-project)
3. [What it does](#what-it-does)
4. [Built with](#built-with)
5. [Getting started](#getting-started)
6. [How it was built](#how-it-was-built)
7. [What I learnt](#what-i-learnt)
8. [Licence](#licence)
9. [Author and acknowledgements](#author-and-acknowledgements)

---

## Project status

**Archived.** This was my DV200 project at Open Window in my second year (August to November 2025), built in consultation with Breakwaters Recruiting. The agency did not adopt it, and the platform has since been retired.

A few things to know before you read on:

- **This is not the Breakwaters website.** The live site at breakwatersrecruitment.co.za is a separate, static marketing site that I built for the agency as freelance work. Its code lives in a private repository and none of it is in this repo.
- **The deployment is offline.** The API on Render and the database are no longer running, so the project only works if you set it up locally with your own services.
- **It led to Tacit.** This is where I first learnt how recruitment work actually runs, and that groundwork became [Tacit](https://keaganboucher.com/work/tacit/), an AI placement dashboard that remembers what recruiters learn in interviews.

---

## About the project

Breakwaters was a platform for matching job seekers with verified companies. Job seekers submitted their details and CV through a guided intake flow, and recruitment officers reviewed, verified and assigned them to companies from an internal dashboard. Every status change was tracked, so the team could see where a candidate was from first contact to placement.

The idea was a curated, human-led alternative to generic job boards: officers stay in control of the matching, with proper tools and consistent data behind them.

<p align="center">
  <img src="./documentation/mockups/homepage-desktop.png" alt="Homepage" width="48%" />
  <img src="./documentation/mockups/ro-dashboard.png" alt="Recruitment officer dashboard" width="48%" />
</p>

<p align="center">
  <img src="./documentation/mockups/client-intake.png" alt="Client intake form" width="48%" />
  <img src="./documentation/mockups/login-screen.png" alt="Login screen" width="48%" />
</p>

---

## What it does

### For job seekers

- Sign up, then complete a multi-step intake form covering personal details, skills and career preferences.
- Upload a CV as a PDF. It is stored in Cloudflare R2 and linked to the candidate's profile.
- Track their own application from a client application page.

### For recruitment officers

- A dashboard of new and in-progress candidates, with filters for status and company.
- Review candidate details, open CVs through short-lived signed URLs, verify information and update statuses.
- Suggest and assign candidates to registered companies, with each assignment tracked over time.
- Share a candidate's profile with a company through a signed, expiring link sent by email.

### For companies

- Register a business account and manage a company profile.
- See the candidates suggested to them, plus basic stats.

### Platform and security

- JWT authentication with bcrypt-hashed passwords and role-based access for job seekers, companies and recruitment officers.
- Helmet security headers, plus rate limiting on the API and stricter limits on the auth routes.
- Email notifications through Nodemailer when a candidate's status changes or they are suggested to a company.

<p align="center">
  <img src="./documentation/mockups/client-view.png" alt="Client view" width="48%" />
  <img src="./documentation/mockups/client-manage.png" alt="Client management" width="48%" />
</p>

<p align="center">
  <img src="./documentation/mockups/candidate-list.png" alt="Candidate list" width="48%" />
</p>

---

## Built with

| Layer | Choice |
| --- | --- |
| Frontend | React (Create React App), React Router, TanStack Query, GSAP and Motion |
| API | Node.js and Express, with Helmet, CORS and express-rate-limit |
| Database | MySQL (via `mysql2`) |
| Auth | JWT and bcrypt, with role-based middleware |
| File storage | Cloudflare R2 through the AWS S3 SDK, with signed URLs for CV access |
| Email | Nodemailer over SMTP |
| Hosting (while live) | Hostinger for the frontend, database and mail, Render for the API |

---

## Getting started

These steps run the prototype locally. You need your own MySQL database, Cloudflare R2 bucket and SMTP mailbox, because the original services are no longer running.

### Prerequisites

- Node.js 18 or later and npm
- MySQL 8 or compatible
- A Cloudflare R2 bucket with an access key
- An SMTP account for sending email

### 1. Clone and install

```bash
git clone https://github.com/Keagan-Boucher/breakwaters-website.git
cd breakwaters-website

cd server && npm install
cd ../client && npm install
```

### 2. Set up the database

There is no migration or schema script in this repo. Create a MySQL database and build the tables from the entity relationship diagram in [`documentation/`](./documentation) (users, clients, companies, CVs and assignments).

### 3. Environment variables

Create `server/.env`:

```env
PORT=5000
CLIENT_ORIGIN=http://localhost:3000
APP_URL=http://localhost:3000

DB_HOST=localhost
DB_PORT=3306
DB_USER=your-db-user
DB_PASSWORD=your-db-password
DB_NAME=breakwaters
DB_POOL_LIMIT=10

JWT_SECRET=a-long-random-string
SHARE_LINK_SECRET=another-long-random-string
SHARE_LINK_TTL_SECONDS=3600

MAIL_HOST=smtp.your-provider.com
MAIL_PORT=587
MAIL_USER=no-reply@yourdomain.com
MAIL_PASS=your-mail-password
MAIL_FROM="Breakwaters <no-reply@yourdomain.com>"

S3_ACCOUNT_ID=your-cloudflare-account-id
S3_ACCESS_KEY_ID=your-r2-access-key
S3_SECRET_ACCESS_KEY=your-r2-secret-key
S3_BUCKET=your-r2-bucket
S3_REGION=auto
CV_SIGNED_URL_TTL=900
```

Optional server settings: `API_MAX_BODY_SIZE`, `API_RATE_LIMIT_MAX_REQUESTS`, `AUTH_RATE_LIMIT_MAX_REQUESTS` and `S3_PUBLIC_BASE_URL`. Setting `TEST_ENDPOINT_TOKEN` turns on the email test routes, so leave it unset unless you need them.

Create `client/.env`:

```env
REACT_APP_API_URL=http://localhost:5000
```

### 4. Run it

```bash
# Terminal 1: the API on http://localhost:5000
cd server
npm run dev

# Terminal 2: the frontend on http://localhost:3000
cd client
npm start
```

---

## How it was built

### Architecture

A three-layer setup:

- **Frontend:** a React single page app handling routing, the intake flow and the three dashboards. Each API area has its own service module in `client/src/services`.
- **API:** an Express server with REST routes for auth, clients, companies, CVs, assignments and share links, in `server/src/routes`.
- **Database:** MySQL, normalised so a single `users` record links to either a client or a company profile, with many CVs per client and many assignments between clients and companies.

<p align="center">
  <img src="./documentation/Entity-Relationship Diagram.png" alt="Entity relationship diagram" width="800">
</p>

### Implementation notes

- Passwords are hashed with bcrypt, and logins return a JWT. Role middleware checks every sensitive route, such as client lists and assignments.
- CVs upload through a dedicated endpoint that streams the file to R2 and stores its metadata in the database. They are only ever read through signed URLs that expire after 15 minutes by default.
- Share links are signed separately from login tokens and expire after an hour by default, so a company can view one candidate without an account.

The original project proposal and the UX work (moodboard, wireframes and UI designs) are in [`documentation/`](./documentation) and [`UX-documentation/`](./UX-documentation).

### Demonstration video

A walkthrough recorded while the platform was live: [Breakwaters Recruitment Platform walkthrough](https://drive.google.com/file/d/1_ypvovtx7XAwqgLDi4TmZw9sYt58C3Oh/view?usp=sharing)

---

## What I learnt

This was my first full backend: authentication, role-based access, a relational schema, file storage and transactional email, all wired together and deployed. The hardest parts were configuring R2 securely, getting SMTP working reliably with Nodemailer, and keeping role checks from making the app feel heavy.

The bigger lesson was about the problem itself. Building this with a real agency was how I first got to understand recruitment work, and that understanding became the starting point for [Tacit](https://keaganboucher.com/work/tacit/).

I used OpenAI Codex as a coding agent for a handful of self-contained tasks, each on its own branch that I reviewed and merged myself.

---

## Licence

Released under the **Boost Software License 1.0**. See [`LICENSE`](./LICENSE) for the full text.

---

## Author and acknowledgements

**Keagan Boucher**

- Portfolio: [keaganboucher.com](https://keaganboucher.com)
- GitHub: [Keagan-Boucher](https://github.com/Keagan-Boucher)
- LinkedIn: [keagan-boucher](https://www.linkedin.com/in/keagan-boucher/)

Thanks to Breakwaters Recruiting for their input, to my lecturers and peers at Open Window for their feedback, and especially to Tsungai for guidance on the full stack build.
