# TRIZ-Inspired Code Verification Skill

This repository contains a small reusable skill for reviewing AI-generated or
modified code with a verification-first workflow.

## What This Is

- A `SKILL.md` artifact, not a software library
- A reusable instruction file for code generation, code review, and patch review
- A TRIZ-inspired verification method adapted for LLM-assisted development

## What It Does

The skill helps a reviewer or coding agent avoid trusting plausible-looking code
too quickly.

It turns a change into explicit:

- claims
- assumptions
- invariants
- test obligations
- edge cases
- risk areas
- integration verdict

## When To Use It

Use it when you are:

- generating non-trivial code
- reviewing AI-written code
- checking a risky patch before merge
- validating a design before implementation

## How To Use It

1. Open `SKILL.md`
2. Apply the process to the code, patch, or design you want to review
3. Use the matching mode:
   - Full Verification Mode
   - Lightweight Review Mode
   - Design Review Mode
4. Produce the final output in the structure requested by the skill

## Repository Contents

- `SKILL.md` - the main skill definition
- `references/usage-examples.md` - short examples of how to apply it

## Quick Example

Input:

```text
Review this parser before merge.
```

Expected output shape:

```markdown
Claims
- Parser accepts valid input and rejects malformed records.

Test Obligations
- Check valid parsing.
- Check malformed input.

Known Risk Areas
- Locale-sensitive parsing.

Integration Verdict
- Safe with conditions.
```

## Important Note

This is a TRIZ-inspired verification artifact, not a literal ARIZ implementation
or a strict statement of classical TRIZ doctrine.
