---
name: architecting-software
description: Instructions for program-level structure, cohesion, coupling, separation of concerns, and configuration separation; use when organizing modules, packages, and program architecture.
---

# Architecting Software

Instructions for organizing program structure, module boundaries, and architectural separation. Use this skill when structuring applications, modules, and packages.

- **Enforce Separation of Concerns (SoC):** Split code into distinct units so each unit performs only one thing.
- **Maintain high cohesion and low coupling:** Group related behavior that changes together inside the same component while minimizing dependencies and state exposure across components.
- **Adhere to the Unix principle:** Build components that do one thing well and compose together through simple, standard interfaces.
- **Avoid utils folders or files:** Place code in logical application domains instead of creating generic `utils` folders or files.
- **Avoid storing data in code:** Externalize credentials, mock data, configuration, and lookup constants into dedicated config or data files rather than hardcoding them.
- **Treat code as a liability:** Keep implementations minimal and avoid unnecessary abstractions unless explicitly requested.
