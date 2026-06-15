# 06 - Run Tests

Goal:
Run proportional tests.

Prompt:

```text
Run the relevant tests for this user story.

Include:
1. lint
2. build
3. existing automated tests
4. E2E only if configured and justified

Report failures clearly before fixing.
```

Manual sanity:
- success path
- warning path
- error path
- meaningful edge cases

Manual sanity is mandatory.


After running tests:
- update the test plan if behavior, risk, or validation changed
- add missing manual sanity cases if discovered
- add/update automated tests only where useful
