# Secretary | AI-assisted recruiting operations

**Sole developer · Workflow design · In daily use**

I joined Secretary in its earliest days as a user and recruiting workflow consultant. Within days, I became the sole developer. I designed and implemented the rules for handling applications, tracking decisions, preparing reports and requesting human approval. I refine the workflow through daily use.

## The problem

Applications arrive by email, recruiters send feedback in messages and candidate records live in several places. When someone applies twice, the recruiter needs to know whether the second application contains new information. A pending question can also get lost when a candidate's status changes.

## How it works

Secretary reconciles incoming applications and recruiter feedback with CiVi and Google Sheets. Scheduled Telegram digests highlight new applications, feedback and cases that need attention.

- **Repeat applications.** An unchanged repeat remains visible without adding another applicant to the backlog. A materially updated CV triggers a review against the existing application.
- **Deferred decisions.** Each deferral records a reason and a date or condition for revisiting it. Open questions stay visible across status changes.
- **Human approval.** A recruiter must explicitly approve a referral. The workflow distinguishes a prepared submission from a confirmed one.

## Reporting

I designed Google Sheets charts to help decide which vacancies to promote, revisit or pause.

- Compare new applications, repeats and confirmed referrals by vacancy.
- Review documented rejection reasons and keep unknown reasons separate.
- Compare days in publication with the number of candidates sent to recruiters, and review referral volume by recruiter.

A referral is counted only after submission is confirmed. A referral does not count as a hire, and a response is linked to a specific post only when there is evidence.

## Architecture

```mermaid
flowchart TD
    Mail["Incoming email"] --> Agent["AI-assisted reconciliation"]
    Messages["Recruiter feedback"] --> Agent
    CiVi["CiVi records"] <--> Agent
    Sheet["Google Sheets records and rules"] <--> Agent
    Agent --> Digest["Scheduled Telegram digest"]
    Digest --> Review["Human review"]
    Review --> Approval["Explicit approval for referral"]
    Approval --> Referral["Submission confirmation"]
    Referral --> Sheet
    Sheet --> Charts["Application, referral and rejection analysis"]
    Charts --> Decisions["Sourcing decisions"]
```

**Tools** — ChatGPT, Gmail, CiVi, Google Sheets, Telegram, WhatsApp and scheduled checks.

Candidate identities, messages and working records are private.

[Back to projects](../README.md#selected-projects)
