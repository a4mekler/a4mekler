# re-Mila | Hebrew vocabulary trainer

**Personal project · Product design and AI-assisted development · Deployed**

## Problem

As a Hebrew learner, I needed a way to practice my own vocabulary rather than follow a fixed course. The tool had to help me recall words, hear their pronunciation, review difficult items and see progress over time.

## Solution

A responsive web application with a personal Hebrew dictionary and multiple practice modes. The learner can review words and mark them as known or needing repetition. Images and audio reinforce recall, while training results are stored separately for each learner.

### Features

- Personalized dictionary with topics, search and filters.
- Interactive flashcards, multiple-choice and word-building exercises.
- Pronunciation audio, images and progress tracking.
- Bulk vocabulary and media import, with a separate service area for content management.
- Google sign-in and invitation-based learner access with independent progress.

## My contribution

I defined the learning workflow and content rules, designed the user experience, prioritized functionality and worked through testing and debugging. I used AI-assisted development to implement and refine the application, including the migration plan and release workflow, and personally validated the learning experience.

## Architecture

```mermaid
flowchart LR
    Learner[Mobile or desktop browser] --> App[Web application]
    App --> Auth[Google Sign-In]
    App --> Backend[Node.js application]
    Backend --> DB[(SQLite)]
    Backend --> Media[Private image and audio storage]
    Release[GitHub release workflow] --> Backend
```

**Stack:** JavaScript, HTML/CSS, Node.js, SQLite, Google OAuth 2.0, GitHub, Google Apps Script, Hetzner. Initial prototype used Cloudflare Workers, D1 and R2.

## Migration and verification

The application was moved from its initial hosted prototype to an independent Node.js deployment. A staged migration verified 13 database tables and approximately 2,400 media files, preserving existing identifiers and learning progress. After launch, a training session was completed and its result remained saved. Signed sequential releases, rollback and data preservation were tested to make ordinary updates repeatable.

**Status:** deployed and used in day-to-day Hebrew study. The production source code, learner records and media library are private.