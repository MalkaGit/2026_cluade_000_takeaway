# 03 - Plan User Story

Goal:
Create/update:
- `<user-story>.plan.md`
- `<user-story>.test-plan.md`

Skip if:
- tiny fix
- obvious implementation
- no meaningful architecture/testing decisions

Prompt:

```text
Given this user story UX flow:
<reference file>

Create a lightweight implementation plan.

Save/update:
docs/05-features/<feature-folder>/02-user-stories/<user-story>.plan.md
docs/05-features/<feature-folder>/02-user-stories/<user-story>.test-plan.md

Include:
1. flow
2. risks
3. decisions
4. architecture
5. manual sanity tests
6. automated tests only where useful

Keep it simple.
No premature optimization.
No heavy technology or design patterns for future imaginary requirements.
Do not assume missing information. If something conflicts or is missing, ask me.
Do not implement yet.
```

Remember:
- planning clarifies execution
- planning must not delay delivery
