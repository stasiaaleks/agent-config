---
name: clean-code
description: 'Write and review clear, maintainable Python code: small functions with one responsibility, explicit names, focused changes, and readable, isolated pytest tests. Use when writing, changing, refactoring, reviewing or testing Python code.'
---

# Clean code for Python

Write code that another maintainer can understand and change without needing
to reconstruct the author's intent. Follow the conventions already used in the
affected package; prefer a small, direct solution over a new abstraction.

## Design and changes

- Address the root cause of a problem, not only its symptoms.
- Keep changes within the requested scope. Do not refactor unrelated code just
  to make it "cleaner."
- Keep configuration near the application's configuration boundary rather than
  scattering literals through business logic. Add options only when needed.
- Separate side effects from decision logic where doing so makes behavior easier
  to reason about and test. Inject dependencies at an appropriate boundary
  when that improves testability; do not add injection for its own sake.
- Choose a straightforward conditional over a class hierarchy or polymorphism
  when the conditional is easier to understand.
- Use data classes or typed models when a group of values has a meaningful
  contract; do not wrap individual primitives without a concrete benefit.

## Names and functions

- Use descriptive, unambiguous, searchable names. Name a value for what it
  represents, not its type or how it is stored.
- Give each function one coherent responsibility and a name that states it.
  Extract a helper when it removes duplication or makes a non-obvious step
  clearer, not just to shorten a function.
- Keep arguments focused. If parameters repeatedly travel together, consider
  a typed object; avoid a new object for a single call site without a benefit.
- Make side effects visible in function names and boundaries. Avoid Boolean
  flags that select substantially different behavior when separate operations
  would be clearer.
- Name non-obvious constants. Leave obvious literals such as zero or one in
  place when naming them would obscure their meaning.

## Readability and structure

- Keep related code together and declare variables near their use.
- Prefer clear loops or small expressions over dense comprehensions, nested
  conditionals, and long lines. Use intermediate names when they clarify
  business meaning.
- Handle boundary cases explicitly and consistently with nearby code.
- Keep indentation and whitespace consistent with the repository formatter;
  do not align expressions with spaces solely for visual columns.
- Avoid duplicating logic, but introduce a shared helper only when it makes
  the callers simpler.
- Write comments for intent, constraints, or surprising consequences, not
  to restate the code. Do not leave commented-out code.

## Tests

- Write focused, readable, repeatable tests that cover behavior and important
  boundaries without relying on test order or external state.
- Use as many assertions as needed to establish one behavior; do not split
  a coherent scenario into multiple tests just to enforce one assertion each.
- Prefer the smallest test scope that verifies the change and preserves the
  relevant existing behavior.
- Structure every test body with `# arrange`, `# act` and `# assert` comments,
  in that order, separated by blank lines.
- Mock with `@patch(...)` decorators instead of `with patch(...)` context
  managers; the mock is passed as a test argument.
- Put shared test data in `conftest.py` as fixtures, not module-level
  constants, so each test gets a fresh copy it can modify safely. Data used
  by a single test file may stay in that file, but still as a fixture.

If the repository already uses a different test style, follow the repository.
