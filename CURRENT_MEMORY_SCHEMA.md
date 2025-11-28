# ⚡ Current State Schema

This file defines the structure and rules (Schema) that must be followed when writing `CURRENT_MEMORY.md`.

## Writing Principles
1. **Hierarchical Structure:** Work must follow the hierarchy of `Goal > Sub-Goal > Task`.
2. **Synchronization:** The Todo List must be logically connected to the current Task.
3. **Causality Recording:** Logs must focus on 'Changes and Impacts', not just actions.

## Required Sections & Structure

### 1. Hierarchy of Focus
- **Lv1. Epic Goal:** The current macro goal of the project (e.g., Build Payment System).
  - **Lv2. Sub-Goal:** Intermediate goal to achieve the Epic (e.g., PG API Integration).
    - **Lv3. Current Task:** The specific task being performed right now (Lowest unit).

### 2. Active Todo List (For Current Task Only)
- List only the detailed steps required to complete the `Lv3. Current Task` above.
- This list is reset when the task changes.

### 3. Known Issues & Blockers
- Unresolved bugs or obstacles hindering development.
- **Format:** `[Issue Type] Symptom Description (Related File)`

### 4. Development Log (Change & Impact)
- Record the last 5 work entries using the format below.
- **Format:**
  - **Task:** [What was implemented]
  - **Changes:** [Which files were modified and what environment settings changed]
  - **Impact:** [How the system changed as a result of this work]