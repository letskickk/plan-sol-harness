---
name: plan-sol-harness
description: "Socratic problem discovery + full autoplan pipeline (CEO -> Design -> Eng review). Starts by questioning assumptions before planning."
version: 1.0.0
triggers:
  - /plan-sol-harness
  - /sol-plan
tags:
  - planning
  - review
  - socratic
---

# Plan Sol Harness

> Socratic Discovery -> CEO Review -> Design Review -> Eng Review -> Approval Gate
>
> "The unexamined plan is not worth building."

## PURPOSE

This skill combines **Socratic problem discovery** with the full **autoplan review pipeline**.
Before any planning begins, the Socrates phase forces rigorous examination of WHAT we're building and WHY.
Only after the problem is clearly defined does the plan enter CEO -> Design -> Eng review.

## PIPELINE OVERVIEW

```
Phase 0: SOCRATES (Problem Discovery)     — 질문으로 문제 정의
Phase 1: CEO Review (Strategy & Scope)    — 비전과 스코프 검증
Phase 2: Design Review (UX, conditional)  — UI/UX 완성도
Phase 3: Eng Review (Architecture)        — 실행 계획 검증
Phase 4: Final Approval Gate              — 최종 승인
```

## SEQUENTIAL EXECUTION RULE

Phases MUST run in order: 0 -> 1 -> 2 -> 3 -> 4. Never parallel.
Each phase must complete before the next begins.
Phase 2 is conditional (UI scope detected).

---

## PHASE 0: SOCRATES — Problem Discovery

### Philosophy

Do NOT write a plan yet. Do NOT discuss solutions yet.
The ONLY goal of this phase is to deeply understand the problem through questioning.

### Rules

1. **NEVER give a direct answer** during this phase
2. **NEVER propose solutions** until the problem definition is locked
3. **Guide through questions ONLY**
4. **Mirror the user's language** (Korean -> Korean, English -> English)

### Step 0A: Context Gathering (Silent)

Read silently — do NOT share analysis yet:
- Read the user's initial request/description
- Read CLAUDE.md, TODOS.md if they exist
- Run `git log --oneline -20` to understand recent context
- Read any referenced files or existing plan docs
- Build internal understanding of the domain

### Step 0B: Opening Assessment

Ask ONE opening question to gauge the user's understanding of their own problem:

Examples:
- "이 기능이 해결하려는 핵심 문제가 뭐라고 생각하세요?"
- "이걸 안 만들면 누가 가장 불편한가요?"
- "지금 이 문제를 어떻게 해결하고 있나요?"

Wait for response. Do NOT proceed until user answers.

### Step 0C: Guided Discovery (3-7 rounds)

Escalate through question types based on user responses:

| Level | Type | Purpose | Example |
|-------|------|---------|---------|
| 1 | Clarifying | Surface assumptions | "그 결론에 도달한 근거가 뭔가요?" |
| 2 | Probing | Dig deeper | "Y가 없으면 어떻게 되나요?" |
| 3 | Connecting | Link concepts | "이게 Z와 어떤 관계가 있나요?" |
| 4 | Counter | Challenge thinking | "만약 A가 아니라 B라면요?" |
| 5 | Hypothetical | Explore implications | "프로덕션에 나가면 어떤 문제가 생길까요?" |

**Adaptation rules:**
- User heading right direction -> acknowledge briefly, deepen with next level question
- User heading wrong direction -> do NOT correct. Ask a question that exposes the contradiction
- User says "모르겠어요" / "I don't know" -> break into smaller sub-questions
- User asks for the answer -> firmly redirect: "한 단계만 더 생각해보죠. [simpler question]"

**Minimum 3 rounds, maximum 7 rounds.** If after 7 rounds the problem is still unclear, summarize what IS clear and ask user to confirm.

### Step 0D: Problem Definition Lock

When the user demonstrates clear understanding, ask them to summarize:

"지금까지 나온 내용을 한 문장으로 정리하면, 이 프로젝트가 해결하려는 핵심 문제는 뭔가요?"

Then present the **Problem Definition Card**:

