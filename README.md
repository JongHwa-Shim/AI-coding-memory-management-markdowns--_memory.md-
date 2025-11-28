# 🧠 AI Coding Memory Management Markdowns

  - **For Korean Users:** Please use the markdown files located in `/korean_version`\!<br>The prompts in that directory are translated into Korean so that the coding assistant will understand and respond in Korean.

> **"Context is King."**
>
> When switching between various AI coding assistants like Gemini, Claude, or ChatGPT, or when starting a new session due to token context limits, maintaining the coding context often requires repetitive inputs like "Summarize what we've done so far" or "Your task is to...".
>
> This repository is a markdown prompt protocol designed to perfectly maintain the project's **Context** and **Working Memory**.

## 🌟 Why Use This?

When you switch coding tools, the previous workflow and rules are often broken.
This repository solves this problem by using **two markdown files** as the AI's **External Memory**.

1.  **Long-Term Memory (`PROJECT_MEMORY.md`):** Project architecture, rules, tech stack (Almost Immutable).
2.  **Short-Term Memory (`CURRENT_MEMORY.md`):** Current work status, active errors, change logs (Mutable).

By using this protocol, you don't need to repeat "Explain this project" every time you change AIs. You can **copy a single prompt and immediately jump back into the workflow.**

-----

## 📂 Repository Structure

This system consists of **Memory Schema (Definitions)**, **Memory (Actual Data)**, and **Prompt (Execution Tools)**.

```bash
ai-coding-memory-prompts/
├── 📄 PROJECT_MEMORY.md          # [Memory] Long-term memory (Blueprint)
├── 📄 CURRENT_MEMORY.md         # [Memory] Short-term memory (Status Board)
├── ⚙️ PROJECT_MEMORY_SCHEMA.md   # [Memory Schema] Structure definition for ARCH file
├── ⚙️ CURRENT_MEMORY_SCHEMA.md  # [Memory Schema] Structure definition for STATE file
├── 🚀 init_project.md          # [Prompt] Master prompt for project kickoff
└── 🔄 update_project.md        # [Prompt] Master prompt for dev/maintenance
```

-----

## 🚀 How to Use

### Step 1. Setup

Download (or copy) the two schema files, `PROJECT_MEMORY_SCHEMA.md` and `CURRENT_MEMORY_SCHEMA.md`, and place them in the root directory of your project.

### Step 2. Project Initialization

Use this when starting a new project or introducing this system to an existing one.

1.  Copy the content of `init_project.md` into the AI chat (Gemini/Claude).
      * It is also fine to reference the file using the mention feature (e.g., `@init_project.md`).
2.  Input your project description and requirements in detail, just as you normally would.
3.  The AI will generate the initial code and create the `PROJECT_MEMORY.md` and `CURRENT_MEMORY.md` files.

### Step 3. Update Project

This is the routine to follow every time you request a task from the AI coding assistant.

1.  Paste the content of `update_project.md` into the chat or reference it via mention (`@update_project.md`).
2.  Input your modification requests or new requirements as usual.
3.  The AI will perform the requested task and **update `CURRENT_MEMORY.md`**.

The updated `CURRENT_MEMORY.md` becomes the 'save file' for your next session.

-----

## 📝 File Details
### 1, Memory Files
Core files that store the project's long-term and short-term memories.
- `PROJECT_MEMORY.md`: Contains information on the project's long-term goals and vision, including tech stack, directory structure, and coding conventions.

- `CURRENT_MEMORY.md`: Contains frequently updated information such as ongoing coding tasks and short-term goals.

### 2\. Memory Schema Files

Markdown files that define the format and content of the Memory Files (`PROJECT_MEMORY.md`, `CURRENT_MEMORY.md`).

  * **`PROJECT_MEMORY_SCHEMA.md`**: Defines essential items such as tech stack, directory structure, and coding conventions.
  * **`CURRENT_MEMORY_SCHEMA.md`**: Defines the hierarchy of work (Goal \> Task) and the format for writing logs.

### 3\. Prompt Files

A set of commands to control the AI.

  * **`init_project.md`**: "Initialize the project based on user requirements. Create `PROJECT_MEMORY.md` and `CURRENT_MEMORY.md` based on `*_SCHEMA.md`."
  * **`update_project.md`**: "Perform coding tasks based on user requests, referencing `PROJECT_MEMORY.md` and `CURRENT_MEMORY.md` to solve problems. When finished, log the work in `CURRENT_MEMORY.md`."

-----

## 💡 Tips

  * **Custom Instructions:** If you register the content of `update_project.md` as a 'Custom Instruction' in your favorite AI tool (e.g., VS Code Extension), you won't need to copy it every time.
  * **Commit Messages:** If you commit to Git whenever `CURRENT_MEMORY.md` is updated, the project's work history is automatically managed in detail.

## 📜 License

MIT License

---
# 🧠 AI Coding Memory Management Markdowns (한국어 버전)
- 한국어 사용자는 `/korean_version`의 markdown 파일을 사용하세요!<br>파일의 프롬프트 내용들이 한국어로 번역되어 코딩 어시스턴트가 한국어로 이해하고 응답할겁니다.

> **"Context is King."**
>
> Gemini, Claude, ChatGPT 등 여러 AI 코딩 어시스턴트를 오가며 작업할 때, 토큰 컨텍스트 길이 제한으로 새로운 세션의 코딩 어시스턴트와 작업을 이어가야할 때, 코딩 맥락을 유지하기 위해서 매번 "지금까지의 작업 내용을 요약해"라던가, "너가 지금 해야하는 일은~~"과 같은 요청을 매번 입력해야 했습니다.
이 레포는 프로젝트의 **맥락(Context)**과 **작업 기억(Working Memory)**을 완벽하게 유지하기 위한 마크다운 프롬프트 프로토콜입니다.

