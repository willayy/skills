---
name: writing-code
description: Instructions for writing clean, flat, formatted implementation code; use when writing, formatting, or refactoring functions and statements.
---

# Writing Code

Instructions for writing and formatting function bodies, control flow, expressions, and dependencies. Use this skill when implementing or refactoring code.

- **Avoid nested calls:** Store return values in intermediate variables before passing them into other functions instead of nesting calls.
  - Example:
    ```py
    # Violation
    result = process_user(fetch_account(get_user_id()))
    ```
- **Limit indenting and nesting depth:** Restrict nesting depth to at most one level from the root level of a function, file, or class, except for switch statements.
  - Example:
    ```py
    # Violation
    for i in range(a):
        for j in range(b):
            # Already illegal
            for k in range(c):
                # Very illegal...
                ...
    ```
- **Minimize branching logic:** Prefer linear, straight-line execution using sequential statements and direct expressions instead of conditional branches whenever possible.
  - Example:
    ```py
    # Violation
    if value < 0:
        clamped = 0
    elif value > 100:
        clamped = 100
    else:
        clamped = value

    # Preferred
    lower_bounded = max(value, 0)
    clamped = min(lower_bounded, 100)
    ```
- **Enforce line limits:** Wrap or split code lines so none exceed 100 characters.
- **Limit anonymous functions:** Restrict anonymous functions to short maps or predicates that stay within the 100-character line limit.
  - Example:
    ```py
    # Violation
    users = map(lambda user: format_profile(user.id, user.attributes) if user.is_active else default_profile(user.id), dataset)
    ```
- **Prefer basic functional programming functions:** Strive to use the eight basic functional programming functions (`map`, `filter`, `reduce`, `flatMap`, `find`, `every`/`some`, `zip`, and `compose`) or their language equivalents instead of manual loops whenever possible.
- **Do not generate comments and documentation:** Omit code comments and documentation unless explicitly requested by the user.
- **Do not use default arguments:** Require callers to pass all arguments explicitly instead of defining default parameter values in function signatures.
- **Do not use default returns:** Handle every conditional branch with explicit return values rather than relying on fallthrough default returns.
- **Reuse open source and standard library:** Use existing functionality from standard libraries or open-source packages instead of reimplementing solutions.
- **Use linting and formatting tools:** Run available workspace linting and formatting tools to validate and format code whenever present.
- **Do not generate tests:** Omit writing tests unless explicitly requested by the user.
