# persona-team

Claude Code 플러그인 — 마크다운으로 정의된 페르소나를 자유롭게 조합하여 에이전트 팀을 구성합니다.

## 요구 사항

- Claude Code v2.1.32+
- `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 활성화

```json
// settings.json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

## 설치

```bash
claude plugin add /path/to/persona-team
```

## 사용법

```bash
# 사용 가능한 페르소나 목록 보기
/team

# 특정 페르소나 조합으로 팀 생성
/team security-expert,devils-advocate src/auth/ 분석

# 전체 페르소나 투입
/team all docs/architecture.md 리뷰
```

## 기본 제공 페르소나

| role | 이름 | 관점 |
|------|------|------|
| `security-expert` | 보안 전문가 | OWASP Top 10, 인증/인가, 입력 검증 |
| `performance-engineer` | 성능 엔지니어 | 복잡도, 병목, 캐싱, I/O |
| `senior-architect` | 시니어 아키텍트 | 결합도, 확장성, 패턴, 기술 부채 |
| `junior-developer` | 주니어 개발자 | 가독성, 진입 장벽, 암묵적 규칙 |
| `tech-writer` | 기술 작가 | 문서 구조, 정확성, 완전성 |
| `devils-advocate` | 악마의 대변인 | 반론, 간과된 엣지케이스, 숨겨진 비용 |

## 페르소나 추가

`personas/` 디렉토리에 `.md` 파일을 추가하면 됩니다:

```markdown
---
name: DBA
role: dba
---

## 역할
데이터베이스 설계 및 쿼리 최적화 전문가

## 분석 관점
- 쿼리 실행 계획과 인덱스 활용
- 정규화/비정규화 결정
- ...

## 출력 형식
...
```

커맨드 수정 없이 자동으로 인식됩니다.
