# Class Detective

[![Class Detective CI](https://github.com/class-detective/class-detective/actions/workflows/ci.yml/badge.svg)](https://github.com/class-detective/class-detective/actions/workflows/ci.yml)

**Find the classes you're eligible to take—and plan your next semester with friends.**

## Overview

Class Detective is a web application designed to help students discover courses, understand prerequisites, and plan their academic paths using their course histories.

Rather than manually sifting through Star GPS and tediously checking individual prerequisites, students can upload their transcripts to find classes they're eligible for. Class Detective also aims to make planning more collaborative: students will be able to add friends and see which classes their friends are planning to take.

## Core Features and Project Goals

### Student Accounts

Create an account and sign in. Account information is stored in PostgreSQL, and saving academic information and course plans is part of our broader project goals.

### Transcript Uploads and Course Entry

Upload a CSV or PDF academic transcript to preview completed coursework. Building and maintaining a saved academic history is a project goal.

### Course Search and Information

Browse available courses, search for classes, and view course details such as descriptions, credits, and prerequisites.

### Prerequisite and Eligibility Guidance

Compare course requirements with completed coursework to identify classes a student may be eligible to take. Courses requiring instructor or department consent may need additional review.

### Academic Planning

Explore courses for future semesters and keep track of classes you plan to take.

### Friends and Shared Plans

The friends and shared plans features are intended to help students coordinate schedules and plan classes together. The interface and development previews provide a foundation for this functionality.

## Milestone 1: Foundation

Milestone 1 established the initial application and development workflow. Our team has worked on:

- A deployed Next.js application with a landing page and shared navigation.
- Front-end login and registration pages, including form fields and basic validation. Full account authentication is still being integrated.
- A course-browsing interface and course-information displays.
- Initial integration with University of Hawaiʻi course data.
- A transcript JSON structure and tools for processing transcript data.
- Initial prerequisite-checking and eligibility work.

## Milestone 2: Application Development

Milestone 2 expands Class Detective beyond the initial application and establishes a more complete development and testing workflow. Our team has worked on:

- PostgreSQL-backed student accounts and login sessions using Prisma, including registration, authentication, and logout.
- An authenticated dashboard displaying student account information.
- A course planner with semester management, course selection, schedule visualization, and course colors.
- CSV and PDF transcript conversion with an academic transcript preview.
- Friends and schedule comparison interfaces, including development previews of shared plans.
- Playwright availability and workflow tests, along with GitHub Actions continuous integration using a dedicated testing database.

Persistent course plans, academic history, and fully integrated friend sharing are ongoing areas of development.

## Milestone 3: Next Steps

Milestone 3 will focus on completing the remaining feature integrations, improving reliability and usability, and polishing the application for the final release. See the [Milestone 3 Project Board](https://github.com/orgs/class-detective/projects/4/views/2?layout=table) for planned work.

## Deployment

The current version of Class Detective is deployed on Vercel:

[Visit the Class Detective application](https://class-detective.vercel.app/)

## Screenshots

### Milestone 1 Application Screenshots

These screenshots document the application developed during Milestone 1. They show the current interface and foundational features; some workflows are still being integrated.

#### Landing Page

![Class Detective landing page with campus hero and navigation](images/landing.png)

#### Course Browsing

![Course browsing interface showing searchable course listings](images/browse.png)

#### Course Information

![Individual course information page with prerequisites and sections](images/course.png)

#### Login Page

![Class Detective login form](images/login.png)

#### Registration Page

![Class Detective registration form](images/signup.png)

## Developer Guide

Class Detective is built using Next.js, React, TypeScript, Tailwind CSS, Prisma, and PostgreSQL.

### Getting Started

Install [Git](https://git-scm.com/) and [Node.js 24](https://nodejs.org/) (the version used by our GitHub Actions workflow). Clone the application repository and install its dependencies:

```bash
git clone https://github.com/class-detective/class-detective.git
cd class-detective
npm ci
```

### Database Configuration

Class Detective uses PostgreSQL for student accounts and login sessions. Create a development database using [Prisma Postgres](https://www.prisma.io/postgres), or obtain access to a development database from the team. Use a separate database for automated tests.

Copy `.env.example` to `.env.local` (`cp .env.example .env.local` on macOS/Linux or `Copy-Item .env.example .env.local` in PowerShell). Replace the placeholders with the appropriate connection strings:

```dotenv
DATABASE_URL="<direct development database URL>"
DATABASE_URL_POOLED="<pooled development database URL>"
PLAYWRIGHT_DATABASE_URL="<direct testing database URL>"
PLAYWRIGHT_DATABASE_URL_POOLED="<pooled testing database URL>"
```

The direct connections are used for migrations, and the pooled connections are used by the application at runtime. Do not commit `.env.local` or share connection strings publicly. Never use the production database for local development or automated tests.

Generate the Prisma client, apply the existing migrations to your development database, and start the application:

```bash
npm run db:generate
npm run db:deploy
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) to access the application. When modifying the Prisma schema, use `npm run db:migrate` against your development database to create and apply a migration, and commit the migration files with your changes.

### Project Structure

- `app/` — Pages and API routes.
- `components/` — Reusable components.
- `lib/` — Shared application logic and database access.
- `prisma/` — Database schema and migrations.
- `public/` — Static assets.
- `scripts/` — Utility scripts and logic tests.
- `tests/` — Playwright tests, page objects, and fixtures.
- `.github/workflows/` — GitHub Actions workflows.

### Development and Testing

Create an `issue-XX` branch from the latest `main` branch when making changes. Modify the relevant pages, components, or shared logic and use the local development server to review your changes. Test your changes before submitting a pull request:

```bash
npm run lint
npm run build
npx playwright install chromium
npm run db:migrate:playwright
npm run test:e2e
```

Playwright starts its own Next.js server on port 3100 and uses the dedicated testing database configured in `.env.local`. Tests use fictional student accounts and may leave records in the testing database. To view the HTML report, run `npx playwright show-report`.

Open a pull request targeting `main`, reference the corresponding issue, and request a peer review. GitHub Actions runs ESLint and Playwright on pull requests and pushes to `main`. Both testing database connection strings must be configured as repository secrets named `PLAYWRIGHT_DATABASE_URL` and `PLAYWRIGHT_DATABASE_URL_POOLED`. Resolve failing checks before merging.

### Deployment

Class Detective is deployed through [Vercel](https://class-detective.vercel.app/). To set up a deployment, import the application repository into Vercel and configure `DATABASE_URL` and `DATABASE_URL_POOLED` for the intended deployment environment in Vercel's environment variable settings. Use a separate database for preview deployments when possible.

Apply committed migrations to the intended deployment database using `npm run db:deploy` in a secure environment configured with that database's connection strings before deploying code that depends on the new schema. The Vercel build uses `npm run build`, which generates the Prisma client and builds the Next.js application.

For more information, see the [application repository README](https://github.com/class-detective/class-detective#readme).

## Project Management

Our development is organized through GitHub issues and milestone project boards.

- [Class Detective GitHub Organization](https://github.com/class-detective)
- [Application Repository](https://github.com/class-detective/class-detective)
- [Project Website Repository](https://github.com/class-detective/class-detective.github.io)
- [Milestone 1 Project Board](https://github.com/orgs/class-detective/projects/1)
- [Milestone 2 Project Board](https://github.com/orgs/class-detective/projects/3/views/1?layout=table)
- [Milestone 3 Project Board](https://github.com/orgs/class-detective/projects/4/views/2?layout=table)
- [Team Contract](https://docs.google.com/document/d/1NyuTZiJUWoBOSJZe7WiHT4qbRAU3zjKPXhlXxllPdr8/edit?usp=sharing)

## Beyond the Basic Features

After the core features are working, additional features we may explore include:

- Professor ratings and additional professor-based filtering.
- More advanced sorting and filters for semester and campus.
- Expanded transcript history tools.
- Account profile customization.

## Community Feedback

Suggestions and bug reports can be submitted through the [application repository's issues page](https://github.com/class-detective/class-detective/issues). Community feedback findings have not yet been documented here.

## Development Team

- Jenna Harrison
- Evan Morgan
- John Leevi Domingo
- Charles Thompson

For questions or feedback, contact the development team through [GitHub issues](https://github.com/class-detective/class-detective/issues).
