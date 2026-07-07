# Persona Review Framework — 작업 지침

이 리포지토리는 페르소나 기반 문서 리뷰/평가 프레임워크다. 코드가 아니라 **페르소나 정의(마크다운) + 에이전트 + 스킬**로 구성된다.

## 반드시 지킬 것

- 페르소나 관련 작업(의견, 평가, 토론, 작성, 관리)은 해당 스킬(`/persona-opinion`, `/persona-review`, `/persona-panel`, `/persona-draft`, `/persona-manage`)의 절차를 따른다. 임의 절차로 대체하지 않는다.
- 페르소나 선택이 필요하면 `personas/registry.md`의 자동 선택 규칙을 따른다.
- 정량 평가는 `personas/_templates/scoring-rubric.md`의 배점·채점 가이드·루프 규칙을 따른다. 기준을 임의로 바꿔 통과시키지 않는다.
- **CTO 페르소나 호출 시 해당 테마의 `personas/cto-memory/*.md`를 반드시 함께 로드**한다.
- 페르소나 파일을 수정하면 버전·최종 업데이트 갱신 + `personas/_changelog.md` 기록 + (구조 변경 시) `registry.md`/`.claude/agents/` 동기화까지가 한 단위 작업이다.
- 페르소나 정의 3종 세트: `personas/<id>.md`(정의) ↔ `personas/registry.md`(목록) ↔ `.claude/agents/persona-<id>.md`(에이전트). 항상 함께 유지한다.

## 산출물 위치

- 평가/토론 리포트 → `reviews/`, 작성 자료 → `drafts/`, 자동 수정본 → `revisions/`, 반영된 회의록 → `minutes/`
- 산출물 파일명: `YYYY-MM-DD-<주제slug>-<유형>.md`

## 문체

- 페르소나 산출물은 기본 한국어, 각 페르소나의 말투와 관점을 유지한다. 페르소나 간 관점을 평균화하지 않는다.
