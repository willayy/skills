---
name: testing-code
description: Instructions for executing code safely, writing inline regression tests, and marking AI-generated tests; use when running project code or writing tests.
---

# Testing Code

Instructions for requesting execution permission, verifying refactors with inline regression tests, and labeling agent-authored tests. Use this skill when running code or writing tests.

- **Request permission before running code or tests:** Prompt the user for explicit permission before executing any project code being worked on or running tests.
- **Write inline regression tests:** Run small inline regression tests in the terminal when refactoring to verify that behavior remains invariant.
- **Comment AI-generated tests:** Add a comment directly above every test written by an agent stating `//AI-GENERATED TEST` using the language's comment syntax.
  - Example:
    ```py
    # AI-GENERATED TEST
    ```
