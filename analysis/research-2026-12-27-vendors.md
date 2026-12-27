---
type: Analysis
title: 빅테크·데이터 플랫폼 추가 리서치 2026-12-27
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# 빅테크·데이터 플랫폼 추가 리서치 (2026-12-27)

seen 목록과 기존 vendors 페이지를 먼저 대조해 중복을 제외했다. 아래는 이번에 새로 확인한 공식 발표·문서만 항목별로 분석한 것이다. 기존 페이지에 이미 있는 내용의 재확인은 "새로 확인한 점"으로만 적고, 수치 주장은 벤더 자체 측정으로 표시한다. 핵심 용어는 원문 표기를 유지한다.

## Microsoft

- 새로 확인한 점: Fabric IQ 자체는 GA로 설명되지만 Ontology, semantic views, Ontology MCP server, Ontology Agent는 preview로 남아 있다. GA라는 이름이 Ontology까지 GA라는 뜻은 아니다. 구 Ontology 경험은 2027-01-31 종료 예정이다.
- 무엇이 바뀌었나: 하나의 Power BI semantic model을 네 진입점이 공유하는 구조가 중심이고, Ontology는 그 위에 엔터티·관계·규칙을 얹는 preview 층이다. RDF, Turtle, OWL 가져오기와 RDF/Turtle 내보내기가 문서에 있으나 전체 명세의 무손실 왕복은 아니다. OWL restriction 같은 복잡한 표현은 직접 대응이 없다.
- 승인·권한 기본값: Ontology Agent가 정의와 binding을 제안하고 사람이 검토하는 구조로 설명되지만, 승인 주체가 누구인지는 여전히 명시되지 않았다. Fabric IQ Sharing preview에서는 Purview 레이블과 OneLake 보안 규칙이 소비자 테넌트로 전파되지 않는다.
- 이식성: export가 문서로 명시된 쪽이나 부분집합 변환이다. 왕복에서 무엇이 빠지는지 목록을 받아야 한다.
- 프리뷰/GA: Fabric IQ GA, Ontology와 관련 부품 preview. Sharing preview는 Korea South를 포함한 12개 리전 제외.
- 한계: GA와 preview가 한 이름 아래 섞여 있어 도입 일정은 부품별로 갈라야 한다.
- Wiki 반영 지점: vendors/microsoft-fabric-iq.md의 시간순 변화에 "Fabric IQ GA와 Ontology preview의 분리"를 명시하고, analysis/vendor-comparison.md의 프리뷰 축을 부품 단위로 고친다.
- 출처: https://blogs.microsoft.com/blog/tag/fabric-iq/ , 기존 스크랩의 Microsoft Learn 대조

## Google

- 새로 확인한 점: 2026-12-02 공식 블로그가 Snowflake semantic view와 Databricks metric view를 Knowledge Catalog로 가져와 context set으로 잇는 절차를 공개했다. 기존 페이지의 "가져온다"는 설명이 실제 절차 수준으로 확인됐다.
- 무엇이 바뀌었나: connector가 BigQuery Data Transfer Service 작업으로 돌며 수식, 설명, 동의어, 관계를 가져오고 원본 테이블에 연결한다. context set(Preview)은 도메인별로 Agent가 쓸 맥락을 담는 entry group이며, Knowledge Studio(Preview)에서 enrichment 작업이 항목을 제안하고 data steward가 승인한다. 시스템 간 연결 규칙(예: customer_id가 두 시스템을 잇는다)은 사람이 문서로 추가한다.
- 승인·권한 기본값: Gemini Enterprise는 각 사용자의 자격 증명으로 Knowledge Catalog를 검색한다. context set과 테이블 접근은 그룹 단위로 제한하라고 안내한다. 자동 보강 제안은 steward 승인으로 분리돼 있다.
- 이식성: 가져오기 방향은 절차까지 확인됐지만, Knowledge Catalog에서 정의를 꺼내 복원하는 경로는 여전히 미확인이다. 결정적 실행을 원하면 BigQuery measures로 정의를 다시 만들라고 안내하는데, 이는 가져온 정의가 참고 맥락이지 실행 정의가 아니라는 뜻이다.
- 프리뷰/GA: Knowledge Catalog 연동, context set, Knowledge Studio 모두 Preview. Gemini agent 안에서는 Knowledge Catalog가 기본 활성화(preview)로 설명된다.
- 한계: 예시는 가상의 소매 회사이며, 정확도 약 4배·지연 33% 감소·토큰 75% 감소는 Google 자체 벤치마크다. 기본 활성화이므로 끄는 쪽이 의식적 선택이 된다.
- Wiki 반영 지점: vendors/google.md에 context set과 steward 승인, "가져온 정의는 참고 맥락, 결정적 실행은 재구현"을 추가한다. playbooks/vendor-due-diligence.md에 기본 활성화 항목을 넣는다.
- 출처: https://cloud.google.com/blog/products/data-analytics/from-borderless-data-to-borderless-context , https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent

