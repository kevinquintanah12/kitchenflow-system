# KitchenFlow — Project Charter

## Overview

**KitchenFlow** streamlines kitchen operations by connecting order intake, prep workflows, and staff coordination into a single system.

## Problem statement

Kitchen teams often juggle multiple tools and informal communication, which leads to missed orders, unclear priorities, and inconsistent execution during peak service.

## Vision

A reliable, easy-to-use platform that gives kitchen staff real-time visibility into what to make, when, and in what order—reducing friction and errors during service.

## Goals

| Goal | Success indicator |
| ---- | ----------------- |
| Centralize order and prep visibility | Staff use one source of truth during service |
| Reduce order errors and delays | Measurable drop in remakes and ticket times |
| Support peak-load operations | System remains responsive under rush volume |

## Scope

### In scope (initial)

- Order display and status workflow for the kitchen
- Role-appropriate views for kitchen staff
- Core backend APIs and a web frontend

### Out of scope (initial)

- Full point-of-sale replacement
- Inventory and procurement automation
- Multi-location enterprise administration

## Stakeholders

| Role | Interest |
| ---- | -------- |
| Kitchen staff | Fast, clear task lists during service |
| Kitchen managers | Oversight, priorities, and reporting |
| Product / engineering | Deliverable milestones and maintainable architecture |

## Constraints and assumptions

- Web-first delivery; mobile-friendly UI is a priority
- Deployment environment and stack choices will be documented in `backend/` and `frontend/` as they are established
- Security and access control follow least-privilege principles

## Success criteria

1. Kitchen staff can see and update order status without leaving the primary workflow screen.
2. Managers can identify bottlenecks during a service period.
3. Documentation (roadmap, epics, issues) stays current as features ship.

## References

- [Roadmap](roadmap.md)
- [Epics](epics.md)
- [Issues](issues.md)
