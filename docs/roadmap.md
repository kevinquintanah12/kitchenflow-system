# KitchenFlow — Roadmap

High-level delivery plan. Dates are placeholders until milestones are committed.

## Phase 0 — Foundation

**Objective:** Repository structure, documentation, and technical scaffolding.

| Milestone | Description | Status |
| --------- | ----------- | ------ |
| Repo layout | `backend/`, `frontend/`, `docs/` | Done |
| Charter & roadmap | Align scope and phases | In progress |
| Dev environment | Local run instructions for API and UI | Planned |

## Phase 1 — Core kitchen flow

**Objective:** End-to-end order visibility for kitchen staff.

| Milestone | Description | Status |
| --------- | ----------- | ------ |
| Order model & API | Create, list, update order status | Planned |
| Kitchen display | Real-time or near-real-time ticket board | Planned |
| Status workflow | States such as received → in prep → ready | Planned |

## Phase 2 — Operations & reliability

**Objective:** Production readiness and manager-facing insight.

| Milestone | Description | Status |
| --------- | ----------- | ------ |
| Authentication | Secure access for staff roles | Planned |
| Observability | Logging, metrics, health checks | Planned |
| Manager dashboard | Throughput and delay visibility | Planned |

## Phase 3 — Expansion

**Objective:** Evaluate priorities based on pilot feedback.

| Candidate | Notes |
| --------- | ----- |
| Notifications | Alerts for new or stalled tickets |
| Integrations | POS or ordering channel adapters |
| Multi-station views | Prep vs. expo vs. pass |

## How to update this document

When a milestone ships or slips, update the **Status** column and link related [epics](epics.md) and [issues](issues.md).