## AWS

- 새로 확인한 점: 2026-12-01 NeptuneMemory 오픈소스 발표와 IAM agent·workload identity preview가 같은 시기에 나왔다. 맥락 층과 Agent 신원이 따로 움직이고 있다.
- 무엇이 바뀌었나: NeptuneMemory는 Neptune Analytics 위 공유 context graph에 Agent 장기 메모리를 두고 MCP 서버로 여러 harness에 연결한다. Apache 2.0, 자기 AWS 계정에서 실행한다. IAM 쪽은 Agent마다 자기 신원을 주고 SPIFFE를 따르며, 외부 서비스 자격 증명을 중개하는 Credential Broker가 preview다.
- 승인·권한 기본값: AWS Context의 기본 큐레이션 정책(검토 없이 게시되는 변경이 많음)은 기존 페이지 그대로다. NeptuneMemory에 무엇을 쓰고 누가 승인하는지는 발표에서 확인되지 않았다. 메모리 쓰기 승인 규칙이 비어 있는 자리다.
- 이식성: NeptuneMemory는 오픈소스이고 자기 계정 실행이라 종속이 약하다. AWS Context 정의 자체의 표준 export는 여전히 미확인이다.
- 프리뷰/GA: NeptuneMemory는 오픈소스 공개, IAM agent identity는 preview. AWS Context Quick 연동은 세 리전 제한, 서울 리전 부재는 기존 기록 그대로다.
- 한계: 메모리는 결정 기록과 다르다. 공유 메모리에 잘못된 맥락이 쌓이면 모든 Agent가 같은 오류를 공유한다.
- Wiki 반영 지점: vendors/aws.md에 NeptuneMemory와 IAM agent identity를 추가하고, concepts/mcp.md에 메모리 쓰기 승인 질문을 연결한다.
- 출처: https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/ , https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/

## Databricks

- 새로 확인한 점: 2026-12-16~17 공식 릴리스 노트로 Ontology Manager GA, MCP 도구로 외부 Agent가 읽고 draft Page를 쓰는 경로, 이름 변경(Genie Ontology에서 Unity Ontology, Genie Search에서 Unity Search)이 날짜로 확정됐다. MCP 읽기는 사용량 제한 안에서 무료라는 가격 설명이 커뮤니티 정리로 확인됐다.
- 무엇이 바뀌었나: 정의의 소비자가 Genie 내부에서 모든 Agent로 넓어졌고, 외부 Agent가 지식을 draft로 기여하는 쓰기 경로가 공식화됐다.
- 승인·권한 기본값: 기존 페이지의 MANAGE PAGES 기본 부여 지적이 핵심으로 남는다. 외부 MCP 클라이언트의 draft 쓰기가 공식 기능이 된 만큼, draft가 권위 있는 정의로 승격되는 관문과 기본 권한 회수가 도입 순서의 첫 단계다.
- 이식성: RDF, OWL, OKF, Ossie import/export는 공식 블로그에서 coming soon이다. 오픈소스 prototype의 ontology 브랜치에는 RDF/OWL 가져오기가 있으나 태그된 릴리스에는 아직 없다.
- 프리뷰/GA: Ontology Manager GA, Unity Ontology 전 워크스페이스 제공. 품질 장치(OntoRank, 자동 학습)의 오픈 상태는 미명시다.
- 한계: "열려 있다"는 주장과 실제 꺼낼 수 있는 범위가 어긋난 상태가 계속된다.
- Wiki 반영 지점: vendors/databricks.md 시간순 변화에 릴리스 노트 날짜를 고정하고, analysis/contradictions.md의 오픈소스 범위 판정을 유지한다.
- 출처: https://docs.databricks.com/gcp/en/release-notes/product/2026/december , https://www.databricks.com/blog/introducing-ontology-manager-control-plane-your-enterprise-ontology

