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

Different fields and priorities make cross-project monitoring difficult.

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 12, "rankSpacing": 18, "diagramPadding": 4}}}%%
flowchart LR
 A[Multiple GitHub Projects] --> B[Field mapping] --> D[Unified observatory]
```

---

## Main user journeys and requirements

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 12, "rankSpacing": 18, "diagramPadding": 4}}}%%
flowchart LR
 A[Connect] --> B[Select]
 B --> C[Map]
 C --> D[Monitor]
 D --> E[Inspect]
```

**Views:** Personal · Team · Wall

**Insights:** Monitoring flags and historical changes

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
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 12, "rankSpacing": 18, "diagramPadding": 4}}}%%
flowchart LR
 G[GitHub API] --> C[Collector] --> D[(PocketBase)] --> S[SvelteKit] --> U[Browser]
```

**TypeScript:** server and collector. **GraphQL:** read-only API.

Server also checks GitHub authorization before displaying data.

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
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 12, "rankSpacing": 18, "diagramPadding": 4}}}%%
flowchart LR
 A[Collect] --> B[Normalize]
 B --> C[Compare]
 C --> D[Store]
```

| Observation | Status |
| --- | --- |
| 10:00 | In Progress |
| 11:00 | Done |

Hourly collection without an open browser.

Observed differences, not every edit.

---

## Security and access

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 12, "rankSpacing": 18, "diagramPadding": 4}}}%%
flowchart LR
 A[GitHub permissions] --> B[Server checks] --> C[Permitted views]
```

Personal · Team · Wall

Server-side credentials; deny unauthorized access.

---

## Semester-2 implementation plan

1. API and authentication
2. Storage and field mapping
3. Collection and monitoring
4. Dashboards
5. Testing and deployment

Mandatory functionality first; optional AI afterward.

---

## Open risks and next steps

| Risk | Planned validation |
| --- | --- |
| Permissions and privacy | Access and revocation tests |
| API limits | Pagination tests |
| Historical accuracy | Compare observations |
| Hosting reliability | Restart and recovery |

*Feasibility to be validated next semester.*

---

<!-- 5xl -->
# Thank you

Questions and discussion
