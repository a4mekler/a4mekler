# Pult Sourcer | Recruiting operations dashboard

**Sole developer · Business analysis · In active use**

I joined Pult Sourcer at the outset as a user and recruiting workflow consultant. Within days, I became the sole developer. I translated recruiting needs into requirements, designed the interface, prioritized releases and used AI-assisted development tools to implement and test changes.

## The problem

A single vacancy can appear in dozens of Facebook groups under different publishing profiles. Recruiters need to know which posts are live, which are awaiting moderation and which still need checking. A missing confirmation can lead to a duplicate post.

## How it works

- **Prepare a vacancy.** Enter details or import a structured Word document. Review the fields, prepare text variants, attach images and set comment templates.
- **Select groups.** Search a shared catalog or import an Excel list. The system identifies duplicate URLs and flags conflicting names for review. Each publishing profile has its own memberships, notes and exclusions.
- **Publish.** Work manually, use a Chromium extension to prepare a post for human submission, or schedule a queue of posts, comment updates and reposts.
- **Review and hand off.** Pause a queue, recheck uncertain results, receive Telegram updates or export a vacancy's group list with post links, dates and statuses for another recruiter.

The interface supports Russian, English and Hebrew.

## Decisions that mattered

**Separate shared information from private work.** Teams can share the group catalog while keeping vacancies and publishing history within the appropriate workspace.

**Keep scheduled work predictable.** A scheduled run saves the chosen groups, actions, text and images. Later edits apply to future campaigns. Each publisher runs one queue at a time, and late confirmations are matched to the original task.

**Make uncertainty visible.** When a post cannot be confirmed, the system asks for review before another attempt. Posts awaiting moderation have their own status.

## Architecture

```mermaid
flowchart TD
    UI["Web dashboard"] --> API["API and access checks"]
    API --> Catalog["Shared group catalog"]
    API --> Data["Workspace and vacancy history"]
    UI <--> Excel["Excel import and export"]
    API --> Queue["Scheduled queue"]
    Queue --> Extension["Chromium extension"]
    Extension --> Groups["Facebook groups"]
    Queue --> Telegram["Telegram updates"]
```

**Technology** — TypeScript, React, Vinext, Chromium extension, Cloudflare D1, Telegram and GitHub Actions. The recovery test used Node.js and SQLite on Hetzner.

## Results and verification

- **Campaign handoff.** For one field technician vacancy, I reviewed a handoff covering **162 unique groups**, 136 still in use. I reconciled **144 current post links** against publication history.
- **Release checks.** I tested delayed starts, queue sequencing and late confirmations in the browser. I kept synthetic link checks separate from live publishing.
- **Recovery test.** I restored a snapshot of **39 tables and 291,639 records** into SQLite in an isolated Hetzner environment and verified data integrity and relationships. Production remains on Cloudflare.

Source code and recruiting records are private.

[Back to projects](../README.md#selected-projects)