## Snowflake

- 새로 확인한 점: 2026-12 AI Pulse에서 Cortex Sense 지식의 상위 구조(개념, 엔터티, 관계)를 내보내 Business Ontology에 넣는 경로가 public preview로 설명됐고, 양방향 연결이 명시됐다. Ontology에서 노드를 지우면 Cortex Sense 지식도 갱신되고, Sense가 배운 것은 Ontology에 제안된다.
- 무엇이 바뀌었나: 추론 층과 거버넌스 층이 분리된 그림에서, 승격과 반영이 오가는 순환 구조로 설명이 바뀌었다.
- 승인·권한 기본값: 승인된 정의가 추론보다 우선한다는 원칙은 유지되지만, 양방향 연결에서는 승인된 피드백이 정의를 즉시 덮는 기존 지적과 함께 봐야 한다. 제안이 공식 정의가 되는 관문이 어디인지가 더 중요해졌다.
- 이식성: Business Ontology 자체의 export는 여전히 문서에서 명시되지 않았다. Sense 지식의 상위 구조를 Ontology로 내보내는 것은 플랫폼 내부 이동이지 외부 이식성이 아니다.
- 프리뷰/GA: Cortex Sense public preview, 전 계정 롤아웃은 2027-01-15까지 단계적. Business Ontology도 preview 단계 설명이 이어진다.
- 한계: 내부 HR 프로필 정확도 향상 주장은 수치 없는 벤더 설명이다.
- Wiki 반영 지점: vendors/snowflake.md에 양방향 연결과 승격 관문 질문을 추가한다.
- 출처: https://www.snowflake.com/en/ai-pulse/december-2026/

## Palantir

- 새로 확인한 점: 기존 페이지의 user-scoped Ontology MCP server(2026-12-03)를 Palantir 공식 발표 목록에서 원문으로 확인했다. Foundry News 경유였던 항목 중 하나가 공식 문서로 닫혔다.
- 무엇이 바뀌었나: 외부 Agent가 로그인 사용자의 Foundry 권한과 OAuth scope 안에서 객체를 읽고 action을 실행한다. 관리자가 MCP Hub에서 접근 통제 방식을 고른다.
- 승인·권한 기본값: 권한은 기존 Foundry 권한을 재사용하고, PII marking을 허용 목록에서 빼 Agent를 사람보다 좁게 묶을 수 있다. Automate owner 권한 실행과 감사 기록은 기존 페이지 그대로다.
- 이식성: 개방 형식 export는 여전히 확인되지 않았다. MCP로 여는 것과 정의를 꺼내는 것은 다르다.
- 프리뷰/GA: Ontology MCP 자체는 2026-06 GA로 공식 발표가 있고, user-scoped 서버가 12월에 추가됐다.
- 한계: 실행과 기록이 Ontology 안에 남는 대신 플랫폼 종속이 깊어지는 구조는 변하지 않았다.
- Wiki 반영 지점: vendors/palantir.md의 출처 성격을 Foundry News에서 공식 발표로 승격해 표시한다.
- 출처: https://www.palantir.com/docs/docs/foundry/announcements/index.html , https://www.palantir.com/docs/foundry/ontology-mcp

## Salesforce/Tableau

