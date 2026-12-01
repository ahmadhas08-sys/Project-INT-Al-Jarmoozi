---
project_outline: "[[00-project/01-project-outline]]"
title: "GitHub Projects Portfolio Observatory · Presentation 2"
h1-scale: 80%
text-scale: 85%
table-scale: 85%
---

<!-- @slide Title -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @set-width 85% -->
<!-- @scale 130% -->
# GitHub Projects Portfolio Observatory

### From fragmented boards to trustworthy portfolio monitoring

Ahmed Al-Jarmoozi  
Neptun: Y8AJ2T · Supervisor: Gergely Laborci · Project ID: 2026-LG-05

<!-- @note -->
> Good morning. This is my second presentation for LG-05. Last time I explained the problem and user needs. Today I will focus on how I propose to build the system, the alternatives I considered, the risks, and the implementation plan. This is a technical proposal, not a finished application.

---

<!-- @slide Specification summary -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @scale 85% -->
## Specification summary

# One view across different GitHub Projects

| Problem | Proposed solution | Boundary |
| --- | --- | --- |
| Different fields and manual comparison | Read-only monitoring with common meanings and history | GitHub remains the source of truth |

<!-- @callout info -->
**Example:** Website “Doing” and Mobile “Active” can both mean “In Progress” after explicit mapping.

<!-- @note -->
> Imagine a manager responsible for a website and a mobile app. Their GitHub Projects have different status and priority labels, so comparing them manually takes effort. My proposed observatory connects the projects, translates those labels using configured mappings, remembers observations, and displays what needs attention. It does not replace GitHub or edit tasks.

---

<!-- @slide Requirements as tests -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @scale 80% -->
## Main user journeys and requirements

# Three journeys, three checks

| Journey | Requirement | How I will test it |
| --- | --- | --- |
| Connect two Projects | FR-01, FR-02 | Both appear if authorized |
| Map different fields | FR-03, FR-04 | “Doing” and “Active” display consistently |
| Monitor and investigate | FR-08, FR-11, FR-12 | Rules and observed changes are explainable |

<!-- @callout info -->
**Views:** Personal assignments · Team comparison · Authorized wall summary

<!-- @note -->
> The functional specification has six use cases and sixteen functional requirements. These are three representative journeys. An authorized user connects two Projects, configures status and priority mappings, then inspects flagged items or detected changes. Personal, team, and wall views are different ways to display permitted information. Each journey has acceptance criteria in the specification.

---

<!-- @slide Key acceptance test -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @layout AB -->
# Key requirement: no false monitoring results

### Supported rule
**Given** an open item with a known due date,  
**when** its deadline is in the past,  
**then** it is flagged **Overdue**.

***

<!-- @set-align left -->

### Missing information
**Given** a Project without a mapped due date,  
**when** the dashboard loads,  
**then** overdue information is **Unavailable**, not zero.

<!-- @note -->
> This is a key design choice. A missing due-date field is not evidence that no work is overdue. The application must distinguish a real zero from data it cannot evaluate. This rule protects the manager from false confidence. We will implement and test this with project fixtures next semester.

---

<!-- @slide Proposed architecture -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @scale 75% -->
## Initial technical proposal

# Separate collection from viewing

<!-- @width 90% -->
```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 10, "rankSpacing": 14, "diagramPadding": 4}}}%%
flowchart LR
 A["GitHub Projects v2"] --> B["Scheduled collector"]
 B --> C[("PocketBase history")]
 C --> D["SvelteKit server"]
 D --> E["Browser dashboards"]
 D -. "Access checks" .-> A
```

**TypeScript** for app and worker · **GraphQL** for read-only access

<!-- @callout info -->
Collection continues without an open browser. Server routes enforce access.

<!-- @note -->
> The main data path is from the GitHub GraphQL API through a scheduled collector into historical storage. When a user opens the application, the SvelteKit server reads permitted data and renders the dashboard. SvelteKit may also make authorized API requests for setup and freshness checks; the diagram highlights the history path. The collector does not depend on the browser being open.

---

<!-- @slide Technology decisions -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @scale 70% -->
# Technology choices: why these?

| Component | Proposed choice | Why | Concern to validate |
| --- | --- | --- | --- |
| Web app | **SvelteKit** | UI and server in one TypeScript project | Hosting |
| Integration | **GraphQL** | GitHub Projects v2 custom fields and items | Pagination, permissions |
| History | **PocketBase / SQLite** | Structured queries and persistent records | Backups, upgrades |
| Monitoring | **Scheduled TypeScript worker** | Runs independently of user sessions | Reliability |

