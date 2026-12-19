# Risk Register

Event Planning & Management System — BSCS 3213L · Lab 3 · Part 5  
Scale: L (likelihood) and I (impact) are 1 to 3. Score = L × I. Built from the risk review in PROCESS.md (Lab 2).

| # | Risk | Type | L | I | Score | Response | Owner | Warning sign |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Only one member understands the backend and database (bus factor of 1) | People | 2 | 3 | 6 | Mitigate: pair on backend tasks, rotate who takes them, and write setup steps in the README | [Owner] | Only one person commits to backend code or answers backend questions |
| 2 | The team does not know the chosen framework or tools well enough | Technical | 2 | 3 | 6 | Mitigate: each member finishes one small tutorial feature in the first days of Sprint 1 and shares what they learned | [Owner] | A task has been stuck for more than 2 days |
| 3 | QR code generation or scanning does not work reliably on phones | Technical | 3 | 2 | 6 | Mitigate: test a QR library on a real phone early, and keep manual check-in as a backup | [Owner] | The QR code cannot be scanned on a phone during the first test |
| 4 | Hosting or deployment fails, or costs money | Technical | 2 | 3 | 6 | Avoid: choose a free host early and deploy a simple first version in Sprint 1 | [Owner] | The app works only on one member’s laptop after the first week |
| 5 | Exams and holidays reduce members’ time in Sprint 1 | Schedule | 2 | 2 | 4 | Mitigate: record each member’s busy days in SPRINT1.md and plan fewer points than we think we can do | [Owner] | Members miss meetings or tasks stay in To Do near mid-sprint |
| 6 | Scope creep: the MVP grows with extras such as payments or chat and becomes too big for the time we have | Schedule | 2 | 3 | 6 | Mitigate: the Product Owner keeps each sprint to core features, keeps the Out of scope list in CHARTER.md, and moves extra ideas to the backlog | [Owner] | Sprint 1 items keep moving to the next sprint or estimates keep growing |
| 8 | Privacy and security of attendee names, emails, attendance records and account passwords (RA 10173) | Legal/Privacy | 3 | 3 | 9 | Mitigate: collect only what we need, hash passwords, limit attendee lists to the organizer of each event, ask for consent at sign-up, and use fake data for testing | [Owner] | A page shows other users’ personal details without a login, or a password is stored as plain text |
| 9 | Passwords, API keys or real personal data are pushed to the public repository | Legal/Privacy | 3 | 3 | 9 | Avoid: keep secrets in environment variables, add them to .gitignore, and check files before pushing, as our Definition of Done requires | [Owner] | A .env file, key or real attendee data appears in a commit or pull request |
| 16 | Duplicate registrations, wrong participant information, or registrations that go over the event’s capacity | Technical | 2 | 3 | 6 | Mitigate: block duplicate registrations, check the seat limit before saving a registration, and test with two people registering for the last seat | [Owner] | A test registration is accepted after the event is full or the same person appears twice |
| 17 | Organizers mark the wrong attendee as present or absent during check-in | Technical | 1 | 2 | 2 | Mitigate: show the attendee’s name after each scan, block a QR code that was already used, and allow undoing a check-in | [Owner] | The attendance count is higher than the number of registered attendees |
| 18 | Event cancellations or schedule changes do not reach registered attendees, who rely on outdated event details | Technical | 2 | 2 | 4 | Mitigate: show a clear “Cancelled” or “Updated” label on the event page and the attendee’s registrations, and show the last updated time | [Owner] | An edited event still shows old details on another page |
| 19 | Organizers and attendees keep using Google Forms or spreadsheets instead of our system | People | 3 | 2 | 6 | Mitigate: use our interviews to find where current tools fail, build the smallest version that fixes that, and ask for user feedback at every Sprint Review | [Owner] | Test users say the old method is easier or ask for features we did not plan |

 
