---
name: writing-code
description: Instructions for writing clean, flat, formatted implementation code, naming identifiers, scoping functions, and hiding internal state; use when writing, naming, formatting, or refactoring functions, variables, and statements. Do not use for organizing modules, folders, or packages (use architecting-software instead) or writing tests (use testing-code instead).
---

# Writing Code

Instructions for writing and formatting function bodies, naming identifiers, scoping functions, hiding internal state, and structuring control flow and expressions. Use this skill when implementing, naming, or refactoring code.

- **Avoid nested calls:** Store return values in intermediate variables before passing them into other functions instead of nesting calls.
  - Example:
    ```py
    # Violation
    result = process_user(fetch_account(get_user_id()))
    ```
- **Limit indenting and nesting depth:** Restrict nesting depth to at most one level from the root level of a function, file, or class, except for switch statements and single-level local block scopes used to limit temporary variable lifetimes.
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
- **Scope functions by reuse and visibility:** Never extract or name a block of code unless it is reused, recursive, needs to be tested in isolation, or is required to stay within the one-level nesting depth limit:
  1. **Inline or local block scope:** Keep code executed once in a linear sequence flat inside the parent function, using single-level local block scopes (`{ ... }`) where supported to limit temporary variable lifetimes.
  2. **Local or nested scope:** Trap logic reused two or more times or recursive exclusively within a single parent function inside that parent function's lexical scope so outside callers cannot depend on it; use a named capturing closure or nested function when it needs outer local variables, or a pure inner function when it only needs explicit arguments, while keeping its body within the one-level nesting limit.
  3. **Module or file scope:** Define a private module-level helper only when logic is reused in two or more different places within the same module (never when reused only inside a single function, where it belongs in a local inner function or closure), is complex enough to warrant a direct unit test, or is extracted to avoid exceeding the one-level nesting depth limit.
  4. **Public API:** Export a function only when external modules need it to interact with the module's domain concept or external boundary.
- **Hide internal state and implementation details:** Mark internal fields, state, and helpers as private or internal while exposing only a minimal, comprehensive public interface for clients.
- **Follow verb-preposition-noun function naming:** Name functions using a verb-(optional) preposition-noun structure, adding prepositions whenever applicable.
- **Avoid single-letter variable names:** Replace single-letter variable names with descriptive identifiers throughout codebases.
- **Avoid abbreviations:** Spell out words completely in variable names without abbreviations.
- **Follow language-specific case styles:** Format identifier names according to the casing conventions of the target programming language.
- **Avoid types in names:** Omit data types and type descriptors from variable and parameter names.
- **Avoid Base or Abstract in names:** Omit `Base` or `Abstract` from class names so semantic role is conveyed by the class or type definition.
- **Use types instead of units:** Represent units of measurement using dedicated custom types rather than primitive types.
  - Examples:
    ```py
    # Anti-pattern
    delay: int
    ```
    ```py
    # Correct
    delay: Seconds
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
- **Limit anonymous functions:** Restrict unnamed inline anonymous functions to short maps or predicates that stay within the 100-character line limit.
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
- **Use linting and formatting tools:** Run available workspace linting and formatting tools to validate and format code whenever present, deferring to any language-specific skill that mandates its own validation tools.
- **Do not generate tests:** Omit writing tests unless explicitly requested by the user.
