# Our Process

## Choosing a process

| Question | Idea 1: Reviewer / Flashcard & Quiz Web App | Idea 2: Event Planning & Management System |
|---|---|---|
| Are requirements fixed and well understood? | Partly. Decks, flashcards, quizzes and a score tracker are clear, but how students like to study is not. | Partly. Event creation, registration, capacity limits, and check-in are clear, but organizers may have different requirements for event categories, updates, and reports. |
| Could a failure harm people or break the law? | No physical harm. It stores accounts and study data, so it must follow RA 10173 (Data Privacy Act). Uploaded notes may raise copyright issues. | A system failure could cause registration errors, overbooking, or inaccurate attendance records, but it is unlikely to cause physical harm by itself. It may store names, contact details, and attendance records, so RA 10173 applies. |
| Will requirements change as users try it? | Yes. Students will ask for new study modes and ways to organize decks. | Yes. Organizers may request different registration options, event categories, check-in methods, and report formats after trying the system. |
| Can users give us feedback often? | Yes. Classmates preparing for exams are easy to reach. | Yes. Student organization officers, event committee members, and students who attend school events are accessible for feedback. |
| Will it run as a live online service? | Yes. | Yes. |

## Our decision

We will use: Scrum with DevOps habits, with 2-week sprints.

Why it fits our project: Both ideas have requirements that may change as students try them, and we can reach potential users regularly for feedback. Scrum with 2-week sprints will let us improve the features based on user feedback, while DevOps habits such as testing and reviewing changes will help us catch problems early. For Idea 2, we will pay particular attention to registration accuracy, event capacity, QR-code check-in, and the privacy of attendee information.

## Sprint dates
- Sprint 0: Fri, Dec 11, 2026 to Thu, Dec 17, 2026 (setup, lab due Dec 17)
- Break: Fri, Dec 18, 2026 to Sun, Jan 3, 2027 (no sprint)
- Sprint 1: Mon, Jan 4, 2027 to Sat, Jan 16, 2027 (2 weeks)
- Sprint 2: Mon, Jan 18, 2027 to Sat, Jan 30, 2027 (2 weeks)

## Risk review

### Idea 1: Reviewer / Flashcard & Quiz Web App

| # | Risk (from AI) | Agree / Disagree / Unsure | Our reason |
|---|---|---|---|
| 1 | Copyright problems if users upload notes, PDFs, or textbook content | Agree | Uploaded materials may contain copyrighted content that users do not own. |
| 2 | Scope creep: adding AI-made quizzes, sharing, and social features | Agree | Adding too many features can make the project difficult to finish. |
| 3 | Wrong or poor-quality flashcards and quiz answers entered by users | Agree | Incorrect information may confuse students and affect their learning. |
| 4 | Students keep using Quizlet or Anki instead | Agree | Students may prefer platforms they already know and use. |
| 5 | Data loss: decks and scores have no backup | Agree | Users may lose their saved study materials and progress. |
| 6 | Bugs in score and accuracy calculation | Agree | Incorrect calculations may show inaccurate quiz results. |
| 7 | Privacy and security of accounts and passwords (RA 10173) | Agree | User information must be protected from unauthorized access. |
| 8 | Uneven workload or a member stops contributing | Agree | Uneven contributions may delay the project's completion. |

Risk the AI missed: Unsupported or oversized uploaded files may fail to process because some files may not be compatible with the system or may be too large to handle properly.

### Idea 2: Event Planning & Management System

| # | Risk (from AI) | Agree / Disagree / Unsure | Our reason |
|---|---|---|---|
| 1 | Incorrect or outdated event details may confuse attendees | Agree | Incorrect dates, times, or venues may cause attendees to miss events. |
| 2 | Duplicate registrations or incorrect participant information | Agree | These may result in inaccurate registration records. |
| 3 | Registrations may exceed the event's capacity | Agree | The system needs to prevent more people from registering than the available slots. |
| 4 | Organizers may mark the wrong attendee as present or absent | Agree | Manual attendance checking may lead to human errors. |
| 5 | Organizers or attendees may prefer Google Forms or spreadsheets | Agree | These tools are familiar and may already meet their basic needs. |
| 6 | Scope creep: adding payment processing, chat, or other complex features | Agree | These features may increase development time and difficulty. |
| 7 | Privacy of attendee names, email addresses, and attendance records | Agree | Personal information must be protected from unauthorized access. |
| 8 | Poor internet connection or system unavailability during an event | Disagree |  Venue internet is outside our software's control, and school events are small, so expected load is low. We checked typical attendance and our hosting limits. |

Risk the AI missed: Event cancellations or schedule changes may not reach registered attendees. Attendees may arrive based on outdated event information if changes are not communicated properly.

### Our top 3 risks and how we reduce them

| Top risk | How we reduce it |
|---|---|
| 1. Privacy and security of personal data (RA 10173). Idea 1 stores accounts and study data, and Idea 2 stores attendee names, emails and attendance records. | Collect only the data we need, hash passwords, limit who can see attendee and account data, and never commit passwords or personal data to the repo (as our Definition of Done requires). |
| 2. Scope creep. Idea 1 could grow into AI quizzes and sharing, and Idea 2 into payments and chat. | The Product Owner keeps each sprint to core features (decks, flashcards and score tracking for Idea 1, or event creation, registration with capacity limits and QR check-in for Idea 2) and moves extra ideas to the backlog. |
| 3. Users keep using their existing tools (Quizlet or Anki for Idea 1, Google Forms or spreadsheets for Idea 2). | Use our interviews to find where current tools fail, build the smallest version that fixes that, and get user feedback at every Sprint Review. |

### Privacy check (RA 10173)

**Will our app collect personal data?** Yes. Both ideas need user accounts, and Idea 2 also records attendee information, so RA 10173 (Data Privacy Act) applies to our project.

| | What we collect | Why we collect it |
|---|---|---|
| Both ideas | Name, email address, and password for each account | To let users sign up, log in, and keep their own data |
| Idea 1 (Reviewer / Flashcard & Quiz Web App) | Decks, flashcards, quiz scores, and accuracy per topic | To save each student's study materials and show their progress |
| Idea 2 (Event Planning & Management System) | Attendee names, contact details, event registrations, and attendance records | To register people, enforce event capacity, issue QR tickets, and record check-in |

**How we protect it**
- We collect only what each feature needs and nothing extra.
- We store passwords as hashes, never as plain text.
- We limit access: students see only their own decks and scores, and organizers see only the attendees of their own events.
- We never commit passwords, tokens, or real personal data to the repo (this is part of our Definition of Done), and we use fake test data while building.
- We tell users what we collect and why, and ask for their consent when they sign up.
- We let users request correction or deletion of their data, and we do not share it with anyone outside the system.
