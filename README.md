# Persona Review Framework

가상의 경영진·연구조직장·사업부장 페르소나들이 문서/보고자료/기술 제안을 **의견 개진 → 토론 → 정량 평가 → 개선 루프**로 다각 검증하는 Claude Code 기반 프레임워크.

## 무엇을 할 수 있나

| 하고 싶은 것 | 사용법 |
|---|---|
| 특정 페르소나 한 명의 의견 듣기 | "CTO 페르소나로 이 문서 검토해줘" (에이전트 `persona-cto` 등 개별 호출) |
| 주제에 맞는 페르소나들이 자동으로 의견 개진 | `/persona-opinion <주제 또는 문서>` |
| 정량 평가(100점) + 임계 점수 미달 시 개선 루프 | `/persona-review <문서> [--threshold 80] [--auto-revise]` |
| 페르소나 간 토론으로 쟁점·개선점 도출 | `/persona-panel <주제 또는 문서>` |
| 보고 대상 관점을 반영한 자료 작성 + 자동 완성도 루프 | `/persona-draft <주제> --audience cto,cfo` |
| 페르소나 관리, CTO 회의록 → 메모리 반영 | `/persona-manage ingest-minutes <회의록>` 등 |

## 페르소나 구성 (20종)

- **경영진/스태프 (7)**: CEO, CTO, CFO, COO, 기술전략팀장, Open Innovation/센싱/소싱 담당 임원, 과제관리 부서장(PMO)
- **연구 테마별 조직장 (8)**: AI센터장, Robot센터장, 통신센터장, S/W혁신센터(SE팀)장, Data Intelligence팀장, Platform팀장, Visual Technology팀장, UX랩장
- **삼성전자 DX부문 사업부장 (5)**: MX, VD, DA, NW, HME

전체 목록·키워드·자동 선택 규칙: [`personas/registry.md`](personas/registry.md)

### CTO의 분야별 메모리

CTO 페르소나는 기본 페르소나(`personas/cto.md`)에 **8개 테마 메모리**(`personas/cto-memory/`)를 조합해 동작한다. AI 과제를 검토하면 `cto-memory/ai.md`가, 로봇+AI 융합 과제면 두 메모리가 함께 로드된다. 회의록을 `/persona-manage ingest-minutes`로 넣으면 CTO 발언이 유형별(`[방향]/[지적]/[지시]/[질문]`)로 해당 테마 메모리에 축적되어, 검토 의견이 실제 CTO의 축적된 관점을 반영하게 된다.

## 디렉터리 구조

```
personas/
  registry.md            페르소나 마스터 목록 + 자동 선택 규칙
  _changelog.md          페르소나 변경 이력
  _templates/            페르소나 정의 / 의견 / 리뷰(루브릭) / 토론 / 회의록 템플릿
  <persona-id>.md        페르소나 정의 20종 (관점, 평가 중점, 시그니처 질문, 메모리)
  cto-memory/            CTO 분야별 메모리 8종 (ai, robot, network, se,
                         data-intelligence, platform, visual-technology, ux)
.claude/
  agents/persona-*.md    페르소나별 개별 호출 서브에이전트 (20종)
  skills/                persona-opinion / persona-review / persona-panel /
                         persona-draft / persona-manage
minutes/                 회의록 보관 (ingest 후)
reviews/                 평가·토론 리포트 산출물
drafts/                  persona-draft 산출물
revisions/               persona-review --auto-revise의 수정본 (원본 보존)
```

## 핵심 동작 원리

### 정량 평가와 루프 (`/persona-review`)

1. 문서 주제에 맞는 평가 패널(3~6명)을 자동 구성하고 관련도 가중치(상3/중2/하1)를 부여
2. 각 페르소나가 [공통 루브릭](personas/_templates/scoring-rubric.md) 6개 축(전략 정합성 20 / 기술 타당성 20 / 사업성 20 / 실행 가능성 15 / 리스크 15 / 완성도 10)으로 채점
3. 가중 평균 종합 점수 산출. 임계치(기본 80점) 미달 또는 Hard Gate(어느 축 40% 미만) 발생 시 → 통합 개선 요구사항 도출 → 문서 수정 → **재평가 루프** (기본 최대 3회)
4. 루프 종료 후 점수 추이와 미해결 이슈를 담은 리포트를 `reviews/`에 저장

### 페르소나 업데이트 (`/persona-manage`)

- 모든 페르소나는 버전 관리되며 변경은 `_changelog.md`에 기록
- CTO 회의록 반영: 발언 추출 → 테마별 라우팅 → 메모리 축적 → 같은 취지 발언 3회+ 시 기본 관점으로 승격 제안
- 새 페르소나 추가 시 정의 파일 + registry + 에이전트 3종 세트를 함께 생성

## 시작해 보기

```
# 1. 기술 제안 문서에 대한 의견 수렴
/persona-opinion my-proposal.md

# 2. 80점 통과까지 자동 개선 루프
/persona-review my-proposal.md --threshold 80 --auto-revise

# 3. CTO 회의록 반영 (예시 회의록으로 시험 가능)
/persona-manage ingest-minutes minutes/example-2026-07-01.md
```
