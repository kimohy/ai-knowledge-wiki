---
type: Analysis
title: 논의의 이동 2026-12-12~28
status: approved
updated: 2026-12-31
owner: Knowledge Hub (제안)
---

# 논의의 이동: 2026-12-12부터 27일까지

2주 동안 질문이 세 번 바뀌었다. 처음에는 Ontology가 무엇이고 왜 필요한가였고, 중간에는 누가 정의를 승인하고 어떤 기본값으로 열리는가였으며, 마지막에는 결정 기록과 실행 통제를 누가 소유하는가였다. 날짜순으로 보면 발표를 따라간 기록 같지만, 실제로는 반론과 감사가 질문을 좁혀 온 과정이다.

## 12월 12일: 개념 구분과 빅테크 수렴

초기 스캔은 Ontology, Knowledge Graph, Semantic Layer의 역할 구분에서 시작했다. 같은 날 빅테크 리서치에서 Microsoft, Google, AWS, Databricks, Snowflake, Palantir, Salesforce, SAP가 모두 의미 층을 제품으로 내놓고 있다는 수렴이 확인됐다. 저녁 보완의 여섯 벤더 대조가 첫 전환점이다. 승인 주체를 명시한 벤더가 NVIDIA뿐이라는 사실이, 제품 유무보다 정의 소유가 차별점이라는 결론을 만들었다.

## 12월 13일: 수치와 경계

Curry 실험(18/48→36/48→48/48)이 역할 분리를 수치로 보여줬지만 합성 데이터라는 한계가 붙었다. 같은 날 Databasin 감사가 Fabric IQ Sharing의 Korea South 제외와 Purview 미전파, Cortex Sense 피드백의 즉시 덮어쓰기를 짚으면서 논의가 출시에서 프리뷰 경계와 승인 게이트로 옮겨갔다. 저녁의 Ontology를 코드처럼 다루자는 글은 운영 규칙의 출발점이 됐다.

## 12월 14~15일: 자동 구축의 한계와 패키지

OntologyBench가 두 번째 전환점이다. 사람이 검증한 Ontology는 정확도를 올리지만 자동 구축은 오히려 해칠 수 있다는 결과가, 생성보다 승인과 검증이 병목이라는 쪽으로 무게를 옮겼다. 15일에는 Databricks 산업별 패키지 Ontology와 Snowflake Composable Semantic Views가 나와, 빈 Ontology를 만들 것인가에서 패키지 정의를 어디까지 덮고 누가 승인할 것인가로 질문이 바뀌었다. 국내 Threads 논의도 개념에서 Graphify, Darkstar 같은 도구로 이동했다.

## 12월 16~17일: 소유권과 기본 권한

Palantir와 Zeta의 post-training 계획은 Ontology의 쓰임을 추론 grounding에서 모델 학습 데이터와 소유권으로 넓혔다. 반대로 NexusOne은 플랫폼 Ontology의 부분 정의와 종속성을 경고했다. 17일 Unity Ontology 발표와 Databasin 코드 감사가 겹치면서, 보도자료의 소유권 주장과 실제 오픈소스 범위, MANAGE PAGES 기본 권한 같은 기본값이 실사 항목으로 올라왔다.

## 12월 18일: 이식성

MithraLens 문서 대조, ohi LinkML의 손실 경고, Microsoft의 Apache Ossie 합류가 같은 날 모였다. 질문이 정의를 만들 수 있는가에서 옮길 때 무엇이 조용히 빠지는가로 이동했다. AWS Context 기본 정책과 NVIDIA 인증 구조, Google 권고 검토는 승인 설계의 대조군을 만들었다.

## 12월 19일: 반론의 날

Atlan 반론이 세 번째 전환점이다. 형식적 Ontology 제품은 소수이고 공개 분석 Agent는 지표와 문서에 기댄다는 지적이, Ontology를 전사에 균일하게 깔 그림을 실패 유형별 투자로 좁혔다. 같은 날 제조 강의 현장의 반문과 Google Looker MCP 발표가 같은 방향을 가리켰다. 외부 Agent조차 승인된 Semantic Layer를 빌려 쓰고 정의와 권한은 남는다는 그림이다.

## 12월 20일: 실패 유형 진단

Netflix Observability 사례가 Ontology가 값을 하는 조건을 관계 사슬 질문으로 특정했고, AWS Context 벤치마크는 Ontology가 있어도 집계에는 결정적 계산 경로가 따로 필요함을 수치로 보였다. 저녁의 실패 유형 구분, 즉 계산인가 규칙인가 정체성인가가 이날 자료들을 하나의 진단 순서로 묶었다. OKF와 LLM Wiki 논의도 이날 시작됐다.

## 12월 21~22일: 운영 사례와 실행 경계

Starbucks, Tencent, Alibaba 사례가 미국 빅테크 발표 밖에서 같은 구조가 운영되는 모습을 보여줬다. 근거 상태 표시, 단계별 지식 공급, 검토를 거치는 자기개선이 공통점이었다. 22일에는 액션 경계와 MCP 호출 신원 논의가 실행 통제를 구체화했고, D ONE 글이 OKF와 LLM Wiki를 정식 Semantic Layer 경로로 인정했다.

## 12월 23~24일: 회의론과 실사 질문의 완성

Threads에서 Ontology가 포장 아니냐는 회의론이 나왔고, AtScale 수치는 Ontology 개선분이 유의하지 않음을 스스로 밝혔다. 요즘IT의 도출 기준과 ObjectOS의 read-write line, WikiDocs의 규칙 위반 비율이 합쳐져 실사 질문 세 개가 완성됐다. 도출하는가, action이 어디서 실행되는가, 우리 실패 중 규칙 위반 비율이 얼마인가.