<!-- @note -->
> TypeScript is required by the project brief and helps reuse types across the components. I propose SvelteKit because one project can cover the frontend and server routes. GraphQL is the official Projects v2 integration path. PocketBase offers straightforward persistent records and filtering for an MVP. The worker collects observations whether anyone is logged in or not. Every choice is still a candidate to validate, not a proven implementation.

---

<!-- @slide GitHub GraphQL -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @layout AB -->
# Getting data from GitHub

### Read-only queries
- Project **items** and **custom fields**
- Status, priority, assignees and optional due dates
- Project and item **IDs** for stable matching

***

<!-- @set-align left -->

### Integration checks
- **Pagination:** fetch every required page
- **Authorization:** OAuth or GitHub App (to validate)
- **Permissions:** personal vs organization Projects
- **Failures:** authentication, rate limits, API errors

<!-- @note -->
> GitHub Projects v2 exposes project information through GraphQL. My collector will read items and custom field values; it will not call update mutations. We cannot simply assume one response contains everything, because GraphQL uses pagination. Stable GitHub identifiers make it possible to match the same item between observations. Personal and organization Projects have different access considerations, so validating permissions is one of the first implementation tasks.

---

<!-- @slide Normalized model -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @scale 80% -->
# Normalization: different names, one meaning

| Website Project | Mobile Project | Common representation |
| --- | --- | --- |
| Doing | Active | **In Progress** |
| P1 | Urgent | **High** |
| Deadline | No due-date field | Date / **Unsupported** |

**Mapping is explicit:** the administrator decides which source values mean the same thing.

<!-- @callout info -->
Never silently guess unsupported values.

<!-- @note -->
> A website team might say Doing while a mobile team says Active. We should not infer these are equivalent automatically. The administrator configures the mapping for each Project. A field that does not exist stays unsupported rather than being treated as an empty value. That difference matters for reliable overdue and other rule calculations.

---

<!-- @slide Data model -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @scale 80% -->
# What must be stored?

| Record | Purpose |
| --- | --- |
| **Monitored Project** | Which GitHub Project is connected |
| **Field Mapping** | How local labels become common values |
| **Collection Run** | When retrieval succeeded or failed |
| **Observation** | Item values at a specific time |
| **Detected Change** | Differences between observations |
| **Project Access** | Which user may view a Project |

<!-- @note -->
> These are logical record types, not finalized database tables. For each item we need its stable GitHub ID and normalized status, priority, assignee, due date when supported, and observation time. We also keep collection outcomes, so a failed run cannot silently erase history. A mapping version helps prevent comparing incompatible interpretations after the administrator changes a mapping. The exact PocketBase collection schema will be tested in semester 2.

---

<!-- @slide Storage alternatives -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @scale 78% -->
## Alternative approaches

# Why not only GitHub Actions snapshots?

| | PocketBase + worker | Actions + snapshot files |
| --- | --- | --- |
| Historical queries | **Database filtering** | Parse snapshot files |
| Configurations | Stored as records | Files or separate store |
| Hosting | Persistent service needed | Scheduled workflows |
| Main risk | Backups and operations | Schedule delays, history access |

**Proposed choice:** PocketBase for structured, access-filtered history.

<!-- @note -->
> The brief asks us to compare at least two ways to keep history and integration configuration. One option is a persistent database with a worker, and the other is scheduled GitHub Actions writing snapshots to a private repository. Actions can be useful for a prototype, but querying many snapshots and separating data per user is more awkward. PocketBase suits the planned dashboards better, though it requires persistent hosting, backups and maintenance. I will validate those costs before finalizing the choice.

---

<!-- @slide Monitoring and history -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @scale 80% -->
# How history detects change

| Collection | Status | Priority |
| --- | --- | --- |
| 10:00 | In Progress | High |
| 11:00 | Done | High |

**Detected:** status changed between two successful observations.

- Initial proposal: **hourly collection**
- Stale: open with no observed relevant change beyond configurable threshold
- First observation = **baseline**, not historical proof

<!-- @note -->
> Suppose the collector sees a high-priority item In Progress at 10 and Done at 11. The application records that a change was detected at collection time. It does not claim the edit happened exactly at 11. The first collection provides a baseline; it cannot prove the item was unchanged for ten days. The stale threshold is initially proposed as ten days, with changes to status, priority, assignee or due date considered relevant where supported.

