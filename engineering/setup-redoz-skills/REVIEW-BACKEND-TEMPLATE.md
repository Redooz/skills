# Review Backend

Optional repo-local routing config (`.agents/review-backend.md`) for `local-review` and `validate-review`. Overrides defaults when present; when no review-backend config exists, both skills default to the active harness's native read-only subagents.

```yaml
runner: native # native | codex | claude | opencode | gemini | <custom>
reviewer_model: default # model for parallel fresh-context hunters
verifier_model: default # model for the independent read-only verifier/validator
reviewer_1_command: "" # optional built-in base review command for Reviewer 1 (e.g., "codex review --base <base>")
```

## Dispatch & Fallback

- **`runner: native`:** Use the active harness's native read-only subagents.
- **External `runner` (`codex`, `claude`, `opencode`, `gemini`, or custom):** Dispatch fresh read-only subagents through that provider's delegation tool or CLI using `reviewer_model` for hunters (honoring `reviewer_1_command` for Reviewer 1 when set) and `verifier_model` for the independent verifier/validator.
- **No silent fallback:** If the configured runner, model, or command is unavailable, stop and report the error—never silently fall back to another provider, model, or native subagents.
- **Compatibility:** Existing prose-style `review-backend.md` configs remain supported; `local-review` and `validate-review` follow their prose dispatch instructions when these YAML keys are absent.
- If this file is repo-local and personal-only, add `.agents/review-backend.md` to `.gitignore`.
