---
name: writing-tests
description: Write, refactor, or prune tests so every assertion proves real behavior at the right boundary without brittle implementation coupling.
---

# Writing Tests

1. **Name the contract first.** Before adding, changing, or deleting a test, state the user action, the observable outcome, and the regression it prevents. Resolve ambiguous behavior before asserting.
2. **Match the boundary to the failure mode.** Test user journeys end-to-end, process/network/database/auth enforcement through the real boundary, and domain invariants with seeded property-based tests (fixed seed, minimal shrunk counterexample, plus explicit examples for known bugs).
3. **Prefer types over trivial tests.** Push structural guarantees into the type system and validate untrusted input at boundaries. Never write tests that mirror static configuration or implementation details.
4. **Assert outcomes, never theater.** Verify observable results through public boundaries. When consolidating or deleting tests, preserve real behavioral coverage.
5. **Report honest proof.** State the exact commands run, what passed, and what stayed unverified. Lower-level passes never prove end-to-end behavior.
