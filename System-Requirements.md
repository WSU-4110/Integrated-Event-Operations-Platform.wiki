# System Requirements

The Integrated Event Operations Platform requirements define the core functionality and quality expectations for the BuilderWars event system.

The requirements are divided into **Functional Requirements (FR)** and **Non-Functional Requirements (NFR)**.

## Functional Requirements

### Registration and Participant Management

- **FR1 – Submit Event Registration:** Allow a prospective participant to submit a complete BuilderWars registration, including a Discord username.
- **FR2 – Assign Initial Registration Status:** Assign each accepted registration an initial status such as Pending or Waitlisted.
- **FR3 – Search and View Participant Records:** Allow authorized organizers to search, filter, and view participant records.
- **FR4 – Update Participant Approval Status:** Allow authorized organizers to update participant registration status while maintaining a status history.

### Discord Verification and Access

- **FR5 – Send Approval Notice and Verification Code:** Send approved participants a secure verification code.
- **FR6 – Verify and Link a Discord Account:** Link an approved participant's registration to their Discord account.
- **FR7 – Assign Discord Role and Private Channel Access:** Automatically assign verified participants the appropriate BuilderWars Discord role and private channel access.
- **FR8 – Handle Verification Failure and Code Resend:** Safely handle failed verification attempts and replacement verification codes.
- **FR9 – Revoke Discord Event Access:** Remove private BuilderWars Discord access when a participant is no longer eligible.

### Attendance

- **FR10 – Check In an Approved Participant:** Allow authorized staff to record the arrival of approved participants.
- **FR11 – Prevent Duplicate Check-In and Correct Attendance:** Prevent duplicate attendance records while allowing authorized corrections.

### Event Content

- **FR12 – Manage the Event Schedule:** Allow organizers to create and maintain the BuilderWars event schedule.
- **FR13 – Manage Announcements and Resources:** Allow organizers to publish announcements and event resources.
- **FR14 – View the BuilderWars Event Hub:** Provide participants with the current event schedule, announcements, and resources.

### Feedback and Reporting

- **FR15 – Submit Post-Event Feedback:** Allow eligible participants to submit structured feedback after the event.
- **FR16 – Export Participant and Attendance Data:** Allow authorized organizers to export participant and attendance information.
- **FR17 – Generate Feedback and Sponsor Summary:** Generate aggregate event information for internal review and sponsor reporting.

### Reusability and Administration

- **FR18 – Configure a Future Hackathon Event:** Allow organizers to reuse the platform for future hackathons.
- **FR19 – Authenticate Organizers and Enforce Dashboard Permissions:** Restrict organizer functions and participant information to authorized users.

## Non-Functional Requirements

- **NFR1 – Security and Access Control:** Protect participant information, organizer functions, credentials, and integration secrets.
- **NFR2 – Privacy and Data Minimization:** Collect and expose only information necessary for operating the event.
- **NFR3 – Usability for Participants and Organizers:** Keep registration, Discord verification, participant lookup, and check-in understandable and accessible.
- **NFR4 – Reliable Event Records and Integrations:** Prevent duplication or silent loss of registration, attendance, Discord, content, and feedback data.
- **NFR5 – Availability During Event Operations:** Keep participant information and organizer operations accessible during the BuilderWars event.
- **NFR6 – Performance Under Expected Event Load:** Maintain acceptable system performance under the expected event workload.

## Requirement Tracking

Each requirement is tracked as a **GitHub Issue** and categorized using functional or non-functional labels. Issues are assigned to the appropriate sprint milestone and team member as development progresses.

Detailed acceptance criteria, preconditions, alternate scenarios, and failure cases are maintained in the project's Software Requirements Specification (SRS).