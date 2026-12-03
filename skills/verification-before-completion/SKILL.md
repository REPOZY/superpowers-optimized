---
name: verification-before-completion
description: >
  Invoke BEFORE saying "done", "tests pass", "ready to merge", or any
  completion claim. Requires fresh command output as evidence — no
  completion without proof. Also routed by using-superpowers at task end.
---

# Verification Before Completion

Do not claim success without fresh command evidence.

## Gate

Before any completion claim:

1. Identify the command that proves the claim.
2. Run that command now, in full — no truncated invocation, no reading a previous run's output. Scope it per *Scale Verification to the Change* below.
3. Inspect exit code and output.
4. State results exactly as observed.
5. **If the change includes a condition or gate that determines when something applies: explicitly state what it does NOT cover. If the answer reveals a gap that should be covered, fix it before proceeding.**

## Scale Verification to the Change

The gate says run the command that proves the claim. It does not say every edit earns a
full-matrix run. Pick the **narrowest command that could actually catch a break from this
change** — a five-minute suite run after a one-line edit is not rigor, it is a reflex.

| Change | Verify with |
|---|---|
| Comment, docstring, one-line edit | that file's tests, after the contract check below |
| One module, component, or panel | its affected tests, plus the whole-repo typecheck/build |
| Several modules inside one subsystem | the affected tests for those modules, plus the whole-repo typecheck/build |
| A shared type, a public contract, a cross-cutting rule, or two subsystems together | the full suite / matrix |
| Dependency, build config, or CI change | the full suite / matrix |

Rules:

- **Widen on evidence, not pre-emptively.** Run the narrow command first. Widen when something
  connected actually breaks — not because it might. A contract change found by the contract check
  below is evidence.
- **Never imply an unrun suite is green.** Report it as unrun. "Radar suite passes; full core
  suite not run" is honest. "Tests pass" is not.
- **The bottom two rows are not negotiable.** Shared contracts and dependency changes have
  unbounded blast radius — targeted tests are blindest exactly there.
- **A project's own matrix wins.** If the repo's CLAUDE.md defines verification scope, follow it
  over this table.

Scoping the command is not a licence to skip the gate. The narrow command still has to run, and
its real output still has to be read.

### Finding the narrow command

"Narrow" means the tests that could see this change: the tests of the changed files **plus the
tests of the files that use them**. A break in a file that uses what you changed is the failure a
targeted run misses most often, so the narrow command always reaches one step past the diff.

1. **Affected tests.** Prefer a runner that follows imports for you:

   | Runner | Command |
   |---|---|
   | Jest | `npx jest --findRelatedTests <changed files>` — follows imports to every test that depends on them |
   | Vitest | `npx vitest related <changed files> --run` |
   | Nx / Turborepo | `nx affected -t test` / `turbo run test --filter=...[<base>]` |
   | pytest | `pytest <test paths>` or `pytest -k <expr>` |
   | pytest + pytest-testmon, only if the project already uses it | `pytest --testmon` — picks tests by the code each one actually ran, so it also finds tests linked only through DI or events. Do not add it for one task: that is a dependency change |
   | Go | `go test ./path/to/pkg/... ./path/to/dependent/...` |
   | Cargo | `cargo test -p <crate>` |
   | .NET | `dotnet test --filter <expr>` |

   For runners without an import graph (pytest, Go, Cargo, .NET, RSpec…), search for the files that
   import each changed module — its import path or module name, including dotted Python imports —
   and add their tests to the command. Do not use `context-snapshot.json`'s `blast_radius` for this:
   it is computed at session start, covers only earlier commits, and goes stale at the first commit.

2. **Whole-repo static check.** If the project has a typecheck or compile step, run it on the whole
   repo, not just the changed files: `tsc --noEmit`, `mypy` / `pyright`, `cargo check`,
   `go build ./... && go vet ./...`, `dotnet build`. It costs seconds to a minute and catches the
   commonest cross-module break — a renamed or removed export, a changed signature. In an untyped
   codebase this step does not exist, and step 1 carries the weight alone.

3. **Contract check on your own diff.** Did the diff change something *existing* that other code
   uses — an exported signature or type, a return shape, a schema, a config key, an environment
   variable, a CLI flag, an HTTP route? If yes, search for its users and run their tests. If those
   users span more than one module, that is the shared-contract row above: run the full suite
   **now**, not at the end. A newly added name that nothing uses yet is not a contract change.

4. **Coupling that imports don't show.** Some code reaches other code through a string or shared
   data, not an import: event and message names and their payloads, DI tokens and registrations,
   database tables and columns, cache keys, feature flags, file paths other code reads, template
   and translation keys. If the diff changed one of these — or changed what it writes there under
   the same name (different values in a column, a different payload, a new config default) —
   search the whole repo for the literal key, including config, fixtures and SQL, and add the
   tests of the files it finds. This step adds tests to the narrow run; it never escalates to the
   full suite. A key with too many unrelated hits (`status`, `id`) cannot be searched this way:
   skip it and say so. Keys built at runtime (`` `user.${action}` ``) cannot be found by search at
   all — the final full run covers them.

