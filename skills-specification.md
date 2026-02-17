### Summary: The Complete Guide to Building Skills for Claude

**Skills** are packaged sets of instructions contained within a folder that teach Claude how to perform specific, repeatable tasks or workflows. By teaching Claude these processes once, users can ensure consistency across conversations without re-explaining preferences or domain expertise.

#### **1. Core Fundamentals**
*   **Structure:** A skill consists of a required **`SKILL.md`** file (Markdown with YAML frontmatter) and optional folders for `scripts/`, `references/`, and `assets/`.
*   **Progressive Disclosure:** Skills utilize a three-level system to minimize token usage:
    *   **Level 1 (YAML frontmatter):** Always loaded; tells Claude when to use the skill.
    *   **Level 2 (SKILL.md body):** Loaded only when the skill is deemed relevant to the task.
    *   **Level 3 (Linked files):** Additional documentation in the folder that Claude navigates only as needed.
*   **Portability:** Skills are designed to work identically across **Claude.ai, Claude Code, and the API**.

#### **2. Planning and Design**
Effective skills begin with concrete use cases, typically falling into three categories:
*   **Document & Asset Creation:** Producing high-quality, consistent outputs like code or presentations using style guides.
*   **Workflow Automation:** Managing multi-step processes with consistent methodology.
*   **MCP Enhancement:** Providing workflow guidance for Model Context Protocol (MCP) tools. While MCP provides the "tools and ingredients," a skill provides the "recipe" or instructions on how to use them effectively.

#### **3. Technical Requirements**
*   **Strict Naming:** The main file must be exactly **`SKILL.md`** (case-sensitive), and the skill folder should use **kebab-case** (e.g., `my-cool-skill`). 
*   **YAML Frontmatter:** This must include a `name` (matching the folder) and a `description`. The description is critical as it must define both **what** the skill does and **when** it should trigger (the specific phrases or tasks that activate it).
*   **Security:** Descriptions must be under 1024 characters and cannot contain XML tags (`<` or `>`).

#### **4. Development and Testing**
*   **Iterative Approach:** Creators are encouraged to iterate on a single challenging task first before expanding coverage. 
*   **Success Metrics:** Performance is measured by **trigger accuracy** (loading at the right time), **functional success** (completing the workflow), and **efficiency** (reducing tool calls and tokens compared to a baseline).
*   **Skill-Creator:** Claude has a built-in `skill-creator` skill that can help users generate `SKILL.md` files from natural language descriptions and review them for common issues.

#### **5. Advanced Patterns and Troubleshooting**
*   **Common Patterns:** These include **sequential orchestration** (step-by-step orders), **multi-MCP coordination** (spanning different services), and **domain-specific intelligence** (embedding specialized logic like compliance checks).
*   **Troubleshooting:** 
    *   If a skill **undertriggers**, the description needs more detail and trigger phrases.
    *   If a skill **overtriggers**, add negative triggers or clarify the scope.
    *   If Claude **ignores instructions**, make them more concise, use bullet points, or add "performance notes" to encourage thoroughness.

#### **6. Distribution**
Skills can be shared by zipping the folder and uploading it via **Settings > Capabilities > Skills** in Claude.ai, or by placing it in the Claude Code directory. For enterprise users, admins can deploy skills workspace-wide with automatic updates.

***

**Would you like me to create a tailored report detailing the specific technical requirements for the YAML frontmatter or perhaps a quiz to test your knowledge of these skill-building concepts?**