---
type: Entity
title: Microsoft Fabric IQ
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# Microsoft Fabric IQ

분석용 semantic model과 운영용 Ontology를 OneLake 위에 나눠 두는 구조다. 하나의 정의를 네 진입점이 공유하는 쪽에 무게가 있다.

## 제품 구성
- Power BI semantic model: 거버넌스된 지표 정의. Microsoft 365 Copilot, Fabric data agent, Copilot in Power BI, Fabric IQ MCP server 네 진입점이 같은 모델을 공유한다.
- Ontology: 엔터티, 관계, 규칙, 액션을 담는 운영 층. Entity는 명사, Relationship은 동사, Metric은 거버넌스된 KPI로 설명된다.
- Fabric IQ MCP server: 자연어 답변 Agent가 아니라 로그인 사용자 권한으로 메타데이터 조회와 DAX 실행을 여는 읽기 전용 도구 층이다. 질의 구성과 설명은 호출 Agent가 맡는다.
- Ontology 초안 에이전트: 발표에서 승인 주체가 설명되지 않은 벤더 중 하나다.

## 시간순 변화
- 2026-10: Microsoft가 Apache Ossie 커뮤니티에 합류했다.
- 2026-12-07: Microsoft, OpenAI, Nvidia, Notion이 Interoperable Context 워킹그룹을 만들었다. 명세, 일정, 거버넌스는 아직 없고 에이전트 메모리는 이동 범위에서 빠져 있다.
- 2026-12-15: 하나의 semantic model을 네 진입점이 공유하는 구조를 공식 블로그로 설명했다.
- Fabric IQ 새 경험에서는 규칙을 자연어로 적되 Ontology가 규칙을 데이터에 실행하지 않고 실행은 operations agent로 넘어간다. 구 경험은 2027-01-31 종료 예정이다.

## 승인과 권한 기본값
- MCP는 읽기 전용이며 실행은 사람이 승인한 뒤 생성자 권한으로 이뤄지는 구조라고 대조됐다.
- Fabric IQ Sharing(프리뷰)은 OneLake 보안 규칙과 Purview 레이블이 소비자 테넌트로 전파되지 않는다. 보안 라벨이 Agent 응답까지 따라가지 않는 지점이다.
- 정의 승인 주체가 발표에서 명시되지 않았다. 소유자 테스트가 선행 조건이라는 점은 공식 블로그도 분명히 한다. 모호한 measure와 문서화되지 않은 규칙이 AI 답변으로 그대로 드러난다.

## 이식성과 export
- 문서 기준 export가 명시된 쪽이다. RDF, Turtle 형식 export가 문서에 있다.
- OneLake 미러링으로 Azure Databricks 데이터에 닿지만 Databricks 쪽 정의(metric views, Unity Ontology)는 넘어오지 않는다. 두 플랫폼을 함께 쓰면 정의마다 권위 있는 집을 하나로 정해야 한다.
- Apache Ossie 합류로 이식성 논의의 전제가 바뀌었지만, 실제 왕복 보존 범위는 미확인이다.

## 리전과 프리뷰 경계
- Ontology는 프리뷰다. Fabric IQ MCP는 GA지만 Ontology와 data agent는 아직 지원하지 않고, Ontology, semantic views, query templates는 preview라는 문서 대조가 있다.
- Fabric IQ Sharing 프리뷰는 Korea South를 포함한 12개 리전이 제외되고 Fabric Data Agent를 지원하지 않는다.

## 주장과 한계
- 정확도 수치의 독립 검증 자료: 미확인.
- action을 Ontology 안에서 트랜잭션으로 실행하지 않는다. 설명은 Ontology가, 실행은 옆의 Agent가 맡는 delegated 구조다.

## 실사 질문
1. Korea South에서 쓸 수 있는 기능과 프리뷰 제외 범위는 어디까지인가.
2. Purview 레이블과 보안 규칙이 공유와 Agent 응답까지 전파되는가.
3. Ontology GA 시점과 MCP의 Ontology 지원 계획은 무엇인가.
4. Databricks와 함께 쓸 때 정의의 권위 있는 집을 어디로 정하는가.

수치와 정확도 주장은 벤더 자체 측정인 경우가 많으니 [벤더 실사](../playbooks/vendor-due-diligence.md) 기준으로 읽는다. 근거는 날짜순 스크랩(sources/scan.md)에 있다.
