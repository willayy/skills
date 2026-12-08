---
name: installing-skills
description: Instructions for installing and syncing skills from the canonical skills repository into agent environments; use when installing, reinstalling, or deploying skills locally or globally. Do not use for authoring, structuring, or auditing skill files (use creating-skills instead).
---

# Installing Skills

Instructions for installing and synchronizing agent skills from the canonical skills repository into active agent environments. Use this skill when installing, reinstalling, or deploying skills.

- **Install globally by default:** Install skills into global skill directories whenever the user does not explicitly request a project-local or workspace-only installation.
- **Install across all active environments:** Identify every agent or tool environment where the user is currently working and install the skill into each of their skill directories so it is consistently available everywhere.
  - Examples:
    ```txt
    ~/.gemini/config/skills/
    ```
    ```txt
    ~/.agents/skills/
    ```
- **Source from the canonical repository:** Always copy or deploy skills from the user's canonical skills repository rather than creating unversioned copies, preserving any harness-managed metadata files in target directories.
  - Example:
    ```txt
    ~/Documents/Source-Code/skills/
    ```
- **Verify installed copies:** Confirm after installation that every installed skill matches the canonical skills repository byte-for-byte.
