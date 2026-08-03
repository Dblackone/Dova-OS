# Standardization Proposal — Dova-OS

**Date:** 2026-08-03
**Agent:** Claude (Senior Planning and Review Agent)
**Phase:** 2 — Proposed Structure
**Status:** **Awaiting approval from Vollmann, and blocked on a prerequisite.** Nothing beyond this report has been implemented.
**Companion:** `docs/reports/2026-08-03-governance-audit.md`

---

## The Blocker

Every other repository in this effort could be audited against its code. **Dova-OS has none.** It is an empty repository — zero commits, zero branches, zero files.

The template's §1 asks for repository purpose, main product, intended users, development stage, main technologies, dependencies, and limitations. For Dova-OS, **all eight are unknown and none can be inferred**. The name hints at an operating system or platform for the DOVA ecosystem, but building governance on a guess would produce exactly the "conflicting active instructions" template §17 exists to prevent — and would be far harder to unwind than to write correctly once.

**Prerequisite: Vollmann states what Dova-OS is.** See "Pending Decisions" for the minimum set of answers needed to unblock.

This proposal therefore presents **two structures** — one that is safe today regardless of the answer, and one that depends on it.

---

## A. Safe Now — Independent of the Answer

These can proceed on approval without knowing what Dova-OS is, because they are true for any project the repository turns out to hold.

| File | Contents |
|---|---|
| *(initial commit)* | Establish `main` as the default branch. Matches App-clones; avoids inheriting Calculator's `master`. Free to do correctly now, awkward to change later. |
| `README.md` | **Placeholder, explicitly marked as such** — states that purpose is undefined and pending Vollmann's input, links to this proposal. A README that honestly says "not yet defined" is far better than an empty repo or an invented description that later has to be retracted. |
| `AGENTS.md` | Authority hierarchy (Vollmann → Codex → Claude → other agents); §3 Human Authorization Rule; §4 scoped full-permission rules and trigger phrases; §5 "at all costs" interpretation and its limits; §6 approval boundaries; §17 conflict-resolution order; handover expectations; commit-attribution format. **This is stack-independent** — it governs how agents work, not what is built, so it is correct regardless of what Dova-OS becomes. |
| `.gitignore` | Universal entries only (`.DS_Store`, editor directories). Stack-specific entries wait for the stack. |
| `CHANGELOG.md` | Started at the initial commit, with a **Governance** section per template §8. |

**Deliberately deferred:** `CODEX.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `SECURITY.md`, `LICENSE`. Each requires knowledge the repository does not yet have — contribution and security guidance depend entirely on the stack and deployment model, and a license is close to irreversible once published.

## B. Blocked — Depends on the Answer

If Dova-OS turns out to be **the DOVA ecosystem hub** (a platform, OS, or shell coordinating multiple products), it is the **one repository of the three where the template's full structure is genuinely warranted**:

```
docs/{overview,requirements,architecture,decisions,workflows,research,reports,guides,archive}/
governance/{authority,agent-roles,approval-rules,permission-model,task-handover,change-control}.md
planning/{roadmap,backlog,current-priorities,milestones,risks,decisions-needed}.md
tasks/{active,completed,blocked,templates}/
agents/{codex,claude,local-agents,specialist-agents,shared}/
src/ tests/ scripts/ config/ deployment/ integrations/
```

Rationale: a multi-workstream platform coordinated across several agents is exactly the situation the template was written for. Splitting governance into `governance/*.md`, tracking work in `tasks/`, and maintaining `planning/roadmap.md` all pay for themselves at that scale — and none of them pay for themselves in a 4-file calculator.

If instead Dova-OS is a **single focused application**, it should get the same right-sized treatment proposed for App-clones — `AGENTS.md` + `CODEX.md` + `CLAUDE.md`, a real README, and `docs/` growing on demand.

If it is a **placeholder or reserved name** with no near-term plan, then §A alone is the correct and final answer, and the repository should be left documented-but-minimal rather than scaffolded.

**These three outcomes produce very different repositories. Guessing between them is the one thing this proposal will not do.**

## C. Files to Update / Move / Archive / Delete

None in any category. There is nothing to update, move, archive, or delete.

## D. Governance Changes

From **no governance** to the template's model, unmodified in substance — Vollmann as owner and final approving authority, Codex as lead orchestrator, Claude as senior planning and review agent, plus the Human Authorization Rule, scoped full permission, "at all costs" limits, approval boundaries, and conflict-resolution order.

Delivered as a single `AGENTS.md` now, expandable into `governance/` if outcome B-hub is confirmed.

## E. Risks and Consequences

| Risk | Severity | Mitigation |
|---|---|---|
| **Scaffolding the wrong structure before purpose is known** | **High** | The reason §B is blocked. Wrong scaffolding is worse than none: it looks authoritative, agents follow it, and unwinding it means contradicting committed instructions. |
| Repository stays empty and ambiguity persists | **Medium** | §A ships something honest and useful immediately, so the repo is no longer a blank unknown even while §B waits. |
| Placeholder README mistaken for a real description | Low | Marked unambiguously as a placeholder, with the open questions listed inline. |
| Governance written before the product exists goes stale | Low | `AGENTS.md` governs agent authority, not technical practice; it is stack-independent by construction. |
| Choosing `main` conflicts with a later preference | Very low | Trivial to rename while the repository has one commit and no clones. |
| Full template structure creates ~30 mostly-empty directories | Medium *(only under outcome B-hub)* | Even then, create directories as work arrives rather than all at once — template §7: *"Do not create empty folders merely to satisfy the template."* |

## F. Pending Decisions for Vollmann

**Blocking — §B cannot start without these:**

1. **What is Dova-OS?** An operating system, a platform, an application, an agent runtime, a documentation hub, or a reserved name?
2. **What is its role in the DOVA ecosystem?** Is it the hub that App-clones and Calculator sit under, or an unrelated sibling? Nothing in any of the three repositories currently references the others.
3. **Who are its users?** Internal agents, external developers, or end users?
4. **What stack?** This determines `.gitignore`, CI, test tooling, and `CONTRIBUTING.md`.
5. **Is this active work or a placeholder?** If placeholder, §A is the complete answer and §B should be dropped entirely.

**Non-blocking:**

6. **License** — deferred until there is code to license, but flagged now since it is close to irreversible once published.
7. **Governance file count** — single `AGENTS.md` (proposed) or the full `governance/` split?

## G. Proposed Implementation Order

**On approval of §A (safe now):**

1. Initial commit establishing `main`.
2. `AGENTS.md`.
3. Placeholder `README.md` with open questions stated inline.
4. `.gitignore`, `CHANGELOG.md`.

**After Vollmann answers questions 1–5:**

5. Rewrite `README.md` with the real identity per template §1.
6. Size the structure to the answer — full template (hub), right-sized (application), or stop at §A (placeholder).
7. Scaffold the stack, add CI and tests.
8. Validation pass against template §19 Phase 5, recorded as a completion report in `docs/reports/`.

Steps 1–4 are safe under any answer. Steps 5–8 are genuinely blocked, and this proposal recommends against starting them on assumption.
