Lean tests. Test our behavior, not the framework, and never add a test just to have one.

Every test must catch a real bug in our own code that nothing else would catch. If you can't name that bug in one sentence, don't write the test.

Don't write:
- Tests that only restate config or constants (asserting a setting equals the value you just set).
- Tests of a gem, framework, or library's own behavior (Rails, Sidekiq, ActiveRecord validations you only declared).
- Tests that duplicate an existing test of the same path, just at another layer or in another file.
- Tests that mock everything and then assert the mocks were called. Those test the implementation, not the behavior.
- Over-defensive edge cases for inputs that can't reach the code.
- New test files for a one- or two-line change that existing tests already cover.

Do:
- Before adding a test, search for an existing one that covers the path, and extend it instead.
- Prefer one behavior-level test (request, job run, public method) over several unit tests of internals.
- Keep setup minimal: reuse fixtures and factories, and create only the records the assertion needs.
- A bug fix gets one regression test that fails without the fix.
- Slow tests need a reason. Never sleep, and don't loop hundreds of records when a handful proves the point.

In the PR:
Say which test covers the change. If you added none, say why existing coverage is enough. If you delete a test, name the test that still covers that behavior.
