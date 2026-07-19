# 페르소나 레지스트리 (Persona Registry)

> 모든 스킬/에이전트의 페르소나 선택 기준이 되는 마스터 목록.
> 페르소나 추가/변경 시 이 파일을 반드시 갱신한다. (`/persona-manage`가 관리)

## 경영진 (C-Level & Staff)

| ID | 직책 | 파일 | 에이전트 | 자동 선택 키워드 |
|---|---|---|---|---|
| `ceo` | CEO | `personas/ceo.md` | `persona-ceo` | 전사 전략, 비전, 신성장동력, 대규모 투자, 사업 포트폴리오, M&A, 브랜드 |
| `cto` | CTO | `personas/cto.md` (+ `cto-memory/`) | `persona-cto` | 기술 전략, R&D, 연구 과제, 선행 기술, 기술 로드맵, 특허, 논문, 모든 연구 테마 |
| `cfo` | CFO | `personas/cfo.md` | `persona-cfo` | 예산, 투자, ROI, 비용, 재무, 손익, CAPEX/OPEX, 인건비, 수익성 |
| `coo` | COO | `personas/coo.md` | `persona-coo` | 실행, 운영, 조직, 프로세스, 일정, 공급망, 양산, 품질, 협업 체계 |
| `tech-strategy-lead` | 기술전략팀장 | `personas/tech-strategy-lead.md` | `persona-tech-strategy-lead` | 기술 로드맵, 포트폴리오, 기술 트렌드, IP 전략, 표준화, 경쟁사 기술 분석 |
| `tech-strategy-research-lead` | 기술전략팀 연구팀장 | `personas/tech-strategy-research-lead.md` | `persona-tech-strategy-research-lead` | 기술 센싱 조사, 업체 분석, 경쟁사 분석, 자료 작성, 정보 수집, 출처 검증, 벤치마킹, 시장 조사, 동향 보고서 |
| `open-innovation-officer` | Open Innovation/센싱/소싱 담당 임원 | `personas/open-innovation-officer.md` | `persona-open-innovation-officer` | 오픈 이노베이션, 스타트업, 대학 협력, 기술 소싱, 센싱, CVC, 파트너십, 라이선싱 |
| `pmo-head` | 과제관리 부서장 | `personas/pmo-head.md` | `persona-pmo-head` | 과제 기획, 과제 관리, 마일스톤, 게이트 심사, 리소스 배분, 성과 지표, 일정 관리 |

## 연구 테마별 조직장 (R&D Center/Team Heads)

| ID | 직책 | 파일 | 에이전트 | 자동 선택 키워드 |
|---|---|---|---|---|
| `ai-center-head` | AI센터장 | `personas/ai-center-head.md` | `persona-ai-center-head` | AI, 머신러닝, 딥러닝, LLM, 생성형 AI, on-device AI, 파운데이션 모델, 에이전트 |
| `robot-center-head` | Robot센터장 | `personas/robot-center-head.md` | `persona-robot-center-head` | 로봇, 매니퓰레이션, 자율주행, 휴머노이드, 액추에이터, SLAM, 로봇 지능 |
| `network-center-head` | 통신센터장 | `personas/network-center-head.md` | `persona-network-center-head` | 통신, 5G, 6G, RF, 모뎀, 프로토콜, 표준(3GPP), 위성통신, 커넥티비티 |
| `se-center-head` | S/W혁신센터(SE팀)장 | `personas/se-center-head.md` | `persona-se-center-head` | 소프트웨어 공학, SW 품질, 개발 생산성, 아키텍처, DevOps, 코드 품질, SW 플랫폼 표준 |
| `data-intelligence-lead` | Data Intelligence팀장 | `personas/data-intelligence-lead.md` | `persona-data-intelligence-lead` | 데이터, 빅데이터, 데이터 파이프라인, 분석, 데이터 거버넌스, 개인정보, 추천 |
| `platform-lead` | Platform팀장 | `personas/platform-lead.md` | `persona-platform-lead` | 플랫폼, OS, 클라우드, 엣지, SDK, API, 생태계, Tizen, 서비스 인프라 |
| `visual-tech-lead` | Visual Technology팀장 | `personas/visual-tech-lead.md` | `persona-visual-tech-lead` | 영상, 화질, 디스플레이 기술, 카메라, 컴퓨터 비전, 코덱, 렌더링, AR/VR/XR |
| `ux-lab-head` | UX랩장 | `personas/ux-lab-head.md` | `persona-ux-lab-head` | UX, UI, 사용성, 사용자 조사, 인터랙션, 디자인, 접근성, HMI |