5. **Wiring files.** If the diff touches where runtime coupling is set up — DI container or module
   registration, event-handler registry, migrations, app startup or middleware order, default
   config — run the project's integration or end-to-end tests when it keeps them separate from
   unit tests. If it doesn't, add no extra run: report "wiring changed, integration covered only by
   the final full run".

### Reusing a full run

A full green run at commit X still counts later when `git diff --stat X..HEAD` is empty and
`git status --porcelain` is empty — same tree, same result. (An untracked new file counts as a
change: a test runner may pick it up.) Cite that run (the commit and its result) instead of
repeating it. Any change since X, committed or not, voids it.

## Applies To

- "Tests pass"
- "Bug is fixed"
- "Build succeeds"
- "Ready to merge"
- Any equivalent wording

## Not Acceptable

- "Should pass"
- "Looks good"
- Trusting old outputs
- Trusting subagent reports without verification

## Minimum Evidence Examples

- Tests: command output with zero failures
- Build: successful exit code
- Bugfix: reproduction case now passes
- Requirements: explicit checklist against plan

## Stub Scan (Implementation Tasks)

When verifying completion of any task that created or modified production code, run a stub scan before claiming done:

```bash
grep -rn "TODO\|FIXME\|placeholder\|NotImplementedError\|raise NotImplementedError" <src-dir> \
  --include="*.ts" --include="*.js" --include="*.py" --include="*.go" --include="*.rs" \
  | grep -v -i "test\|spec\|__tests__"
```

Adjust `<src-dir>` and `--include` patterns to the project's language and source structure. If any match falls in a file this task created or modified: the task is not done. Remove the stub or confirm with the user it is intentional before claiming completion.

## Regression Test Verification (Red-Green Cycle)

When verifying a bugfix with a regression test, the test must prove it catches the bug:

```
✅ Write test → Run (PASS) → Revert fix → Run (MUST FAIL) → Restore fix → Run (PASS)
❌ "I've written a regression test" (without red-green verification)
```

A regression test that has never been seen failing proves nothing — it might pass for the wrong reason.

## Agent Delegation Verification

When a subagent reports success, verify independently:

```
✅ Agent reports success → Check VCS diff → Verify changes match task → Report actual state
❌ Trust agent report at face value
```

## Rule

If evidence is missing, report current status as unverified and run the command.

## Self-Consistency Verification

When the verification reasoning is non-trivial (multi-step inference, ambiguous evidence, or configuration changes), apply multi-path reasoning (see `self-consistency-reasoner`) before declaring the verdict:

1. Generate 3 **independent** reasoning paths evaluating: "Does this evidence actually prove the claim?"
2. Each path should approach the evaluation differently: one checks what the evidence proves, one checks what it *doesn't* prove, one considers alternative explanations for the output.
3. Take the majority-vote verdict:
   - **All agree "verified"**: claim is proven.
   - **Majority agrees but minority dissents**: flag what the dissenting path identified — it may reveal a gap in the evidence.
   - **No majority**: evidence is insufficient. Do not claim completion. State what additional evidence is needed.

The paths are written by you in one pass, so they share your assumptions: a dissent is a real signal to act on, while unanimity only means none of your three angles found a gap. It targets the most expensive verification failure — confidently declaring "done" on evidence that doesn't prove what you think it proves — but it narrows that risk; it does not remove it.

## User-Facing Change Verification

When a change alters what a user sees or does in a running program — a UI, a CLI, a tray or desktop app, an extension — passing tests prove the units, not the program. Integration bugs (window events, startup registration, layout at real sizes) pass every unit test and every diff review.

1. Run the real program and exercise the changed path the way a user would: click it, invoke it, resize it, restart it if startup is involved.
2. Capture what proves it: command output, a screenshot, a log line.
3. If you cannot run it (no display, missing credentials, platform you lack), say so in the completion claim: "unit tests pass; not run in the real app." The user then knows exactly what is still unproven.

## Configuration Change Verification

When a change affects provider selection, feature flags, environment variables, or credentials:

Do not claim success based on operation success alone. Verify the **outcome reflects the intended change**.

| Change | Insufficient | Required |
|--------|-------------|----------|
| Switch API/LLM provider | Status 200 | Response contains expected provider or model name |
| Enable feature flag | No errors | Feature behavior is actually active |
| Change environment | Deploy succeeds | Logs or env vars reference the new environment |
| Set credentials | Auth succeeds | Authenticated identity or context is correct |

**Gate:**
1. Identify: what should be *different* after this change?
2. Locate: where is that difference observable? (response field, log line, runtime behavior)
3. Run: a command that shows the observable difference.
4. Verify: output contains the expected difference — not just that the operation completed.
