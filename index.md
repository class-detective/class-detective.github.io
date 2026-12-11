# Class Detective

[![Class Detective CI](https://github.com/class-detective/class-detective/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/class-detective/class-detective/actions/workflows/ci.yml)

**Find the classes you're eligible to take—and plan your next semester with friends.**

## Overview

Class Detective is a web application designed to help University of Hawaiʻi students simplify course selection and academic planning. Around registration time, students often find courses they're interested in taking, only to discover that they haven't completed the required prerequisites. Determining which courses they qualify for by checking requirements against their academic history can be time-consuming and frustrating. Class Detective aims to reduce this frustration and save students valuable time during the registration process.

Class Detective brings course searching and prerequisite checking together in one place. Students can browse available courses, review course and section information, and compare prerequisite requirements against their completed and in-progress coursework to identify classes they may be eligible to take.

The application also supports semester planning by allowing students to organize courses, select specific sections, and visualize their weekly schedules. Students can also connect with friends and compare schedules. By making course information and eligibility easier to understand, Class Detective aims to help the UH community make more informed enrollment decisions and plan their semesters with greater confidence.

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

## User Guide

This guide walks through every page of the final Class Detective release. The screenshots use live Spring 2027 UH Mānoa class data and a sample student account. Open the [deployed application](https://class-detective.vercel.app/) to follow along.

### Landing Page

![Class Detective landing page with campus hero and navigation](images/guide/landing.png)

The landing page explains what Class Detective does: you upload a transcript, search courses, check your eligibility, and plan your semesters with friends. From this page you can:

- Click **Get started** or **Sign Up** to create an account.
- Click **Login** to sign in to an existing account.
- Click **Learn More** or **About** to read about the project.
- Click **Courses** in the navigation bar to browse classes without an account.

### Creating an Account

![Sign-up form filled in with a name, major, email, and password](images/guide/signup.png)

Click **Sign Up** to open the registration form. Enter your full name, then type in the **Search for your major...** box and choose your major. Enter your email and password, then type each one again to confirm it. Passwords must be 8 to 128 characters, and the eye button shows or hides what you typed. Click **Create account**. Class Detective signs you in and opens your dashboard.

### Logging In

![Login form with email and password fields](images/guide/login.png)

Click **Login**, enter your email and password, and click **Log in**. After you sign in, the navigation bar shows **Courses**, **Planner**, **Friends**, **Upload**, and **About**, plus **Dashboard** and **Log out** on the right. Class Detective asks you to confirm before it logs you out.

### Your Dashboard

![Dashboard showing the academic summary cards and the friends, completed courses, and saved plans sections](images/guide/dashboard.png)

The dashboard is your account home. It shows your name, email, and major, and it has these sections:

- **Academic summary:** counts of your completed courses, friends, and saved semester plans.
- **Friends & Shared Plans:** up to five of your friends, a **Friend requests** button with the number of pending requests, and **View friends**.
- **Completed Courses:** courses from your saved transcript. Click **View Academic History** to see your full history, or **Upload transcript** (**Manage transcript** after you've saved one) to open the upload page.
- **Saved Semester Plans:** the semesters you've planned. Click **Open planner** to edit them.

Each section loads separately. If one can't load, it shows its own **Try again** button and the rest of the dashboard still works. You must be signed in to see the dashboard. If you aren't, Class Detective sends you to the login page.

### Uploading a Transcript

![Upload page with a reviewed transcript, the Save to my profile button, and the privacy note](images/guide/upload.png)

Click **Upload** to add your courses to Class Detective. Your saved transcript is used to show your academic history and to check which courses you can take.

1. Get your transcript. In STAR, open the **Combination Transcript by Semester**, press Ctrl+P (Cmd+P on a Mac), and choose **Save as PDF** as the destination. You can also upload a CSV transcript.
2. Drag the file onto **Drag and drop your transcript here**, or click **Browse files**. PDF and CSV files up to 10 MB work.
3. Check the **Review your courses** table. It lists each course's semester, credits, grade, and status, with totals above it. Click **Remove file** to start over with a different file.
4. Click **Save to my profile**. If you already saved a transcript, the button says **Replace saved transcript**, and saving replaces the old one.

The **Saved transcript** panel shows the file type, the number of courses, and when you saved it. Click **Remove from profile** to delete your saved transcript. Your file is read on your device. Only your course records, the file type, and the save date are stored, not the original file, your name, or your Banner ID.

### Academic History

![Academic History page with summary totals and the Courses by Semester table](images/guide/academic-history.png)

Click **View Academic History** on the dashboard to see every course from your saved transcript. The page shows your total, completed, and in-progress courses and the credits listed. Under **Courses by Semester**, you can:

- Choose **All courses**, **Completed**, or **In progress** to filter the list.
- Search by course code or title. Click **Clear filters** to reset.
- See each course's credits, grade, and status. Transfer courses have a **Transfer** badge.

This page is not an official degree audit. Click **Back to Dashboard** to return.

### Browsing and Searching Courses

![Browse Courses page searched for "ICS 4", showing eligibility badges and ICS 414 expanded with the eligibility explanation and sections](images/guide/browse-search.png)

Click **Courses** in the navigation bar to browse classes. You don't need an account. At the top of the page:

- Choose a **campus** (any UH campus; UH Mānoa is the default) and a **semester**.
- Pick a department in the **Search subjects...** dropdown.
- Type a course code or name, such as "314" or "software", in the search box. The list filters as you type.

Each course card shows its credits, number of sections, and open seats. If you've saved a transcript, each card also shows your eligibility: **Eligible**, **Expected to be eligible** (after the courses you're taking now), **Completed**, **Ineligible**, **Approval required**, or **Review required**. Click a card to expand it. You'll see why you're eligible or not under **Your eligibility**, and a table of sections with the CRN, instructor, Rate My Professors rating, days and times, and seats. Click **View course details →** to open the course's full page.

If live UH data can't be reached, Class Detective shows the last saved course information and says when it was last updated.

### Course Details

![ICS 321 course details page with course information, prerequisites checked against the student's history, and a sections table](images/guide/course.png)

Each course has its own page, such as `/courses/ICS-321`. It shows:

- The course description.
- **Course Information:** credits, department, semester, number of sections, open seats, and course attributes.
- **Prerequisites:** each requirement, marked **Completed**, **In progress**, **Not taken**, **Grade too low**, or **Not met** based on your transcript, plus a count of how many you've met and your overall eligibility. Requirements with choices say **Complete any one of these options**, and corequisites are labeled. Click **Original catalog description** to read the requirement text from the catalog.
- **Sections:** each section's CRN, instructor (click the name to email them), days and times, location, seats, and waitlist.

If you aren't signed in or haven't uploaded a transcript, the page asks you to log in and upload your academic history to check your eligibility. Click **Back to search** to return to the course list.

### Planning Your Semesters

![Course Planner with Spring 2027 containing three courses, eligibility indicators, and the weekly schedule grid](images/guide/planner.png)

Click **Planner** to build a semester-by-semester plan.

1. Under **Add a Semester**, choose a term and year, then click **+ Add Semester**. Past semesters can't be added.
2. In that semester's **Find a course** box, type a subject or course code, such as `ICS` or `ICS 314`.
3. If the semester's schedule is published, click the **View sections** button (it shows how many sections there are), then click **Add** next to the section you want. If the schedule isn't out yet, the planner says **Planning ahead**, and you click **Add to plan** to add the course without choosing a section.
4. Each class appears on the **Weekly Schedule**, so you can spot time conflicts. Online or asynchronous classes appear under **Without a fixed time**.
5. Each planned course shows whether you're eligible to take it, based on your saved transcript.
6. Click a planned course to see its section, instructor rating, and meeting times. Click its colored dot to change its schedule color, or click **Course Details** to open the course page in a new tab.
7. The cards at the top count your planned semesters, courses, and estimated credits. Click **Remove** to drop a course or **Remove Semester** to drop a semester. Click **Undo** if you change your mind.

Your plan saves automatically and shows **All changes saved** when it's done. If a save fails, click **Retry**. Class Detective warns you before you leave the page with unsaved changes.

### Friends

![Friends page with your friend code, the Add a friend form, and your friends list](images/guide/friends.png)

Click **Friends** to connect with classmates.

- **Your friend code:** a six-digit code. Click **Copy** and send it to a classmate.
- **Add a friend:** enter a classmate's code and click **Find friend**. When they appear, click **Send request**.
- **Friends:** the people you're connected with. Click **View friend** to open a friend's page. To remove a friend, click **Remove friend**, choose them, and confirm.

Adding a friend does not share your plans or academic history. Sharing is always your choice.

### Friend Requests

![Friend Requests page with incoming and outgoing requests](images/guide/friend-requests.png)

Click **View requests** on the Friends page, or **Friend requests** on the dashboard. Under **Incoming requests**, click **Accept** or **Decline**. Under **Sent requests**, click **Cancel request** to take one back. Click **Back to Friends** to return.

### A Friend's Page

![A friend's page with the schedule comparison, plan sharing, and Classes you can take together](images/guide/friend-page.png)

Each friend has a page where you can plan together:

- **Compare plans:** choose a semester to see your schedule, your friend's, or both on one weekly grid. Matching classes are marked **Same course** or **Same section**, and open times you share are marked **Shared downtime**. You only see the plans your friend has shared with you.
- **Plan sharing:** click **Share plan** next to a semester to let this friend see it. Click **Stop sharing** to hide it again. Sharing one semester keeps your other plans and your academic history private.
- **Classes you can take together:** both of you click **Share my eligibility**. Then choose a term, check the subject (it starts as `ICS`), and click **Find classes**. Class Detective lists the classes you're both eligible for. A class marked **After current courses** means one of you needs to finish a course you're taking now. Only the matching classes are shared, never your grades or course history. Click **Stop sharing eligibility** to turn it off.

### About

![About page describing the Class Detective project and team](images/guide/about.png)

The **About** page explains the problem Class Detective solves for UH students, summarizes its main features, and introduces the team under **Meet the Team**.

## Developer Guide

Class Detective is built using Next.js, React, TypeScript, Tailwind CSS, Prisma, and PostgreSQL. The application retrieves course information from UH's course API and instructor ratings from Rate My Professors.

### Getting Started

Install [Git](https://git-scm.com/) and [Node.js 24](https://nodejs.org/) (the version used by our GitHub Actions workflow). Clone the application repository and install its dependencies:

```bash
git clone https://github.com/class-detective/class-detective.git
cd class-detective
npm ci
```

### Database Configuration

Class Detective uses PostgreSQL to store student accounts, login sessions, academic histories, semester plans, friendships, sharing preferences, and cached course data. Create a development database using [Prisma Postgres](https://www.prisma.io/postgres), or obtain access to a development database from the team. Use a separate database for automated tests.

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
- `components/` — Reusable interface components.
- `lib/` — Shared application logic, prerequisite evaluation, caching, and database access.
- `prisma/` — Database schema and migrations.
- `public/` — Static assets.
- `scripts/` — Utility scripts, transcript converters, and unit tests.
- `tests/` — Playwright tests, page objects, and fixtures.
- `.github/workflows/` — GitHub Actions workflows.

### Application Architecture

**Accounts and Academic History:** Students can upload CSV and PDF transcripts to personalize their course eligibility results. Transcripts are processed in the browser, and only the necessary academic information and save details are retained. Students can replace or remove their saved transcript.

**Course Data and Eligibility:** Course information is retrieved from UH's course API. Prerequisites are evaluated against a student's completed and in-progress courses to provide eligibility guidance, rather than a guarantee of registration. Instructor ratings are retrieved separately from Rate My Professors.

**Semester Planning:** Students can create and save semester plans using published UH Mānoa course offerings. The Planner also supports provisional planning for future semesters whose offerings have not yet been published.

**Friends and Collaborative Planning:** Students can connect with friends, share semester plans, compare schedules, identify shared downtime, and discover mutually eligible courses. Plan sharing and eligibility sharing are managed separately. Mutual eligibility requires permission from both students and does not expose their grades or academic histories.

### Course Data Caching and Outage Handling

To reduce the impact of UH API outages, Class Detective saves previously retrieved course information in its database. When live data is unavailable, the application can display cached information while informing users that it may be outdated. Stale seat availability is not presented as current.

With the development server running normally, warm the cache for selected departments:

```bash
node scripts/warm-course-cache.mjs http://localhost:3000 202730 MAN ICS MATH COMG
```

This example uses Spring 2027 (`202730`) at UH Mānoa (`MAN`). To simulate an outage, stop the server and run the following in PowerShell:

```powershell
$env:COURSE_DATA_OFFLINE = '1'
npm run dev
```

On macOS/Linux, use `COURSE_DATA_OFFLINE=1 npm run dev`. Previously cached course data should remain available; uncached offerings cannot be retrieved during a complete outage.

To restore live retrieval, stop the server, run `Remove-Item Env:COURSE_DATA_OFFLINE` in PowerShell (or `unset COURSE_DATA_OFFLINE` on macOS/Linux), and restart with `npm run dev`. This simulation only applies in development.

### Development and Testing

Create an `issue-XX` branch from the latest `main` branch when making changes. Use the local development server to review your changes and run the following checks before submitting a pull request:

```bash
npm run lint
npm run test:unit
npm run build
npx playwright install chromium
npm run db:migrate:playwright
npm run test:e2e
```

Unit tests verify individual functions and shared application logic. Playwright tests verify user interactions through a browser. Playwright starts its own Next.js server on port 3100 and uses the dedicated testing database configured in `.env.local`. Its student fixtures create fictional accounts and attempt to remove them after testing. Interrupted runs may leave test records behind. Always use fictional data for development and testing.

To rerun failed browser tests or view the HTML report:

```bash
npx playwright test --last-failed
npx playwright show-report
```

### Continuous Integration

Open a pull request targeting `main`, reference the corresponding issue, and request a peer review. GitHub Actions runs ESLint, unit tests, and Playwright on pull requests and pushes to `main`. Both testing database connection strings must be configured as repository secrets named `PLAYWRIGHT_DATABASE_URL` and `PLAYWRIGHT_DATABASE_URL_POOLED`. Resolve failing checks before merging.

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
