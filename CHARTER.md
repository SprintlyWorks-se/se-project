# Project Charter: SprintlyWorks: Event Planning & Management System

## Vision
- For event organizers, student organizations, and attendees who struggle with scattered event details, manual registration errors, slow on-site check-in, and lack of real-time visibility. SprintlyWorks is a web-based Event Planning & Management System that centralizes event publishing, automated capacity control, digital QR code check-in, and live attendance reporting. Unlike group chats, social media feeds, Google Forms, and printed attendance sheets, it prevents duplicate entries and overbooking while providing real-time headcounts and instant pass verification in one place. 

## Users
- **Event Organizers (Admins / Student Organization Officers / Committee Heads):** Create events, manage schedules, monitor live registration counts, check in attendees, and generate post-event reports.
- **Attendees (Students / Participants / Guests):** Browse upcoming school or community events, register online, receive digital passes /QR codes, and view event updates.
- **System Administrators:** Approve organizer accounts, oversee platform activity, and manage venue or category listings.

## MVP scope
**In scope:**
- Event creation and management (title, description, date, venue, banner, and maximum participant limit).
- Event discovery and filtering by date, category (e.g., seminar, workshop, sports), or slot availability.
- Online registration with automatic capacity control (closes registration once the seat limit is reached)
- Digital ticket / QR code generation and fast on-site check-in.
- Organizer dashboard with real-time registration stats, live attendance tracking, and one-click CSV/Excel export.
- Role-based access and basic data privacy handling aligned with RA 10173 (names, contact information, and attendance records).

**Out of scope (for now):**
- Paid ticketing and online payment gateway / E-wallet integration
- Automated SMS or third-party push notification gateways
- Custom event microsite builder or drag-and-drop floor plan designer
- Post-event feedback survey analytics and automated certificate generation

## Success criteria
- At least 5 attendees can browse events, filter by category or date, register online, and receive a unique digital pass/QR code in under 2 minutes without assistance.
- Registration automatically closes with a clear message once an event reaches its configured maximum participant limit, preventing duplicate entries or overbooking during testing.
- An event organizer can check in 10 test attendees via QR code or manual lookup, see the live headcount update immediately on the dashboard, and export an accurate CSV/Excel attendance report.

## Constraints
- Deadline: April 2027
- Team: 5 members, 6-10 hours per week
- Tools: HTML, CSS, JavaScript, Python Django or Flask (backend/local server), MySQL / SQLite, and GitHub