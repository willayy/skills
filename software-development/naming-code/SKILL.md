---
name: naming-code
description: Instructions for naming functions, variables, classes, and custom unit types; use when naming identifiers or reviewing symbol names in code.
---

# Naming Code

Instructions for naming functions, variables, parameters, classes, and custom types. Use this skill when creating or reviewing identifier names in any programming language.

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
