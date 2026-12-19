# Estimates

Reference item: #<number> Attendee can browse upcoming events = 2 points

Scale used: 1, 2, 3, 5, 8, 13, 21. Any item that ends at 13 or more is split into smaller items.

## Planning poker log

Items where the first votes differed (at least 5). With 5 members, write 5 votes per row.

| Item | First votes | Final | What the discussion uncovered |
|------|-------------|-------|-------------------------------|
| #<18> | 3, 3, 8, 5, 3 | 5 | <Needs form validation (past dates, missing venue), edit/cancel flow, and database/auth wiring—explaining why the estimate moved up from 3 to 5.
> |
| #<19> | 2, 2, 2, 2, 3 | 2 | <Needs form validation (past dates, missing venue), edit/cancel flow, and database/auth wiring—explaining why the estimate moved up from 3 to 5.
> | 
| #<20> | 3, 3, 3, 3, 5 | 3 | < Should it be optional, or do we need to assign specific participants.> |
| #<21> | 3, 3, 3, 2, 5 | 3 |<Requires unique/signed QR tokens, duplicate-scan blocking, offline/low-light camera fallback, and manual check-in backup.>|
| #<22> | 3, 3, 3, 2, 2 | 3 |< Needs clear definitions of registered vs. checked-in counts, CSV/PDF export formatting, and RA 10173 access limits per organizer.>|

## Final estimates (all backlog items)

| Item | Title | Points |
|------|-------|--------|
| # 23 | Organizer can create an event | 3 |
| # 24 | User can sign up and log in and Organizer can edit or cancel an event | 3 |
| # 25 | Attendee can browse upcoming events | 2 |
| # 26 | Attendee can filter events by date and category | 2 |
| # 27 | Organizer can set a maximum number of participants | 3 |
| # 28 | Attendee can register for an event | 3 |
| # 29 | Registration closes automatically when the event is full | 5 |
| # 30 | Attendee gets a QR code after registering |  5 |
| # 31 | Organizer can check in an attendee manually | 3 |
| # 32 | Organizer can see live registration count | 2 |
| # 33 | Organizer can export the attendee list as CSV | 2 |
| # 34 | User can view the system on mobile and desktop | 3 |

## Open questions for the Product Owner

- <questions the team could not settle; when votes cannot agree, take the higher number for now and write the question here>

## AI comparison

(Part 7: fill this in after planning poker is finished and the AI has estimated at least 8 items, including the reference item.)

| Item | Team | AI | Who is closer, and why? |
|------|------|----|-------------------------|
| #<number> | | | |

### 3 biggest gaps

1. <Item>: <1 to 2 sentences. What did the AI miss about our team, tools or users? Or what did our team miss?>
2. <Item>: <explanation>
3. <Item>: <explanation>

### Changes after comparing

- <Which estimates did we change and why? If none, write "No changes" and say why. If changed, update the board and the points and total in SPRINT1.md.>