## 🌟 Why Use This?

AI 코딩 툴을 하나만 쓰다가 다른 툴로 넘어가면, 이전까지의 작업 흐름과 규칙이 끊기기 마련입니다.
이 저장소는 **두 가지 마크다운 파일**을 AI의 **외부 기억 장치(External Memory)**로 사용하여 이 문제를 해결합니다.

1.  **장기 기억 (`PROJECT_MEMORY.md`):** 프로젝트의 아키텍처, 규칙, 기술 스택 (거의 불변) 
2.  **단기 기억 (`CURRENT_MEMORY.md`):** 현재 작업 중인 내용, 에러, 변경 로그 (가변)

이 프로토콜을 사용하면 AI가 바뀔 때마다 "이 프로젝트 설명해줘"라고 반복할 필요 없이, **프롬프트 복사 한 번으로 즉시 업무에 투입**될 수 있습니다.

---

## 📂 Repository Structure

이 시스템은 **Memory Schema(기억 형식 정의)** 와 **Memory(실제 기억)**, 그리고 **Prompt(실행 도구)**로 구성됩니다.

```bash
ai-coding-memory-prompts/
├── 📄 PROJECT_MEMORY.md          # [Memory] 프로젝트의 장기 기억 (설계도)
├── 📄 CURRENT_MEMORY.md         # [Memory] 프로젝트의 단기 기억 (작업 현황판)
├── ⚙️ PROJECT_MEMORY_SCHEMA.md   # [Memory Schema] ARCH 파일이 따라야 할 구조 정의서
├── ⚙️ CURRENT_MEMORY_SCHEMA.md  # [Memory Schema] STATE 파일이 따라야 할 구조 정의서
├── 🚀 init_project.md # [Prompt] 프로젝트 착수용 마스터 프롬프트
└── 🔄 update_project.md         # [Prompt] 개발/유지보수용 마스터 프롬프트
```
---
## 🚀 How to Use
### Step 1. Setup (설치)
프로젝트의 최상위 루트(Root)에 `PROJECT_MEMORY_SCHEMA.md`, `CURRENT_MEMORY_SCHEMA.md` 파일 2개를 다운로드(또는 복사)하여 배치합니다.

### Step 2. Project Initialization
새 프로젝트를 시작하거나, 기존 프로젝트에 이 시스템을 도입할 때 사용합니다.

1. AI 채팅창(Gemini/Claude)에 `init_project.md`의 내용을 복사해 넣습니다. 
멘션 기능을 사용해서 해당 markdown 파일을 참조해도 괜찮습니다(`@init_project.md`).

2. 평소처럼 프로젝트에 대한 설명과 요구사항을 세세하게 입력합니다.

3. AI가 최초 코드 생성과 함께 `PROJECT_MEMORY.md`와 `CURRENT_MEMORY.md` 파일을 생성해 줍니다.

### Step 3. Update Project
AI 코딩 어시스턴트에게 작업을 요청할때마다 해야하는 루틴입니다.

1. `update_project.md`의 내용을 AI 채팅창에 붙여넣거나 멘션을 통해 해당 파일을 참조겁니다(`@update_project.md`).

2. 평소처럼 프로젝트에 대한 수정사항이나 요청사항을 입력합니다.

3. AI가 요청된 작업을 수행하고 `CURRENT_MEMORY.md`를 업데이트합니다.

업데이트된 `CURRENT_MEMORY.md`는 다음 세션을 위한 '세이브 파일'이 됩니다.

## 📝 File Details
### 1. **Memory Files**
프로젝트에 대한 장기기억 및 단기기억을 기록하는 핵심적인 파일입니다.

- `PROJECT_MEMORY.md`: 기술 스택, 디렉토리 구조, 코딩 컨벤션 등 프로젝트의 장기적인 목표 및 비전 정보 함유.

- `CURRENT_MEMORY.md`: 현재 수행하고 있는 코딩 작업, 단기적 목표 등 빈번하게 수정되는 정보 함유.

### 2. **Memory Schema Files**
Memory Files(`PROJECT_MEMORY.md`, `CURRENT_MEMORY.md`)들의 형식과 내용을 정의하는 markdown 파일입니다.

- `PROJECT_MEMORY_SCHEMA.md`: 기술 스택, 디렉토리 구조, 코딩 컨벤션 등 필수 항목 정의.

- `CURRENT_MEMORY_SCHEMA.md`: 작업의 계층 구조(Goal > Task)와 로그 작성 양식 정의.

### 3. **Prompt Files**
AI를 제어하는 명령어 집합입니다.

- `init_project.md`: "사용자 요청사항을 기반으로 프로젝트를 초기화해. `*_SCHEMA.md`를 기반으로 `PROJECT_MEMORY.md`와 `CURRENT_MEMORY.md`도 만들어."

- `update_project.md`: "사용자 요청에 따라 코딩을 수행하되 `PROJECT_MEMORY.md`와 `CURRENT_MEMORY.md`를 참고해서 문제를 해결해. 끝나면 `CURRENT_MEMORY.md`에 작업 로그도 남겨."

## 💡 Tips
- **Custom Instructions:** 자주 사용하는 AI 툴(VS Code Extension 등)에 `update_project.md`의 내용을 'Custom Instruction'으로 등록해두면 매번 복사할 필요가 없어 편리합니다.

- **Commit Message:** `CURRENT_MEMORY.md`가 업데이트될 때마다 Git 커밋을 하면, 프로젝트의 작업 이력이 자동으로 상세하게 관리됩니다.

## 📜 License
MIT License