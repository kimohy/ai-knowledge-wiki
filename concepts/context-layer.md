---
type: Concept
title: Context Layer
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# Context Layer

계산식은 맞는데 환불 제외 규칙을 놓쳐 행이 틀리는 장면이 출발점이다. Semantic Layer가 지표 계산 방식을 정한다면, context layer는 소유자, lineage, 최신성, 업무 규칙, 인용 출처를 지표 옆에 얹어 답이 왜 그 숫자인지를 설명할 수 있게 하는 층이다(2026-12-27 확인 자료의 구분).

실패 유형으로 가르면 순서가 된다. 숫자가 세션마다 다르면 계산 문제라 Semantic Layer, 계산은 맞는데 규칙을 놓치면 context layer, 같은 대상이 두 이름으로 갈리면 Ontology의 일이다(2026-12-20). Agent의 쓰기도 층마다 다르다. Semantic Layer에서는 새 계산식을 만들면 안 되고, context에서는 교정이 리뷰된 규칙이 되며, Ontology에서는 draft를 남기고 steward가 발행한다.

## 확인된 근거

- 2026년 주요 플랫폼이 같은 진단에 도달했다. AI 실패 원인은 모델이 아니라 비즈니스 의미를 알려주는 층의 부재라는 것이다. 접근은 플랫폼 네이티브(Databricks, Snowflake, Microsoft), 운영 Ontology(Palantir, Salesforce, ServiceNow), 카탈로그 기반 컨텍스트(Google Knowledge Catalog, AWS Context) 세 갈래로 갈린다(2026-12-12 리서치).
- 공통 패턴은 AI가 초안과 추론을 만들고 사람이 승인하며 승인된 정의만 Agent에 제공하는 것이다. MCP로 외부 Agent에도 여는 방향이다.
- Starbucks China Starling(2026-12-19): 답변 근거를 표준 근거, 통제된 파생, 미확인 정의 세 상태로 표시하고 MCP 도구 연결이 데이터 권한을 자동으로 주지 않는다고 분리했다. 근거 상태 표시가 context layer의 실물 형태다.
- Tencent Subtext(2026-12-14): 단계별 의사결정에 필요한 지식만 짧게 주는 설계로 870만 테이블을 18개월 운영했다. 수치는 저자 보고다.
- Alibaba QwenPaw-Data 2.0(2026-12-13): 경험 재사용을 자동 학습이 아니라 평가, 검토, 버전 릴리스로 거버넌스한다. 저자 보고 v1 논문이며 동료 검토 여부는 표시되지 않았다.

## 소유권이 갈리는 지점

- 플랫폼 Ontology는 자기 플랫폼이 볼 수 있는 범위까지만 학습하므로, 여러 시스템에 걸친 정의는 플랫폼마다 부분 정의로 갈라진다(NexusOne, 2026-12-15). 자사 control plane을 파는 벤더 글이라 결론에는 이해관계가 있지만, 어디서 학습하는지, 누가 승인하는지, 권한이 의미를 따라가는지, export해 복원할 수 있는지, 어디서 실행되는지 다섯 테스트는 실사에 쓸 만하다.
- implied context는 플랫폼 팀이 추론하되 비즈니스 소유자가 받아들여야 자기 것이 되고, Ontology는 비즈니스가 소유하고 데이터 조직이 Knowledge Graph를 구현한다는 소유자 구분이 있다(McKinsey, 2026-12-18). 컨설팅 프레임이라 수치는 그 기준으로 봐야 한다.
- 정의가 바뀐 시점을 모르면 숫자가 다 맞아도 결론이 틀린다. 원본 권위, 지식 소유, 컨텍스트 구성을 구분하고, 단일 플랫폼이면 네이티브로 충분하지만 지식이 흩어지고 Agent 실행 환경이 여럿이면 독립 층을 검토하라는 판단 기준이 제시됐다(Modus, 2026-12-10). 독립 층을 파는 벤더 글이다.
- 카탈로그 control plane의 종속성이 테이블 형식보다 위험하다는 주장도 있다. 권한, 행과 열 정책, 자격 증명, 커밋, 이름, lineage가 함께 이동하는지가 실사 질문이다(Snowflake 공식 블로그, 2026-12-18). 경쟁사 비교 부분은 Snowflake의 평가다.

