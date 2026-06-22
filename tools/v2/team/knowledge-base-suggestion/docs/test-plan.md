# Knowledge Base Suggestion Test Plan

## Scope

This plan covers the isolated Knowledge Base Suggestion tool under:

```text
tools/v2/team/knowledge-base-suggestion/
```

The tool is not wired into the main app yet, so verification should focus on folder-local fixtures, deterministic suggestion logic, and reviewer-readable expected outcomes.

## Fixture Matrix

Create or review fixtures for these cases before integrating the tool:

| Case | Input | Expected result |
| --- | --- | --- |
| Exact article match | Email asks a known policy question with matching tags | Suggest the existing article with high confidence |
| Partial match | Email contains related vocabulary but misses a key tag | Suggest the closest article with medium confidence and a clear reason |
| Missing documentation | Email asks about an unsupported process | Return `draft-new` with a proposed title |
| Stale article | Best match exists but is marked stale | Suggest review before linking |
| Duplicate suggestion | Same article was already linked in the thread | Suppress the duplicate |
| Sensitive content | Email includes credentials, secrets, or private wallet material | Return no suggestion and flag for manual review |

## Manual Review Checklist

- Suggestions include a human-readable reason.
- Low-confidence suggestions are not presented as authoritative.
- Synthetic fixtures do not contain production inbox content or customer data.
- Article URLs are canonical and do not point to private local paths.
- The tool does not import app shell, routing, authentication, database, wallet, or Stellar modules.

## Future Automated Tests

When implementation code lands, add folder-local tests for:

1. Token and tag normalization.
2. Ranking ties and deterministic ordering.
3. Confidence thresholds.
4. Stale article handling.
5. Duplicate suppression.
6. Sensitive-content guardrails.
7. Empty article catalog behavior.

The tests should run without network access and without any production app providers.

## Known Limitations

- This plan documents expected coverage before the tool has a full core engine.
- It does not validate production permission checks; those belong to a future integration adapter.
- It does not define UI copy, navigation, or app-level telemetry.
