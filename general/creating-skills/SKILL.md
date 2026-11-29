---
name: creating-skills
description: Instructions for authoring and formatting skills; use when designing, creating, or auditing agent skills.
---

# Creating Skills

Instructions for authoring and formatting skills.
Use this skill when designing, creating, or auditing agent skills.

- **Include YAML frontmatter:** Include frontmatter with a `name` matching the directory name and a `description` specifying invocation triggers.
  - Example:

    ```yaml
    ---
    name: migrating-databases
    description: Instructions for creating, validating, and applying relational database schema migrations; use when modifying database tables, constraints, or migration scripts.
    ---
    ```
- **Format skill names:** Name each skill directory using lowercase kebab-case with a single `-ing` verb followed by a noun or noun phrase.
  - Examples:
    ```txt
    writing-python
    ```
    ```txt
    creating-relational-databases
    ```
    ```txt
    reviewing-text
    ```
    ```txt
    answering-questions
    ```
- **Add top-level heading:** Begin with a single top-level heading reflecting the scope, place it under the YAML frontmatter.
  - Example:

    ```markdown
    ---
    <Some YAML frontmatter>
    ---

    # Migrating Databases
    ```
- **Write single-paragraph intro:** Place one intro paragraph under the top-level title specifying the purpose of the skill and its invocation triggers.
  - Example:

    ```markdown
    Instructions for creating, validating, and applying relational database schema migrations. Use this skill when modifying database tables, constraints, or migration scripts.
    ```
- **Write action-oriented instructions:** Formulate instructions as action-oriented rules that dictate specifically how to perform a task, never general "what to do" statements that leave execution up to interpretation.
  - Examples:
    ```markdown
    - **Anti-pattern:** "Write good error handling."
    ```
    ```markdown
    - **Correct:** "Catch specific exceptions, log the failure details, and return an explicit error status."
    ```
- **Prevent overlap and contradiction:** Never include overlapping or contradicting instructions. If two or more instructions significantly overlap the user should be notifired.
- **Format instructions:** Format instructions as top-level bullet points, using bold text for the generic action followed by a description for exacts. If an instruction requires a procedure, place indented enumerated steps directly beneath its top-level bullet point. Place examples directly beneath the rule as indented bullet points starting with `- Example:` or `- Examples:`, using fenced code blocks (```` ``` ``` ````) to contain each individual example.
  - Examples:
    ````markdown
      - **Validate input schema:** Reject requests with missing required fields and return a 400 status code.
        - Example:
          ```json
          {"error": "Missing required field: email"}
          ```
    ````
    ```markdown
      - **Update configuration:** Follow these steps when modifying configuration files:
        1. **Inspect configuration:** Read the existing config file before making changes.
        2. **Apply updates:** Write the modified values and validate the schema.
    ```
- **Limit instruction length:** Keep each instruction to 1–10 sentences, using as few as needed to clearly convey the rule. Notify the user if an instruction requires more sentences, as it is likely too complicated or vague.
- **Omit extra sections:** Do not use intermediate section headers (`##`) or any sections outside the YAML frontmatter, top-level heading, intro paragraph, and instruction list.
- **Limit skill scope:** Restrict each skill to instructions for one type of task, never more.
- **Keep skills agent-agnostic:** Write instructions so any agent can follow them without hardcoding a specific agent's name, proprietary tools, or harness-specific directory paths outside of examples.
- **Avoid clashing with harness functionality:** Never write skill instructions that conflict with or duplicate built-in agentic harness functionality, and notify the user if a clash or duplication is detected.
