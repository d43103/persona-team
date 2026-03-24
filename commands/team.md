---
description: 페르소나 기반 에이전트 팀 생성
allowed-tools: Read, Glob
---

# 페르소나 기반 에이전트 팀 생성

## 실행 절차

### 1단계: 페르소나 로드

${CLAUDE_PLUGIN_ROOT}/personas/ 디렉토리의 모든 .md 파일을 읽어라.
각 파일의 YAML frontmatter에서 `name`과 `role`을 추출하라.

### 2단계: 인자 파싱

인자 형식: `[페르소나들] [대상/작업]`

- 인자가 없으면: 사용 가능한 페르소나 목록을 표로 보여주고, 사용할 페르소나와 작업 대상을 물어라.
- `all`이면: 모든 페르소나를 사용하라.
- 콤마 구분 role 목록이면: 해당 페르소나만 사용하라. (예: `security-expert,devils-advocate`)
- role과 정확히 매칭되지 않으면: name 필드에서 유사한 것을 찾아 제안하라.

### 3단계: 에이전트 팀 생성

선택된 각 페르소나 파일의 **전체 내용**을 해당 팀원의 생성 프롬프트로 사용하라.

팀 생성 시 다음을 지시하라:
- 각 팀원은 자신의 페르소나에 정의된 역할, 분석 관점, 출력 형식을 엄격히 따를 것
- 모든 팀원은 독립적으로 분석을 완료한 후, 서로의 발견을 공유하고 토론할 것
- 리더는 팀원들의 토론이 끝나면 결과를 종합하여 최종 보고서를 작성할 것

### 사용 예시

```
/team
/team security-expert,devils-advocate src/auth/ 분석
/team all docs/architecture.md 리뷰
/team junior-developer,tech-writer README.md 가독성 검토
```

$ARGUMENTS
