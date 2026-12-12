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

This guide walks through every page of the current Class Detective release. Screenshots use live Spring 2027 UH Mānoa class data and a sample student account. Visit the [deployed application](https://class-detective.vercel.app/) to follow along.

### Landing Page

![Class Detective landing page with campus hero and navigation](images/guide/landing.png)

The landing page is the first thing visitors see. It explains what Class Detective does: upload transcripts, search courses, and plan ahead. From here you can:

- Click **Get started** or **Sign Up** to create an account.
- Click **Login** if you already have an account.
- Click **Learn More** or **About** to read more about the project.
- Click **Courses** in the navigation bar to browse classes without signing in.

### Creating an Account

![Sign-up form filled in with a name, major, email, and password](images/guide/signup.png)

Click **Sign Up** to open the registration form. Enter your full name, choose your major from the list, and type your email and password twice to confirm them. Passwords must be 8 to 128 characters. The form checks your entries before submitting. Click **Create account** to save your account to the Class Detective database. You'll be signed in and taken to your dashboard.

### Logging In

![Login form with email and password fields](images/guide/login.png)

Returning users click **Login**, enter their email and password, and click **Log in**. Once you're signed in, the navigation bar adds **Planner**, **Friends**, and **Dashboard** links. Click **Log out** in the top-right corner to end your session. You'll be asked to confirm first.

### Your Dashboard

![Dashboard showing the student's name, email, major, and summary cards](images/guide/dashboard.png)

Your dashboard is your account home. It shows:

- Your name, email address, and field of study from registration.
- Summary counts for completed courses and friends.
- A **Friends & Shared Plans** panel and a **Completed Courses** list. These fill in as you add friends and save your academic history.

The dashboard is only available when you're signed in. If you aren't, you'll be sent to the login page.

### Browsing and Searching Courses

![Browse Courses page filtered by "software", with ICS 314 expanded to show its sections](images/guide/browse-search.png)

Click **Courses** in the navigation bar to see every ICS course offered at UH Mānoa in Spring 2027. Each course card shows its credits, number of sections, and total open seats. On this page you can:

- Type a course code or name (for example, "314" or "software") in the search box. The list filters as you type, and the counter shows how many courses match.
- Click a course card to expand it and see each section's CRN, instructor, meeting days and times, and seats filled.
- Click **View course details** to open that course's full information page.

### Course Details

![ICS 314 course details page with course information, prerequisites, and a sections table](images/guide/course.png)

Each course has its own page (for example, `/courses/ICS-314`). It shows:

- The official course description.
- **Course Information:** credits, department, semester, number of sections, and open seats.
- **Prerequisites:** the requirements taken from the course description.
- **Sections:** every section's CRN, instructor (click the name to email them), days and times, location, seats, and waitlist count.

Click **Back to search** to return to the course list.

### Uploading a Transcript

![Transcript upload page after a CSV transcript was converted, showing a table of courses for review](images/guide/upload.png)

Signed-in students can upload their transcript to build an academic history. To upload one:

1. Drag your transcript file onto the upload area, or click **Browse files** and choose it. CSV files up to 10 MB are supported.
2. Class Detective converts the file and shows a **Review your courses** table. The table lists each course's semester, credits, and grade, and marks it Completed or In progress.
3. Check the summary totals (total courses, completed courses, and credits) to make sure your transcript was read correctly.
4. Click **Remove file** to clear the upload and start over.

PDF uploads are recognized but can't be processed yet. Upload a CSV transcript instead. Saving reviewed courses to your account (the **Add courses** button) is planned for the next milestone.

### Planning Your Semesters

![Course Planner with Spring 2027 containing ICS 314, ICS 311, and ICS 321 and a weekly schedule grid](images/guide/planner.png)

Click **Planner** to build a semester-by-semester course plan. To use it:

1. Under **Add a Semester**, choose a term and year, then click **+ Add Semester**.
2. In that semester's **Find a course** box, type a subject or course code such as `ICS` or `ICS 314`.
3. Choose a section and click **Add**. If a course has more than one section, click **View sections** first.
4. Each added class appears on the **Weekly Schedule** grid, so you can spot time conflicts. Online or asynchronous classes appear under **Without a fixed time**.
5. Click a planned course to expand its section details. Click its colored dot to change its schedule color, or click **Course Details** to open the course page.
6. The cards at the top track your planned semesters, courses, and credits. Click **Remove semester** to delete a semester.

### Friends

![Friends page with friend code, add a friend form, friends list, and friend requests panels](images/guide/friends.png)

Click **Friends** to see the social side of Class Detective. This page has the planned layout for:

- **Your friend code:** a code you can copy and share with classmates.
- **Add a friend:** enter a classmate's friend code to find them and send a request.
- **Friends:** the people you're connected with.
- **Friend requests:** accept or decline incoming requests and cancel ones you've sent.

Adding a friend never shares your plans automatically, because plan sharing is opt-in. Friend codes and requests will be connected to the database in Milestone 3.

### About

![About page describing the Class Detective project and team](images/guide/about.png)

The **About** page explains the problem Class Detective solves for UH students, summarizes its main features (searching courses, planning ahead, tracking progress, and connecting with friends), and introduces the team in **Meet the Team**.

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
- [Effort Estimation Report](https://docs.google.com/spreadsheets/d/1NhPYxTHC_8gx3zX72aKr2hsItOwru17b8QFsOk_DV6c/edit?usp=sharing)

## Beyond the Basic Features

After the core features are working, additional features we may explore include:

- Professor ratings and additional professor-based filtering.
- More advanced sorting and filters for semester and campus.
- Expanded transcript history tools.
- Account profile customization.

## Community Feedback

Suggestions and bug reports can be submitted through the [application repository's issues page](https://github.com/class-detective/class-detective/issues).

### Student 1

**Positive Feedback:**
- Liked the clean and straightforward user interface.
- Appreciated being able to immediately see course eligibility based on their transcript.
- Liked being able to see eligible courses when planning with friends.

**Suggestions for Improvement:**
- Felt that the interface resembled Google Forms and could benefit from a more modern design.
- Suggested adding more visual elements and improving color contrast.
- Recommended supporting friends from different disciplines by indicating which courses are required or elective for each person when planning together.

### Student 2

**Positive Feedback:**
- Thought all of the core features were useful and appreciated having so much information consolidated in one place.
- Particularly liked the integration of course availability across the UH system.
- Appreciated the thought put into the planner and how students would realistically use it.
- Described Class Detective as a genuinely useful tool with a lot of potential.

**Suggestions for Improvement:**
- Add a dark mode option.
- Include direct links to STAR, UH Course Availability, and official UH course pages.
- Add campus maps and walking directions to visualize classroom locations, distances, and travel times.
- Integrate campus navigation with the Friends feature to suggest meetup locations based on everyone's schedules.
- Add a timeline view to visualize where students would be throughout the day.
- Move the "Open in Planner" button next to course details for easier access.
- Make the Filters panel header entirely clickable, while requiring users to click a dedicated button or caret to expand course results.
- Improve consistency across header styles, dropdowns, caret icons, button colors, and card layouts.
- Bold dynamic values in the Browse Courses subtitle.
- Add missing labels for open seats and caret icons to the Course Level and Credits filters.
- Update the favicon to match the main website logo.
- Clarify the purpose and functionality of Shared Downtime.

**Bugs Reported:**
- The "Open in Planner" button does not consistently add selected courses to the Planner, although navigating directly to the generated URL works.
- ICS 110P5 at Kapiolani Community College could not be found.
- The live UH course data warning occasionally appears even when UH systems seem to be operational.
- On iPhone, course colors cannot be changed in either Chrome or Safari.

### Student 3

**Positive Feedback:**
- Liked the detailed course information, search functionality, timeslots, and instructor information.
- Appreciated the Rate My Professor links.
- Thought the user interface looked great.
- Noticed that most features loaded quickly, likely due to caching.

**Suggestions for Improvement:**
- Reduce the number of clicks required for common workflows, such as selecting dropdowns, adding information, navigating pages, accessing Rate My Professor, uploading transcripts, and signing in.
- Display cached information directly on course pages, including professor ratings and comments.
- Add filters for required courses and visual curriculum course maps.
- Regularly retrieve information from Rate My Professor, UH, STAR, and other sources.
- Explore direct UH/Duo sign-in integration.
- Add campus map functionality that can generate or export walking routes based on scheduled classes.
- Explore an AI-powered academic advising assistant using retrieval-augmented generation (RAG) and major/course requirement information.
- Improve backend performance and data presentation using available Vercel capabilities.
- Consider streaming or pagination for large course listings and combo boxes.
- Add optional themes or fun features, such as a small animal chatbot.

*Note: This student mentioned that they did not log in, so they may not have experienced all of the application's functionality.*

### Student 4

**Positive Feedback:**
- Specifically appreciated the Rate My Professor integration.

**Suggestions for Improvement:**
- Add a direct link to Rate My Professor.
- Explore integrating with STAR or UH transcripts so students can retrieve their academic information without manually uploading transcripts.

**Bugs Reported:**
- Some courses display negative seat availability. For example, ICS 635 displayed -4 available seats out of 20.

### Student 5

**Positive Feedback:**
- Described the user interface as very smooth.

**Suggestions for Improvement:**
- Improve the course planner so that it can display classes without requiring additional user input.

**Bugs Reported:**
- Course information needs to be refreshed to display updated information.

### Overall Findings

Overall, feedback from the five community members was positive. Testers appreciated the application's clean interface, course eligibility checking, course availability information, detailed class information, and planning features. Several testers also highlighted the convenience of having multiple UH resources consolidated into one application.

The most common areas for improvement involved user interface consistency, reducing unnecessary interactions, improving course information reliability, and providing additional integrations with UH resources. Testers also suggested several potential future features, including dark mode, campus maps, improved transcript integration, and additional planning tools.


## Development Team

- Jenna Harrison
- Evan Morgan
- John Leevi Domingo
- Charles Thompson

For questions or feedback, contact the development team through [GitHub issues](https://github.com/class-detective/class-detective/issues).
