# Folder Structure

The folder structure supports delivery.

It is not a bureaucracy.

---

## Root Structure

```text
project-root/
├── README.md
├── CLAUDE.md
├── .claude/
│   └── commands/
├── .github/
│   └── copilot-instructions.md
└── docs/
    ├── 000-how-we-work/
    ├── 01-templates/
    ├── 02-product/
    ├── 03-ai/
    ├── 04-system/
    ├── 05-features/
    └── 06-deployment/
```

---

## docs/000-how-we-work

Start here.

```text
01-folder-structure.md
02-how-we-work-product.md
03-how-we-work-developer.md
```

- Product file explains how to move from idea/epic to user stories.
- Developer file explains how to implement user stories with AI.

---

## docs/01-templates

Templates used by AI to create useful docs quickly.

```text
docs/01-templates/
├── product/
└── feature/
```

You do not manually fill all templates.

AI uses them only when useful.

---

## docs/02-product

Project-specific product context.

```text
product-definition.md     # mandatory
architecture.md           # mandatory
glossary.md               # optional
```

Update these per project.

---

## docs/03-ai

Reusable AI rules:
- planning behavior
- coding rules
- testing rules
- documentation rules

---

## docs/04-system

Long-lived system knowledge:
- system overview
- important architecture
- cross-feature diagrams
- global tech decisions

Do not put every feature detail here.

---

## docs/05-features

Feature workspaces.

Use only when the feature/story is large enough to justify docs.

Example:

```text
docs/05-features/
└── 0001-smart-search/
    ├── 00-feature-overview.md
    ├── 01-architecture.md
    ├── 02-user-stories/
    │   ├── 0001-partial-search.ux-flow.md
    │   ├── 0001-partial-search.plan.md
    │   └── 0001-partial-search.test-plan.md
    ├── 03-diagrams/
    └── 04-release-guide.md
```

Rules:
- Feature folders are numbered by creation order.
- User stories are numbered inside feature.
- Use 4 digits: `0001`, `0002`, etc.
- Do not use dates in folder/file names.
- Dates can go inside files if useful.
- Tiny fixes may not need feature docs at all.

---

## docs/06-deployment

Use for:
- local setup
- environments
- Docker
- monorepo notes
- deployment
- production issues
