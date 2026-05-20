# KitchenFlow — Issues

Tracked work items. Prefer linking each issue to an [epic](epics.md) and roadmap [phase](roadmap.md).

## Status legend

| Status | Meaning |
| ------ | ------- |
| `open` | Not started |
| `in_progress` | Actively being worked |
| `blocked` | Waiting on dependency or decision |
| `done` | Completed and verified |

## Issue template

```markdown
### I-XXX: Title

**Epic:** E-XXX  
**Status:** open  
**Priority:** P0 | P1 | P2  
**Description:** What and why.

**Tasks**
- [ ] Task 1
- [ ] Task 2

**Notes:** Optional context, links, or decisions.
```

---

## Open issues

### I-001: Initialize documentation set

**Epic:** E-001  
**Status:** done  
**Priority:** P1  
**Description:** Create project charter, roadmap, epics, and issues templates under `docs/`.

**Tasks**

- [x] Add `project-charter.md`
- [x] Add `roadmap.md`
- [x] Add `epics.md`
- [x] Add `issues.md`

---

### I-002: Scaffold backend application

**Epic:** E-001  
**Status:** open  
**Priority:** P1  
**Description:** Add backend project skeleton, dependencies, and local run instructions in `backend/README.md`.

**Tasks**

- [ ] Choose stack and initialize project
- [ ] Health check endpoint
- [ ] Document environment variables and run commands

---

### I-003: Scaffold frontend application

**Epic:** E-001  
**Status:** open  
**Priority:** P1  
**Description:** Add frontend project skeleton and local dev instructions in `frontend/README.md`.

**Tasks**

- [ ] Choose framework and initialize project
- [ ] Placeholder kitchen board route or page
- [ ] Document install and dev server commands

---

## Backlog

_Add future issues here or move open items from templates above._
