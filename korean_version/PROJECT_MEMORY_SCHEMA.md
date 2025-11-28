# 🏛️ Project Architecture Schema

이 파일은 `PROJECT_MEMORY.md`가 작성될 때 반드시 따라야 하는 구조와 규칙(Schema)을 정의합니다.

## 작성 원칙
1. **거시적 관점 유지:** 세세한 함수 단위가 아닌, 프로젝트 전체를 관통하는 규칙을 적는다.
2. **불변성:** 자주 바뀌는 내용은 적지 않는다.

## 필수 포함 항목 및 구조

### 1. Project Identity
- **Project Name:** 프로젝트 명
- **Mission Statement:** 이 프로젝트가 해결하고자 하는 궁극적인 문제와 목적

### 2. High-Level Architecture
- **Design Pattern:** 적용된 아키텍처 패턴 (e.g., Clean Architecture, MVC)
- **Data Flow:** 데이터가 흐르는 대략적인 방향

### 3. Tech Stack & Decisions
- **Core Stack:** 언어, 프레임워크 (버전 포함)
- **Infra/DB:** 데이터베이스, 캐시, 배포 환경
- **Key Libraries:** 프로젝트의 성격을 결정짓는 핵심 라이브러리

### 4. Directory Structure Strategy
- 주요 폴더 트리와 각 폴더가 가지는 '책임'과 '역할'을 명시한다.
- 특정 파일이 어디에 위치해야 하는지에 대한 규칙을 적는다.

### 5. Global Coding Conventions
- **Naming:** 변수, 파일, 클래스 명명 규칙
- **Error Handling:** 전역 에러 처리 전략