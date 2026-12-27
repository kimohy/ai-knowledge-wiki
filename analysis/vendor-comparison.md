---
type: Analysis
title: 벤더 대조
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# 벤더 대조

아홉 벤더를 같은 여섯 축으로 놓는다. 정의 소유, 승인 기본값, action 실행 위치, 이식성, 리전과 프리뷰, MCP 통제다. 제품이 있는지는 이미 답이 끝난 질문이고, 갈리는 것은 이 여섯 가지다. 각 셀에는 근거의 성격을 붙였다. 공식 문서나 발표 기준인지, 제3자 감사인지, 아직 미확인인지다. 벤더 페이지([../vendors/](../vendors/databricks.md))가 개별 서술이라면 이 페이지는 나란히 놓고 읽는 자리다.

## 한눈에

| 벤더 | 정의 소유 | 승인 기본값 | action 실행 | 이식성 | 리전/프리뷰 | MCP 통제 |
|---|---|---|---|---|---|---|
| Databricks | modeled와 learned 분리, 순위는 OntoRank | MANAGE PAGES 전 계정 기본 부여 (감사 지적) | 옆의 Agent, action 내장은 발표 단계 | export coming soon 표기 | 서울 미확인, Beta 미리보기 의존 | 도구 전부 기본 노출, 승인 정책 Beta |
| Snowflake | 승인된 정의가 추론보다 우선 | 승인 피드백이 정의 즉시 덮음 | 옆의 Agent (문서가 명시) | Ossie 교환 preview, Ontology export 미확인 | Cortex Sense 단계 롤아웃, 서울 미확인 | 도구별 권한, 호출 역할 실행 |
| Microsoft | 하나의 semantic model을 네 진입점 공유 | 승인 주체 발표에서 미설명 | operations agent로 위임 | RDF/Turtle export 문서 명시 | Ontology preview, Korea South 제외 항목 있음 | 읽기 전용, 로그인 사용자 권한 |
| Google | 정의는 Looker, Agent는 외부 | 권고는 검토 후 적용, 자동 보강 승인은 미확인 | 옆의 Agent | 가져오기는 확인, 내보내기 미확인 | Knowledge Catalog preview, 서울 미확인 | 권한 상속이 컴파일 단계에서 붙음 |
| AWS | 관리형 추론과 전문가 승인 가속기 병행 | 변경 유형 다수가 검토 없이 게시 | 옆의 Agent | Iceberg 강조, 정의 export 미확인 | 서울 리전 없음 (2026-12-15 기준) | 접근은 열림, 통제 상세 미확인 |
| Palantir | 객체, 링크, action, 보안을 한 Ontology에 | 객체별 security policy 필수 | Ontology 안 트랜잭션 | 개방 형식 없음 (문서 대조) | 국내 제공 형태 미확인 | 사용자 권한과 OAuth scope, PII 제외 가능 |
| Salesforce/Tableau | semantic model 자산을 지식 엔진으로 | 미확인 | 미확인 | Ossie 주도, 왕복 손실 미확인 | GA와 서울 미확인 | MCP 지원, 통제 상세 미확인 |
| SAP | 자사 팀이 정의, 구축한다고 설명 | 미확인 | 미확인 | 미확인 | 미확인 | 미확인 |
| Denodo | 분산 소스 위 의미 층, skill 중앙 거버넌스 | skill 승인 워크플로 미확인 | 미확인 | Ossie importer/exporter 문서 명시 | GA와 서울 미확인 | MCP 제공, 권한 전파 미확인 |

표의 빈칸에 가까운 행이 둘 있다. SAP와 Salesforce/Tableau는 스크랩에서 확인된 범위가 좁아, 없는 것을 없다고 적는 대신 미확인으로 남겼다. 이 둘은 대조에서 지는 것이 아니라 아직 실사 자료가 없는 것이다.

## 축별 읽기

### 정의 소유

