---
project_outline: "[[00-project/01-project-outline]]"
---

<!-- 5xl -->
# GitHub Projects Portfolio Observatory

Author: Ahmed Al-Jarmoozi  
Neptun: Y8AJ2T  
Supervisor: Gergely Laborci  
Project ID: 2026-LG-05

---

<!-- 2xl -->
[prmd.atom-forge.eu/docs](https://prmd.atom-forge.eu/docs)

---

## Specification summary

- Multiple Projects, fragmented information
- Different custom fields and priorities
- Limited historical visibility
- Unified read-only monitoring

```mermaid
flowchart LR
 A[Website] --> D[Observatory]
 B[Mobile] --> D
 C[Infrastructure] --> D
```

---

## Main user journeys and requirements

```mermaid
flowchart LR
 A[Connect] --> B[Select]
 B --> C[Map]
 C --> D[Monitor]
 D --> E[Inspect]
```

- Personal work
- Team comparison
- Read-only wall summary
- Monitoring indicators and historical changes

---

## Field normalization

| Website | Mobile | Common value |
| --- | --- | --- |
| Doing | Active | In Progress |
| P1 | Urgent | High |

Explicit mappings; unsupported values remain unknown.

---

## Initial technical proposal

```mermaid
flowchart TD
 U[Authorized user] --> S[SvelteKit / TypeScript]
 S --> G[GitHub GraphQL API]
 S --> D[(PocketBase)]
 C[Scheduled collector] --> G
 C --> N[Normalize and compare]
 N --> D
```

Read-only integration; persistent history.

---

## Storage alternatives

| PocketBase | GitHub Actions snapshots |
| --- | --- |
| Structured records | Versioned files |
| Database filtering | Additional processing |
| Persistent hosting | Scheduled workflows |
| Application access checks | Repository access boundaries |

**Preferred:** PocketBase and scheduled collector.

---

## Background monitoring

```mermaid
flowchart LR
 A[Collect] --> B[Normalize]
 B --> C[Compare]
 C --> D[Store]
```

| Observation | Status |
| --- | --- |
| 10:00 | In Progress |
| 11:00 | Done |

- Independent of browser activity
- Proposed hourly collection
- Configurable stale threshold
- Observed differences, not every edit

---

## Security and access

```mermaid
flowchart TD
 A[GitHub authorization] --> B[Server access checks]
 B --> C[Personal]
 B --> D[Team]
 B --> E[Wall summary]
```

- Server-side credentials
- Application roles never override GitHub permissions
- Deny unauthorized or uncertain access

---

## Semester-2 implementation plan

```mermaid
flowchart TD
 A[API and authentication] --> B[Storage and mapping]
 B --> C[Collection and monitoring]
 C --> D[Dashboards]
 D --> E[Testing and deployment]
```

Mandatory functionality first; optional AI afterward.

---

## Open risks and next steps

| Risk | Planned validation |
| --- | --- |
| GitHub permissions | Authorization and revocation tests |
| API limits | Pagination and collection tests |
| Historical accuracy | Observation comparison tests |
| Data privacy | Access-control tests |
| Hosting reliability | Restart and recovery tests |

Proposed architecture; feasibility to be validated.

---

<!-- 5xl -->
# Thank you

Questions and discussion
