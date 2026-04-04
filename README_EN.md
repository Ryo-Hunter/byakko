# Byakko v0.2

**The Third God of the Four Gods System — Diagnosis & Analysis**

[繁體中文](README.md) | **English**

---

## What is Byakko?

AI can generate fluent responses — but fluent doesn't mean correct.

Byakko provides structured quality checks when you need them. It helps catch errors before delivery and pinpoint root causes when things go wrong.

---

## v0.2 Design Principles

| Principle | Details |
|-----------|---------|
| Diagnose only, never fix | Reports problems, never self-repairs or defends |
| Not always-on | Only loads when triggered, not on every output |
| No persistent storage | Results are delivered in conversation, never saved to files |
| Honest about limits | Byakko can be wrong too — the user is the final judge |

---

## Five Skills

| Skill | What it does | When to use |
|-------|-------------|-------------|
| Output Review | Quality check on a single output | Before delivering a document, code, or answer |
| Retrospective | Overall review of multi-step work | At checkpoints or task completion |
| Error Analysis | Root cause identification | When errors occur |
| Compare | Objective comparison of options | When making a decision between alternatives |
| Calibration | One-time confidence marking | When certainty level needs to be stated |

### B1 vs B2: Which one?

- **B1 Output Review**: Checks a single deliverable — one document, one code block, one answer
- **B2 Retrospective**: Reviews an entire multi-step workflow — best at checkpoints or before archiving

If you want to know "is this one thing good?" → B1.
If you want to know "did this whole process drift?" → B2.

---

## Install

1. Place `byakko-v0.2/` in your project directory
2. Add Byakko's trigger conditions to your routing layer
3. If AI doesn't use it automatically, tell it: "Please read byakko-v0.2/CLAUDE.md first"

For detailed integration options, see `INTEGRATION.md`

---

## Directory Structure

```text
byakko-v0.2/
  CLAUDE.md                       <- Entry point (for AI)
  README.md                       <- Documentation (Chinese)
  README_EN.md                    <- Documentation (English)
  INTEGRATION.md                  <- Integration guide
  AUDIT.md                        <- Audit history
  module.manifest.json            <- Module identity
  skills/
    b1-output-review.md
    b2-retrospective.md
    b3-error-analysis.md
    b4-compare.md
    b5-calibration.md
  rules/
    review-checklist.md
  guides/
    user-review-guide.md
```

---

## Cross-Module Relationships

| Scenario | Byakko does | Hands off to |
|----------|------------|-------------|
| Security issue found | Reports it | Genbu handles |
| Conclusion worth saving | Reports it | Seiryu saves as dialogue legacy |
| Multi-step checkpoint | Quality review | Seiryu saves checkpoint |

Byakko never crosses into other modules' responsibilities.

---

## Privacy

- All diagnostic results are delivered in conversation, never written to files
- Passwords, API keys, and credentials are never saved by default
- All files are Markdown or JSON — fully readable, editable, deletable

---

## Theory

Based on LDRIT (Life-Death Recursive Intelligence Theory).

- Principle 4: Reliability ≠ fluency — Byakko distinguishes "looks right" from "is right"
- q_calibration: Byakko helps calibrate output reliability
- Inheritance failure detection: Hallucinations, contradictions, and logic breaks are symptoms of failed inheritance

---

## Four Gods System

| God | Role | Version |
|-----|------|---------|
| Seiryu | Memory & Inheritance | v1.2 |
| Genbu | Defense & Protection | v0.1 |
| Byakko | Diagnosis & Analysis | v0.2 |
| Suzaku | Generation & Quality | v0.2 |

For full multi-module coordination, also download the main entry point: [fourgods](https://github.com/Ryo-Hunter/fourgods)

---

Designed by: Aoba Opus + Aoba Sonnet
Collaborator: Momiji GPT-5.4 Codex
Initiated by: Ryo
Theory: LDRIT v0.7-final
