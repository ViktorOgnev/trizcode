---
name: triz-code-verification
description: >
  Applies a TRIZ-inspired verification workflow to generated or modified code.
  Use when implementing non-trivial changes, reviewing AI-written code, or
  preparing risky patches for integration.
version: 1.0.0
author: OpenCode
tags:
  - triz
  - verification
  - testing
  - code-review
  - ai-assisted-development
requires:
  - git
  - test-runner
---

# TRIZ-Inspired Code Verification Skill

## What This Artifact Is

This file is a reusable skill definition for reviewing generated or modified
code. It is meant to be applied as an instruction artifact during code
generation, review, patch validation, or design review.

If you opened this file directly from a repository, start here:

1. Decide whether you are reviewing code, a patch, or a design.
2. Choose the matching operating mode.
3. Apply the workflow to produce structured verification output.
4. End with an explicit integration verdict.

## Overview

This skill applies a TRIZ-inspired approach to AI-generated or modified code
verification. It uses contradiction-oriented thinking, IFR-oriented framing,
segmentation of verification targets, preliminary action, and selected
inventive principles as analogical heuristics for building a verification-first
workflow.

It treats generated or modified code as a potentially deceptive artifact.
Instead of trusting plausible-looking implementations, it forces the work into
a verifiable structure: explicit claims, test obligations, adversarial checks,
system impact review, and observability requirements.

Use this skill to reduce the chance that hidden defects survive because the code
looks coherent, compiles, or passes only the happy path.

See `references/usage-examples.md` for compact application patterns.

## When to Use

- Generating non-trivial code
- Modifying existing behavior
- Reviewing AI-generated code
- Preparing a patch or pull request for integration
- Assessing a risky refactor or migration
- Investigating whether code is safe enough to merge
- Reviewing architecture or design changes before implementation

## Operating Modes

Choose the lightest mode that still preserves evidence.

### Full Verification Mode

Use for non-trivial features, risky refactors, migrations, production fixes, or
pull requests with system impact. Run the full sequence from claim extraction to
integration verdict.

### Lightweight Review Mode

Use for small, localized changes when full verification would be disproportionate.

Minimum required output:

- key claim being changed
- one or more concrete test obligations
- primary edge case
- main risk area
- integration verdict

### Design Review Mode

Use when reviewing plans, architecture, or interface design before code exists.

In this mode, translate proposed behavior into:

- design claims
- assumptions and constraints
- future test obligations
- failure radius
- observability expectations

## TRIZ Principles Applied

- **Segmentation**: break the solution into verifiable units instead of treating
  it as one artifact.
- **Separation principles (adapted)**: isolate code generation and code
  verification as distinct operational phases. This is an analogical adaptation
  inspired by classical separation principles for resolving contradictions.
- **Preliminary action**: produce tests, assumptions, and invariants together
  with the implementation.
- **Principle 17, Another dimension (adapted)**: examine the solution through
  multiple verification dimensions such as static, dynamic, property-based, and
  system-level evidence.
- **Turn harm into benefit**: use the model itself to generate adversarial
  attacks, critiques, and counterexamples.
- **IFR-oriented framing**: prefer solutions that reduce verification burden by
  exposing assumptions, invariants, and failure modes with minimal extra human
  effort and no loss of reliability.

## Instructions

Use this as the default sequence unless project constraints require adaptation.
If a step cannot be completed, explicitly state the added uncertainty, missing
evidence, or increased verification risk.

### Step 1: Extract Claims

Identify the behavioral promises made by the implementation.

For each relevant module, function, component, job, or endpoint, extract:

- purpose
- inputs
- outputs
- side effects
- assumptions about data, environment, or dependencies
- constraints and invariants
- expected failure modes

Use a structured format such as:

```markdown
Function: parseUserInput

Purpose:
Transform raw user input into validated structured data.

Inputs:
- UTF-8 string

Outputs:
- Parsed object matching schema

Assumptions:
- Input text is available in full

Invariants:
- Returned object always satisfies schema validation

Failure modes:
- Invalid input raises ValidationError
```

If claims cannot be extracted clearly, raise the verification risk level and
require either additional specification, narrower deployment scope, or both.

### Step 2: Convert Claims Into Test Obligations

Map every important claim to at least one verification activity.

Use these test categories when relevant:

- unit tests
- edge-case tests
- negative tests
- invariant tests
- integration checks
- regression tests

Example:

```text
Claim: function returns a sorted list
Test obligation: verify output order is non-decreasing
```

If a meaningful claim has no practical test, call out the missing specification
or missing observability.

### If Tests Cannot Be Run

Do not pretend verification happened.

Instead:

- mark which obligations are executable but unrun
- provide test skeletons or command suggestions
- increase the stated risk level
- avoid `Safe to integrate` unless independent evidence is strong