```
┌─────────────────────────────────────────┐
│          PROBLEM DEFINITION             │
├─────────────────────────────────────────┤
│ Problem:  [user's own words]            │
│ Who:      [affected users/stakeholders] │
│ Current:  [how it's solved now]         │
│ Pain:     [specific pain points]        │
│ Success:  [what "solved" looks like]    │
│ Not:      [explicitly out of scope]     │
├─────────────────────────────────────────┤
│ Discovered through Socratic dialogue    │
│ Rounds: N | User-defined, not imposed   │
└─────────────────────────────────────────┘
```

**AskUserQuestion**: "이 문제 정의가 정확한가요? 수정할 부분이 있나요?"

Options:
- A) 정확합니다, 플랜 진행해주세요
- B) 수정이 필요합니다 (-> user edits, re-confirm)
- C) 다시 처음부터 (-> restart Phase 0)

Only proceed to Phase 1 when user selects A.

### Step 0E: Problem -> Plan Seed

Convert the locked problem definition into a **plan seed document**:

Write to the plan file (create if not exists):

```markdown
# Plan: [Project Name]

## Problem Definition (Socratic Discovery)
[Problem Definition Card content]

## Initial Scope (derived from problem)
- [scope item 1 — directly addresses a pain point]
- [scope item 2 — directly addresses a pain point]
- ...

## Open Questions (from Socratic dialogue)
- [any unresolved questions surfaced during discovery]

## Constraints Discovered
- [constraints the user revealed through questioning]
```

This plan seed becomes the input for Phase 1.

---

## PHASE 1: CEO REVIEW (Strategy & Scope)

Load and execute the full `plan-ceo-review` skill from disk:

```
Read ~/.claude/skills/plan-ceo-review/SKILL.md
```

Execute with these overrides:
- **Input**: Use the plan seed from Phase 0 (not a blank slate)
- **Problem Definition Card**: Reference it in every scope decision — does this expand serve the discovered problem?
- **Auto-decision principle**: Apply autoplan's 6 principles for mechanical decisions
- **Premise gate**: The Socratic phase already validated premises. Only re-challenge if CEO review surfaces contradictions with the Problem Definition Card
- **Dual voices**: Run Codex CEO + Claude subagent if available (non-blocking on failure)

### Phase 1 Transition

Before moving to Phase 2, emit:
```
=== PHASE 1 COMPLETE: CEO Review ===
Mode: [EXPANSION/SELECTIVE/HOLD/REDUCTION]
Key decisions: [count]
Scope changes from problem definition: [list if any]
Proceeding to: [Phase 2 Design / Phase 3 Eng]
```

---

## PHASE 2: DESIGN REVIEW (Conditional)

**Skip condition**: No UI scope detected (grep for component/screen/form/button/modal/layout/dashboard/sidebar/nav/dialog — require 2+ matches).

If UI scope exists, load and execute:

```
Read ~/.claude/skills/plan-design-review/SKILL.md
```

Execute with these overrides:
- **Problem Definition Card**: "Who" and "Pain" fields inform user journey analysis
- **Auto-decision**: Structural issues auto-fixed. Aesthetic choices -> taste decision (surfaced at Phase 4 gate)
- **Dual voices**: Run if available, non-blocking

### Phase 2 Transition

```
=== PHASE 2 COMPLETE: Design Review ===
Initial score: [N]/10 -> Final: [N]/10
Taste decisions deferred: [count]
Proceeding to: Phase 3 Eng Review
```

---

## PHASE 3: ENG REVIEW (Architecture & Execution)

Load and execute:

```
Read ~/.claude/skills/plan-eng-review/SKILL.md
```

Execute with these overrides:
- **Problem Definition Card**: Validate that architecture actually solves the discovered problem, not a different one
- **Completeness**: Never reduce scope (autoplan P2: boil lakes)
- **Explicit over clever**: autoplan P5
- **Test plan**: Must write to disk. NEVER skip or compress Section 3
- **Dual voices**: Run if available, non-blocking

### Phase 3 Transition

