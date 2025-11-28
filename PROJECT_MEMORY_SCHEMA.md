# 🏛️ Project Architecture Schema

This file defines the structure and rules (Schema) that must be followed when writing `PROJECT_MEMORY.md`.

## Writing Principles
1. **Macro Perspective:** Focus on project-wide rules, not specific function details.
2. **Immutability:** Do not include information that changes frequently.

## Required Sections & Structure

### 1. Project Identity
- **Project Name:** Name of the project.
- **Mission Statement:** The ultimate problem this project solves and its purpose (1-2 sentences).

### 2. High-Level Architecture
- **Design Pattern:** Applied architectural patterns (e.g., Clean Architecture, MVC).
- **Data Flow:** The general direction of data flow.

### 3. Tech Stack & Decisions
- **Core Stack:** Language, Framework (including versions).
- **Infra/DB:** Database, Cache, Deployment environment.
- **Key Libraries:** Core libraries that define the project's character.

### 4. Directory Structure Strategy
- The main folder tree and the 'Responsibility' and 'Role' of each directory.
- Rules regarding where specific files should be located.

### 5. Global Coding Conventions
- **Naming:** Naming rules for variables, files, and classes.
- **Error Handling:** Global error handling strategy.