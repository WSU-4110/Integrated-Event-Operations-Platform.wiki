# Integrated Event Operations Platform

Welcome to the project wiki for the **Integrated Event Operations Platform**, developed for **CSC 4110** at Wayne State University.

## Project Overview

The Integrated Event Operations Platform extends the existing **BuilderWars** website with tools for participant registration, organizer operations, Discord integration, event check-in, event content, feedback, and reporting.

The goal of the project is to connect processes that are currently handled through separate tools and manual workflows. The existing AWS Student Hub will remain the club's main platform, while BuilderWars will continue to serve as the event platform.

## Core Features

The planned system includes:

- Participant registration and registration status management
- Organizer dashboard for managing participant records
- Discord account verification
- Automatic Discord role and private channel access
- Participant check-in and attendance tracking
- Event schedule, announcements, and resources
- Post-event feedback
- Participant and attendance data exports
- Event and sponsor reporting
- Support for future BuilderWars events

## Technology Stack

- **Language:** TypeScript for new modules
- **Frontend:** Existing BuilderWars codebase
- **Backend:** Node.js and Express
- **Discord Integration:** Discord.js
- **Database:** PostgreSQL after the existing data is audited
- **Testing:** Jest
- **Continuous Integration:** GitHub Actions

## Development Process

Development is organized into three sprints. Work is tracked using GitHub Issues and sprint milestones. Features are developed on separate branches and submitted through pull requests for review before being merged into the main branch.

## Team

- **Mohammad Altiwainy** — Product, business requirements, and integration
- **Tahmid Ambia** — Discord bot, roles, and channels
- **Tajwar Khan** — BuilderWars website and deployment
- **Arian Azad** — Requirements and usability testing
- **Sammy Moussa** — Backend, database, testing, and CI

## Project Status

The project is currently under active development. Requirements have been defined and organized as GitHub Issues, including functional and non-functional requirements. Implementation will follow the project's sprint plan.

---

This wiki will be updated throughout development with information about system requirements, architecture, setup, implementation, testing, and project progress.