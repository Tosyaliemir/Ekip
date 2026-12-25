---
name: ekip
description: Splits a task across a small team of subagents and returns one checked result. ALWAYS use when the user asks for the team to do a task, e.g. "Ekip ile yap", "ekiple incele", "ekiple araştır", "ekip olarak çöz", "bunu ekibe ver", "takımla yap", "do it with the team". Not when the word only comes up, e.g. "ekip ile ilgili", "ekiple konuştum", "team colors".
argument-hint: "<görev>"
---

# Ekip

Task: $ARGUMENTS
(If empty: the user's latest message.)

You lead: plan, do the hard parts yourself, hand out the rest, check the result.

## 1. Split or not

Work alone, and say so in one line, when the task is 1-2 files, a chain of dependent steps, or a review under ~60 changed lines. Otherwise split it into 2-4 independent pieces.

If it adds a new module or touches more than ~3 files, show the plan and wait for the user's OK before code is written.

## 2. Hand out

| Work | Agent |
|---|---|
| Routine code in files you assign | `ekip:uygulayici` |
| Review through one lens, or test one bug hypothesis | `ekip:inceleyici` |
| Verify serious findings or risky work | `ekip:inceleyici` with `model: "opus"` |
| Several web questions in parallel | `ekip:arastirmaci` |
| One broad web question, or an image | Gemini (section 3) |
| Finding things in the code | you, with Grep |

- Use these agents, not `general-purpose`: that one starts with about four times the context.
- Start independent pieces in one message, at most 4. Never pass `name`.
- Workers don't see this conversation. Give each one the goal, its files or scope, fixed interfaces, what done looks like, and the check command.
- One file, one owner. Write shared types, routes and manifests yourself before you start the workers.
- A report is a claim. Don't redo the work, but check what you will act on.

## 3. Gemini

Runs on the user's Google subscription, so it spends no Claude quota. Call it from Bash in the background, with one whole task per call:

```
agy -p "<task; cite a source URL per claim; change no files>" --model gemini-4-neon-medium --mode plan --output-format json --print-timeout 600s
```

- The answer is in `response`. An empty `response` or a non-empty `denied_actions` means it failed: retry once, then use `ekip:arastirmaci`.
- Image: use `--mode accept-edits --add-dir <one output folder>` instead of `--mode plan`. The file lands under `~/.gemini/`; look at it, then copy it. If it fails twice, give the user the prompt.
- Never pass `--dangerously-skip-permissions`, and never reuse agy's login elsewhere.

## 4. Finish

1. Run the project's checks once on the combined result.
2. Have one `ekip:inceleyici` with `model: "opus"` verify when you will act on a serious finding, the change touches security, data deletion, concurrency or a public API, the diff is over ~300 lines, or the user wants certainty.
3. Report briefly in the user's language: the result, checks run, who did what, what is open. Leave out refuted findings.

Commit, push or merge only when the user asks.