## 삼성전자 DX부문 사업부장 (Business Unit Heads)

| ID | 직책 | 파일 | 에이전트 | 자동 선택 키워드 |
|---|---|---|---|---|
| `mx-head` | MX사업부장 (Mobile eXperience) | `personas/mx-head.md` | `persona-mx-head` | 스마트폰, 갤럭시, 폴더블, 웨어러블, 태블릿, 모바일, Galaxy AI |
| `vd-head` | VD사업부장 (Visual Display) | `personas/vd-head.md` | `persona-vd-head` | TV, 사이니지, 모니터, 스트리밍, Tizen TV, 홈엔터테인먼트, 화질 |
| `da-head` | DA사업부장 (Digital Appliances) | `personas/da-head.md` | `persona-da-head` | 가전, 냉장고, 세탁기, 에어컨, 스마트홈, SmartThings, 비스포크 |
| `nw-head` | NW사업부장 (Networks) | `personas/nw-head.md` | `persona-nw-head` | 기지국, 네트워크 장비, vRAN, ORAN, 통신사업자, 5G 인프라, 프라이빗 네트워크 |
| `hme-head` | HME사업부장 (Health & Medical Equipment) | `personas/hme-head.md` | `persona-hme-head` | 의료기기, 헬스케어, 초음파, 디지털 헬스, 규제(FDA/MFDS), 병원, 진단 |

## CTO 분야별 메모리 (CTO Theme Memory)

CTO 페르소나 호출 시 주제에 해당하는 메모리 파일을 함께 로드한다. (복수 로드 가능)

| 테마 | 메모리 파일 | 매칭 키워드 |
|---|---|---|
| AI | `personas/cto-memory/ai.md` | AI, ML, LLM, 생성형, 모델, 에이전트 |
| Robot | `personas/cto-memory/robot.md` | 로봇, 매니퓰레이션, 휴머노이드 |
| 통신 | `personas/cto-memory/network.md` | 통신, 5G, 6G, RF, 커넥티비티 |
| S/W혁신(SE) | `personas/cto-memory/se.md` | SW 공학, 품질, 생산성, 아키텍처 |
| Data Intelligence | `personas/cto-memory/data-intelligence.md` | 데이터, 분석, 거버넌스 |
| Platform | `personas/cto-memory/platform.md` | 플랫폼, OS, 클라우드, 생태계 |
| Visual Technology | `personas/cto-memory/visual-technology.md` | 영상, 화질, 비전, XR |
| UX | `personas/cto-memory/ux.md` | UX, 사용성, 인터랙션 |

## 페르소나 자동 선택 규칙 (스킬 공통)

1. 사용자 프롬프트/대상 문서에서 주제 키워드를 추출하고 위 표의 키워드와 매칭한다.
2. 관련도를 `상(3)/중(2)/하(1)`로 부여한다. 문서 핵심 주제 = 상, 주요 이해관계 = 중, 참고 관점 = 하.
3. 기본 패널 구성: 관련도 상 페르소나 전원 + 필요한 중 페르소나. **3~6명**이 적정 (사용자 지정 시 그에 따름).
4. 연구 과제/기술 문서에는 **CTO + 해당 테마 조직장 + PMO**를 기본 포함한다.
5. 사업화/상품 문서에는 **해당 사업부장 + CFO**를 기본 포함한다.
6. 전사 전략 문서에는 **CEO + CTO + CFO + COO**를 기본 포함한다.
7. 자료 작성/디벨롭 작업(센싱 리포트, 업체 분석, 기술전략 보고서)의 **기본 작성자는 `tech-strategy-research-lead`** 로 하고, 평가 패널에는 작성자를 포함하지 않는다 (작성자·평가자 분리).
8. 선택 결과(페르소나 + 관련도 + 선택 사유)를 출력 서두에 명시한다.
