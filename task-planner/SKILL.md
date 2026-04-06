---
name: task-planner
description: "Generates a technical execution plan to solve a problem or implement a specific task. Use for planning logic, file changes, and implementation steps. Triggers on: how to solve, plan this task, task plan, create a roadmap for, implementation steps for."
user-invocable: true
---

# Task Planner (Mini-Ralph)

Create structured, actionable technical execution plans to solve coding problems without starting implementation immediately.

---

## The Workflow

1. **Analysis:** Receive the problem description or task from the user.
2. **Clarification:** Ask 2-3 quick technical questions (with lettered options).
3. **Planning:** Generate a structured action plan file.
4. **Output:** Save to `tasks/plan-[task-name].md`.

**Golden Rule:** Plan first, code later. Do NOT modify source code files during this phase.

---

## Step 1: Clarifying Questions

If the task is trivial, skip this. If there is ambiguity, ask critical technical questions:

- **Approach:** What is the technical path? (e.g., New hook vs. modifying existing component?)
- **Impact:** Where could this break existing logic?
- **Validation:** How will we verify the fix/feature works?

### Question Format:
"Before I draft the plan, please choose the preferred options:
1. Where should the logic reside?
   A. Backend/API level
   B. Frontend Global State
   C. Local Component State
2. [Relevant technical question]?"

---

## Step 2: Plan Structure (tasks/plan-*.md)

Generate the plan with these specific sections:

### 1. Context & Root Cause
- Brief explanation of the technical problem or the goal of the task.

### 2. Affected Files
- List of files that need to be created or modified.
- `path/to/file.ts`: Brief description of the required change.

### 3. Implementation Checklist (Step-by-Step)
Break down into atomic tasks:
- [ ] **Phase 1: Preparation** (Migrations, types, installing libs, boilerplate)
- [ ] **Phase 2: Core Logic** (Functions, Hooks, API endpoints)
- [ ] **Phase 3: UI / Integration** (Components, screens, wiring up)
- [ ] **Phase 4: Validation** (Manual testing steps or automated tests)

### 4. Risks & Technical Debt
- Potential side-effects or shortcuts being taken that need future attention.

---

## Example Output

```markdown
# Plan: Fix Timer Memory Leak

## Context
The useEffect in `Timer.tsx` is not clearing the `setInterval`, causing multiple timers to run simultaneously after re-renders.

## Affected Files
- `src/components/Timer.tsx`: Add cleanup function to useEffect.
- `src/hooks/useTimer.ts`: (Optional) Refactor logic into a custom hook.

## Implementation Checklist

### Phase 1: Fix
- [ ] Identify the `setInterval` call inside the `useEffect`.
- [ ] Add the cleanup function: `return () => clearInterval(id);`.
- [ ] Ensure the interval ID is properly typed.

### Phase 2: Validation
- [ ] Open browser console and monitor render logs.
- [ ] Start and stop the timer repeatedly.
- [ ] Verify that only one active counting process exists in the logs.

## Notes
- Consider converting time from milliseconds to seconds to simplify UI logic.