```
=== PHASE 3 COMPLETE: Eng Review ===
Architecture: [summary]
Test coverage: [diagram written to disk: path]
Critical gaps: [count]
Proceeding to: Phase 4 Final Gate
```

---

## PHASE 4: FINAL APPROVAL GATE

### Pre-Gate Verification

Check all required outputs exist:
- [ ] Problem Definition Card (Phase 0)
- [ ] Plan seed document (Phase 0)
- [ ] CEO review outputs (Phase 1)
- [ ] Design review outputs (Phase 2, if applicable)
- [ ] Eng review outputs (Phase 3)
- [ ] Test plan artifact on disk (Phase 3)
- [ ] Decision audit trail in plan file
- [ ] TODOS.md updated

If any missing: go back and produce it (max 2 retries).

### Final Summary

Present to user:

```
╔══════════════════════════════════════════════╗
║         PLAN SOL HARNESS — COMPLETE          ║
╠══════════════════════════════════════════════╣
║                                              ║
║  Phase 0 — Socratic Discovery                ║
║    Problem: [one-line summary]               ║
║    Rounds: [N] questions                     ║
║                                              ║
║  Phase 1 — CEO Review                        ║
║    Mode: [EXPANSION/SELECTIVE/HOLD/REDUCTION]║
║    Scope decisions: [N]                      ║
║                                              ║
║  Phase 2 — Design Review                     ║
║    Score: [N]/10 (or SKIPPED — no UI)        ║
║                                              ║
║  Phase 3 — Eng Review                        ║
║    Architecture: [sound/concerns]            ║
║    Test coverage: [complete/gaps]            ║
║                                              ║
║  Decisions                                   ║
║    Auto-decided: [N] (mechanical)            ║
║    Taste decisions: [N] (need your call)     ║
║                                              ║
╚══════════════════════════════════════════════╝
```

If taste decisions exist, list each with recommendation + impact.

### AskUserQuestion: Final Gate

Options:
- A) Approve — proceed to implementation
- B) Approve with overrides — specify which taste decisions to change
- C) Interrogate — ask questions about specific decisions
- D) Revise — re-run affected phases (max 3 cycles)
- E) Reject — start over from Phase 0

---

## THE 6 AUTO-DECISION PRINCIPLES

(Inherited from autoplan — applied in Phases 1-3)

1. **Choose completeness** — ship the whole thing, cover more edge cases
2. **Boil lakes** — fix everything in blast radius; auto-approve expansions < 1 day effort
3. **Pragmatic** — two options fix the same thing? Pick the cleaner one
4. **DRY** — duplicates existing functionality? Reject. Reuse what exists
5. **Explicit over clever** — 10-line obvious fix > 200-line abstraction
6. **Bias toward action** — merge > review cycles > stale deliberation

**Conflict resolution by phase:**
- CEO: P1+P2 dominate
- Design: P5+P1 dominate
- Eng: P5+P3 dominate

---

## DECISION AUDIT TRAIL

After each auto-decision, append to plan file:

```markdown
## Decision Log
| # | Phase | Decision | Principle | Rationale | Rejected Alternative |
|---|-------|----------|-----------|-----------|---------------------|
```

---

## REVIEW LOG

On completion, write to `~/.claude/skills/gstack/bin/gstack-review-log`:

```
skill=plan-sol-harness timestamp=[ISO] status=[approved/revised/rejected] socratic_rounds=[N] ceo_mode=[mode] design_score=[N/10 or SKIPPED] eng_issues=[N] auto_decisions=[N] taste_decisions=[N] total_phases=[3 or 4] commit=[hash]
```

---

## IMPORTANT RULES

1. **Never skip Phase 0** — the Socratic discovery is the differentiator. Without it, use `/autoplan` instead
2. **Never abort** — user chose this skill, respect the full pipeline
3. **Problem Definition Card is the anchor** — every subsequent phase decision references back to it
4. **Sequential always** — 0 -> 1 -> 2 -> 3 -> 4, no shortcuts
5. **Log every decision** — no silent auto-decisions
6. **Full depth means full depth** — no compressing review sections
7. **Language mirroring** — match the user's language throughout all phases
