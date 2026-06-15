# How We Work - Developer

This is the main daily execution guide.

Goal:

```text
Deliver working software without drowning in docs.
```

Most docs should be created or updated by AI.

Your job:
- guide
- approve
- simplify
- manually validate
- ship

---

# Developer Guidelines

```text
Requirements and plans are expected to evolve during implementation.
```

```text
Do not wait for perfect requirements before starting implementation.
```

```text
If documentation slows delivery, simplify or delete it.
```

```text
Implementation reality beats original plans.
```

```text
AI-generated docs are drafts, not truth.
Human judgment wins.
```

```text
Prefer working software over polished documentation.
```

---

# Process Proportionality

Tiny task:
- maybe no feature folder
- maybe no requirements doc
- maybe no plan doc
- maybe only manual sanity testing

Medium task:
- lightweight requirements
- lightweight plan
- lightweight test plan

Large/risky task:
- architecture review
- stronger tests
- release guide
- deployment review
- DB/external-service review

Always ask:

```text
What is the smallest useful process for this task?
```

---

# Claude Basics

Permission modes:
- Ask before edit:
  - learning
  - consulting
  - planning
  - risky work
- Edit automatically:
  - approved implementation
  - focused fixes
- Auto mode:
  - only when scope is trusted

Session:
- Prefer one session per feature/user story.
- New session = cleaner context.
- Context grows over time.

Compact:
- Use `/compact` around 60% context or after large implementation.
- Preserve:
  - decisions
  - changed files
  - tests
  - remaining tasks
- Drop old exploration.

Prompt:

```text
/compact Keep:
- final decisions
- changed files
- test results
- remaining issues
- PR readiness

Drop old exploration details.
```

---

# Developer.1 - Product: Run Product And Learn It

Goal:
Understand the current product/code enough to start safely.

Steps:
1. Open project.
2. Make sure reusable AI files exist.
3. Start Claude session and run `/init` if needed.
4. Ask Claude to explain the project.
5. Ask Claude to run the app.
6. Manually play with screens.

Prompt:

```text
Please review this project in ELI5.

Explain:
1. what the app does
2. main folders
3. important flows
4. important files
5. how to run it

Do not change files.
```

---

# Developer.2 - Product: Pick User Story To Implement

Pick ONE user story.

Important:
- one active user story at a time
- do not implement future stories
- do not turn a small story into a platform

---

# Developer.3 - Product: User Story Requirements (UX Flow)

Goal:
Clarify the user story behavior and flow.

Skip this step if:
- tiny fix
- obvious UX flow
- no ambiguity
- no architecture risk

Output created by AI:

```text
docs/05-features/<feature-folder>/02-user-stories/<user-story>.01-requirements.md
```

Use the templates from:

```text
docs/01-templates/
```

BUT:
- templates are guidance
- not every section is mandatory
- Claude should keep docs proportional
- Claude may add/remove sections if it improves execution clarity

Prompt:

```text
I want to consult only. Do not change files.

Today:
<current behavior>

I want:
<desired user story>

Please help me sharpen the UX flow.

Create/update:
docs/05-features/<feature-folder>/02-user-stories/<user-story>.01-requirements.md

Use the templates under docs/01-templates only as guidance.
Keep the output practical and proportional.
Do not over-document.
```

---

# Developer.4 - Developer: User Story Design (Developer Plan)

Goal:
Create a lightweight implementation plan.

Skip this step if:
- tiny fix
- obvious implementation
- no meaningful architecture/testing decisions

Output created by AI:

```text
docs/05-features/<feature-folder>/02-user-stories/<user-story>.02-plan.md
```

Important:
If implementation already became clear:
- stop planning
- stop refining docs
- start implementing

Planning exists to unblock execution.

Prefer consistency with the existing codebase
over introducing a theoretically cleaner architecture.

Avoid:
- unnecessary rewrites
- architecture churn
- replacing working patterns without strong reason

Prompt:

```text
Create/update:
docs/05-features/<feature-folder>/02-user-stories/<user-story>.02-plan.md

Use templates under docs/01-templates only as guidance.

Include only sections that actually help implementation.

Include:
1. implementation flow
2. risks
3. decisions
4. architecture only if relevant
5. manual sanity strategy
6. automation strategy only if useful

Keep it simple.
No premature optimization.
Do not implement yet.
```

---

# Developer.5 - Developer: Review Plan (And Approve It)

Usually skip deep review.

Review BEFORE implementation only if:
- DB changes
- external services
- deployment
- Docker
- auth/payments
- risky architecture
- irreversible side effects

Prompt:

