# Knowledge Base Suggestion Architecture

## Purpose

Knowledge Base Suggestion is an isolated team tool that identifies when an email thread should link to an internal knowledge base article or propose a new article for missing documentation.

The V2 workspace is intentionally self-contained. It must not register routes, change the mail renderer, modify authentication, update the database schema, or wire into Stellar integrations until a future integration issue explicitly allows it.

## Folder Contract

All implementation for this tool lives in:

```text
tools/v2/team/knowledge-base-suggestion/
```

Recommended internal layout:

```text
components/      Local UI surfaces and presentational states
services/        Suggestion scoring, article matching, and draft generation
hooks/           Optional React adapters around local service functions
tests/           Fixture-driven tests for matching and guardrails
docs/            Test plans, review notes, and integration constraints
fixtures/        Sample emails, article metadata, and expected suggestions
```

## Module Boundaries

- `services/` owns pure suggestion logic and must accept plain objects so it can be tested without React or app providers.
- `components/` renders supplied suggestion state and may not fetch global app data directly.
- `hooks/` may compose local services for demo surfaces, but should not subscribe to production inbox state.
- `tests/` should cover matching confidence, empty results, stale article handling, and duplicate suggestion suppression.
- `docs/` records manual review expectations and known limitations.

## Data Ownership

This tool may read local fixtures shaped like:

- email subject, sender role, recipients, body excerpt, and thread tags
- knowledge base article id, title, summary, owner, tags, freshness, and canonical URL
- suggestion decision, confidence, rationale, and review status

The tool must not persist production inbox content, credentials, wallet data, or customer-private article bodies in this folder. Fixtures should be synthetic or redacted.

## Dependencies

Allowed dependencies:

- TypeScript standard language features
- folder-local fixtures and helpers
- existing test runner conventions used by neighboring `tools/v2` workspaces

Disallowed dependencies:

- app shell routing or navigation
- authentication/session providers
- production inbox state
- database clients
- wallet or Stellar core modules

## Integration Constraints

Future integration should pass normalized email and article metadata into this tool through a narrow adapter. The adapter should own permissions and data fetching, while this workspace only returns deterministic suggestion results.

Suggested output shape:

```ts
type KnowledgeBaseSuggestion = {
  articleId?: string
  title: string
  confidence: 'low' | 'medium' | 'high'
  reason: string
  action: 'link-existing' | 'draft-new' | 'no-suggestion'
}
```

## Review Checklist

- Changes stay inside `tools/v2/team/knowledge-base-suggestion/`.
- Tests or documented test plans cover positive, negative, and low-confidence cases.
- No production data, secrets, private keys, or wallet material are committed.
- The tool remains isolated from the main app until a future integration issue permits wiring.
