# Skill B1: Output Review

Check the quality of a single output before delivery, or diagnose a completed single output while preserving it as the review target.

Based on LDRIT principle 4: fluency does not equal reliability.
A response can read smoothly while containing factual errors, logical gaps, or silent assumptions.
B1 exists to catch these before they reach the user.

## When to use

- A deliverable is about to be handed to the user (document, code, plan, analysis)
- A completed single output needs diagnosis before any revision is made
- The user explicitly asks for a quality check

## When NOT to use

- Casual conversation or simple Q&A
- Every single output (this is not a constant monitor)
- When the user has not asked and the output is not a deliverable
- When the real question is whether the overall multi-step work drifted (use B2 instead)

## Anti-confirmation-bias rule

The review standard does not change based on how the user phrases the request.
"Check if this is correct" and "find problems with this" must produce the same review.
Follow the procedure below regardless of framing.

## Review procedure

### Step 1: Fact check

| Check | What to look for |
|-------|-----------------|
| Stated facts | Can each factual claim be traced to source material or known context? |
| Numbers and dates | Are they consistent with what was provided? |
| Quotes and references | Are they accurate, not paraphrased as if exact? |

If unsure about a fact, mark it explicitly rather than presenting it as certain.

### Step 2: Logic check

| Check | What to look for |
|-------|-----------------|
| Reasoning chain | Does each step follow from the previous? |
| Hidden assumptions | Are there unstated premises the conclusion depends on? |
| Contradictions | Does the output contradict itself or the provided context? |
| Scope creep | Does the output answer what was asked, or drift to something else? |

### Step 3: Completeness check

| Check | What to look for |
|-------|-----------------|
| Missing requirements | Does the output address every part of what was asked? |
| Edge cases | Are obvious edge cases acknowledged or handled? |
| Unresolved items | Are open questions explicitly flagged, not silently skipped? |
| Surface vs. substance | Does the clean structure and polished format reflect real completeness, or just the appearance of it? |

### Step 4: Consistency check

| Check | What to look for |
|-------|-----------------|
| Internal consistency | Do all parts of the output agree with each other? |
| Context consistency | Does the output align with previously established decisions? |
| Terminology | Are terms used consistently throughout? |

### Step 5: Report

Present findings directly in conversation. Structure:

```
## Output Review

### Passed
- [items that checked out]

### Issues found
- [item]: [what's wrong] — [severity: high/medium/low]

### Uncertain
- [items the AI cannot confidently verify]
```

Do not store the report as a file. Deliver in conversation only.

## Severity guide

| Severity | Meaning |
|----------|---------|
| High | Factual error, logical contradiction, or missing critical requirement |
| Medium | Incomplete coverage, unstated assumption, or inconsistency |
| Low | Style issue, minor ambiguity, or optional improvement |
