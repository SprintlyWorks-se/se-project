# SprintlyWorks-se

BSCS 3213 / 3213L Software Engineering. Team project repository.

**Project ideas (one will be chosen in Sprint 0):** (1) Reviewer / Flashcard & Quiz Web App, (2) Event Planning & Management System.

See [TEAM.md](TEAM.md) for members, [PROCESS.md](PROCESS.md) for our process and risks, and [INTERVIEW.md](INTERVIEW.md) for user interview questions.

## Working Agreement

| Question | Our answer |
|---|---|
| Where do we talk? | Messenger group chat for quick updates, Discord for voice/calls, and GitHub issues for tasks |
| When do we meet? | Daily Scrum on chat every day before 10:00 PM, sprint meetings on Discord |
| How fast do we reply? | Within 30 mins to 1 hour on weekdays|
| How do we decide? | Discuss, then majority vote. The Product Owner breaks ties on priorities. |
| What if someone can't finish a task? | Tell the Scrum Master at least 2 days before the deadline |
| What if someone stops contributing? | Team talks to them first, then tells the instructor |

**Sprint 1 roles**

- Product Owner: Sophia Gwyneth Dichoso
- Scrum Master: Jocelyn Parane
- Developers: Leinad Dela Cruz, Ron Morante, John Willford Fuaso

Roles rotate every sprint: Jocelyn, then Ron, then Leinad, then Sophia, then John Willford with the Scrum Master being the next person in the list.

## Definition of Done

- [ ] Meets the acceptance criteria in the issue
- [ ] Reviewed by at least one other team member
- [ ] All tests pass
- [ ] No passwords, tokens or personal data in the code
- [ ] README or docs updated if anything changed
- [ ] AI use recorded in AI_LOG.md
- [ ] Issue card moved to Done on the Project Board

## Team Reflection

1. **Which Agile value will be hardest for us, and why?**

   "Individuals and interactions over processes and tools" may be hardest because we work on different schedules and mostly talk by chat. We will need to meet on purpose, not only update each other.

2. **Which risk did the AI get wrong or exaggerate, and how did you know?**

   The AI exaggerated the risk of poor internet connection or system
   unavailability during an event for Idea 2. We marked it Disagree in
   PROCESS.md because a venue's internet is outside our control, and our
   events are school-sized, so a basic hosting plan should handle the
   expected number of users. We checked this by looking at the usual
   attendance of school events and the limits of our hosting option.

3. **What will our Scrum Master do if a task is stuck in In Progress for too long?**

   The Scrum Master asks about it at the Daily Scrum, finds the blocker, and helps by pairing the owner with a teammate or splitting the task. If it is still stuck after 2 days, the Product Owner decides whether to reduce the scope.

## Planning Reflection

1. **Which estimate is your team least sure about, and why?**

   We are least sure about the estimates for our QR code generation and scanning items, since none of us have fully tested how reliably a QR library works on different phones yet. If camera permissions or scanning speed behave differently across devices, we may need extra time to debug and build a manual check-in fallback.

2. **Which risk in your register worries you most, and what will its owner do this sprint?**

   Risk #7 (privacy and security of attendee names, emails, attendance records, and passwords under RA 10173) and Risk #8 (pushing secrets or real personal data to the public repo) worry us most because both have the highest score of 9. This sprint, we will only collect essential data, hash passwords, use fake data for testing, and Fuaso will keep API keys and credentials in environment variables listed in `.gitignore` while checking every commit before pushing.

3. **If Sprint 1 falls behind, what will your team cut or change first?**

   If Sprint 1 falls behind, we will keep the core flow working first, such as creating and browsing events and basic registration, and move lower-priority or extra polish items back to the Backlog for Sprint 2. As a backup, we will also prioritize manual check-in before advanced QR edge cases so users still have a working end-to-end event flow by the end of the sprint.
