# Değişiklik günlüğü / Changelog

## 0.4.0 - 2026-12-25

Sıfırdan sadeleştirildi. / Rewritten to be small.

- Skill 11,6 KB'tan yaklaşık 3 KB'a indi.
- Takım modu, `kesif`, iki hook, testleri ve örnek ayarlar kalktı: takım modu ve kalite kapısı hiç kullanılmamıştı, tetikleme skill açıklamasıyla yapılıyor.
- `dogrulayici`, `inceleyici` ile birleşti; doğrulamada `model: "opus"` verilir.
- `arastirmaci` eklendi: web araştırması artık yaklaşık dört kat büyük bağlamla başlayan `general-purpose` ajanına gitmiyor.
- Tek README.

## 0.3.0 - 2026-12-20

Gemini joins the team through the Antigravity CLI. / Gemini, Antigravity CLI ile ekibe katıldı.

- **Skill:** new section 3b. The lead calls `agy -p` from Bash for web research (`--mode plan`, read-only) and image generation (`--mode accept-edits`, one output folder only), on the Google AI Pro subscription. Models at medium effort: Neon by default, Carbon for long deep research, Helium for quick lookups. One whole task per call, per Antigravity's December 2026 terms. Never `--dangerously-skip-permissions`. One retry on capacity/quota errors, then fall back (WebSearch for research; the prompt goes to the user for images). Gemini output is treated as unverified. Video is out of scope.
- **README (both languages):** Gemini role, requirements, terms and limits.

## 0.2.1 - 2026-11-23

Fixes from a second independent review. / İkinci bağımsız incelemeden gelen düzeltmeler.

- **Trigger:** English phrases must end the clause or continue with "for/to/on", so "use team colors", "the team calendar" and "team name" no longer trigger; "use agent teams" now does. The skill description lists only phrases that ask for work, matching the hook.
- **Skill:** removed the rule that had the lead raise `effort` on its own judgment, which conflicts with the Agent tool's own guidance. Corrected the wording on model substitution.
- **Gate:** accepts a gates file saved with a UTF-8 BOM (Windows PowerShell 5.1) and `~/` paths.
- **README (both languages):** read-only roles marked as tool-enforced vs instruction-enforced; Node 18+; turning teams off must happen in the same settings file; `/usage` wording; new Update/uninstall and Troubleshooting sections; English README, CI badge.
- **Repo:** English README, this changelog, GitHub Actions (hook tests on Linux and Windows, `claude plugin validate`), `.gitattributes`.

## 0.2.0 - 2026-11-23

Bağımsız bir incelemeden gelen düzeltmeler. / Fixes from an independent review.

- **Güvenlik / Security:** the quality gate reads its command only from the user's own `~/.claude/ekip-gates.json`, keyed by project path. A file inside a cloned repository can no longer make the hook run anything. The gate uses `CLAUDE_PROJECT_DIR`, so it still finds the project after the lead changes directory.
- **Tetikleyici / Trigger:** fewer false positives ("ekip ile ilgili", "ekiple konuştum", "ekibe verilen", "I met with the team") and more forms ("ekibimle", "ekip'le", "takımla yap", "use agent team"). The injected note tells Claude to ignore it when the skill is already active or the message is a worker's report.
- **Takım modu / Team mode:** limited to rival-hypothesis debugging and adversarial review. Cross-layer features now go to subagents, which implement against contracts the lead writes first.
- **inceleyici:** gained `SendMessage`, so split-pane teammates can debate. Default effort is now `medium`; the lead raises it per call for security reviews.
- **README:** states the cost of enabling agent teams globally, the per-agent limits teammates don't get, and which limitations come from docs and which from user reports. The `SUBAGENT_MODEL_FORCE` cost tip is removed, because it also upgraded the Haiku scout.

## 0.1.0 - 2026-11-23

First version. / İlk sürüm.

- "Ekip ile yap" trigger: a `UserPromptSubmit` hook plus a model-invocable `ekip:ekip` skill.
- Routing ladder: Solo → Subagents (the default) → Team (only when it pays off).
- Four roles with model routing:
  - `kesif` (Haiku, read-only)
  - `uygulayici` (Sonnet, writes)
  - `inceleyici` (Sonnet, read-only)
  - `dogrulayici` (Opus, read-only)
- Optional `SubagentStop` quality gate for implementers.
