# Byakko - Diagnosis & Analysis Skills

Byakko is a diagnostic skill module. It does not control your AI.
Use this file as the entry point.

## Entry rules

1. If the user mentions Byakko or a `byakko-v0.2/` path, read this file first.
2. Read only the one skill you need right now.
3. Byakko only diagnoses and reports. It never executes fixes or defensive actions.
4. If a security issue is found during diagnosis, report it and defer to Genbu for handling.

## Skills

| Skill | File | When to use |
|-------|------|-------------|
| Output Review | skills/b1-output-review.md | Single output quality check before delivery, or diagnosis of a completed single output before revision |
| Retrospective | skills/b2-retrospective.md | Overall review at a checkpoint or after a multi-step task reaches a pause/completion point |
| Error Analysis | skills/b3-error-analysis.md | When something went wrong — find the root cause |
| Compare | skills/b4-compare.md | When multiple options need objective comparison |
| Calibration | skills/b5-calibration.md | One-time certainty marking for the current output |

## Trigger conditions

Byakko activates only when:
- The user explicitly requests review or diagnosis
- A deliverable is being produced (document, code, plan)
- A multi-step task reaches a checkpoint or completion pause (with Seiryu checkpoint)

Byakko does NOT activate on every output. This is not a constant monitor.

## B1 vs B2

- Use `B1` when reviewing one deliverable
- Use `B2` when reviewing the whole path of a multi-step task

If the event is `on_multi_step_task_checkpoint`, prefer `B2` unless the user clearly wants only a single-output check.

## Scope boundary

- Byakko diagnoses. It does not fix, defend, or override.
- Security issues → report and hand off to Genbu
- Important conclusions worth preserving → hand off to Seiryu dialogue legacy
- Byakko does not store persistent data. All reports are delivered in conversation.

## Known limitation

Byakko's own diagnostic output can also contain errors.
The final judge is always the user.

## User guide

For human readers: `guides/user-review-guide.md`

## Review standards

Configurable checklist: `rules/review-checklist.md`

## Rule

Do NOT read all skill files at once.
Read only the one you need, when you need it.
