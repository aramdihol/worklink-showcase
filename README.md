# WorkLink GY: a job board for Guyana

A job board website where job seekers search and apply in two minutes, and employers post jobs and manage applicants. Pages are rendered on the server, so they load fast on phones and show up well on Google.

> **Showcase repo.** The full source is private. This repo has screenshots and an overview. All companies, jobs and people are **demo data**, and contact details are masked.

![Home page](screenshots/1-home.png)

## What it does

| Who | Features |
|---|---|
| Job seekers | Search and filter (keyword, category, region, job type, work mode, minimum salary, date posted), save jobs, upload a CV once, apply in two minutes, follow each application (Sent → Viewed → Shortlisted / Not selected), daily or weekly email job alerts |
| Employers | Sign up with a company, post jobs (free posts per month), edit, close or renew jobs, see views and applicants, download CVs, set each applicant's status, contact by WhatsApp |
| Staff | Approve every new or edited job before it goes live, mark companies as verified |

## Safety built in

- Every new or edited job is reviewed before it goes live, to keep out scams.
- CVs are stored outside the public folder and only sent to the applicant, the employer they applied to, or staff.
- CV uploads must be real PDF or Word files, up to 5 MB.
- Job alerts made without an account must be confirmed by email.
- Sign-in locks an account for 15 minutes after 5 wrong passwords.

## Screenshots

| | |
|---|---|
| ![Job search](screenshots/2-job-search.png) | ![Job detail](screenshots/3-job-detail.png) |
| Search with filters and counts | Job page with share buttons |
| ![Employer dashboard](screenshots/4-employer-dashboard.png) | ![Applicants](screenshots/5-applicants.png) |
| Employer dashboard | Applicants and their status |
| ![Post a job](screenshots/6-post-a-job.png) | |
| Posting a job (reviewed before it goes live) | |

## How it's built

- **Backend:** Python 3.12, Django 5.2, server-rendered pages
- **Email:** job alerts and closing-date reminders as scheduled commands
- **Tests:** 64 automated tests (Django test runner)

Sister project: [FixLink GY](https://github.com/aramdihol/fixlink-showcase), a directory of tradespeople.

## Author

Built by **Amarnauth Ramdihol** (Guyana). More work: [github.com/aramdihol](https://github.com/aramdihol)

---

© 2026 Amarnauth Ramdihol. All rights reserved.
