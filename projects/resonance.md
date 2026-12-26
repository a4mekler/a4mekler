# RESONANCE | Choir management assistant

**Independent project · Product design, workflow automation and AI-assisted development · Deployed**

## Problem

Organizing a choir involves multiple ongoing workflows: maintaining membership lists, tracking who attends rehearsals, recording subscriptions and expenses, distributing materials by voice part and reminding members about payments. Separate channels and spreadsheets make it difficult to see the current state.

## Solution

A web-based administration dashboard connected to a Telegram bot. The application provides a shared operational view for managing choir records while the bot handles repertoire distribution and reminders.

### Features

- Member management and voice-part groups, including first and second subgroups.
- Rehearsal attendance and individualized membership fees.
- Payment records, expense tracking and financial summaries.
- Repertoire and rehearsal materials distributed through Telegram.
- Scheduled reminders with duplication safeguards and a preview mode.

## My contribution

As a choir organizer, I mapped real administrative needs into product requirements, designed workflows and financial business rules, and prioritized improvements based on rehearsal and management experience. I worked through implementation, testing, migration and release validation using AI-assisted development.

## Architecture

```mermaid
flowchart LR
    Admin[Administrator] --> Dashboard[Web dashboard]
    Dashboard --> Auth[Google Sign-In]
    Dashboard --> Backend[Node.js application]
    Backend --> DB[(SQLite)]
    Backend <--> Telegram[Telegram Bot API]
    Schedule[Scheduled reminders] --> Backend
    Release[GitHub release workflow] --> Backend
```

**Stack:** JavaScript, HTML/CSS, Node.js, SQLite, Google OAuth 2.0, Telegram Bot API, GitHub, Google Apps Script, Hetzner.

## Migration and verification

A rehearsed migration preserved the data model and existing Telegram material references; 21 database tables were verified on import. The operational system was moved to independent hosting, with controlled webhook switching and a single reminder schedule. Synthetic tests covered persistence, duplicate handling, signed releases, fallback and rollback. The live bot was verified and an ordinary signed update was applied automatically.

**Status:** deployed for choir administration. This publicly shareable case study excludes participant identities, payment details, repertoire files, access credentials and production source code.