# Usage Examples

## Lightweight Review Mode

Use this for a small localized change.

```markdown
Claims
- The change only affects date formatting in the profile header.

Test Obligations
- Verify ISO date renders correctly for a normal value.
- Verify null date falls back to placeholder text.

Primary Edge Case
- Locale-specific formatting on a non-English locale.

Known Risk Areas
- Silent timezone shifts.

Integration Verdict
- Safe with conditions: merge after null and locale cases are checked.
```

## Design Review Mode

Use this before implementation exists.

```markdown
Claims
- New import pipeline should be idempotent.
- Duplicate records should not create duplicate writes.

Assumptions
- Source system provides stable external IDs.

Future Test Obligations
- Replay the same import twice and verify no duplicate writes.
- Inject partial upstream failures and verify retry behavior.

Failure Radius
- Data duplication, noisy alerts, and reporting drift.

Observability Requirements
- Per-import metrics, duplicate-write counter, structured failure logs.

Integration Verdict
- Unsafe until verified: design is plausible but idempotency proof is missing.
```

## Full Verification Mode

Use this for risky or system-impacting code changes.

```markdown
Claims
- Parser accepts UTF-8 strings and returns schema-valid records.
- Invalid records raise ValidationError.

Assumptions
- Schema version matches caller expectations.

Invariants
- Returned records always include required fields.

Test Obligations
- Unit test valid parsing.
- Negative test malformed payloads.
- Edge-case test empty input.
- Property test round-trip serialization.

Known Risk Areas
- Locale-sensitive date parsing.
- Silent fallback defaults.

Observability Requirements
- Structured parser failure logs.
- Metric for rejected records by reason.

Integration Verdict
- Safe with conditions: merge after malformed-input and locale tests pass.
```