## 제품 상태

- Snowflake Cortex Sense: 2026-12-09 public preview 시작, 전 계정 롤아웃 2027-01-15 완료 예정. 메타데이터만 스캔하고 PDF, Word, Excel은 읽지 않으며, 승인된 피드백이 Business Ontology 정의를 즉시 덮을 수 있다(2026-12-11 감사).
- Databricks Unity Ontology: 2026-12-16 발표, Ontology Manager GA. 오픈소스 구현은 ontology 브랜치 prototype이고 태그된 릴리스에는 아직 없으며, 자동 학습과 OntoRank 같은 품질 장치의 오픈 상태는 명시되지 않았다(2026-12-25 분석). RDF, OWL, OKF, Ossie import/export는 보도자료와 블로그 표기가 갈려 coming soon으로 봐야 한다.
- AWS Context: 2026-12-01 GA 보도와 AWS Quick 연동이 있으나 Quick 연동 리전은 세 곳으로 제한되고, 2026-12-15 기준 서울 리전에 없다는 정리가 있다. 기본 큐레이션 정책에서는 일부 제안만 사람 검토를 거치고 가져오기, 문서 추출, 엔티티 병합, 직접 수정은 검토 없이 게시된다.
- Google Knowledge Catalog: preview이며 Gemini가 기본 활성화된다는 정리가 있다(2026-12-23). dbt, Snowflake, Databricks, Looker, SAP의 semantic model을 하나의 context graph로 가져오는 방향이다.
- Denodo Platform 9.6(2026-12-14 발표): metric view, Knowledge Graph, agent skills를 MCP로 제공하고 Apache Ossie importer와 exporter를 문서에 명시한다. 왕복에서 권한과 승인 상태가 보존되는지는 미확인이다.

## 반론과 한계

- 지표 정의 자체가 갈라져 있으면 context layer는 모순을 자동화할 뿐이다. 정의를 먼저 맞추고 한 도메인부터 시작해 Agent 답변에 출처 인용을 요구하는 순서가 제시됐다(2026-12-27).
- 학습된 맥락이 인기를 권위로 착각할 수 있다. 자주 열리는 대시보드에서 학습한 snippet이 재무 보고 정의를 이길 수 있어, steward가 인증한 modeled knowledge가 학습된 지식을 이기는 override 구조와 발행 권한 기본값 검토가 필요하다(2026-12-26).
- 표준화는 두 갈래다. semantic model 교환은 Apache Ossie, Agent 맥락 이동은 Interoperable Context 워킹그룹(2026-12-07 보도)이 맡는 모양새이나 후자는 명세와 거버넌스가 없고 Agent 메모리와 대화 이력이 이동 범위에서 빠져 선언 단계다.

## 실사 질문

1. 맥락이 어디서 학습되는가. 플랫폼이 볼 수 있는 범위 밖의 정의는 어떻게 되는가.
2. 누가 정의를 승인하고 충돌을 해소하는가. 승인 전 초안은 Agent 답에 쓰이는가.
3. 권한이 의미를 따라가는가. 외부에서 가져온 맥락이 원본 접근권과 무관하게 전체에 보이지 않는가.
4. export해 다른 곳에 복원하면 권한, 승인 상태, 출처, lineage가 함께 이동하는가.
5. Agent 답에 근거 상태와 인용 출처가 붙는가.

관련: [Semantic Layer](semantic-layer.md) · [Ontology](ontology.md) · [MCP](mcp.md) · [벤더 실사](../playbooks/vendor-due-diligence.md)