```text
Review this implementation plan before implementation.

Check:
1. overengineering
2. architecture risk
3. simplest useful solution
4. missing flows
5. missing validations/tests
6. what should be postponed

Do not implement.
```

---

# Developer.6 - Developer: Implementation (Code Only)

Goal:
Implement only the current user story.

Prompt:

```text
Implement only the current user story.

Use:
- requirements doc
- plan doc

Keep scope small.
Use existing patterns.
Avoid overengineering.
Do not implement postponed items.
```

---

# Developer.7 - Developer: Manual Verification, Feedbacks And Code Changes

Goal:
See the feature working before investing heavily in automation.

This is a very important step.

Implementation usually changes after:
- manually using the feature
- seeing the UX
- discovering edge cases
- getting feedback

Manual sanity should cover:
- success path
- warning path
- error path
- important edge cases

Prompt:

```text
Help me manually verify the implemented user story.

Focus on:
1. success flow
2. warning flow
3. error flow
4. important edge cases
5. obvious UX issues
6. overengineering
7. simplification opportunities

Suggest only practical improvements.
```

---

# Developer.8 - Developer: Simplification

Use rarely.

Only after:
- feature works
- manual sanity passed

Do not optimize code before:
- feature works
- manual sanity passed
- bottleneck is proven real

Avoid speculative optimization.

Prompt:

```text
Suggest the smallest useful simplification.

Prefer:
- readability
- consistency
- less code
- simpler flow

Avoid large rewrites.
```

---

# Developer.9 - Developer: Feature Review

Goal:
Final lightweight engineering review before test automation and PR.

Prompt:

```text
Review the implemented user story like a senior startup engineer.

Check:
1. correctness
2. unnecessary complexity
3. regression risks
4. readability
5. simplification opportunities
6. what should wait/postpone

Suggest only practical improvements.
```

---

# Developer.10 - Developer: Sync Plan With Reality

Goal:
Update docs to reflect implementation reality.

Output files:

```text
docs/05-features/<feature-folder>/02-user-stories/<user-story>.01-requirements.md
docs/05-features/<feature-folder>/02-user-stories/<user-story>.02-plan.md
```

Prompt:

```text
Update the feature docs to reflect implementation reality.

Update only what changed.

Use templates only as guidance.

Keep docs concise and practical.

Do not add bureaucracy.
```

---

# Developer.11 - QA: Create/Update Test Plan + Implement Automated Tests

Goal:
Create/update test strategy and implement useful automated tests.

Output created by AI:

```text
docs/05-features/<feature-folder>/02-user-stories/<user-story>.03-test-plan.md
```

Important:
The test plan is the strategy.
The actual test files are the implementation.

The test plan should exist BEFORE implementing/running automated tests.

Testing priority:
1. manual sanity
2. targeted unit/component/integration tests
3. E2E only if already configured and useful

Prompt:

```text
Create/update:
docs/05-features/<feature-folder>/02-user-stories/<user-story>.03-test-plan.md

Then implement/update the smallest useful automated tests.

Use templates only as guidance.

Focus on:
1. changed behavior
2. regression risks
3. bugs found
4. important edge cases
5. existing project test patterns

Avoid unnecessary E2E tests.
Do not add test infrastructure unless clearly needed.
```

---

# Developer.12 - QA: Run Automated Tests And Fix Issues

Goal:
Verify the current user story safely.

Prompt:

```text
Run the relevant tests for this user story.

Include:
1. lint
2. build
3. existing automated tests
4. newly added/updated tests
5. E2E only if configured and justified

Report failures clearly before fixing.
```

---

# Developer.13 - Bug Fixes

Prompt:

```text
Investigate this bug.

Find root cause.
Make the smallest safe fix.

If useful:
- add/update regression test
- update test plan

Run relevant tests after the fix.

Do not expand scope.
```

---

# Developer.14 - Update Docs Before PR

Goal:
Make docs reflect implementation reality without polishing forever.

Prompt:

```text
Update the feature docs before PR.

Remove stale assumptions.
Keep docs concise and useful.

Use templates only as guidance.

Do not add bureaucracy.
```

---

# Developer.15 - Create PR

Prompt:

```text
Prepare PR summary.

Include:
1. what changed
2. tests run
3. risks
4. postponed items
```

---

# Definition Of Done

A user story is done when:
- implementation works
- manual sanity passed
- relevant automated tests passed
- test plan reflects current reality
- docs were updated only where needed
- PR summary is ready

Important:
Do not chase perfection.

The goal is:

```text
safe enough
clear enough
tested enough
ready to deliver
```