## 12월 25~27일: 결정 기록과 파일 구조의 실물

새 공식 발표가 없는 대신 층 구분이 작업과 오류 기준으로 수렴했고, 전자상거래 승인 큐 사례가 Semantic Layer와 실행 통제의 조합을 실물로 보여줬다. Dnotitia AKB는 LLM Wiki 파일 구조의 실물이었고, Unity Ontology 기본 권한 글은 승인 흐름이 기본값에서 무너지는 지점을 짚었다. MCP 2.0 제목의 과장을 공식 스펙으로 바로잡은 것도 이 시기다. 27일에는 context layer 구분과 자체 구축 신호로, 정의가 맞는가 다음 질문이 소유와 출처를 답에 붙일 수 있는가로 이동했음이 확인됐다.

## 12월 28일: 실행 권한의 객체화

Boundary 논문(arXiv:2612.27320) 해설이 권한을 Agent 버전과 Enterprise Service 사이의 승인된 Connection 객체에 두는 설계를 구체화했다. 정의 승인과 기본값 논의 다음 질문이 실행 권한을 누가 어떤 객체로 승인하고 회수하는가로 이동했다. 같은 날 확인한 Ossie 왕복 감사(12월 5일 실측)는 세 버전 동시 존재와 지표의 조용한 NULL 변환으로 이식성 판정을 버전 단위로 좁혔다. 국내에서는 Ontology가 판매 언어가 된 홍보 신호가 확인됐으나 효과 검증은 여전히 비어 있다.

## 12월 29일: 검증과 집행의 경계

FB15k-237 검증기 실험의 저자 정정이 타입 검증과 진위 검증의 구분을 확정했다. Harbor Credit 비교(12월 28일 갱신)는 Ontology가 있어도 업무 정책은 Semantic API 같은 실행 경로에서 집행해야 하며, as_of와 cutoff 분리, 신선도 보류가 요청 설계에 들어가야 함을 실물로 보여 줬다. 뒤늦게 확인한 Salesforce Agent Identity·Memory(12월 3일 발표, 12월 8일 GA)는 신원 분리가 제품 기본 기능이 됐음을 보여 주지만 공유 메모리 쓰기 거버넌스는 비어 있다.

## 12월 30일: 판단 불가 시의 기본값

정책 엔진이 결정에 이르지 못할 때의 기본값이 설계 항목으로 올라왔다. Kong Konnect Policies(12월 17일 GA)는 평가할 수 없으면 거부하고, Bloom Atlas 2026은 Agent 세션 다섯 중 하나가 권한 프롬프트를 끈 상태였다고 보고한다(자사 고객 편향). 통제는 끌 수 있는 프롬프트가 아니라 게이트웨이 기본값에 있어야 하며, 판단 불가 거부는 규칙 거부와 구분해 기록해야 한다. 12월 통제 지점은 신원·규칙·접근 검사·개입 네 곳으로 정리됐고, SAP Ontology Manager는 2027년 예정으로 일정이 구체화됐다(전문지 정리 기준).

## 12월 31일: 신선도 검사의 단위 확정

Harbor Credit 확장판(12월 30일 갱신)이 신선도 검사를 질문 단위로 확정했다. 관계 갱신이 보류 중이면 답할 수 있는 질문은 답하고 관계가 필요한 보고만 보류하며, 관계만 바뀐 정정은 행 변경 감시가 놓친다. 추적은 모델 선택과 계산을 분리해 정렬·페이지 절단 경계를 확인 가능하게 해야 한다. ClickHouse Loom 문서는 코드 참조 기반 stale 표시와 plan/apply digest 검사를 보여 줬고, 국내 Threads는 개념 구분 수렴과 형식화 범위 논의 단계에 머물렀다.

## 이동의 요약

| 시기 | 중심 질문 | 전환을 만든 자료 |
|---|---|---|
| 12/12~13 | 의미 층이 왜 필요한가 | 빅테크 수렴, 승인 주체 대조, Curry 실험, 프리뷰 경계 감사 |
| 12/14~18 | 누가 승인하고 어디까지 열려 있는가 | OntologyBench, Unity Ontology 감사, 이식성 대조 |
| 12/19~20 | 어떤 실패에 어떤 층이 필요한가 | Atlan 반론, Looker MCP, Netflix 사례, 실패 유형 진단 |
| 12/21~24 | 실행과 기록을 어떻게 통제하는가 | 운영 사례, 액션 경계, 회의론, 실사 질문 세 개 |
| 12/25~27 | 결정 기록과 지식 파일을 누가 소유하는가 | 승인 큐 사례, AKB, 기본 권한 함정, MCP 스펙 정정 |
| 12/28~29 | 권한과 정책을 어느 객체와 경로에서 집행하는가 | Boundary 연결 승인, Ossie 버전 감사, 검증기 정정, Harbor Credit, Agent Identity |
| 12/30 | 판단할 수 없을 때 무엇이 기본값인가 | Kong 평가 불가 거부, Bloom 프롬프트 비활성 실측, SAP Ontology Manager 2027 예정 |
| 12/31 | 신선도와 stale을 어느 단위로 검사하는가 | Harbor Credit 질문 단위 게이팅·관계 정정 함정, Loom 코드 참조 stale 표시 |

남은 질문은 근거 지도에 정리한 대로, action 경유의 안전성 직접 비교, 왕복 변환 실증, 국내 사례 효과 검증이다.

관련: [근거 지도](evidence-map.md) · [LLM Wiki](../concepts/llm-wiki.md) · [MCP](../concepts/mcp.md)