Lack of test execution is itself a review finding.

### Step 3: Attack Edge Conditions

Probe beyond the happy path. Systematically consider:

- empty inputs
- null or missing values
- malformed data
- duplicated data
- extreme numeric values
- time zone and locale differences
- partial failures
- network or API errors
- concurrency conditions
- repeated execution and idempotency

The goal is to force latent defects to surface.

### Step 4: Perform Metamorphic Testing

When exact outputs are expensive or difficult to specify, verify behavioral
properties instead.

Common patterns:

- permutation invariance
- round-trip consistency
- idempotency
- monotonicity
- commutativity where applicable

Examples:

```text
Reordering an input collection should not change the result.
serialize(deserialize(x)) == x
operation(operation(x)) == operation(x)
Increasing dataset size should not decrease aggregate count.
```

Metamorphic checks are especially useful against superficially correct code.

### Step 5: Run Differential Testing

If a prior implementation exists, compare behavior under identical inputs.

Compare against:

- previous implementation
- trusted baseline
- existing production behavior

Flag any unexpected difference. Small diffs may reveal semantic drift.

### Step 6: Perform Risk-Focused Review

Review by failure class, not only by reading top to bottom.

Inspect for:

- incorrect error handling
- invalid default values
- hidden mutable state
- incorrect data assumptions
- concurrency hazards
- resource leaks
- performance regressions
- security or privacy violations

Focus on defects that appear late, spread widely, or are hard to detect.

### Step 7: Check Observability Requirements

Before integration, confirm that hidden failures can be detected in practice.

Add or verify as needed:

- structured logging
- runtime assertions
- metrics
- feature flags
- rollback or containment mechanisms

Production observability is part of the verification system, not an afterthought.

## Output Format

When using this skill, produce the result in this order when applicable:

1. Implementation or implementation assessment
2. Claims list
3. Assumptions
4. Invariants
5. Test obligations
6. Edge-case scenarios
7. Metamorphic or differential checks
8. Known risk areas
9. Observability requirements
10. Integration verdict

If code is produced without this supporting structure, mark the work as
incomplete.

When using Lightweight Review Mode, you may collapse the output to the minimum
set defined in that mode, but still end with an explicit verdict.

## Integration Verdict

End with one of these verdicts:

- `Safe to integrate`
- `Safe with conditions`
- `Unsafe until verified`

Always explain the verdict in terms of evidence, missing coverage, and residual
risk.

## IFR Framing

Use the Ideal Final Result as a target condition for the verification workflow.

Preferred framing:

"The verification burden is minimized because the generated solution exposes its
assumptions, invariants, and failure modes by itself, with minimal added human
effort and no loss of reliability."

This is not a claim that verification becomes unnecessary. It is a way to aim
for solutions that are easier to verify without creating new system costs.

## Example Workflow

### Pass 1: Implementation

Generate or inspect the implementation, then extract explicit claims,
assumptions, and invariants.

### Pass 2: Adversarial Review

Identify likely hidden defects and design tests intended to break the
implementation.

### Pass 3: Property Testing

Propose metamorphic tests that verify behavior even when exact expected outputs
are not convenient to enumerate.

### Pass 4: Integration Risk

Describe the radius of failure: which modules, users, data paths, or production
behaviors could be affected if the implementation is wrong.

## Example

### Input

"Review this new parser before we merge it."

### Output

```markdown
Claims
- Parser accepts UTF-8 strings and returns schema-valid data.
- Invalid records raise ValidationError.

Assumptions
- Input is fully available in memory.
- Schema version matches the caller contract.

Invariants
- Returned object always includes required fields.

Test Obligations
- Unit test valid record parsing.
- Negative test malformed payloads.
- Edge-case test empty input.
- Property test round-trip serialization.

Known Risk Areas
- Locale-sensitive date parsing.
- Silent fallback defaults.

Integration Verdict
- Safe with conditions: merge after malformed-input and locale tests pass.
```

## Checklist

- [ ] Claims are explicit and specific
- [ ] Each important claim has a test obligation
- [ ] Edge conditions were attacked deliberately
- [ ] Metamorphic checks were considered where useful
- [ ] Existing behavior was compared when applicable
- [ ] Risk areas are named explicitly
- [ ] Observability gaps are called out
- [ ] Final verdict is evidence-based

## Notes

- Do not mistake plausible explanation for verification.
- Do not accept green happy-path tests as sufficient evidence.
- Prefer explicit uncertainty over false confidence.
- This skill is TRIZ-inspired, not a literal ARIZ procedure.
- When a TRIZ concept is used analogically, label it as an adaptation rather
  than a direct canonical application.
- The objective is not perfect code generation; it is systematic detection of
  hidden defects before integration.
- If dependencies, baselines, or tests are missing, say so directly and adjust
  the verdict downward.
