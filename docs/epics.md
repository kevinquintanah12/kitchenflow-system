# KitchenFlow — Epics

Epics group related work toward roadmap outcomes. Link issues in [issues.md](issues.md) under each epic.

## Epic template

```markdown
### E-XXX: Title

**Roadmap phase:** Phase N  
**Status:** Planned | In progress | Done  
**Goal:** One sentence outcome.

**Acceptance criteria**
- [ ] Criterion 1
- [ ] Criterion 2

**Issues:** #issue-ids or links to issues.md entries
```

---

## E-001: Project foundation

**Roadmap phase:** Phase 0  
**Status:** In progress  
**Goal:** Establish repo structure, docs, and conventions so feature work can start consistently.

**Acceptance criteria**

- [x] `backend/`, `frontend/`, and `docs/` directories exist
- [x] Charter, roadmap, epics, and issues documents exist
- [ ] Backend and frontend scaffolds with README run instructions
- [ ] CI baseline (lint/test) defined

**Issues:** I-001, I-002

---

## E-002: Kitchen order pipeline

**Roadmap phase:** Phase 1  
**Status:** Planned  
**Goal:** Kitchen staff can view and progress orders through a defined status workflow.

**Acceptance criteria**

- [ ] Order persistence and REST (or equivalent) API
- [ ] Status transitions enforced server-side
- [ ] Kitchen board UI lists active tickets with clear status

**Issues:** _(to be added)_

---

## E-003: Access and operations

**Roadmap phase:** Phase 2  
**Status:** Planned  
**Goal:** Secure, observable deployment suitable for pilot use.

**Acceptance criteria**

- [ ] Authenticated sessions with role-based views
- [ ] Health and readiness endpoints
- [ ] Basic operational runbook in docs

**Issues:** _(to be added)_
