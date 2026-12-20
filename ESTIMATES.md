# Estimates

Reference item: #25 Attendee can browse upcoming events = 2 points

Scale used: 1, 2, 3, 5, 8, 13, 21. Any item that ends at 13 or more is split into smaller items.

# Epics are not estimated

## Planning poker log

Items where the first votes differed (at least 5). With 5 members, write 5 votes per row.

| Item | First votes | Final | What the discussion uncovered |
| --- | --- | --- | --- |
| `#24` | 3, 3, 8, 5, 3 | 5 | Needs form validation (past dates, missing venue), edit/cancel flow, and database/auth wiring—explaining why the estimate moved up from 3 to 5. |
| `#26` | 2, 2, 2, 2, 3 | 2 | Filter rules (date range, keyword, upcoming only), pagination/empty states. |
| `#27` | 3, 3, 3, 3, 5 | 3 | Should it be optional, or do we need to assign specific participants? |
| `#30` | 3, 3, 3, 2, 5 | 3 | Requires unique/signed QR tokens, duplicate-scan blocking, offline/low-light camera fallback, and manual check-in backup. |
| `#32` | 3, 3, 3, 2, 2 | 3 | Needs clear definitions of registered vs. checked-in counts, CSV/PDF export formatting, and RA 10173 access limits per organizer. |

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

## AI comparison

The AI estimated all 12 items on its own, without seeing the team's points. It used the same reference item (#25 = 2 points) and the same scale (1, 2, 3, 5, 8, 13, 21).

| Item | Team | AI | Who is closer, and why? |
|------|------|----|-------------------------|
| 1. #23 Organizer can create an event | 3 | 3 | Same. A form, validation (past dates, missing venue) and saving to the database is about 1.5x the reference. |
| 2. #24 Sign up/log in and edit/cancel an event | 3 | 5 | AI is closer. This bundles two features: authentication (password hashing, sessions, RA 10173) and an edit/cancel flow. Our own poker log shows that edit/cancel and auth wiring pushed the create-event estimate up, so 3 looks low. |
| 3. #25 Attendee can browse upcoming events (reference) | 2 | 2 | Same (reference item). Both of us anchored on one list page with a simple query and event cards. |
| 4. #26 Filter events by date and category | 2 | 3 | Team is closer. The filter reuses the browse page and query from #25, so most of the work is already done. The AI counted it as a separate piece of work. |
| 5. #27 Set a maximum number of participants | 3 | 2 | Team is closer. The AI treated it as one extra form field. The team found an open question (optional limit, or specific participants?), and the limit also has to connect to registration and #29. |
| 6. #28 Attendee can register for an event | 3 | 3 | Same. Needs a logged-in user, a duplicate check and a capacity check. |
| 7. #29 Registration closes when the event is full | 5 | 5 | Same. Both of us counted the "last seat" case (two people registering at once) from the risk table. |
| 8. #30 Attendee gets a QR code after registering | 5 | 5 | Same. Needs unique tokens, QR generation and a place to show or send the code. |
| 9. #31 Organizer can check in an attendee manually | 3 | 3 | Same. A list with a check-in button, plus undo and the wrong-attendee protection from the risk table. |
| 10. #32 Organizer can see live registration count | 2 | 3 | Team is closer. A count query is small. The AI added extra time for the "live" refresh, but simple polling or a page refresh is enough for this sprint. |
| 11. #33 Export the attendee list as CSV | 2 | 2 | Same. One query written out to a CSV file, plus organizer-only access. |
| 12. #34 View the system on mobile and desktop | 3 | 5 | Team is closer, as long as a responsive CSS framework is used from the start. The AI assumed every page would need separate mobile fixes and testing. |

### 3 biggest gaps

1. **#24 Sign up/log in and edit/cancel an event:** The AI estimated 5 points while our team estimated 3. The AI considered the additional work involved in authentication and event editing/cancellation, which our team may have underestimated.

2. **#34 View the system on mobile and desktop:** The AI estimated 5 points while our team estimated 3. The AI may have overestimated the work because our team expects to use responsive layouts instead of creating separate versions for mobile and desktop.

3. **#26 Filter events by date and category:** The AI estimated 3 points while our team estimated 2. The AI may have counted filtering as separate work, while our team expects to reuse the existing event-browsing page and query.

### Changes after comparing

- No changes. We decided to keep our current estimates because they are based on our team's understanding of the project requirements and available tools. However, we will clarify the scope of #24 before deciding if its estimate needs to change.
