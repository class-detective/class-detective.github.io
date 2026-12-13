# Class Detective

[![Class Detective CI](https://github.com/class-detective/class-detective/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/class-detective/class-detective/actions/workflows/ci.yml)

**Find the classes you're eligible to take—and plan your next semester with friends.**

## Overview

Class Detective is a web application designed to help University of Hawaiʻi students simplify course selection and academic planning. Around registration time, students often find courses they're interested in taking, only to discover that they haven't completed the required prerequisites. Determining which courses they qualify for by checking requirements against their academic history can be time-consuming and frustrating. Class Detective aims to reduce this frustration and save students valuable time during the registration process.

Class Detective brings course searching and prerequisite checking together in one place. Students can browse available courses, review course and section information, and compare prerequisite requirements against their completed and in-progress coursework to identify classes they may be eligible to take.

The application also supports semester planning by allowing students to organize courses, select specific sections, and visualize their weekly schedules. Students can also connect with friends and compare schedules. By making course information and eligibility easier to understand, Class Detective aims to help the UH community make more informed enrollment decisions and plan their semesters with greater confidence.

## Deployment

The current version of Class Detective is deployed on Vercel:

[Visit the Class Detective application](https://class-detective.vercel.app/)

## Core Features

### Student Accounts

Create an account to save your academic history, semester plans, and sharing preferences. Edit your profile from the dashboard.

### Transcript Uploads and Academic History

Upload a CSV or PDF transcript, review your courses, and save them to your profile. View, replace, or remove your saved academic history.

### Course Search and Information

Browse courses by campus, semester, and department. Explore course descriptions, prerequisites, sections, and instructor ratings.

### Prerequisite and Eligibility Guidance

Compare course requirements with your academic history to find classes you may be eligible to take. Some requirements need additional review or approval.

### Academic Planning

Build and save semester plans, choose course sections, and visualize your weekly schedule. Plan ahead even before future schedules are published.

### Friends and Shared Plans

Connect with friends, choose which plans to share, compare schedules and downtime, and discover classes you may be able to take together.

## Milestone 1: Foundation

Milestone 1 established the initial application and development workflow. Our team has worked on:

- A deployed Next.js application with a landing page and shared navigation.
- Front-end login and registration pages, including form fields and basic validation. Full account authentication was still being integrated at this stage.
- A course-browsing interface and course-information displays.
- Initial integration with University of Hawaiʻi course data.
- A transcript JSON structure and tools for processing transcript data.
- Initial prerequisite-checking and eligibility work.

## Milestone 2: Application Development

Milestone 2 expanded Class Detective beyond the initial application and established a more complete development and testing workflow. Our team has worked on:

- PostgreSQL-backed student accounts and login sessions using Prisma, including registration, authentication, and logout.
- An authenticated dashboard displaying student account information.
- A course planner with semester management, course selection, schedule visualization, and course colors.
- CSV and PDF transcript conversion with an academic transcript preview.
- Friends and schedule comparison interfaces, including development previews of shared plans.
- Playwright availability and workflow tests, along with GitHub Actions continuous integration using a dedicated testing database.

Persistent course plans, academic history, and fully integrated friend sharing remained areas of development for M3.

## Milestone 3: Integration and Refinement

Milestone 3 focused on completing our core features, improving reliability, and responding to community feedback. Our team has worked on:

- Saved semester plans, academic histories, and a dashboard with live student data.
- Friend requests, sharing permissions, schedule comparisons, and shared course eligibility.
- Improved prerequisite guidance, transcript processing, and student data privacy.
- Course data caching to support browsing during API outages.
- Easier course discovery, planning, and navigation.
- Expanded automated testing, with over 100 browser tests.

Community feedback also led to automatic data refreshing and improved department discovery. In testing, the Spring 2027 UH Mānoa department list grew from 98 to 151 departments.

See the [Milestone 3 Project Board](https://github.com/orgs/class-detective/projects/4/views/2?layout=table) for the full development history.

## User Guide

This guide introduces Class Detective’s main features using sample student accounts and Spring 2027 UH Mānoa courses. Open the [deployed application](https://class-detective.vercel.app/) to follow along.

### Landing Page

![Class Detective landing page with campus hero and navigation](images/guide/landing.png)

From the landing page, click **Get Started** to create an account or open your dashboard if you are already signed in. Use **Login** to sign in, **Learn More** to read about the project, or **Courses** to browse classes without an account.

### Creating an Account

![Sign-up form filled in with a name, major, email, and password](images/guide/signup.png)

Click **Sign Up** to open the registration form. Enter your full name, then type in the **Search for your major...** box and choose your major. Enter your email and password, then type each one again to confirm it. Passwords must be 8 to 128 characters, and the eye button shows or hides what you typed. Click **Create account**. Class Detective signs you in and opens your dashboard.

### Logging In

![Login form with email and password fields](images/guide/login.png)

Click **Login**, enter your email and password, and click **Log in**. Once signed in, use the navigation bar to access **Courses**, **Planner**, **Academic History**, **Friends**, and **Dashboard**. Class Detective asks for confirmation before logging you out.

### Your Dashboard

![Dashboard showing account information, friends, completed courses, and saved semester plans](images/guide/dashboard.png)

The dashboard is your account home. Click **Edit profile** to update your name or major. Below your profile are three sections, each with a count:

- **Friends & Shared Plans:** view friends and pending requests.
- **Completed Courses:** open **View Academic History** to review your courses, or **Upload transcript** to add or replace your transcript.
- **Saved Semester Plans:** open a saved semester or click **Open planner** to edit your plans.

If one section fails to load, click **Try again** to reload that section.

### Uploading a Transcript

![Upload page with a reviewed transcript, the Save to my profile button, and the privacy note](images/guide/upload.png)

Open the transcript upload page from your dashboard or Academic History to add your courses to Class Detective. Your saved transcript is used to show your academic history and to check which courses you can take.

1. Get your transcript. In STAR, open the **Combination Transcript by Semester**, press Ctrl+P (Cmd+P on a Mac), and choose **Save as PDF** as the destination. You can also upload a CSV transcript.
2. Drag the file onto **Drag and drop your transcript here**, or click **Browse files**. PDF and CSV files up to 10 MB work.
3. Check the **Review your courses** table. It lists each course's semester, credits, grade, and status, with totals above it. Click **Remove file** to start over with a different file.
4. Click **Save to my profile**. If you already saved a transcript, the button says **Replace saved transcript**, and saving replaces the old one.

After saving, use **View Academic History** or **Browse Courses** to continue. The **Saved transcript** panel shows the file type, the number of courses, and when you saved it. Click **Remove from profile** to delete your saved transcript. Your file is read on your device. Only your course records, the file type, and the save date are stored, not the original file, your name, or your Banner ID.

### Academic History

![Academic History page with summary totals and courses grouped by semester](images/guide/academic-history.png)

Open **Academic History** from the navigation bar or dashboard. Your saved transcript is organized by semester, with totals for course records, completed courses, in-progress courses, and listed credits.

- Filter by course status, such as **Passed**, **Failed**, or **In progress**, or search by course code or title.
- Review grades, credits, and individual course attempts. Transfer courses are labeled separately.
- Open a linked UH course code for more information, or click **Upload new transcript** to manage your saved transcript.

This page is not an official degree audit. Listed credits are not necessarily earned credits.

### Browsing and Searching Courses

![Browse Courses page searched for "ICS 4", showing eligibility badges and ICS 414 expanded with the eligibility explanation and sections](images/guide/browse-search.png)

Click **Courses** in the navigation bar to browse classes. You don't need an account. At the top of the page:

- Choose a **campus** (any UH campus; UH Mānoa is the default) and a **semester**.
- Pick a department in the **Search subjects...** dropdown.
- Type a course code or name, such as "314" or "software", in the search box. The list filters as you type.

Each course card shows its credits, number of sections, and open seats. If you've saved a transcript, each card also shows your eligibility: **Eligible**, **Expected to be eligible** (after the courses you're taking now), **Completed**, **Ineligible**, **Approval required**, or **Review required**. Click a card to expand it. You'll see why you're eligible or not under **Your eligibility**, and a table of sections with the CRN, instructor, Rate My Professors rating, days and times, and seats. Click **View course details →** to open the course's full page.

If live UH data cannot be reached, Class Detective can show previously cached course information and indicate when it was last updated.

### Course Details

![ICS 321 course details page with course information, prerequisites checked against the student's history, and a sections table](images/guide/course.png)

Each course has its own page, such as `/courses/ICS-321`. It shows:

- The course description.
- **Course Information:** credits, department, semester, number of sections, open seats, and course attributes.
- **Prerequisites:** each requirement, marked **Completed**, **In progress**, **Not taken**, **Grade too low**, or **Not met** based on your transcript, plus a count of how many you've met and your overall eligibility. Requirements with choices say **Complete any one of these options**, and corequisites are labeled. Click **Original catalog description** to read the requirement text from the catalog.
- **Sections:** each section’s CRN, instructor, days and times, location, seats, and waitlist. Instructor ratings are shown when available.
- **Your friends:** see friends who have shared plans containing this course, or check shared eligibility when both of you have opted in.

For supported UH Mānoa courses, click **Open in Planner** to start planning the course without automatically adding it.

If you aren't signed in or haven't uploaded a transcript, the page asks you to log in and upload your academic history to check your eligibility. Click **Back to search** to return to the course list.

### Planning Your Semesters

![Course Planner with Spring 2027 containing three courses, eligibility indicators, and the weekly schedule grid](images/guide/planner.png)

Click **Planner** to build a semester-by-semester plan.

1. Under **Add a Semester**, choose a term and year, then click **+ Add Semester**. Past semesters can't be added.
2. Under **Find a course**, choose a department to see its courses immediately. Filter the results by course number or title, or enter a full course code such as `ICS 314`.
3. If the semester's schedule is published, click the **View sections** button (it shows how many sections there are), then click **Add** next to the section you want. If the schedule isn't out yet, the planner says **Planning ahead**, and you click **Add to plan** to add the course without choosing a section.
4. Each class appears on the **Weekly Schedule**, so you can spot time conflicts. Online or asynchronous classes appear under **Without a fixed time**.
5. Each planned course shows whether you're eligible to take it, based on your saved transcript.
6. Click a planned course to see its section, instructor rating, and meeting times. Click its colored dot to change its schedule color, or click **Course Details** to open the course page in a new tab.
7. The cards at the top count your planned semesters, courses, and estimated credits. Click **Remove** to drop a course or **Remove Semester** to drop a semester. Click **Undo** if you change your mind.

Your plan saves automatically and shows **All changes saved** when it's done. If a save fails, click **Retry**. Class Detective warns you before you leave the page with unsaved changes.

### Friends

![Friends page with your friend code, the Add a friend form, and your friends list](images/guide/friends.png)

Click **Friends** to connect with classmates.

- **Your friend code:** your code is hidden by default. Reveal it, then click **Copy** to share it with a classmate.
- **Add a friend:** enter a classmate's code and click **Find friend**. When they appear, click **Send request**.
- **Friends:** the people you're connected with. Click **View friend** to open a friend's page. To remove a friend, click **Remove friend**, choose them, and confirm.

Adding a friend does not share your plans or academic history. Sharing is always your choice.

### Friend Requests

![Friend Requests page with incoming and outgoing requests](images/guide/friend-requests.png)

Open **Friend requests** from Friends or the dashboard. The navigation bar shows a badge when you have incoming requests. Under **Incoming requests**, click **Accept** or **Decline**. Under **Sent requests**, click **Cancel request** to take one back. Click **Back to Friends** to return. Request counts and lists refresh automatically.

### A Friend's Page

![A friend's page showing both students' weekly schedules](images/guide/friend-page.png)

Each friend has a page where you can plan together:

- **Plan sharing:** choose a semester and click **Share plan** to let this friend see it. Click **Stop sharing** to hide it again.
- **Weekly Schedule:** select a semester to compare and display your schedule, your friend’s, or both. See matching classes and shared downtime when both plans are available.
- **Classes you can take together:** both friends must enable **Share my eligibility**. Choose a semester and department, then click **Find classes** to see matching eligibility results. Click **Stop sharing eligibility** to revoke access.

![Shared eligibility results showing courses both friends may be able to take](images/guide/shared-eligibility.png)

Shared plans and permissions refresh automatically while you are using the page. Eligibility results are guidance, not enrollment approval. Your grades and academic history are not shared with friends.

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

Open a pull request targeting `main`, reference the corresponding issue, and request a peer review. GitHub Actions runs a production build, ESLint, unit tests, and Playwright on pull requests and pushes to `main`. Both testing database connection strings must be configured as repository secrets named `PLAYWRIGHT_DATABASE_URL` and `PLAYWRIGHT_DATABASE_URL_POOLED`. Resolve failing checks before merging.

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

## Future Improvements

Future work could include more comprehensive prerequisite interpretation and additional course search filters.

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


## Contact Us

Class Detective was developed by:

- [Jenna Harrison](https://jennaharrison.github.io/)
- [Evan Morgan](https://evanmmorgan.github.io/)
- [John Leevi Domingo](https://johnleevidomingo.github.io/)
- [Charles Thompson](https://charleythompson.github.io/)

For questions or feedback, contact the development team through [GitHub issues](https://github.com/class-detective/class-detective/issues).