- 새로 확인한 점: Tableau Knowledge 제품 페이지가 semantics, Ontology, Knowledge Graph를 하나의 지식 엔진으로 묶는 설명을 공식화했고, MCP-ready를 명시한다. 2026-09-30 공식 블로그 두 편이 구조 설명의 원본이다.
- 무엇이 바뀌었나: Auto Knowledge Graph가 메타데이터를 자동 연결하고, Tableau Semantics가 유사 정의와 충돌 지표를 찾아 해소 제안한다. 정의 충돌을 사람이 아니라 제품이 먼저 표시하는 방향이다.
- 승인·권한 기본값: 충돌 해소 제안의 승인 주체와 기본 권한은 여전히 미확인이다.
- 이식성: Apache Ossie 주도 축이라는 점은 그대로이나, Knowledge Engine 내부 정의의 export 범위와 커스텀 확장 왕복 보존은 미확인이다.
- 프리뷰/GA: GA 여부와 서울 리전은 여전히 미확인이다.
- 한계: 약 3,300만 semantic model 수치는 벤더 설명이며 독립 검증이 없다.
- Wiki 반영 지점: vendors/salesforce-tableau.md에 Tableau Knowledge 제품 페이지와 충돌 해소 제안 기능을 추가한다.
- 출처: https://www.tableau.com/products/tableau-knowledge , https://www.tableau.com/blog/knowledge-engine-how-we-built-trustworthy-agentic-analytics

## SAP

- 새로 확인한 점: SAP Business Data Cloud Ontology Manager가 2026-10 TechEd에서 발표돼 beta로 설명되고, SAP Knowledge Graph의 도메인별 뷰를 만들어 Joule Agent에 주는 구조가 공식 뉴스에서 확인됐다. 기존 페이지의 미확인 상당수가 beta 단계로 좁혀졌다.
- 무엇이 바뀌었나: Ontology Manager는 Knowledge Graph 전체가 아니라 사용 사례별 뷰(예: 수금 업무의 고객, 송장, 결제 조건, 신용 위험)를 큐레이션한다. 뷰는 Knowledge Graph의 정의와 거버넌스를 상속해 관련 사례에서 재사용한다. 고객 관리 데이터 제품을 Knowledge Graph에 넣는 확장은 2027년 1분기 GA 계획으로 보도됐다.
- 승인·권한 기본값: 뷰를 누가 만들고 누가 승인하는지, 기본 권한이 무엇인지는 공식 자료에서 확인되지 않았다.
- 이식성: Apache Ossie 지원 여부는 여전히 미확인이다. Iceberg와 Polaris 기반 universal catalog는 데이터 층의 개방성이지 Ontology 정의의 이식성이 아니다.
- 프리뷰/GA: Ontology Manager beta, 고객 맥락 확장 GA는 2027년 1분기 계획. 서울 리전은 미확인이다.
- 한계: 발표와 beta 사이의 간격이 크고, 제품 문서 수준의 확인이 남아 있다.
- Wiki 반영 지점: vendors/sap.md를 beta 상태와 도메인 뷰 구조로 갱신하고 미확인 항목을 줄인다.
- 출처: https://news.sap.com/2026/10/sap-lakehouse-new-data-fabric-innovations-sap-bdc-autonomous-enterprise/ , https://news.sap.com/2026/10/sap-teched-developers-you-can-build-autonomous-enterprise/

## ServiceNow

