# Class Detective

[![Class Detective CI](https://github.com/class-detective/class-detective/actions/workflows/ci.yml/badge.svg)](https://github.com/class-detective/class-detective/actions/workflows/ci.yml)

**Find the classes you're eligible to take—and plan your next semester with friends.**

## About Class Detective

Class Detective is a web application designed to help students discover courses, understand prerequisites, and plan their academic paths using their course histories.

Rather than manually sifting through Star GPS and tediously checking individual prerequisites, students can upload their transcripts to find classes they're eligible for. Class Detective also aims to make planning more collaborative: students will be able to add friends and see which classes their friends are planning to take.

## Core Features

### Student Accounts

Create an account and sign in to save academic information and course plans.

### Transcript Uploads and Course Entry

Upload an academic transcript or manually enter completed courses to build an academic history.

### Course Search and Information

Browse available courses, search for classes, and view course details such as descriptions, credits, and prerequisites.

### Prerequisite and Eligibility Guidance

Compare course requirements with completed coursework to identify classes a student may be eligible to take. Courses requiring instructor or department consent may need additional review.

### Academic Planning

Explore courses for future semesters and keep track of classes you plan to take.

### Friends and Shared Plans

Add friends and view the courses they plan to take, making it easier to coordinate schedules and plan classes together.

## Milestone 1: Current Progress

Milestone 1 established the initial application and development workflow. Our team has worked on:

- A deployed Next.js application with a landing page and shared navigation.
- Front-end login and registration pages, including form fields and basic validation. Full account authentication is still being integrated.
- A course-browsing interface and course-information displays.
- Initial integration with University of Hawaiʻi course data.
- A transcript JSON structure and tools for processing transcript data.
- Initial prerequisite-checking and eligibility work.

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

Install [Git](https://git-scm.com/) and [Node.js](https://nodejs.org/), then run:

```bash
git clone https://github.com/class-detective/class-detective.git
cd class-detective
npm ci
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) to access the application.

### Project Structure

- `app/` — Pages and API routes.
- `components/` — Reusable components.
- `lib/` — Shared application logic.
- `prisma/` — Database schema.
- `public/` — Static assets.
- `scripts/` — Utility scripts and logic tests.
- `tests/` — Playwright tests.

### Development

Create an `issue-XX` branch from `main` when making changes. Test your changes before submitting a pull request.

```bash
npm run lint
npm run build
npx playwright install chromium
npm run test:e2e
```

GitHub Actions automatically runs ESLint and Playwright. The application is deployed through [Vercel](https://class-detective.vercel.app/).

## Project Management

Our development is organized through GitHub issues and milestone project boards.

- [Class Detective GitHub Organization](https://github.com/class-detective)
- [Application Repository](https://github.com/class-detective/class-detective)
- [Project Website Repository](https://github.com/class-detective/class-detective.github.io)
- [Milestone 1 Project Board](https://github.com/orgs/class-detective/projects/1)
- [Milestone 2 Project Board](https://github.com/orgs/class-detective/projects/3)
- [Milestone 3 Project Board](https://github.com/orgs/class-detective/projects/4)
- [Team Contract](https://docs.google.com/document/d/1NyuTZiJUWoBOSJZe7WiHT4qbRAU3zjKPXhlXxllPdr8/edit?usp=sharing)

## Beyond the Basic Features

After the core features are working, additional features we may explore include:

- Professor ratings and additional professor-based filtering.
- More advanced sorting and filters for semester and campus.
- Expanded transcript history tools.
- Account profile customization.

## Development Team

- Jenna Harrison
- Evan Morgan
- John Leevi Domingo
- Charles Thompson
