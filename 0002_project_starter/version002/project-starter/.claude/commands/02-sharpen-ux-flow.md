# 02 - Sharpen UX Flow

Goal:
Create/update `<user-story>.ux-flow.md`.

Use:
- ask-before-edit
- consultation mode

Skip if:
- tiny fix
- obvious UX
- no ambiguity
- no architecture risk

Prompt:

```text
I want to consult only. Do not change files.

Today:
<current behavior>

I want:
<desired user story>

Please help me sharpen the UX flow.

Include:
1. input
2. validation
3. success path
4. warning path
5. error path
6. meaningful edge cases
7. what should be postponed

Save it as:
docs/05-features/<feature-folder>/02-user-stories/<user-story>.ux-flow.md
```

Rules:
- keep it practical
- do not implement
- do not over-document
