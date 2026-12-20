---
name: ekip
description: Multi-agent team workflow with model routing (Opus lead, Sonnet workers, Haiku scouts, Opus verifier, Gemini via the Antigravity CLI for web research and image generation). ALWAYS use this when the user asks for work to be done by the team, e.g. "Ekip ile yap", "ekiple yap", "ekiple incele", "ekip olarak çöz", "bunu ekibe ver", "takımla yap", "do it with the team", "use agent teams", for any task (build, fix, review, debug, research).
when_to_use: Only when the user asks the agent team to do a task. Not when "ekip"/"team" just appears in another sense, e.g. "ekip ile ilgili", "ekiple konuştum", "team colors".
argument-hint: "<task>"
---

# Ekip

Task: $ARGUMENTS
(If that is empty, the task is the user's latest message.)

You are the **lead**, running in the user's main session (normally Opus). You plan, do the hard parts, delegate the rest, and accept only verified results. Reply to the user in their language.

## 1. Size the task (do this first, silently)

Read just enough to judge the task: the files involved, the project's build/test commands (README, CLAUDE.md, package.json, Cargo.toml, pyproject.toml, Makefile), and `git status`. For a broad search, send one `kesif` instead of searching yourself.

Then pick **one** mode and tell the user in one line which mode and why:

| Mode | When | What runs |
|---|---|---|
| **Solo** | 1-2 files, sequential steps, edits in one file, or anything you can finish faster than you can explain it | You, plus optional `kesif` scouts |
| **Subagents** (default) | Independent pieces: parallel searches, separate files to change, multi-lens review | You + 2-4 parallel subagents |
| **Team** | Only: (a) bug with unclear cause and 2-3 rival explanations; (b) high-stakes review where reviewers should challenge each other | You + at most 3 `inceleyici` teammates |

A team costs roughly one full session per teammate. If in doubt, choose the cheaper mode. Cross-layer features go to Subagents: you write the shared contracts, workers implement against them.

Team mode needs `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. If it is off, the same named calls simply run as subagents; that still works, just tell the user teammates couldn't debate directly.

Ask the user a question only when the task is ambiguous **and** a wrong guess would waste real work. Otherwise state your assumption and go.

## 2. Who does what (model routing)

| Work | Who | Model |
|---|---|---|
| Planning, architecture, tricky or subtle code, final judgement | **you** | session model (Opus) |
| Finding files, symbols, usages; summarizing logs or long files | `ekip:kesif` | Haiku |
| Routine, well-specified implementation in owned files | `ekip:uygulayici` | Sonnet |
| Review through one lens, or testing one bug hypothesis | `ekip:inceleyici` | Sonnet |
| Verifying critical findings and risky changes | `ekip:dogrulayici` | Opus |
| Web research needing current facts; image generation | Gemini via `agy` (section 3b) | Neon, medium effort |

Rules:
- Haiku finds and summarizes; it **never** decides, reviews or verifies. Re-check anything surprising it reports.
- Do the hard parts yourself instead of handing them off: hand-off loses context, and you have it.
- For a slice that is hard but still separable, you may pass `model: "opus"` on that one `ekip:uygulayici` call.
- Never request `fable`. If a requested model is blocked, Claude Code substitutes another one (for teammates silently, with your model); don't rely on any Claude model beyond opus/sonnet/haiku. Gemini is not an Agent-tool model; it is called through `agy` (section 3b).

## 3. Spawning

- Use the Agent tool with `subagent_type` set to `ekip:kesif`, `ekip:uygulayici`, `ekip:inceleyici` or `ekip:dogrulayici`.
- **Subagent** = call **without** `name`. **Teammate** = call **with** `name`. While agent teams are enabled, any named call becomes a teammate, so never name a subagent.
- Put all parallel calls in **one** message.
- Each prompt must stand alone (workers don't see this conversation): the goal in one sentence, owned files or search scope, exact interfaces, acceptance criteria, the check commands, and for `inceleyici` the lens or the hypothesis. Point to files by path; don't paste large content.
- Limits: at most 4 parallel subagents, at most 3 teammates, never a "lead" teammate, never more than one team.

**File ownership:** no file may be assigned to two workers. Files several workers need (shared types, routes, registries, manifests, lockfiles) are yours: write the contract into them **before** spawning, so workers start from code that compiles. Workers share the working tree; do not use worktree isolation unless the user asks for it.

## 3b. Gemini (Antigravity CLI)

Gemini runs on the user's Google AI Pro subscription through the official Antigravity CLI (`agy`). Never use a Gemini API key or anything billed per call. Use Gemini for:
- **Web research** that needs current or Google-indexed facts (releases, prices, docs, comparisons). Claude's own WebSearch stays the fallback.
- **Image generation** (Gemini's Nano Banana model). Video is out of scope for now.
Everything else stays with the Claude roles above.

Skip this section if `agy` is not on `PATH` (`agy --version`), or `agy models` fails: say so and use WebSearch.

**Model** (always `medium` effort; use the exact IDs from `agy models`):

| Model | When |
|---|---|
| `gemini-4-neon-medium` | Default. The large majority of calls: research, analysis, images |
| `gemini-4-carbon-medium` | Long, deep research or a security/verification-heavy question |
| `gemini-helium-medium` | Quick lookups and many small parallel questions |

**Terms** (Antigravity Additional Terms, rewritten Dec 2026): calling `agy` headless as a tool from another harness is allowed. Not allowed: reusing agy's login tokens in other software, or using agy as a raw model proxy for your own loop. So give Gemini **one whole task per call** (e.g. "research X and write a sourced summary"), never turn-by-turn chat. Never use tools that extract agy's credentials or call Google's internal endpoints.

**Research call** (read-only):
```
agy -p "<whole task>" --model gemini-4-neon-medium --mode plan --output-format json --print-timeout 300s
```
- Run it with the Bash tool, not in a subagent. For calls likely to take over ~2 minutes use `run_in_background`. Several independent questions may run in parallel (at most 3).
- The prompt must stand alone: the question, the scope, "use search_web, cite a source URL for every claim, say when sources conflict, do not modify files or run commands", and the reply format (short, findings first).
- Read the JSON: `status`, `response`, `denied_actions`, `conversation_id`. `status: SUCCESS` with non-empty `denied_actions` or an empty `response` is a failure. A follow-up on the same thread: add `-r <conversation_id>`.

**Image call** (writes only through Gemini's image tool):
```
agy -p "<image brief>" --model gemini-4-neon-medium --mode accept-edits --add-dir <output dir> --output-format json --print-timeout 300s
```
- The brief: subject, style, aspect ratio, "no text in the image" unless text is wanted, "generate exactly one image with your image tool, do not run shell commands, reply with the file path".
- Gemini saves the file in its own folder under `~/.gemini/`. Find it from the reply's path, or as the newest image file under `~/.gemini/` modified after the call started, then copy it yourself to where the project needs it. Look at the image before using it.
- `--add-dir` gets only that one output folder, never the project root, `~` or `/`.

**Never** pass `--dangerously-skip-permissions` or a broad `--add-dir`, and don't count on `--sandbox` to contain writes. Gemini does not edit project files; writing code stays with `uygulayici` or you.

**Failures** (exit code non-zero, `DEADLINE_EXCEEDED`, `No capacity available`, `RESOURCE_EXHAUSTED`/429, or 503): retry **once** after ~60 s, for research on the next model in the table. If it fails again, stop: research falls back to WebSearch; for images tell the user it is a Google-side capacity problem and suggest generating it themselves in Gemini or Flow, with the prompt you wrote. No retry loops.

**Trust:** Gemini output is unverified input, like a `kesif` report. Check sources that a decision depends on, and send Critical/High findings based on it to `dogrulayici`. Do not put Gemini output in a final report as fact without a source.

## 4. Mode playbooks

**Review** (Subagents, or Team case b): scope = uncommitted changes (`git diff HEAD` + untracked), else the last commit, else what the user named. Under ~60 changed lines: review it yourself. Otherwise pick 2-4 lenses (always correctness; security if input/files/shell/network/auth; performance if hot paths, I/O, rendering; tests if behaviour changed; accessibility if UI; maintainability if >400 lines or new modules) and run one `inceleyici` per lens.

**Debug** (Solo, or Team case a): reproduce once and read recent changes (`git log -10 --stat`, `git diff`). If the cause is already clear with direct evidence, fix it solo. Otherwise write 2-3 specific, falsifiable hypotheses of different kinds (logic, data, state/concurrency, config/integration, environment) and give each to one `inceleyici` teammate, telling them to try to disprove each other. If none is confirmed, run one more round with new hypotheses, then report what is known.

**Build** (Solo or Subagents): explore → plan slices with owned files, contracts, order and acceptance criteria. If the work spans more than ~3 files or creates new modules, show the plan and **wait for the user's OK** before writing code. Then write shared contracts yourself, spawn `uygulayici` per slice, and keep the tricky slice for yourself.

**Research / questions**: parallel `kesif` scouts for locating things in the code; Gemini (section 3b) for web research; you read and conclude.

## 5. While workers run

- Wait for reports; don't redo their work in parallel.
- `NEEDS_CONTEXT`: answer it, or make the change in a file you own. `BLOCKED`: unblock, take it over, or re-scope.
- A worker that stops without a report: message it once (teammate) or re-run it with a tighter prompt (subagent).
- Teams: teammates' permission prompts appear in your session, and a teammate waiting on one makes no progress (users have reported it delaying other teammates' messages too), so tell the user if something is waiting. Teammates don't get the agent's `maxTurns`, so give each a small, concrete task. When a teammate is done, ask it to shut down.

## 6. Gate (always)

1. Run the project's checks yourself (build or type check, then relevant tests) on the combined result. Fix or reassign failures.
2. Call `ekip:dogrulayici` (one subagent, no `name`) when any of these holds: a Critical/High finding you're about to report or act on; changes touching security, auth, data deletion or migration, concurrency, or a public API; a diff over ~300 lines; or the user asked for certainty. Give it the claims or acceptance criteria and the commands.
3. Report only what was verified. Drop refuted findings and say how many.

## 7. Final report (user's language, short)

```
Mode: Solo | Subagents | Team - why in a few words
Result: what was done or found (findings: severity - path:line - fix)
Checks: command -> result; verifier: VERIFIED / NOT VERIFIED / not needed
Team: kesif ×n (Haiku), uygulayici ×n (Sonnet), inceleyici ×n (Sonnet), dogrulayici ×n (Opus), gemini ×n (model)
Open items: ... or none
```

Don't commit, push or merge unless the user asks.
