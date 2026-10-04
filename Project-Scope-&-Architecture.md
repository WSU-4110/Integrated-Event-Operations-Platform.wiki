# Project Scope & Architecture

## Project Scope

The Integrated Event Operations Platform extends the existing **BuilderWars website and Admin Access area** to provide a more connected system for managing hackathon participants and event operations.

The platform connects participant registration, organizer tools, Discord access, check-in, event content, feedback, and reporting while continuing to use existing external platforms where appropriate.

## In Scope

The project includes:

- Participant registration and participant records
- Registration status and organizer approval
- Organizer dashboard and protected Admin Access
- Discord account verification
- Automatic Discord role and private channel access
- Participant check-in and attendance tracking
- Event schedules, announcements, and resources
- Post-event participant feedback
- Participant and attendance exports
- Feedback and sponsor reporting
- Reusable configuration for future BuilderWars events

## Out of Scope

The following are not part of the current project scope:

- Replacing the AWS Student Hub
- Creating a third public website
- Building a mobile application
- Processing payments or disbursing funds
- Automating official approvals
- Building a hosted multi-organization platform

Sponsor tracking, budget summaries, marketing tasks, and logistics or compliance checklists may be considered as future additions after the core requirements are stable.

## System Architecture

The platform connects several existing and new components.

### BuilderWars Website

The existing BuilderWars website remains the primary event website. It provides participant-facing event information and will be extended to support registration and other event functionality.

### Organizer Dashboard

Authorized organizers use the protected Admin Access area to manage:

- Participant records
- Registration and approval status
- Discord verification status
- Check-in and attendance
- Event schedules
- Announcements and resources
- Feedback
- Reports and exports

### Backend Services

The backend connects the BuilderWars website, organizer dashboard, participant records, and external integrations.

New backend modules are planned to use **Node.js, Express, and TypeScript**.

### Database

The database stores information related to:

- Events
- Participants
- Registration status
- Discord verification
- Attendance
- Event content
- Feedback
- Reporting

The project plans to use **PostgreSQL** after the existing production data is audited.

### Discord Integration

Discord is used for participant communication and private event access.

The system will use **Discord.js** to support verification and automatically manage the appropriate BuilderWars participant roles and private channel access.

### AWS Student Hub

The AWS Student Hub remains the club's general platform. It is not being replaced by this project.

The Student Hub and BuilderWars remain separate platforms, with BuilderWars continuing to serve as the event-specific website.

### Shipyard

Shipyard remains an external service used for project submissions. The Integrated Event Operations Platform will link to or interact with the existing service rather than rebuilding its functionality.

## High-Level System Flow

The intended participant workflow is:

1. A participant registers through the BuilderWars website.
2. The system creates a participant record and assigns an initial registration status.
3. An authorized organizer reviews the participant through the dashboard.
4. An approved participant receives Discord verification instructions.
5. The participant verifies their Discord account.
6. The system assigns the appropriate Discord role and private event access.
7. Event staff use the dashboard to check in participants.
8. Organizers manage event information and resources.
9. After the event, participants can submit feedback.
10. Organizers can generate attendance, feedback, and sponsor-related reports.

## Architecture Goal

The goal of the architecture is to connect the existing BuilderWars website with reusable backend services, participant data, organizer tools, and Discord automation without unnecessarily replacing systems that already serve the organization.