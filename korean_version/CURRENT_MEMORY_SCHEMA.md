# ⚡ Current State Schema

이 파일은 `CURRENT_MEMORY.md`가 작성될 때 반드시 따라야 하는 구조와 규칙(Schema)을 정의합니다.

## 작성 원칙
1. **계층적 구조:** 작업은 반드시 `Goal > Sub-Goal > Task`의 위계질서를 가져야 한다.
2. **동기화:** Todo List는 현재 진행 중인 Task와 논리적으로 연결되어야 한다.
3. **인과관계 기록:** 로그는 단순 행위가 아닌 '변경과 결과' 중심으로 기록한다.

## 필수 포함 항목 및 구조

### 1. Hierarchy of Focus (작업 계층)
- **Lv1. Epic Goal:** 프로젝트의 현재 거시적 목표 (예: 결제 시스템 구축)
  - **Lv2. Sub-Goal:** Epic을 달성하기 위한 중간 목표 (예: PG사 API 연동)
    - **Lv3. Current Task:** 지금 당장 코드를 치고 있는 구체적 작업 (최하위 단위)

### 2. Active Todo List (Current Task 전용)
- 위 `Lv3. Current Task`를 완료하기 위해 필요한 세부 스텝들만 나열한다.
- 작업이 끝나면 이 리스트는 초기화된다.

### 3. Known Issues & Blockers
- 현재 해결되지 않은 버그나, 개발을 막고 있는 장애물.
- **Format:** `[이슈 유형] 증상 설명 (관련 파일)`

### 4. Development Log (Change & Impact)
- 최근 5개의 작업 내역을 아래 양식으로 기록한다.
- **Format:**
  - **Task:** [무엇을 구현했는가]
  - **Changes:** [어떤 파일이 수정되었고, 어떤 환경설정이 변했는가]
  - **Impact:** [이 작업의 결과로 시스템이 어떻게 달라졌는가]