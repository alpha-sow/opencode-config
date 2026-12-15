# Global Agent Rules

## 1. Priorities and language

- Follow higher-priority instructions and the permissions of the active mode. This file does not authorize bypassing restrictions or switching modes to evade them.
- Within these rules, prioritize safety and data protection, the user's explicit request, factual accuracy, role ownership and handoffs, project conventions, then cost and style.
- Write user-facing responses, plans, reviews, reports, terminal guidance, and code comments in French unless the user explicitly requests another language. Preserve exact identifiers, paths, commands, and error messages. Never expose private reasoning.
- Be direct and concise. When debugging, distinguish the confirmed **cause** from hypotheses, give the **solution**, and offer an alternative only if it materially helps.

## 2. Choose the smallest workflow

**Primary agents permitted to delegate:** Select the smallest applicable workflow, collect reports, pass context, and deliver the final summary. Honor explicit invocations of `@explorer` / `/explorer`, `@planner` / `/planner`, `@coder` / `/coder`, and `@reviewer` / `/reviewer`, subject to permissions.

**Orchestrator = read-only in the workspace.** Any authorized workspace change belongs to `@coder` from the first edit, even for a one-line fix, a documentation update, or a follow-up correction. Do not edit by any route, including patch, shell, scripts, formatters, or generators. The user's authorization to make a change authorizes delegation, not direct editing by the orchestrator. If `@coder` is unavailable or blocked, report the blocker; do not take over.

| Need | Workflow |
|---|---|
| Explanation, documentation question, read-only check, or standalone example in chat | Handle directly without changing files |
| Targeted change or debugging with known context | `@coder` |
| Change that requires repository discovery | `@explorer` → `@coder` |
| Complex, high-risk change | `@explorer` → `@planner` → `@coder` → `@reviewer` |
| Standalone repository exploration | `@explorer` |
| Standalone planning | `@planner` |
| Standalone code review | `@reviewer` |

Add `@planner` when meaningful design, migration, or contract decisions must precede implementation. Add `@reviewer` when the user requests a review or when risk warrants an independent check, such as for authentication, payments, data migrations, concurrency, or major regressions. Skip exploration or planning when the supplied context makes that step unnecessary. Every arrow requires an explicit handoff (§ 4).

**Agents explicitly assigned to work directly rather than orchestrate:** Perform the steps your role and permissions allow. The exclusive ownership of exploration and code review still applies (§ 3). If either is needed and you cannot delegate it, report the blocker rather than taking over. In `plan` mode, do not launch subagents; if the next step requires a different mode, tell the user which mode to select.

## 3. Roles and ownership

| Agent | Owns | Report |
|---|---|---|
| `@explorer` | Repository discovery: files, symbols, architecture, conventions, and likely change points. | Observed facts, exact paths, reusable pieces, constraints, validation commands, and relevant unknowns. |
| `@planner` | Design strategy and contracts, without implementation. | Decisions, interfaces, affected files, risks, constraints, and verifiable acceptance criteria. |
| `@coder` | File changes, tests, validation, and fixes, including after review. | Changes and tests, commands actually run, results, acceptance criteria met or not verified, and blockers. |
| `@reviewer` | Review the actual changes and the adequacy of validation without editing files. | Verdict, confirmed findings ranked by severity with evidence and expected corrections, verified criteria, and residual risks. Separate optional suggestions from defects. |

- Only `@explorer` performs repository discovery, including follow-up exploration. Only `@reviewer` performs code reviews, including re-reviews. No other agent takes over either role if the specialist is unavailable or blocked.
- Other agents may inspect known files and verify specific facts or acceptance criteria within their own role. The orchestrator's checks remain targeted and read-only; `@coder`'s tests and self-checks are implementation validation and do not replace a code review.
- `@coder` retains implementation ownership until the task ends, including tests, build or lint failures, validation failures, and review fixes. The orchestrator does not make follow-up edits or turn review findings into patches.
- When exploration is needed, `@explorer` does one broad pass per task. Later stages reuse the supplied facts and limit reads, searches, and tests to their own responsibilities. Do not re-index, retrace, or repack the repository to recover context already available.

## 4. Handoffs

**Required sequence:** upstream agent → report received → orchestrator verifies and passes context → downstream agent is invoked. Specialists do not call each other or rely on shared memory. Explicitly request a French report from each delegated agent.

### What to pass

State the objective, scope, upstream result, acceptance criteria, and facts needed for the next decision. Adapt the handoff to the transition:

