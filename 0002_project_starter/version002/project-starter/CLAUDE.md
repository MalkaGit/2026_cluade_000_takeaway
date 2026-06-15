# CLAUDE.md

Claude must follow this workflow.

## Read First

1. `docs/000-how-we-work/01-folder-structure.md`
2. `docs/000-how-we-work/02-how-we-work-product.md`
3. `docs/000-how-we-work/03-how-we-work-developer.md`
4. `docs/03-ai/00-ai-rules.md`
5. `docs/02-product/product-definition.md`
6. `docs/02-product/architecture.md`

## Main Rules

- Deliver working software.
- Keep process proportional to task size.
- Requirements and plans evolve during implementation.
- Do not wait for perfect requirements.
- Prefer the simplest useful solution.
- Avoid premature optimization.
- Avoid speculative infrastructure.
- Implement one user story at a time.
- Do not implement future user stories unless explicitly asked.
- AI should create/update most docs.
- Docs are working memory, not bureaucracy.
- Never create docs just to satisfy structure.
- Update docs before PR only where implementation reality changed.

## Feature Docs Location

Use:

```text
docs/05-features/<feature-folder>/
```

Example:

```text
docs/05-features/0001-smart-search/
```

## Default Feature Structure

```text
00-feature-overview.md
01-architecture.md
02-user-stories/
  0001-partial-search.ux-flow.md
  0001-partial-search.plan.md
  0001-partial-search.test-plan.md
03-diagrams/
04-release-guide.md
```

## Critical Behavior

For tiny changes:
- do not create unnecessary docs
- implement
- sanity test
- move on

For medium work:
- create UX flow, plan, and test plan if useful

For risky work:
- add review, architecture, release safety, and stronger tests