정의가 어디에 사는지가 첫 축이다. Databricks는 사람이 모델링한 지식과 사용에서 학습한 지식을 한 층에 두고 OntoRank로 순위를 매긴다. 긴 꼬리를 덮는 대신 인기가 권위와 섞일 수 있어, 자주 열리는 대시보드에서 학습한 snippet이 재무 보고 정의를 이기는 장면이 가능하다. Snowflake는 반대쪽이다. Cortex Sense가 추론하고 Business Ontology가 공식 의미를 쥐며, 승인된 정의가 추론보다 우선한다는 원칙이 문서로 분명하다. Microsoft는 하나의 Power BI semantic model을 네 진입점이 공유하는 쪽에 무게가 있고, Google은 정의 소유권과 Agent 소유권을 가장 선명하게 나눴다. Looker가 정의를 쥐고 외부 Agent가 빌려 쓴다.

AWS는 두 갈래가 병행한다. 관리형 AWS Context는 자동 추론이고, Context Ontology Accelerator는 전문가가 승인한 것만 들어간다. 같은 회사 안에서도 자동과 승인이 나뉘어 있어, 어느 쪽을 쓰는지가 소유 구조를 정한다. Palantir는 객체와 링크에 action과 보안을 결합해 정의와 실행을 한곳에 둔다. Denodo는 분산 소스 위에 의미 층을 얹고 agent skills까지 중앙 거버넌스에 넣는다. 정의 승인에서 작업 지시의 등록과 버전 관리까지 범위가 넓어지는 사례다.

### 승인 기본값

발표 문구와 기본값이 어긋나는 지점이 여럿이다. Databricks는 Agent 기여 맥락을 초안으로 두고 사람이 게시를 정한다고 발표했지만, MANAGE PAGES가 기본으로 모든 계정 사용자에게 부여되고 그 권한으로 발행한 Page를 Genie One이 권위 있는 정의로 취급한다는 감사 지적이 있다. "사람이 결정한다"가 기본값에서는 "누구나 결정한다"가 된다. Snowflake는 승인된 정의만 제공한다는 원칙 아래에서, 승인된 피드백이 Business Ontology 정의를 즉시 덮어쓸 수 있다. 관문이 있어도 관문 뒤가 즉시 반영이면 승인 기록과 변경 기록을 따로 설계해야 한다.

AWS는 기본 큐레이션 정책에서 그라운딩 제안과 추적 분석만 사람 검토로 돌리고, 가져오기, 문서 추출, 엔티티 병합, 직접 수정은 검토 없이 게시한다. 변경 유형별 표를 받지 않으면 승인 구조를 알 수 없는 대표 사례다. Google BigQuery recommendation hub는 반대 설계다. 학습 결과를 자동 반영하지 않고 권고 검토 단계로 분리했다. Microsoft는 Ontology 초안 에이전트 발표에서 승인 주체를 설명하지 않은 쪽이고, SAP는 자사 팀이 정의하고 구축한다고 설명하는 쪽이다. 고객 도메인 소유자가 승인하는 구조인지는 미확인이다. Salesforce/Tableau와 Denodo의 승인 기본값은 미확인이다.

### action 실행 위치

이 축에서는 Palantir만 갈린다. 다섯 플랫폼을 문서로 대조한 정리에서, 업무 객체와 관계는 모두 모델링하지만 action을 Ontology 안에서 트랜잭션으로 실행하는 것은 Palantir뿐이었다. Snowflake 문서는 Business Ontology가 operational action layer가 아니라고 스스로 밝히고, Microsoft Fabric IQ는 규칙을 자연어로 적되 실행은 operations agent로 넘기며, Databricks의 action 내장은 발표 단계다. Google도 옆의 Agent가 실행하는 구조로 분류된다.

실행 위치가 중요한 이유는 기록 때문이다. Ontology 안에서 실행되면 누가 승인했고 무엇이 바뀌었는지가 객체 이력에 남고, 옆에서 실행되면 그 기록이 Agent 도구 로그에 흩어진다. 후자를 택하면 결정 기록을 따로 설계해야 한다는 비용이 따라온다. Salesforce/Tableau, SAP, Denodo의 실행 위치는 스크랩에서 확인되지 않았다.

### 이식성

