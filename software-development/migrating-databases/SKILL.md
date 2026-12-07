---
name: migrating-databases
description: Instructions for creating, structuring, and managing relational database migrations; use when creating, modifying, or organizing database migration folders and scripts. Do not use for designing new relational schemas or normalization from scratch; use creating-relational-databases instead.
---

# Migrating Databases

Instructions for creating, organizing, and maintaining database migration folders. Use this skill when creating or structuring database migrations.

- **Separate up and down folders:** Organize migration folders inside top-level `up/` and `down/` directories for forward and rollback migrations.
  - Example:
    ```txt
    migrations/
    ├── up/
    └── down/
    ```
- **Name migration folders by date:** Name each migration folder using its ISO date (`YYYY-MM-DD`) in both `up/` and `down/`, appending `-2`, `-3`, and so on for additional migrations created on the same date.
  - Examples:
    ```txt
    up/2026-11-29/
    ```
    ```txt
    up/2026-11-29-2/
    ```
    ```txt
    down/2026-11-29/
    ```
    ```txt
    down/2026-11-29-2/
    ```