---

<!-- @slide Error and access -->
<!-- @slide-theme slate amber slate -->
<!-- @layout AB -->
# Failure and privacy are part of the design

### If collection fails
- Keep the **previous successful observation**
- Mark the data as **outdated**
- Do not display a false “all clear”

***

<!-- @set-align left -->

### If access is denied
- Enforce **GitHub + application permissions**
- Recheck access to cached history
- Restrict wall mode to **permitted summaries**

<!-- @note -->
> History introduces two important risks. First, the collector may fail or be rate limited, so the previous data remains available only with an obvious freshness warning for users who are still authorized. Second, saving data locally does not give us permission to share it forever. Server checks must enforce both app roles and source authorization. A wall display is read-only and can show only summaries explicitly permitted for its viewers. When access is uncertain, protected data should be denied rather than shown from cache.

---

<!-- @slide Quality and verification -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @scale 78% -->
# How will I verify the system?

| Quality | Planned acceptance check |
| --- | --- |
| Security | Denied or revoked viewers receive no protected data |
| Correctness | Same input and configuration produce the same flags |
| Reliability | Failed collection preserves last valid observations |
| Integration | Retrieve all pages from two contrasting Projects |

Performance and retention targets will follow representative measurements.

<!-- @note -->
> These are planned tests, not results. Security checks include revocation and server-side credentials. Rule tests use fixed input and evaluation time. Failure tests ensure incomplete collections cannot overwrite valid history. Performance and retention targets remain open until representative project sizes are measured.

---

<!-- @slide Implementation plan -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @scale 80% -->
## Semester-2 implementation plan

# Validate the riskiest assumption first

1. **API + authorization:** two differently configured Projects
2. **Mapping + storage:** common model and test fixtures
3. **Collector + history:** pagination and failure recovery
4. **Dashboards:** personal, team, wall and recent changes
5. **Evaluation:** access tests, usability, deployment and backup

**Optional AI summaries only after mandatory functionality.**

<!-- @note -->
> I will start with the question that could block the whole design: can I retrieve the necessary data securely from two different GitHub Projects, including private and organization constraints? Then I will implement the common data model and its mappings, historical collection and rules, dashboard views, and testing. This order reduces the risk of discovering a critical API limitation at the end of the semester.

---

<!-- @slide Risks and validation -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @scale 78% -->
## Open risks and next steps

| Risk | Test | Fallback |
| --- | --- | --- |
| API permissions | Test and revoke access | Adjust connection method |
| Pagination/rate limits | Multi-page collection | Smaller, slower batches |
| Incomplete observations | Simulate failed runs | Preserve last valid data |
| History privacy | Denied viewer test | Deny uncertain access |
| Hosting reliability | Restart and restore | Alternative persistent host |

<!-- @callout info -->
**Honest limitation:** snapshots show observed differences, not every intermediate GitHub edit.

<!-- @note -->
> The technical proposal is based on clear tests. I will test GitHub permissions, including revocation, with representative Projects. I will simulate multi-page queries and API failures. I will test whether history is preserved without giving misleading results. I will test denied access to old observations and restart recovery. An important limitation is that hourly observation cannot guarantee capturing every intermediate edit. This is monitoring, not a complete GitHub audit log.

---

<!-- @slide Closing -->
<!-- @slide-theme slate amber slate -->
<!-- @set-align left -->
<!-- @scale 125% -->
# One consistent view.
# Observed history.
# Authorized access.

**GitHub remains the source of truth.**

Thank you. Questions?

<!-- @note -->
> To summarize, I propose a read-only observatory that maps different GitHub Projects to common meanings, uses scheduled observations to detect important changes, and protects who can see the results. The riskiest API and permission questions will be tested first in semester 2. Thank you.
>
> Likely questions:
> - Why PocketBase instead of Actions snapshots? Structured database queries, mappings and user access are easier; hosting and backup are costs.
> - How do changes happen without a browser? A scheduled worker collects independently and compares successful observations.
> - How does wall mode stay private? Only explicitly permitted summary data, with server-side application and GitHub authorization checks.
> - Why no exact edit time? Periodic snapshots reveal differences between collection times, not every edit.
> - Why TypeScript? The brief requires it, and shared types help app and worker.
> - Why not edit GitHub? The scope is a read-only monitoring overlay, so GitHub remains the system of record.