문서 기준으로 export가 명시된 쪽은 Microsoft(RDF, Turtle)와 Denodo(Apache Ossie importer/exporter)다. Databricks는 보도자료가 RDF, OWL, OKF, Ossie import/export를 쓰지만 공식 블로그는 같은 기능을 coming soon으로 표기하고, OWL export는 상용 Ontology Manager GA에서도 아직 없다는 코드 감사가 있다. Snowflake는 Horizon Catalog의 Ossie 교환이 public preview이고 Business Ontology 자체의 export는 문서에 명시되지 않아 Unverified로 남아 있다. Palantir는 SDK와 API 경유만 있고 개방 형식이 없다는 문서 대조가 있다. 모델 가중치는 고객이 소유할 수 있게 됐지만 Ontology와 결정 기록의 이식성은 별개다.

Google은 가져오는 방향이 확인되고 내보내는 경로는 미확인이다. OKF는 파일 형식이라 이식성 주장이 강하지만 다른 벤더 소비자가 concept 파일을 존중하는지는 검증이 남았다. AWS는 Iceberg로 내보내 종속성을 줄인다고 강조하지만 Ontology 정의 자체의 표준 형식 export 범위는 미확인이다. 공통 한계는 왕복 보존이다. Ossie 가져오기에서 식 없는 필드와 지표가 조용히 빠지거나 커스텀 확장이 사라지는 사례가 보고됐고, 권한과 승인 상태와 출처가 함께 이동하는지는 어느 벤더도 확인되지 않았다.

### 리전과 프리뷰

국내 도입에서 먼저 걸리는 축이다. Microsoft Fabric IQ Sharing 프리뷰는 Korea South를 포함한 12개 리전이 제외되고, Ontology 자체가 프리뷰이며 Fabric IQ MCP는 GA지만 Ontology를 아직 지원하지 않는다. AWS Context는 2026-12-15 기준 서울 리전에 없고 Quick 연동은 세 리전으로 제한된다. Snowflake Cortex Sense는 public preview로 2027-01-15까지 단계 롤아웃 중이고, Composable Semantic Views도 프리뷰다. Google Knowledge Catalog는 preview다.

Databricks는 Ontology Manager가 GA라고 발표했지만 Context Engine이 Beta 미리보기 두 개를 켜야 한다는 감사 지적이 있고, 서울 리전 지원은 미확인이다. Palantir, Salesforce/Tableau, SAP, Denodo의 국내 제공 형태와 서울 리전은 모두 미확인이다. 프리뷰 기능을 전제로 국내 일정을 잡으면 안 되는 이유가 이 축에 모여 있다.

### MCP 통제

같은 MCP라도 통제가 갈린다. Palantir는 로그인 사용자의 Foundry 권한과 OAuth scope 안에서만 읽고 실행하며, PII marking을 허용 목록에서 빼 Agent를 사람보다 좁게 묶을 수 있다. Google Looker는 쿼리 컴파일 단계에서 사용자 권한과 역할 필터와 행 수준 정책을 상속한다. Snowflake는 도구별 권한과 역할 기반 접근으로 호출 역할의 권한으로 실행된다. Microsoft Fabric IQ MCP는 읽기 전용 도구 층이라 질의 구성과 설명은 호출 Agent가 맡는다.

Databricks는 등록된 MCP의 모든 도구가 기본 노출돼 관리자가 골라야 하고 승인 정책은 Beta다. 외부 MCP 클라이언트가 draft Page를 쓸 수 있다는 점도 경계 설계 항목이다. AWS, Salesforce/Tableau, SAP, Denodo는 MCP 제공 자체는 확인되지만 도구 단위 통제와 권한 전파의 상세는 미확인이다.

## 읽는 법

이 표로 순위를 매기면 안 된다. 축마다 강한 쪽이 다르고, 미확인이 많은 행은 자료가 없는 것이지 기능이 없는 것이 아니다. 실무에서는 실패 유형이 축을 고른다. 숫자가 갈리면 정의 소유와 승인 기본값을, 업무를 바꾸는 Agent면 action 실행 위치와 MCP 통제를, 플랫폼을 바꿀 가능성이 있으면 이식성을 먼저 본다. 근거의 강약과 자료끼리 어긋나는 지점은 [모순과 판정](contradictions.md)에 모았다.
