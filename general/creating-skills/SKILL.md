---
name: creating-skills
description: Instructions for authoring, structuring, and formatting skills; use when designing, creating, or auditing agent skills. Do not use for authoring AGENTS.md rule files (use creating-rules instead) or installing skills into agent environments (use installing-skills instead).
---

# Creating Skills

Instructions for authoring, structuring, and formatting agent skills.
Use this skill when designing, creating, or auditing agent skills.

- **Include YAML frontmatter:** Include frontmatter with a `name` matching the directory name and a `description` specifying both invocation triggers and explicit negative triggers to prevent competing skills from falsely activating simultaneously.
  - Example:

    ```yaml
    ---
    name: migrating-databases
    description: Instructions for creating, validating, and applying relational database schema migrations; use when modifying database tables, constraints, or migration scripts. Do not use for designing new relational schemas from scratch; use creating-relational-databases instead.
    ---
    ```
- **Format skill names:** Name each skill directory using lowercase kebab-case with a single `-ing` verb expressing the workflow phase or action (when) followed by a noun or noun phrase expressing the subject (what).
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
- **Add top-level heading:** Begin with a single top-level heading reflecting the scope and place it under the YAML frontmatter.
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
- **Prevent overlap and contradiction:** Never include overlapping or contradicting instructions. If two or more instructions significantly overlap the user should be notified.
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
- **Scope and split skills by workflow phase:** Map each `SKILL.md` to one cohesive capability or sequential workflow with a clear trigger boundary. Keep rules used together in the same phase and steps of a single linear pipeline inside one `SKILL.md`, and never split by micro-topic within the same phase because overlapping descriptions cause competing triggers and missed activations. Split a skill into separate skills only when both conditions hold:
  1. **Independent triggers:** The tasks happen during different phases of work, such as implementing code versus writing tests or authoring commits, rather than running together on the same task.
  2. **Low co-activation:** A single task rarely needs both rule sets at the same time.
- **Manage context budgets with routed references:** Keep `SKILL.md` lean by placing only core decision logic, guardrails, and always-on rules directly inside it, and offload heavy lookup material such as schemas, large templates, or situational edge cases into a `references/` subfolder. Never move critical always-on rules into `references/` because the agent harness does not auto-load reference files. Whenever `SKILL.md` points to a file in `references/`, write a mandatory conditional routing instruction rather than a vague pointer.
  - Examples:
    ```markdown
    - **Anti-pattern:** "See references/migrations.md for details."
    ```
    ```markdown
    - **Correct:** "If the task involves zero-downtime table rewrites, you MUST read `references/migrations.md` before proceeding."
    ```
- **Keep skills agent-agnostic:** Write instructions so any agent can follow them without hardcoding a specific agent's name, proprietary tools, or harness-specific directory paths outside of examples.
- **Avoid clashing with harness functionality:** Never write skill instructions that conflict with or duplicate built-in agentic harness functionality, and notify the user if a clash or duplication is detected.
- **Store skills in the canonical repository:** Always create and update skills inside the user's canonical skills repository as their default location rather than authoring them directly inside an installed agent directory, and then install them using the `installing-skills` skill.
  - Example:
    ```txt
    ~/Documents/Source-Code/skills/
    ```
- **Audit skills after every change:** Whenever a skill is added or updated, sweep the affected skill against every rule in this skill—including YAML frontmatter with negative triggers, naming, single-heading formatting, sentence limits, phase-based scoping, agent-agnostic wording, and cross-skill overlap or contradiction—and notify the user of any overlap, contradiction, or harness clash before finishing.