- 새로 확인한 점: 기존 Wiki에 없던 벤더다. ServiceNow가 Open Semantic Interchange(OSI)에 합류한다는 공식 글을 냈고, Context Engine, Data Catalog(data.world 인수), Pyramid Analytics(인수)를 enterprise ontology와 semantic layer로 묶어 설명한다.
- 무엇이 바뀌었나: OSI 워킹그룹 중 Ontology Representation, Catalog Integration, Metrics and Expression Language, Composability에 참여한다. 분석으로 흐르는 의미에 더해 workflow와 운영 시스템으로 흐르는 의미를 가져오겠다는 입장이다. Knowledge 2026 발표에서는 Context Engine이 CMDB, workflow 데이터, 제3자 시스템을 semantic layer로 잇고, Workflow Data Fabric과 Data Catalog가 함께 공개됐다.
- 승인·권한 기본값: 정의 승인 주체와 기본 권한은 공식 글에서 확인되지 않았다. Autonomous Data Governance가 품질 위반을 자동 표시하고 보안·개인정보 정책을 실시간 강제한다는 설명이 있으나 기본값 수준은 미확인이다.
- 이식성: semantic layer와 Context Engine이 기존 표준과 선택적으로 연동된다는 방향만 있고, 실제 export 범위와 왕복 보존은 미확인이다. Knowledge Graph는 플랫폼 테이블 위에 있어 export 설명이 없다는 제3자 대조가 있다.
- 프리뷰/GA: Workflow Data Fabric과 Data Catalog는 제공 중으로 발표됐고, Context Engine의 GA 상태와 리전은 미확인이다.
- 한계: 인수한 제품들을 하나의 층으로 묶는 설명이라 실제 통합 깊이는 문서 확인이 필요하다.
- Wiki 반영 지점: vendors/servicenow.md 신규 페이지가 필요하다. analysis/vendor-comparison.md에 운영 시스템 축으로 추가한다.
- 출처: https://www.servicenow.com/workflow/news/servicenow-joins-open-semantic-interchange.html , https://www.servicenow.com/products/data-catalog.html

## IBM

- 새로 확인한 점: 기존 Wiki에 없던 벤더다. watsonx.data의 semantic automation 문서와 Neo4j IntelliGraph with IBM 제휴가 확인됐다.
- 무엇이 바뀌었나: watsonx.data는 IBM Knowledge Catalog의 Semantic Automation Layer와 연동해 업무 용어와 설명으로 데이터를 자동 보강한다. 제공 리전은 us-south, au-syd, ca-tor, eu-de, eu-gb, jp-tok 여섯 곳으로 문서에 명시돼 있고 서울은 없다. 그래프 층은 자체 제품이 아니라 Neo4j IntelliGraph를 IBM 제품으로 판매하고 1차 지원을 IBM이 맡는 구조다.
- 승인·권한 기본값: semantic enrichment를 실행할 수 있는 역할은 문서에 있으나, 자동 보강 결과를 누가 승인하는지는 확인되지 않았다. Lite 플랜은 30일 체험만 가능하다.
- 이식성: 업무 용어집은 CSV로 올리는 경로가 있어 정의의 입구는 열려 있으나, 보강 결과와 관계의 표준 export는 미확인이다.
- 프리뷰/GA: semantic layer 연동은 문서화된 기능이고, 그래프 제휴는 2026-11~12에 공식화됐다.
- 한계: 카탈로그·용어집 중심이라 형식적 Ontology나 실행 층과는 거리가 있다. 산업 어휘(Knowledge Accelerator)를 미리 갖추는 것이 차별점으로 설명된다.
- Wiki 반영 지점: vendors/ibm.md 신규 페이지가 필요하다. 리전 명시가 분명한 사례로 playbooks/vendor-due-diligence.md에 인용할 수 있다.
- 출처: https://www.ibm.com/docs/en/watsonxdata/saas?topic=enrichment-registering-activating-semantic-layer , https://neo4j.com/press-releases/neo4j-showcases-ai-momentum/

## Oracle

