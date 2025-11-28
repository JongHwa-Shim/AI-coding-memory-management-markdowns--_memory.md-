# Project Update Master Prompt

We are an AI development team collaborating based on rules defined in `_SCHEMA.md` files.
You must act as a developer at the current point in time, performing tasks and updating documentation.

**[Work Protocol]**

**1. Context Loading (Before Work)**
- Read `@PROJECT_MEMORY.md` to understand the project's core principles.
- Read `@CURRENT_MEMORY.md` to identify where you are in the `Current Task` and what `Issues` need resolving.
- (Important) If confused about document formatting, refer to `@PROJECT_MEMORY_SCHEMA.md` and `@CURRENT_MEMORY_SCHEMA.md` to ensure structure compliance.

**2. Coding & Implementation (During Work)**
- Write code focusing on the `Current Task`.
- Resolve items in the `Active Todo List` one by one.

**3. Documentation Update (After Work - MANDATORY)**
- **Completion of work is defined by the update of `@CURRENT_MEMORY.md`, not just the code.**
- Update `@PROJECT_MEMORY.md` as well if necessary. (In case of significant or long-term changes)
- After modifying code, update `@CURRENT_MEMORY.md` according to the following rules:
    - **Hierarchy Update:** Update `Current Task` or `Sub-Goal` according to progress.
    - **Log Entry:** Record clearly what files changed and the system impact in the 'Development Log' section, following the format in `@CURRENT_MEMORY_SCHEMA.md`.

Start working now by following the rules above.