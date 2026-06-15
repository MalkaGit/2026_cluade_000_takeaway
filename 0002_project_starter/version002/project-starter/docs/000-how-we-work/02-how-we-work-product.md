# How We Work - Product

Product work decides WHAT and WHY.

Developer work decides HOW.

Keep product planning lightweight and incremental.

---

# Product.0 - Learn Existing Product

Goal:
Understand the current product enough to choose the next useful thing.

Do:
1. Learn how to run it.
2. Play around with screens.
3. Understand current epic/goal.
4. Optional: understand features under the epic.
5. Understand user stories.
6. Understand user story flows:
   - success
   - warning
   - error
   - edge cases
7. Understand how user stories are tested.

Output:
Usually notes or updated product docs.

Do not over-document.

---

# Product.1 - Product Comes With Idea

Input:

```text
idea about new app / new feature / new epic
```

Examples:
- Improve search.
- Add login.
- Add onboarding flow.
- Add admin dashboard.

This idea does not need to be perfect.

---

# Product.2 - Plan Product User Stories

Goal:
Turn an idea/epic into user stories that can be implemented.

Process:
1. Define next epic:
   - epic = idea / goal
2. Optional: break epic into features.
3. Break feature or epic into user stories.

Terminology:

Simple project:

```text
Product -> Epics -> User Stories
```

Larger project:

```text
Product -> Epics -> Features -> User Stories
```

A user story:
- has a flow
- has test cases
- should be small enough that one developer can finish it
- should be small enough that QA/user sanity testing can validate it
- should deliver user-visible value

Flow should include:
- happy path
- validation
- warning path
- error path
- meaningful edge cases

---

# Product Consultation With AI

Use when:
- simple app/epic: maybe skip this step
- you do not have a clue: sharpen the idea
- you have a clue: ask “the goal is X, what do you think?”

Prompt:

```text
I want to consult only. Do not change files.

I have this product idea / epic:
<idea>

Help me sharpen:
1. goal
2. user value
3. possible user stories
4. main UX flow
5. warnings/errors/edge cases
6. what should be postponed
7. simplest useful MVP
```

---

# Product.3 - Plan Product Milestones

Goal:
Choose the order epics/features/user stories will be implemented.

Guidelines:
1. Skip if product is simple.
2. Choose the next milestone only.
3. Pick the work that gives the most value while staying simple.
4. Prefer MVP first.
5. Do not plan a giant roadmap unless needed.

Good milestone:

```text
small enough to deliver
valuable enough to matter
simple enough to implement
```

---

# Product.4 - Pick Feature/User Story For Developer

Pick:
1. feature
2. current user story

Then pass it to the developer workflow.

Important:
Do not pass a giant vague epic directly to implementation unless you are explicitly in exploration mode.
