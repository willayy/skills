---
name: architecting-software
description: Instructions for program-level structure, module and package boundaries, cohesion, coupling, separation of concerns, and configuration separation; use when organizing modules, folders, packages, and program architecture. Do not use for writing individual function bodies or statement-level control flow; use writing-code instead.
---

# Architecting Software

Instructions for organizing program structure, module and package boundaries, and architectural separation. Use this skill when structuring applications, modules, folders, and packages.

- **Group modules by domain concept, not technique:** Organize modules by the single invariant, domain concept, or external boundary they own (nouns) rather than by programming technique (verbs such as parsing, formatting, validation, or IO). Keep each unit focused on one domain responsibility so Separation of Concerns and high cohesion align with domain boundaries instead of fragmenting one type across verb-named files.
- **Minimize coupling across components:** Minimize dependencies and state exposure between components while composing focused units through simple, standard interfaces following the Unix principle.
- **Choose module, folder, and package boundaries deliberately:** Place code at the narrowest structural boundary that matches its invariants and dependencies:
  1. **Same file:** Keep a type and every function that accesses its private fields to uphold its invariants in the same module, including its serialization, parsing (`FromStr`/`TryFrom`), and string formatting (`Display`) implementations.
  2. **Separate file:** Create a separate module when code communicates with a distinct external system (such as `db/sqlite`, `fs/lockfile`, `cli`, or `csv`) or wraps a heavy third-party dependency so the rest of the codebase never imports that library directly.
  3. **Folder module:** Split a single file into a folder module (`foo.rs` + `foo/` or `foo/__init__.py`) only when it grows too large to read comfortably (~700–1,000 lines) and contains distinct sub-concepts or adapters that operate purely through the parent module's public API without reaching into private fields.
  4. **Separate package or crate:** Split into a separate package or crate only when you need compiler or linter enforcement of strict dependency direction (such as preventing core domain logic from importing database or CLI libraries), compile-time or build caching isolation, or independent reuse across multiple binaries or applications.
- **Apply the Rule of Three for shared boilerplate:** Never create generic utility modules or folders (`utils`, `helpers`, `common`). When three or more modules repeat the same low-level mechanism, extract that mechanism into a focused noun-named tool module (such as `scanner` or `tokens`) or a trait/base interface that knows nothing about higher-level domain types.
- **Avoid storing data in code:** Externalize credentials, mock data, configuration, and lookup constants into dedicated config or data files rather than hardcoding them.
- **Treat code as a liability:** Keep implementations minimal and avoid unnecessary abstractions unless explicitly requested.
