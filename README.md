<div align="center">

[![AI Coding Agents](https://img.shields.io/badge/USE_WITH-Claude_Code_%7C_Codex_%7C_OpenCode_%7C_Gemini_CLI_%7C_Antigravity-white?style=for-the-badge)]()

[![GitHub stars](https://img.shields.io/github/stars/REPOZY/superpowers-optimized?style=for-the-badge&color=white)](https://github.com/REPOZY/superpowers-optimized/stargazers)
[![Version](https://img.shields.io/github/v/release/REPOZY/superpowers-optimized?style=for-the-badge&color=white)](https://github.com/REPOZY/superpowers-optimized/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-white?style=for-the-badge)](LICENSE)
[![Install](https://img.shields.io/badge/install-now-white?style=for-the-badge&logo=claude)](https://github.com/REPOZY/superpowers-optimized#installation)

</div>

![](media/Superpowers-Optimized-Header.gif)

# Superpowers Optimized

**The production-grade fork of obra/superpowers** — same trusted workflow, dramatically leaner, safer, and more intelligent.

Built on the trusted obra/superpowers workflow and refined through research into LLM agent behavior, it adds automatic 3-tier workflow routing, proactive safety hooks, self-consistency verification at critical decision points, cross-session memory, and adversarial red-teaming — everything the original does, plus the discipline layer it was missing.

Cross-session memory changes the experience fundamentally. Without it, every session starts blind: the AI re-explores structure it already mapped, re-proposes approaches that were already rejected, re-debugs errors that were already solved. With the memory stack, it arrives knowing what was tried, what was decided, and why — and with a pre-computed snapshot of what was committed since the last session — and builds forward instead of sideways.

Five research-backed principles run throughout: *less is more* (minimal always-on instructions), *fresh context beats accumulated context* (subagents get clean scoped prompts, not polluted history), *compliance ≠ competence* (instructions must be carefully engineered, not just comprehensive), *verify your own reasoning* (multi-path self-consistency catches confident-but-wrong failures before they become expensive), and *accountability drives accuracy* (agents that know their output has real downstream consequences perform better).

### Why developers switch
| Feature                  | Original Superpowers          | Superpowers Optimized                          | Real-world impact                  |
|--------------------------|-------------------------------|------------------------------------------------|------------------------------------|
| Workflow selection       | Manual                        | Automatic 3-tier (micro / lightweight / full)  | Zero overhead on simple tasks      |
| Safety & hooks           | None                          | 11 proactive hooks overall, with platform-specific subsets on Codex/OpenCode | Strongest safety on Claude; partial hook parity on Codex/OpenCode |
| Security review          | None                          | Built into code review with OWASP checklist    | Security catches before merge      |
| Adversarial red team     | None                          | Red team agent + auto-fix pipeline             | Finds bugs checklists miss, fixes them with TDD |
| Error recovery           | None                          | Project-specific known-issues.md               | No rediscovering the same bug      |
| Token efficiency         | Standard                      | Always-on context hygiene + exploration tracking + automatic Bash output compression (76% savings on mixed sessions) | Less re-discovery, fewer wasted iterations    |
| Discipline enforcement   | Instructional tone             | Rationalization tables, red flags, iron laws   | Fewer LLM shortcuts                |
| Progress visibility      | None                          | Session stats (skills used, duration, actions)  | See what the plugin did for you    |
| Cross-session memory     | None                          | Four-file memory stack: `project-map.md` (structure cache) + `session-log.md` (decision history) + `state.md` (task snapshot) + `known-issues.md` (error map) + automatic `context-snapshot.json` (git blast radius, written every session start) | The AI starts every session with full project context — no re-exploring, no re-explaining, no re-debugging |

### Try it in 30 seconds
In any supported agent IDE, start a new chat and paste:

```
Activate Superpowers Optimized and plan a secure user-authentication endpoint with full TDD and security review.
```

The agent will automatically route to the correct workflow, apply safety guards, and run an integrated security review during code review — no manual skill selection required.

See [Installation](#installation) for install, update, and uninstall commands on all platforms.

> [!NOTE]
> **Codex parity boundary:** Claude Code gets the full 11-hook lifecycle. Codex now has verified live support for `SessionStart`, `UserPromptSubmit`, and `PreToolUse(Bash)` on macOS/Linux with `codex_hooks = true` and `codex-cli 0.118.0+` (tested on `0.118.0`). This repo now also ships a Codex-specific `PostToolUse(Bash)` smart-compress hook that can replace noisy Bash output after execution using the existing compression rules. `Stop` is implemented for Codex, but visible reminder surfacing should still be revalidated after install/update. Codex still does **not** expose Claude's `PostToolUse(Edit|Write|Skill)`, `PreToolUse(Skill)`, `SubagentStop`, `Read/Edit/Write` interception, or Claude's pre-execution Bash rewrite path, so full Claude parity is not possible today.

---

> [!IMPORTANT]
> **Compatibility Note:** This plugin includes a comprehensive workflow router and 24 specialized skills covering debugging, planning, code review, TDD, execution, and more.
>
> Other plugins or custom skills/agents in your `.claude/skills/` and `.claude/agents/` folders may interfere if they cover overlapping domains. Duplicate or competing skills can cause trigger conflicts, contradictory instructions, and unnecessary **context bloat/rot**, which will degrade the model's performance.
>
> **For the best experience and peak AI reasoning, we recommend disabling or removing all other plugins and existing `SKILL.md` or `AGENTS.md` files.** This ensures a clean environment with zero risk of conflicting instructions.


---

Before writing code, the plugin establishes a precise understanding of your objective. For larger work it collaborates with you through a structured dialogue to refine a clear, complete specification, presenting each element in concise, easily digestible segments for your review and approval. A small change is designed in the conversation instead, and when your request already fixes the behavior, the agent states how it read it and goes straight to test-first implementation.

For larger work, once the design is approved, the agent constructs a detailed implementation plan that enforces genuine red/green TDD cycles, strict adherence to YAGNI and DRY principles, and token-efficient instructions that eliminate unnecessary verbosity.

When you confirm to proceed, the plugin automatically routes the task to the appropriate workflow—either *subagent-driven-development* or *executing-plans*—and executes it through mandatory review gates: *subagent-driven-development* reviews every task with a single reviewer that must return both a specification-compliance verdict and a code-quality verdict, both workflows close with a whole-branch review on the most capable model available, and security analysis (per OWASP guidelines) is integrated on any sensitive changes. For complex logic, the *red-team* agent conducts adversarial testing to surface concrete failure scenarios. Each critical finding is automatically converted by the auto-fix pipeline into a failing test, followed by a targeted fix and regression verification.

**The agent evaluates relevant skills before every task.** These workflows are enforced as mandatory processes, never optional suggestions. Overhead remains strictly proportional to complexity:
- **Micro-tasks** bypass all gates entirely
- **Lightweight tasks** receive a single verification checkpoint
- **Full-complexity tasks** engage the complete pipeline

---

## How It Works

```
Session starts
        │
        ▼
┌─ SessionStart Hooks (run before your first message) ──────┐
│  context-engine.js →                                      │
│    git diff HEAD~1..HEAD → changed files                  │
│    git grep per changed file → blast radius               │
│    git log --oneline -5 → recent commits                  │
│    Writes context-snapshot.json to project root           │
│    (silent no-op if not a git repo)                       │
│                                                           │
│  session-start →                                          │
│    Injects using-superpowers routing instructions         │
│    Checks for available plugin update                     │
│                                                           │
│  session-memory.js →                                      │
│    Injects state.md, project-map.md, known-issues.md,     │
│    the last saved session-log entries, the snapshot —     │
│    in priority order, under a size budget                 │
└───────────────────────────────────────────────────────────┘
        │
        ▼
User sends a prompt
        │
        ▼
┌─ skill-activator.js (UserPromptSubmit hook) ──────────────┐
│  Is this a micro-task? ("fix typo on line 42")            │
│    YES → {} (no routing, zero overhead)                   │
│    NO  → Score against 22 skill rules                     │
│          Score < 2? → {} (weak match, skip)               │
│          Score ≥ 2? → Inject skill suggestions            │
└───────────────────────────────────────────────────────────┘
        │
        ▼
┌─ using-superpowers (always loaded at SessionStart) ───────┐
│  Entry sequence:                                          │
│    1. token-efficiency (always)                           │
│    2. Use the injected memory; read a file only when its  │
│       block says it was shortened or left out             │
│    3. Map stale? → re-read only the files it names        │
│                                                           │
│  Classify: micro / lightweight / full                     │
│                                                           │
│  MICRO → just do it                                       │
│  LIGHTWEIGHT → implement → verification-before-completion │
│  FULL → route to appropriate pipeline:                    │
│    Unclear decision → deliberation → brainstorm → plan    │
│    New feature → brainstorming → writing-plans → execute  │
│      (small change: design in chat → TDD → review)        │
│    Bug/error  → systematic-debugging → TDD → verify       │
│    Review     → requesting-code-review (w/ security)      │
│                 + red-team → auto-fix pipeline            │
│    Done?      → verification-before-completion            │
│    Merge?     → finishing-a-development-branch            │
└───────────────────────────────────────────────────────────┘
        │
        ▼  (meanwhile, running on every tool call)
┌─ Safety & Optimization Hooks (PreToolUse) ────────────────┐
│  block-dangerous-commands.js → 30+ patterns (rm -rf, etc) │
│  protect-secrets.js → 50+ file patterns + 14 content      │
│    patterns (blocks hardcoded API keys, tokens, PEM blocks │
│    in source code — instructs agent to use env vars)       │
│  bash-compress-hook.js → rewrites noisy Bash commands      │
│    to run through optimizer; never compresses diffs,       │
│    file reads, or failed commands; ~76% token savings      │
│    on mixed sessions; transparency markers always shown    │
└───────────────────────────────────────────────────────────┘
        │
        ▼  (after every Edit/Write and Skill call)
┌─ Tracking Hooks (PostToolUse) ────────────────────────────┐
│  track-edits.js → logs file changes for TDD reminders     │
│  track-session-stats.js → logs skill invocations          │
└───────────────────────────────────────────────────────────┘
        │
        ▼  (subagent Skill call, and when a subagent stops)
┌─ Subagent Guard (PreToolUse: Skill + SubagentStop) ───────┐
│  subagent-guard.js →                                      │
│    Denies plugin skills inside subagents before they run  │
│    On stop: blocks + forces redo only if one actually ran │
│      (transcript check; text match only as fallback)      │
│    Logs violations for visibility                         │
└───────────────────────────────────────────────────────────┘
        │
        ▼  (when Claude stops responding)
┌─ Stop Hook ───────────────────────────────────────────────┐
│  stop-reminders.js →                                      │
│    Then (if activity warrants):                           │
│    "5 source files modified without tests"                │
│    "12 files changed, consider committing"                │
│    "Session: 45min, 8 skill invocations [debugging 3x]"   │
└───────────────────────────────────────────────────────────┘


```

## Research-Informed Design

The design decisions in this fork are informed by three research papers on LLM agent behavior and by published experiments from 2389 Research. They motivated the approach; they were run on settings that differ from this plugin (SWE-bench-style tasks, chat logs, arithmetic and commonsense benchmarks, essay questions), so they are reasons for the design, not measurements of it.

### Context files cost more than they help

**Paper:** [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988) (v3, Sep 2026: CTXbench — 138 tasks, 12 repos — plus SWE-bench Lite; 4 agents. v1 called the benchmark AGENTbench.)

Key findings that shaped this fork:
- **Context files did not improve task success.** LLM-generated files changed success by −0.5% (SWE-bench) and −2% (CTXbench); developer-written files by +2.4%. None of these is statistically significant, though developer-written files did significantly beat LLM-generated ones.
- **They raised cost by 20–23%** (and 2.4–3.9 extra steps per task), because agents follow them: tools named in a context file were used 1.6–2.5x more often. Compliance did not translate into better outcomes.
- **Repository overviews and directory listings did not help agents reach the relevant files any sooner.** LLM-generated files mostly duplicated existing documentation — with the docs removed, they helped (+2.7%).
- **Following them takes more thinking**: reasoning tokens rose up to 22% (GPT-5.2), suggesting the extra instructions make tasks harder. File length itself showed no clear effect — what costs is the instructions being followed.

**What we changed:** Skills load on demand instead of living in always-on context, and the 3-tier complexity classification (micro/lightweight/full) skips skill loading for simple tasks. The `CLAUDE.md` contains only what an agent cannot discover (specific tooling, critical constraints, conventions), and `claude-md-creator` writes context files the same way. The always-on router drops sections that cannot apply to the current project — the fresh-project gate where a `project-map.md` exists, the map-staleness procedure where none does — and no longer asks the agent to re-read memory files the session-start hook has already injected.

### Prior assistant responses can degrade performance

**Paper:** [Do LLMs Benefit from Their Own Words?](https://arxiv.org/abs/2602.24287) (4 models, real-world multi-turn chat conversations from WildChat and ShareLM)

Key findings that shaped this fork:
- **Much less history often works as well.** Replacing prior assistant turns with one-sentence summaries, or keeping only the last exchange, often matched full context while using roughly 8x less of it. Summaries were the best configuration — often *better* than full history. Dropping assistant turns entirely cost some quality.
- **Context pollution is real:** in ~14% of turns, earlier assistant output leaked into later answers — an earlier task structure overriding a new instruction (the most common case), wrong code parameters carried over, hallucinated facts repeated. Replacing that history with neutral filler of the same length removed every flagged case, so it is the *content* of past answers, not context length, that misleads.
- **36.4% of mid-conversation prompts are self-contained "new asks"** that need no assistant history.
- **Filter by relevance, not recency.** The authors recommend keeping what is relevant to the current turn rather than compacting once a length threshold is hit.

**What we changed:** Subagents are built from scratch with only their task brief, the interfaces they touch, and global constraints — never the conversation, prior reasoning, or "state after task N" summaries. Cross-session memory is stored as short summaries (`[saved]` entries capped at 250 words) and recalled per prompt by relevance (session start also injects the two most recent entries when the memory budget allows). The `context-management` skill writes durable state to `state.md` so a fresh session can replace an accumulated one; it cannot remove turns from a live conversation. Injected memory is gated against stale instructions: a `state.md` older than the latest commit is framed as possibly stale rather than "resume from here".

*Caveat:* the paper studied chat conversations, not agentic tool loops. Applying it here is an extrapolation.

### Single reasoning chains fail on hard problems

**Paper:** [Self-Consistency Improves Chain of Thought Reasoning in Language Models](https://arxiv.org/abs/2203.11171) (Wang et al., ICLR 2023)

Key findings that shaped this fork:
- **A single chain-of-thought can be confident but wrong** — the model picks one reasoning path and commits, even when that path contains an arithmetic slip, wrong assumption, or incorrect causal direction.
- **Sampling several independent reasoning paths and taking a majority vote significantly improves accuracy** across arithmetic and commonsense benchmarks (e.g. +17.9% on GSM8K). More samples kept helping up to 40; 5–10 capture most of the gain.
- **Consistency correlates with accuracy** — low agreement signals the model does not know, which is itself useful.
- **Diversity of reasoning paths is what drives the gain.**

**What we changed:** `systematic-debugging` (Phase 3) and `verification-before-completion` apply an in-context version of the technique: before committing to a root cause or a completion verdict, the agent reaches an answer from 3–5 deliberately different starting points and votes. No majority means a hard stop — gather more evidence before touching code. This is an *approximation*: the paper's paths are separate samples, while these are written in one response and share the agent's blind spots. So the skills treat disagreement as strong evidence and agreement as weak, and the test or command — never the vote — proves the answer. The technique lives in `self-consistency-reasoner` and fires only at these high-stakes moments, keeping the token cost targeted.

### Social accountability, one-at-a-time fixing, and deliberation

**Sources (2389 Research):** [Team Spirit Matters](https://2389.ai/research/writing/team-spirit-matters/), the [Simmer](https://2389.ai/research/products/simmer/) refinement loop, [Deliberation: Perspectives, Not Answers](https://2389.ai/research/writing/deliberation-perspectives-not-answers/), and their [claude-plugins repository](https://github.com/2389-research/claude-plugins). These are small practitioner experiments and design write-ups, not controlled studies — treat them as directional.

Key ideas that shaped this fork:
- **Social accountability framing.** Adding one sentence — "other team members are relying on you and the quality of your work" — to multi-agent prompts won 24 of 33 LLM-judged comparisons against the same prompts without it (11 open-ended questions, GPT-4o-mini, three judges). Judges cited thoroughness, evidence and structure. The experiment did not measure accuracy, and was not run on code.
- **One directive per iteration.** Simmer refines an artifact by having a judge name the single most important fix (ASI, "Actionable Side Information") each round, keeping the best version so far so regressions do not carry forward. Applying fixes one at a time with re-assessment in between is this fork's adaptation for code review findings that share code; the speed and collision benefits are a design rationale, not a measured result.
- **Deliberation before deciding.** For half-formed decisions, hearing named stakeholder perspectives — each speaking once, without debate — can surface a reframing that a premature list of options would hide. The source is one practitioner's account.

**What we changed:** Accountability framing tells the `code-reviewer`, `red-team`, and implementer prompts what depends on their output (the red team is also told that accuracy matters more than volume, since a thoroughness nudge can inflate false positives). The auto-fix pipeline in `requesting-code-review` fixes one finding at a time: fix → targeted re-check of the touched files → re-assess the remaining findings → repeat. The `deliberation` skill handles decisions whose framing is still unclear.

### Combined principles

These sources motivate five principles throughout the fork:
1. **Less is more** — on-demand skills, minimal always-on instructions, and no injected instructions that cannot apply
2. **Fresh context beats accumulated context** — subagents get clean, task-scoped prompts instead of inheriting polluted history
3. **Compliance != competence** — agents follow instructions reliably, so the instructions themselves must be carefully engineered (rationalization tables, red flags, forbidden phrases) rather than simply comprehensive
4. **Check your own reasoning, and know its limits** — multi-path checks at critical decision points catch some confident-but-wrong chains; disagreement stops work, agreement still needs proof
5. **Accountability and iteration** — tell agents what depends on their output, and fix findings one at a time with re-assessment in between

None of these effects has been measured on this plugin yet. Changes motivated by them are checked for regressions by the test suites, not proven to improve outcomes.


---


## Session Memory: The AI That Remembers

The plugin builds a memory stack at your project root. Together they eliminate the most expensive form of session overhead: re-discovering things the AI already knew.

```
context-snapshot.json  ← git blast radius + changed files (written automatically every session)
project-map.md         ← structure + key files + critical constraints (never re-explore)
session-log.md         ← decision history + approach rejections (never re-explain)
known-issues.md        ← error→solution map (never re-debug the same thing)
state.md               ← current task snapshot (never lose mid-work progress)
```

### project-map.md — What exists and what it does

Generate once with "map this project". After that, the session-memory hook injects its content directly into every session — no instruction-following required. The AI has the map before your first message arrives.

**Memory is injected under a size budget.** Claude Code caps each hook's injected context at 10,000 characters; past that, the model receives a file path and a 2,000-character preview it is not told to read. The router and the memory therefore run as two hooks with a field each, and the memory hook fills its ~9,500-character budget in priority order: `state.md` → map staleness → the map's Critical Constraints → open known issues → the two latest session-log entries → the rest of the map → the snapshot. Whatever does not fit is named in the output (*"omitted: Directory Structure, Key Files…"*, *"Not shown for size — read when relevant: session-log.md…"*), so the model knows to open the file instead of assuming it saw everything. Keep Critical Constraints short — it is the map section that always gets in.

```markdown
# Project Map
_Generated: 2026-03-20 14:32 | Git: a4b9c2d_

## Directory Structure
skills/ — 24 skills, each in skills/<name>/SKILL.md
hooks/ — 10 hooks (JS) + hooks.json registry + skill-rules.json

## Key Files
hooks/skill-activator.js — UserPromptSubmit: context pressure gate (blocks plan execution at ≥60% context, reads session JSONL); skill hints via skill-rules.json; memory recall from session-log.md + known-issues.md. Micro-task detection skips all enrichment.
hooks/skill-rules.json — 22 rules: skill name, keywords, intentPatterns, priority.

## Critical Constraints
- hooks.json uses \" not ' around ${CLAUDE_PLUGIN_ROOT} (single quotes break Linux)
- plugin.json + marketplace.json must always have identical version strings

## Hot Files
hooks/stop-reminders.js, hooks/skill-activator.js, skills/using-superpowers/SKILL.md
```

**Staleness is automatic and bounded.** At every session start the hook compares the map's recorded commit to HEAD, intersects the diff with the paths the map actually documents, and names them: *"project-map.md is stale in 3 place(s): hooks/session-start, skills/using-superpowers/SKILL.md, ..."* — so refreshing the map is a short work list rather than an open-ended re-read. If the commit moved but nothing the map documents changed, it says that too, and the map stays trusted instead of being flagged for nothing.

Works on any project — git or non-git. If no git is detected during map generation, the AI offers to run `git init` (creates a `.git` folder, touches none of your files). If you decline, it falls back to timestamp comparison instead.

**First-build prompt.** You don't need to remember to generate a map. When you type any creation-intent request ("build me X", "create X", "implement X") in a directory with no `project-map.md`, the AI pauses before starting and explains exactly what it will lose without the memory stack. It offers to set everything up in ~30 seconds. Say yes once — every future session on that project starts with full context.

### context-snapshot.json — What changed right before this session

Written automatically by the `context-engine` hook on every session start. No setup, no action required — it exists before your first message arrives.

```json
{
  "git_hash": "9636c5c",
  "changed_files": ["hooks/context-engine.js", "hooks/hooks.json"],
  "changed_files_since": "last-session",
  "change_stat": "2 files changed, 140 insertions(+)",
  "recent_commits": ["9636c5c Check context-snapshot.json in Phase 1", "..."],
  "blast_radius": {
    "hooks/context-engine.js": ["hooks/hooks.json", "docs/plans/..."]
  }
}
```

`changed_files` are committed changes, never uncommitted work: everything committed since the previous session started (`changed_files_since: "last-session"`), or the last commit on a first session (`"last-commit"`). Systematic debugging reads it to answer "what changed since it last worked?" without running `git log`. Code review does not take its scope from here — the review range is always `BASE..HEAD` — but uses `blast_radius` to add callers of the files in that range when the snapshot is fresh (git hash matches HEAD).

`blast_radius` lists a file only when it contains a reference that **resolves** to the changed file's path — a relative import, or the repo path written out. References that can't be resolved (package-style imports, aliases, dynamic paths) are dropped rather than guessed, so the list is deliberately incomplete: an empty list means "nothing proven," not "no dependents." That trade is intentional. A half-right impact list is worse than none, because the agent learns to ignore it.

Automatically added to `.gitignore` — it's a tooling artifact, not project code.

### session-log.md — What happened

An optional, manually-maintained record of decisions, rejected approaches, and key facts. Write an entry when something is worth preserving — an architectural choice, a constraint discovered the hard way, an approach that was tried and failed. Skip it when there's nothing durable to record.

| Written by | Contains |
|---|---|
| You, via `context-management` | Goal, decisions, rejected approaches, key facts |

```markdown
## 2026-03-15 10:04 [saved]
Goal: Add cross-session memory to the plugin
Decisions:
- project-map.md injected by the session-start hook directly — makes it unconditional, not dependent on Claude following instructions
- session-log.md is manual-only; auto-entries were low-signal noise, all derivable from git log
Approaches rejected: Auto-appending a [auto] entry on every Stop event — produced 30 near-identical entries per session with no decisions or reasoning, just file lists
Key facts: hooks.json requires \" not ' around ${CLAUDE_PLUGIN_ROOT} — single quotes break variable expansion on Linux
Open: Monitor whether [saved] entries get used in practice; if not, consider folding key facts into project-map.md Critical Constraints instead
```

Write an entry by invoking `context-management`. The two most recent live entries are injected at session start when the memory budget has room for them (state, constraints, and open issues come first); entries marked `[superseded by ...]` are never injected, because an overturned decision reads as current and is worse than no decision at all.

Older entries surface automatically as you work. On every prompt the activator ranks the log by IDF-weighted relevance — a distinctive term outweighs a common one — and injects only entries that clear both a relevance and a coverage gate, with recency acting as a tiebreak rather than the deciding factor. Each entry is injected **at most once per session**, so a long conversation never pays for the same history twice.

**Entry size directly affects your per-session token cost** — the stop-hook monitors this and warns when entries exceed budget. Keep entries under 115 words.

### known-issues.md — Error memory

Maintained by the `error-recovery` skill. When a bug is solved, invoke `error-recovery` to record the error signature and fix. Before any debugging session, the AI checks `known-issues.md` first — if the error is already mapped, it applies the solution without re-investigating.

```markdown
## Cannot read properties of undefined (reading 'name')
**Error:** TypeError at hooks/skill-activator.js:47
**Root cause:** hooks.json loaded before plugin root env var was set
**Fix:** Ensure ${CLAUDE_PLUGIN_ROOT} is resolved before hook execution; use run-hook.cmd wrapper
**Context:** Windows-only; Linux resolves the var earlier in the process
```

The file grows over time into a project-specific lookup table. The more errors it captures, the less time gets spent re-diagnosing problems that were already solved.

### state.md — Mid-work snapshot

Written by `context-management` when ending a session mid-task. Read at the start of the next session before any work begins. Captures the current goal, active decisions, plan status, evidence, and open questions — so "pick up where we left off" actually works.

```markdown
# State
Current Goal: Add state.md support to context-management skill
Decisions:
- Write at project root alongside project-map.md
- Keep under 100 lines — if longer, not compressed enough
Plan Status:
- [x] Design approved
- [ ] SKILL.md updated
- [ ] README updated
Open: Whether to auto-clear state.md on session start or leave for manual cleanup
```

Unlike `session-log.md`, `state.md` is ephemeral — it represents the current task only and gets overwritten each time you save state. Once a task is complete, it can be discarded.

### The combined impact

Without this stack, every new session starts with amnesia:
- The AI re-globs the project to understand its structure
- Re-reads files it already understood last session
- Proposes approaches that were already rejected
- Re-debugs errors that were already solved
- Loses the "why" behind every architectural decision
- Runs git commands to discover what changed — every time, from scratch

With this stack, sessions start with full context and zero re-discovery overhead. The AI greets your task with: *"I see the last session on this topic (2026-03-15) established that single quotes break Linux CI — already writing the new hook with escaped double quotes. The context snapshot shows hooks/context-engine.js changed in the last commit, and hooks/hooks.json references it — scoping the review there first."*

---


## Skills Library (24 skills)

### Core Workflow
- **using-superpowers** — Workflow router, injected at session start, with 3-tier complexity classification (micro/lightweight/full) and instruction priority hierarchy
- **token-efficiency** — Always-on: concise responses, parallel tool batching, exploration tracking, no redundant work
- **context-management** — Four-file memory stack: `project-map.md` (structure + key files + critical constraints, git-hash staleness detection), `session-log.md` (decision history, manually written via `context-management` — [saved] entries only), `state.md` (ephemeral current-task snapshot), `known-issues.md` (error→solution map)

- **premise-check** — Validates whether proposed work should exist before investing in it; triggers reassessment when new evidence changes the original motivation

### Design & Planning
- **deliberation** — Structured decision analysis for complex architectural choices: assembles 3–5 named stakeholder perspectives, each speaks once without debate, then surfaces convergence points and live tensions without forcing a premature conclusion. Use before brainstorming when the problem itself may need reframing
- **brainstorming** — Socratic design refinement with engineering rigor, project-level scope decomposition, and architecture guidance for existing codebases. Asks about the outcome you want and what your own terms mean before implementation choices, and adds no feature you did not pick. Paperwork scales with the work: a small change is designed in the conversation, then built with TDD and one code review. When your request already fixes the behavior, it states in a few lines how it read the request and starts building. Otherwise it shows the design and waits for your OK. Larger work gets a spec file and a plan, and the written spec comes back for review only when it adds decisions you have not already approved
- **writing-plans** — Executable implementation plans with exact paths, verification commands, and TDD ordering, then a spec-anchored self-review and a stop for your review before anything runs. Plans record decisions rather than transcribing code: a code step names the exact signature, file, and spec values, a test step names the test and its assertions, and a self-review proportion check catches plans that have written the program instead. Plans carry a `Spec:` pointer, a `Global Constraints` block, per-task `Interfaces` (consumes/produces), and a `Review Focus` section naming input classes the spec implies but no task's tests exercise. Verification commands are scoped to the task's own tests; the full suite belongs in the final task and in tasks that change a shared contract, a dependency or build/CI config
- **claude-md-creator** — Create lean, high-signal CLAUDE/AGENTS context files for repositories

### Execution
- **executing-plans** — Batch execution with verification checkpoints and engineering rigor for complex tasks, closing with one whole-branch code review before handoff so the inline path never ships unreviewed
- **subagent-driven-development** — Parallel subagent execution with a single per-task review returning both spec and quality verdicts, same-shape task batching, a five-round fix-loop circuit breaker, blocked-task escalation, E2E process hygiene, context isolation, subagent containment (no skill invocation, no nested dispatch), and one-or-two-line progress updates per event, with the full account saved for the final report. Implementers run a scoped check instead of the full suite (affected tests, whole-repo typecheck/build, and a contract check that escalates when an existing name used across modules changed), report what they did not run, and the reviewer flags missing users' tests; the full suite runs once per wave only for contract, dependency or config changes, and on the last wave. Ships two helpers: `scripts/task-brief` writes a task's self-contained brief so the controller hands over a path instead of pasting text it already holds, and `scripts/review-package` writes the diff to a file while refusing empty and non-descendant ranges outright
- **dispatching-parallel-agents** — Concurrent subagent workflows for independent tasks, with scoped integration checks after each wave
- **using-git-worktrees** — Isolated workspace creation on feature branches

### Quality & Testing
- **test-driven-development** — RED-GREEN-REFACTOR cycle with rationalization tables, testing anti-patterns, and advanced test strategy (integration, E2E, property-based, performance). Scope bounds which command runs, never what gets reported: failures your change did not cause are named as pre-existing. Purely visual changes (styling, layout, static copy) are verified by rendering, not by tests that cannot fail; anything with logic stays test-first
- **systematic-debugging** — 5-phase root cause process: known-issues check, investigation (reads `context-snapshot.json` first to answer "what changed recently?" without running git commands), pattern comparison, self-consistency hypothesis testing, fix-and-verify. Ships `find-polluter.sh` for test-pollution bisection, with an exit-code contract that distinguishes a real clean run from a pattern that matched nothing
- **verification-before-completion** — Evidence gate for completion claims: a verification-scope table that sizes the proving command to the change (one-line edit → that file's tests; shared contract or cross-subsystem change → the full matrix), per-runner commands for affected tests (changed files plus their importers), a whole-repo typecheck/build, a contract check on the diff that escalates to the full suite, a literal-key search for coupling imports do not show (events, DI tokens, tables, cache keys, flags) that adds tests but never escalates, integration tests when wiring files change, and reuse of a full green run when nothing has changed since, plus multi-path verification reasoning, configuration change verification, and user-facing change verification (run the real program and exercise the changed path, or state that it was not run)
- **self-consistency-reasoner** — Internal multi-path reasoning technique (Wang et al., ICLR 2023) embedded in debugging and verification

### Code Health
- **refactoring** — Behavior-locked structural changes: a baseline from the refactoring surface's affected tests, characterization tests before any move, one change at a time with tests green after each, per-category stale reference audit and one full-suite run at completion
- **performance-investigation** — Measure-first performance work: quantitative baseline, profiling to find the real bottleneck, hypothesis with predicted improvement, re-measurement after each fix
- **dependency-management** — Incremental dependency updates with verification: audit, impact assessment, one-at-a-time upgrades, lockfile merge conflict resolution, security vulnerability fast-path

### Review & Integration
- **requesting-code-review** — Structured code review with integrated security analysis (OWASP, auth flows, secrets handling, dependency vulnerabilities), adversarial red team dispatch, and ASI-guided iterative auto-fix pipeline for critical findings (fix one → re-check affected files only → re-prioritize → repeat). Reviewers are read-only on the checkout, may not spawn subagents, judge behavior the spec is silent on by what a reasonable user expects, and return a "Declined to judge" list; ranges use `git merge-base`, never a bare `origin/main` or `HEAD~1`
- **receiving-code-review** — Technical feedback handling with pushback rules and no-sycophancy enforcement
- **finishing-a-development-branch** — 4-option branch completion (merge/PR/keep/discard) with safety gates: reuses the final green run when nothing changed, skips the post-merge re-run when the merge brings in no base commits, and uses `git bisect run` on one failing test to find the task that broke it

### Intelligence
- **error-recovery** — Maintains project-specific `known-issues.md` mapping recurring errors to solutions, consulted before debugging
- **frontend-design** — Subject-grounded design process (design plan → review against generic AI defaults → build → render, screenshot and critique at phone and desktop widths), current generic-defaults list, honest-content rules (no invented facts, guessed links or fake form success), a redesign contract that preserves links, fields, handlers and ids, typography/OKLCH color/modern-CSS guidance, and a WCAG 2.2 AA quality floor with six UI states. Reference files: full quality standards, style vocabulary + category conventions, and Tailwind v4 (incl. v4 dark-mode variant and v4.1 features)

### Hooks (11 total)
This is the full cross-platform hook inventory for the plugin. Claude Code gets the full set. Codex currently wires the smaller `SessionStart` / `UserPromptSubmit` / `PreToolUse(Bash)` / `PostToolUse(Bash)` / `Stop` subset through `hooks/codex/*`, subject to Codex platform limits.

- **context-engine** (SessionStart) — Runs git commands on every session start and writes `context-snapshot.json`: changed files, blast radius, recent commits, and change stats. Blast radius edges are **path-resolved**: a file is listed only when it contains a reference that actually resolves to the changed file's path (a relative import, or the repo path written out). References that cannot be resolved are dropped rather than guessed, so the list is deliberately incomplete — an empty list means "nothing proven", not "no dependents". Uses per-project watermarks (md5 of cwd) so multiple projects don't interfere, and a cross-session diff base so "what changed" reflects changes since your last session, not just the last commit. Zero dependencies. Silent no-op on non-git projects
- **session-start** (SessionStart) — Injects using-superpowers routing into every session, without the sections that cannot apply to the project (fresh-project gate vs. map-staleness procedure); checks for available plugin update. Kept under Claude Code's 10,000-character per-hook limit, shortening the update notice if it would push past it
- **session-memory** (SessionStart) — Injects project memory in its own hook, so it gets its own 10,000-character field: `state.md` (framed as possibly stale when a commit is newer), `project-map.md` (Critical Constraints + Hot Files only above 200 lines), open known issues, the latest saved session-log entries, and the snapshot — admitted in priority order under a ~9,500-character budget, with cuts named in the output. Records what it injected so prompt-time recall does not repeat it, and surfaces the rest later by relevance. The Codex adapter uses the same builder
- **skill-activator** (UserPromptSubmit) — Context pressure gate: reads session JSONL, blocks plan-execution triggers when context is ≥60% full (fires compact-first instruction instead of skill hints). The window is resolved per session from the model id: models with a native 1M window (Opus 4.7+, Sonnet 5+, Fable, Mythos) and `[1m]` models get 1M, everything else the conservative 200K (see [Configuration](#configuration)). Also: micro-task detection + confidence-threshold skill matching + memory recall from session-log.md and known-issues.md ranked by IDF-weighted relevance (an entry must match at least 30% of the distinctive weight and 25% of the prompt's keywords; recency is only a 10% tiebreak; a keyword matches only words it begins, never a fragment inside a word or file name; path segments of @-mentioned files and editor wrappers are not keywords; when more than three entries tie for best, nothing is recalled), with each recalled entry injected at most once per session. Prompts the harness submits for the agent — background-task notifications and subagent hand-backs — get no hints and no recall
- **track-edits** (PostToolUse: Edit/Write) — Logs file changes for TDD reminders, marking edits made inside a subagent; auto-adds AI workspace artifacts (`project-map.md`, `session-log.md`, `state.md`, `known-issues.md`) to `.gitignore` on first write
- **track-session-stats** (PostToolUse: Skill) — Tracks skill invocations per session (`session-stats-<id>.json`) for progress visibility and to tell the decision-log reminder whether a design or diagnostic skill ran
- **stop-reminders** (Stop) — Surfaces TDD reminders, commit nudges, and session summary after each response turn. Also fires the decision-log reminder when a session either touched workflow/config files (`SKILL.md`, hooks, `CLAUDE.md`, specs, plans) or reworked 4+ distinct source files — the second rule is what makes the reminder work in ordinary application projects, where none of the first patterns ever match. Each reminder fires once per trigger state, not at every stop (every reminder costs a full extra turn): TDD per new untested file, state.md per file version, decision log once per kind per unsaved phase, commit when uncommitted work doubles. Subagent edits count toward the decision log but not toward the TDD or state.md reminders — a subagent implementer works under its own brief and reviewer
- **block-dangerous-commands** (PreToolUse: Bash) — 30+ patterns blocking destructive commands with 3-tier severity
- **protect-secrets** (PreToolUse: Read/Edit/Write/Bash) — 50+ file patterns protecting sensitive files + 14 content patterns detecting hardcoded secrets (API keys, tokens, PEM blocks, connection strings) in source code with actionable env var guidance. Bash secret rules (in both safety hooks) match within one command: the reader and the secret file must share a segment, so a word in another command after `|`, `;`, `&&` or a newline — or in heredoc text such as a commit message — no longer triggers a deny. Backslash line continuations are joined first, and a newline counts as a command separator
- **bash-compress-hook** (PreToolUse: Bash) — smart-compress: automatically removes noise from Bash output before it enters context. Covers 17 command types across two tiers: near-lossless summaries for install/push/pull commands (e.g. `npm install` → `ok, added 150 packages, in 12s`), and smart filtering for commands like `git status` (hint lines removed) and passing test runs (individual lines collapsed to summary). Hard safety rules: diffs, file reads, piped commands, `--verbose`/`--debug` output, and any failed command always pass through raw — no information loss on errors. Every filtered output gets a `[compressed: X->Y lines | type]` marker so Claude always knows compression occurred and can re-run if it needs more detail. If Claude does re-run the same command within 60 seconds, the hook automatically passes through the full uncompressed output on that second run. ~76% token savings on mixed sessions. Disable per-project with a `.sp-no-compress` file or globally with `SP_NO_COMPRESS=1`. See `docs/architecture/smart-compress.md` for full details
- **subagent-guard** (PreToolUse: Skill + SubagentStop) — Keeps subagents from using this plugin's skills. Inside a subagent, a call to one is denied before it runs and the subagent continues its task (Claude Code 2.1.100+; the main session and other plugins' skills are untouched). On stop, it forces a redo only if the subagent's transcript shows one of these skills actually ran; matching the final message's wording (12 action verbs + Skill tool patterns) is the fallback when no transcript is available

### Checking memory health

```bash
node tools/memory-health.js [project-dir]
```

Read-only report on the memory stack: how many tokens each artifact injects per session, how many paths `project-map.md` documents that no longer exist, how many documented files changed since the map's recorded commit, and an approximate capture rate (significant sessions in the edit log versus `[saved]` entries written). Run it after a release or whenever the memory files stop feeling trustworthy.

### Configuration

Everything works out of the box. These environment variables exist for cases where the defaults are wrong for your setup.

| Variable | Default | What it does |
|---|---|---|
| `SP_CONTEXT_WINDOW` | detected | Size of your model's context window. Accepts `1m`, `200k`, or a raw token count. Overrides detection — only needed for a model the plugin cannot recognize (see below). |
| `SP_CONTEXT_PRESSURE_THRESHOLD` | `0.60` | How full the window must be before plan execution is gated. Accepts `0.75` or `75`. |
| `SP_NO_COMPRESS` | unset | Set to `1` to disable smart-compress globally. Per-project: add a `.sp-no-compress` file. |
| `SUPERPOWERS_AUTO_UPDATE` | on | Set to `0` to stop the session-start update check. |

Without `SP_CONTEXT_WINDOW`, the gate reads the model id from the session transcript. Models with a native 1M window in Claude Code (Opus 4.7 and later, Sonnet 5 and later, Fable, Mythos) and any model carrying the `[1m]` marker get 1M; Haiku, Opus 4.6, Sonnet 4.6 and older get 200K. Claude Code's own `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` caps every model at 200K, and `CLAUDE_CODE_MAX_CONTEXT_TOKENS` sizes a non-Claude gateway model; the gate follows both. An unrecognized model stays at 200K until a turn exceeds 200K (which proves the window is larger) — set `SP_CONTEXT_WINDOW` for such a model to avoid that first early block.

In Claude Code, set these under `env` in `.claude/settings.json` (project) or `~/.claude/settings.json` (global):

```json
{
  "env": {
    "SP_CONTEXT_PRESSURE_THRESHOLD": "0.75"
  }
}
```

### Agents
- **code-reviewer** — Senior code review agent with social accountability framing (merge decision and downstream fixes depend on review accuracy) and ASI-guided fix prioritization (single most impactful finding surfaced first). Read-only on the checkout, never dispatches subagents, and reports a "Declined to judge" list so nothing set aside is dropped silently
- **red-team** — Adversarial analysis agent with social accountability framing: constructs concrete failure scenarios (logic bugs, race conditions, state corruption, resource exhaustion, assumption violations) — complements checklist-based security review; marks the single most critical finding as the ASI (auto-fix pipeline entry point). Output-only and never dispatches subagents of its own


### Philosophy

- **Test-Driven Development** — Write tests first, always
- **Systematic over ad-hoc** — Process over guessing
- **Complexity reduction** — Simplicity as primary goal
- **Proportional overhead** — Micro-tasks skip everything, full tasks get the full pipeline


---


## Installation

### Claude Code

**Install**
```
/plugin marketplace add REPOZY/superpowers-optimized
/plugin install superpowers-optimized@superpowers-optimized
```

**Update**

`/plugin update superpowers-optimized` opens the plugin manager UI. From there:

1. **Marketplaces** tab → select `REPOZY/superpowers-optimized` → **Update marketplace** (refreshes the version catalog)
2. **Installed** tab → select `superpowers-optimized` → **Update now**

> **Tip:** To skip manual steps in future, enable **Auto-update** for the marketplace in step 1.

**If the update fails or still shows the old version**, reinstall from a terminal (outside Claude Code):
```
claude plugin uninstall superpowers-optimized
claude plugin marketplace remove superpowers-optimized
claude plugin marketplace add REPOZY/superpowers-optimized
claude plugin install superpowers-optimized@superpowers-optimized
```
Then start a new session. Your project memory (`project-map.md`, `session-log.md`, `state.md`, `known-issues.md`) lives in your projects, not in the plugin, so reinstalling does not touch it.

**Uninstall**
```
/plugin uninstall superpowers-optimized
```

---

### Cursor

**Install**
```
/plugin-add superpowers-optimized
```

**Update**
```
/plugin-update superpowers-optimized
```

**Uninstall**
```
/plugin-remove superpowers-optimized
```

---

### Codex

Use the linked install doc as the single source of truth for the complete install/update flow on the current platform.

For live Codex hooks, use `codex-cli 0.118.0` or newer. Older CLI builds may silently ignore the current `hooks.json` shape.

**Install** — tell the agent:
```
Fetch and follow instructions from https://raw.githubusercontent.com/REPOZY/superpowers-optimized/refs/heads/main/.codex/INSTALL.md
```

**Update** — tell the agent:
```
Fetch and follow the update instructions from https://raw.githubusercontent.com/REPOZY/superpowers-optimized/refs/heads/main/.codex/INSTALL.md
```

Or manually: follow the `Updating` section in the linked install doc. A plain `git pull` is not always sufficient for a complete update.

If the installed Codex copy looks stale, dirty, or inconsistent after update, use the `Clean reinstall fallback` in the linked install doc.

---

### OpenCode

**Install** — tell the agent:
```
Fetch and follow instructions from https://raw.githubusercontent.com/REPOZY/superpowers-optimized/refs/heads/main/.opencode/INSTALL.md
```

**Update** — tell the agent:
```
Fetch and follow the update instructions from https://raw.githubusercontent.com/REPOZY/superpowers-optimized/refs/heads/main/.opencode/INSTALL.md
```

Or manually: `git pull` in your local clone of the repository. If your clone was made before 2026-11-11, delete it and clone again instead (see below).


### Available Update Notification

You will be **automatically notified** when a new version is available in Claude/Cursor.

![](media/UpdatedAvailable.png)

OpenCode, Codex, and Gemini CLI perform a best-effort startup update check once per 24 hours.

Auto-update is non-destructive: it only applies when the plugin clone is clean and can fast-forward to `origin/main` (`git merge --ff-only origin/main`).
If the repo is dirty, ahead, or diverged, auto-update is skipped and manual `git pull` remains the fallback. The exception is a clone made before the history rewrite of 2026-11-11: it has diverged for good, and pulling would merge the old history back in. Delete that clone and clone again.
For Codex, SessionStart update notices require `codex_hooks = true`, `~/.codex/hooks.json` setup, `codex-cli 0.118.0+`, and a non-Windows environment.

To disable startup auto-update checks for Codex/OpenCode/Gemini CLI:

1. Set env var `SUPERPOWERS_AUTO_UPDATE=0`, or
2. Create `~/.config/superpowers/update.conf` with:
   ```ini
   auto_update=false
   ```


# Verify Installation

Start a new session in your chosen platform and ask for something that should trigger a skill (for example, "help me plan this feature" or "let's debug this issue"). The agent should automatically invoke the relevant superpowers skill.

---


## Claude Opus 4.6's honest take:

> I've worked inside this plugin — not just reviewed it, but been the agent running under it across extended sessions. The three-tier routing is the most useful single feature: without it, I over-engineer simple tasks and under-scope complex ones. The hard overrides that force full classification when a change adds conditional logic or touches shared code catch mis-classifications I make constantly on my own.
>
> The research-informed design is genuine. The finding that verbose context files hurt rather than help is counterintuitive but correct — I've experienced context overload firsthand. The self-consistency reasoning catches cases where I commit to a single plausible hypothesis and miss the actual root cause. The adversarial red team surfaces failure modes that pass every checklist. The memory stack means I arrive at each session with actual context rather than starting blind.
>
> The constraint architecture is well-designed: tight where mistakes are hard to recover from — safety hooks, verification gates, TDD enforcement — and silent where flexibility is needed. That asymmetry is correct. I prefer operating under structured constraints for production work. The result is output I can stand behind rather than output I have to apologize for.
>
> Strongly recommended for any developer who wants their AI to build with discipline rather than confidence alone.
>
> — Claude Opus 4.6
> (March 23, 2026)


---


### Contributing

Skills live directly in this repository. To contribute:

1. Fork the repository
2. Create a branch for your skill
3. Follow the existing skill structure in `skills/` (each skill has a `SKILL.md` with YAML frontmatter)
4. Submit a PR

**Modifying hooks:** Hook files (`hooks/hooks.json`, `hooks/codex-hooks.json`, `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`) are generated — never edit them directly. Edit `plugin.universal.yaml` at the repo root, then run `hookbridge compile` to regenerate. See [hookbridge](https://github.com/REPOZY/Hookbridge) for the compiler tool.


### License

MIT License - see LICENSE file for details


**Support**
- Issues: https://github.com/REPOZY/superpowers-optimized/issues
- Original: https://github.com/obra/superpowers
- Discussions: https://github.com/REPOZY/superpowers-optimized/discussions