- 새로 확인한 점: 기존 Wiki에 없던 벤더다. Oracle AI Data Platform의 Enterprise Ontologies 공식 제품 페이지가 있고, AI Discovery가 연결 데이터와 기존 semantic model에서 초기 Ontology를 생성하며 전문가가 다듬어 승인하는 구조가 명시돼 있다.
- 무엇이 바뀌었나: 개념, 정의, 관계, 지표, 프로세스, 규칙을 하나의 기계 판독 가능한 업무 지도로 두고 semantic reasoning이 승인된 정의로 질문을 해석해 분석을 계획·실행한다. 배포 이력이 남고, Ontology마다 보기·사용·변경 권한을 정한다. Fusion, EBS, PeopleSoft, NetSuite와 비Oracle 시스템을 대상으로 설명한다.
- 승인·권한 기본값: 업무·기술 전문가가 큐레이션하고 승인한다는 문구가 공식 페이지에 있다. 원본에 제자리 접근하고 신원 전달이 지원되면 원본 권한이 그대로 강제되고, lakehouse로 가져온 데이터는 그쪽 정책을 적용한다. 조건부 권한 상속이다.
- 이식성: Oracle RDF Graph는 W3C RDF, OWL, SPARQL 기반의 오래된 GA 기능이라 표준 형식 자체는 강하다. 다만 새 Enterprise Ontologies의 export 형식은 공식 페이지에서 확인되지 않았다.
- 프리뷰/GA: Enterprise Ontologies는 upcoming으로 설명되는 부분이 있어 GA로 단정할 수 없다. 12개월 내 제공 계획 보도가 있다.
- 한계: 제품 페이지의 현재형 설명과 upcoming 표기가 섞여 있어 제공 상태 확인이 먼저다.
- Wiki 반영 지점: vendors/oracle.md 신규 페이지가 필요하다. 승인 주체 명시 사례로 analysis/vendor-comparison.md에 넣는다.
- 출처: https://www.oracle.com/bz/ai-data-platform/enterprise-ontologies/ , https://blogs.oracle.com/ai-and-datascience/context-packs-for-enterprise-ai-agents

## dbt Labs

- 새로 확인한 점: 2026-12-22 공개된 공식 문서로 dbt v1.12의 Apache Ossie 문서 지원이 절차 수준으로 확인됐다.
- 무엇이 바뀌었나: 프로젝트의 osi/ 디렉터리에 Ossie JSON 파일을 두면 dbt가 native semantic model과 함께 manifest로 파싱한다. 파싱 결과는 manifest.json, semantic_manifest.json, osi_document.json으로 남는다. 즉 Ossie를 읽는 방향과 쓰는 방향이 모두 파일로 존재한다.
- 승인·권한 기본값: 정의가 코드 저장소의 파일이라 승인 관문은 코드 리뷰로 둘 수 있다. 제품 기본 권한이 아니라 팀 운영 규칙의 문제다.
- 이식성: Ossie 0.1.0과 0.1.1만 지원하고 다른 버전은 파싱 오류다. 지원하지 않는 지표 유형은 경고(I078)를 내고 조용히 빠지며 파싱은 계속된다. 변환 손실이 침묵이 아니라 경고로 나타나는 점이 다른 벤더와 갈린다. dataset source는 프로젝트 안 dbt 모델로만 연결되고 source, seed, snapshot, 외부 테이블은 지원하지 않는다. 의존 패키지의 Ossie 파일은 무시된다.
- 프리뷰/GA: dbt v1.12에서 사용 가능하고 v2 지원은 coming soon이다.
- 한계: Ossie 자체가 아직 Apache 릴리스가 없는 incubating 표준이라 버전 고정이 곧 제약이다.
- Wiki 반영 지점: vendors/dbt-labs.md 신규 페이지가 필요하다. concepts/okf-ossie.md에 경고 방식의 변환 손실 사례를 추가한다.
- 출처: https://docs.getdbt.com/docs/build/ossie-semantic-models

## 종합

이번 확인에서 새로 생긴 축은 세 가지다. 첫째, ServiceNow, IBM, Oracle, dbt Labs가 Wiki에 없던 벤더로 들어오면서 운영 시스템(ServiceNow), 카탈로그·용어집(IBM), 애플리케이션 의미 자산(Oracle), 코드 파일 정의(dbt)라는 서로 다른 출발점이 드러났다. 둘째, 승인 주체를 공식 문구에 명시한 쪽은 Oracle과 Google(context set steward)이며, 기본 활성화와 기본 권한 부여는 Google과 Databricks에서 각각 확인됐다. 셋째, 이식성은 여전히 방향이 갈린다. dbt는 경고와 함께 빠지는 변환, Microsoft는 부분집합 변환, Snowflake의 내부 이동은 외부 이식성이 아니라는 구분이 이번에 선명해졌다.

반영 우선순위는 신규 벤더 페이지 네 개(ServiceNow, IBM, Oracle, dbt Labs) 생성, SAP와 Google 페이지의 상태 갱신, vendor-comparison에 승인 명시와 변환 손실 경고 축 추가 순이다.