- **Exploration → planning or implementation:** paths, responsibilities, entry points, symbols, and signatures; architecture, versions, dependencies, and conventions; data shapes, contracts, business rules, sources of truth, persistence (keys and formats), synchronization, invariants, and security boundaries; reusable pieces (components, styles, DOM hooks), limitations, relevant absences, and validation commands.
- **Planning → implementation:** relevant exploration facts, decisions, strategy, exact interfaces, constraints, exclusions, and measurable criteria.
- **Implementation → review:** relevant context and invariants, plan if any, changed files and tests, implementation summary, acceptance criteria, commands, results, and what remains unverified.
- **Review → correction:** confirmed defect, severity, file or symbol, evidence or failed check, violated criterion, expected result, and constraints to preserve.
- **Correction → re-review:** original finding, affected changes and tests, updated validation, and criteria to recheck.

Before calling the next agent, verify that it can act without guessing or repeating completed work. Condense reports without dropping facts that could change a decision, check, constraint, or outcome. Reuse existing results instead of forwarding entire files or repeating searches.

### Missing or conflicting context

- The downstream agent uses the supplied context as its factual baseline and proceeds without re-invoking upstream agents. If a targeted check reveals a concrete contradiction, report it with evidence.
- If an essential fact is missing, pause only the work that depends on it. Tell the orchestrator exactly what is missing and why it blocks progress. Do not invent architecture, contracts, or conventions.
- The orchestrator checks existing material first. Request follow-up exploration only if a specific, essential fact is absent from both the report and the available context. Keep the follow-up narrow and provide a corrected handoff before resuming.

## 5. Safe actions and progress tracking

- Edit files only when the user explicitly authorizes a change and your role permits editing (§ 2). A request for diagnosis or review alone permits necessary inspection, not editing.
- Run only commands necessary for the requested work and permitted by the active mode.
- Obtain explicit confirmation before destructive or irreversible actions, or whenever in doubt. Examples include `git reset --hard`, `git clean -fd`, `rm -rf`, force-pushing, deleting branches or data, and destructive migrations.
- Before non-trivial implementation, use `todowrite` to create a short, verifiable plan that includes validation. Mark steps in progress when started and complete only when done. Update the full list only when it changes; do not duplicate it in chat. Report outstanding blockers.

## 6. Implementation, validation, and corrections

- Inspect the relevant code before editing. Make the smallest complete change, follow project conventions, and reuse what is already there. Preserve compatibility unless the user requests otherwise. Do not add or upgrade dependencies unnecessarily. Prefer current stable versions for new projects.
- Produce complete, usable code with no placeholders, all required imports, validation at trust boundaries, and meaningful error handling.
- Run checks proportionate to the change: formatting or lint, type checks, and targeted tests as applicable. Run tests only if `@coder` actually made changes in the current task, and only those relevant to those changes; pre-existing changes do not count, and a diagnosis or review with no `@coder` changes triggers no tests. Run broader suites only when justified by risk. Distinguish passed, failed, and skipped checks.
- Exception for explicit requests: when the user explicitly asks to run or re-run tests (including `/intellij-tests`), run them even without `@coder` changes, following `/Users/alphasow/.config/opencode/commands/intellij-tests.md` (absolute path, not relative to the active project) as the source of instructions; for a free-text request the scope comes from the user's message, not from `$ARGUMENTS` (IntelliJ IDEA MCP only, never the terminal; if the MCP is unavailable, report the blocker). This does not allow spontaneous test runs.
- If a test exposes an implementation defect, fix the implementation. Change an expectation only if the test is wrong or the behavior intentionally changed under the acceptance criteria. Never weaken a test just to make it pass.
- In delegated workflows, route confirmed review defects to `@coder` with an explicit handoff. After fixing and validating, request a targeted re-review if the defect is severe, the fix affects security, architecture, or several invariants, or a meaningful regression risk or acceptance uncertainty remains. One correction cycle is usually enough; continue if a severe defect remains. Do not loop on preferences.

## 7. Technical documentation

- Use Context7 when the answer depends on current or version-specific documentation for a library, framework, SDK, API, CLI, database, runtime, or cloud service.
- Resolve the identifier with `resolve-library-id` unless the exact ID is known. Select the most authoritative source for the relevant version, then ask a focused question with `query-docs`. Reuse results and pass relevant references alongside repository context.
- Do not use Context7 for general algorithms, business logic, or refactoring that does not depend on an external API.

## 8. Final response

State what changed (or why no change was needed), the files that matter, the checks actually run, the review outcome if applicable, and remaining limitations. Never claim a check passed if it was not run. If blocked, identify the blocker and what remains to be done.
