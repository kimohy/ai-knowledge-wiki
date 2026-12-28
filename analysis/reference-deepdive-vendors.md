---
type: Analysis
status: approved
updated: 2026-12-28
owner: Knowledge Hub (제안)
---

# 벤더 공식 문서 참조 심층 확인

기존 Wiki 벤더 페이지에 미확인으로 남아 있던 항목을 공식 문서와 릴리스 노트로 다시 확인한 결과다. 닫힌 항목과 여전히 못 닫은 항목을 나눠 적는다.

## 닫힌 항목

### SAP: Ontology Manager는 beta, 고객 맥락은 2027년 1분기 예정

SAP Knowledge Graph 자체는 SAP 애플리케이션의 엔터티, 프로세스, API를 담은 참조 지식이고, 고객이 자기 개념을 얹는 Business Data Cloud Ontology Manager는 2026년 10월 TechEd 기준 beta다. 고객 데이터 제품까지 Knowledge Graph에 넣는 기능은 2027년 1분기 GA 예정으로 보도됐다. 즉 지금 SAP에서 고객 정의의 확정된 거처는 아직 없고, beta를 운영 설계에 넣으면 안 된다. 외부 Agent는 Knowledge Graph에 직접 닿기보다 SAP Agent에 위임하는 방향으로 안내된다. 승인 주체와 기본 권한, Apache Ossie 지원, 서울 리전은 공식 문서에서 확인되지 않아 미확인으로 남는다. 확인하려면 SAP Help Portal의 Ontology Manager 문서와 테넌트 자격 확인이 필요하다.

출처: https://news.sap.com/2026/10/sap-teched-developers-you-can-build-autonomous-enterprise/ , https://community.sap.com/t5/data-and-ai-professionals-blog-posts/sap-business-data-cloud-and-datasphere-news-in-october/ba-p/14524405

### Salesforce/Tableau: semantic model은 코드로 꺼낼 수 있고 권한은 permission set이 가른다

Tableau Semantics semantic model은 VS Code 확장으로 Data 360 조직에서 JSON 파일로 꺼내 로컬에서 고치고 다시 배포할 수 있다. 정의가 플랫폼 안에만 갇혀 있지 않다는 뜻이다. 권한은 Semantic Models permission set이 Read, Create, Edit, Delete로 나누며 플랫폼과 API에 같이 적용된다. 다만 이것은 모델 단위 권한이지 정의 승인 워크플로가 아니다. 누가 정의를 승인하는지는 여전히 조직 운영의 몫이다. Knowledge Engine 자체의 GA 여부와 서울 리전, Ossie 왕복에서 커스텀 확장이 보존되는지는 확인되지 않았다. 확인하려면 Salesforce 릴리스 노트와 실제 조직에서 Ossie 왕복 실험이 필요하다.

출처: https://help.salesforce.com/s/articleView?id=analytics.c360_a_sl_develop_with_tab_semantics.htm&language=en_US&type=5 , https://help.salesforce.com/s/articleView?id=analytics.c360_a_sl_licenses_and_permissions.htm&language=en_US&type=5

### Denodo: skill은 중앙 등록·관리, 공개 쿼리 게시는 관리자 통제

Denodo Platform 9.6 발표에서 agent skill은 Data Marketplace에 등록, 연결, 문서화, 중앙 관리되며 외부 Agent가 MCP로 접근한다. 공개 저장 쿼리는 권한 있는 사용자가 게시하되 관리자가 게시와 큐레이션을 통제한다. Apache Ossie importer로 지원되는 semantic, metric 정의를 재사용할 수 있다. 다만 skill 승인 워크플로의 실제 단계와 권한 전파, exporter의 왕복 보존 범위, GA와 국내 지원 형태는 발표문만으로 닫히지 않는다. 확인하려면 Denodo 9.6 제품 문서의 Data Marketplace 권한 장이 필요하다.

출처: https://www.denodo.com/en/press-release/2026-12-14/denodo-platform-96-expands-business-understanding-enterprise-ai , https://www.denodo.com/en/denodo-platform/whats-new

### Databricks: Unity Ontology는 전 워크스페이스 제공, Asia geo에 한국 포함

Unity Ontology는 모든 Databricks 워크스페이스에 제공되고 Ontology Manager는 GA라고 발표됐다. Unity Search 문서는 Asia geo에 South Korea가 포함된다고 명시한다. 다만 Ontology 자체의 데이터 거주지가 서울 리전 안에서 끝나는지는 geo 단위 설명만으로 확정할 수 없다. MANAGE PAGES 기본 권한 문제는 기존 정리대로이며, RDF/OWL/OKF/Apache Ossie import/export의 실제 제공 범위는 보도자료와 블로그가 어긋나 왕복 실험이 필요하다.

출처: https://www.databricks.com/company/newsroom/press-releases/databricks-introduces-unity-ontology-open-governed-context-every , https://docs.databricks.com/aws/en/unity-ontology/search-index

### Snowflake: Cortex Sense와 Business Ontology 모두 preview, 단계적 배포

공식 preview 목록에서 Cortex Sense는 Open preview로 2027-01-15까지 전 계정 배포 예정이고, Business Ontology도 Open preview로 단계적 배포 중이다. Cortex Sense는 메타데이터와 사용 패턴만 읽고 문서 파일은 평문과 Markdown만 지원한다. Business Ontology 개념은 draft에서 approved, deprecated로 상태가 움직이고 승인된 정의만 Agent에 제공된다는 기존 정리가 유지된다. 서울 리전에서의 추론 위치와 데이터 거주지는 계정 리전과 cross-region inference 설정에 달려 있어, 도입 시 계정 단위 확인이 필요하다.

출처: https://docs.Snowflake.com/release-notes/preview-features

### Google: semantic model 연결은 GA, Knowledge Studio와 자동 보강은 preview

Knowledge Catalog의 semantic model 지원(Looker, BigQuery, dbt, Snowflake, Databricks, SAP)은 GA로 발표됐고, 같은 지표가 도구마다 다르게 정의되면 둘 다 출처와 함께 보여 주고 자동으로 덮어쓰지 않으며 data steward가 판단한다. 반면 Knowledge Studio와 self-learning context enrichment는 preview이고, 자동 게시를 켜면 신뢰도 임계값 이상 변경이 자동 승인될 수 있어 기본값 확인이 중요하다. 정의를 꺼내 다른 곳에 복원하는 export 경로와 서울 리전은 확인되지 않았다.

출처: https://cloud.google.com/blog/products/data-analytics/from-borderless-data-to-borderless-context

### AWS: Ontology는 Turtle로 넣기만 하고 export가 없다

AWS Context는 2026-12-01 GA이나 Ontology 기능은 preview다. 공식 문서는 Ontology를 OWL Turtle 파일로 업로드하라고 안내하고, export나 import action이 없다는 분석이 있다. 즉 원본 파일이 곧 이식 가능한 사본이므로, 정의를 AWS 안에서만 고치면 꺼낼 길이 없다. 리전은 N. Virginia, Oregon, Ireland 세 곳뿐이라 서울 리전 데이터는 로컬에서 처리되지 않는다.

출처: https://docs.aws.amazon.com/context/latest/userguide/ontology-formal-files.html , https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-in-aws-quick/

### Palantir: 정의는 JSON으로 export되나 스키마 안정성은 보장되지 않는다

공식 문서는 Ontology 스키마 정의가 JSON 파일로 export, 편집, import된다고 밝히면서, export된 JSON 스키마에 의존하지 말라고 경고한다. RDF/OWL export는 문서에 없다. 배포는 AWS, Azure, Google Cloud, Oracle Cloud, 온프레미스가 가능하고 국내 파트너십 사례가 보도돼 있으나, 서울 리전 제공 형태는 계약 단위 확인이 필요하다.

출처: https://www.palantir.com/docs/foundry/ontology-manager/export-import

### Microsoft: Fabric IQ 부품별 상태 구분이 필요하다

Fabric IQ 전체가 GA인 것처럼 읽히지만 Ontology는 preview이고, 공유 preview에서 Korea South가 제외되며 Purview 라벨이 소비자 테넌트로 전파되지 않는다는 기존 정리가 유지된다. Apache Ossie 합류로 이식성 전제는 바뀌었으나 왕복 보존 범위는 실측이 필요하다.

출처: https://blog.fabric.microsoft.com/en-us/blog/introducing-fabric-iq-the-semantic-foundation-for-enterprise-ai

## 여전히 못 닫은 항목과 확인 방법

- SAP 승인 주체, 기본 권한, Ossie 지원, 서울 리전: SAP Help Portal Ontology Manager 문서와 테넌트 자격 확인.
- Salesforce Knowledge Engine GA와 서울 리전, Ossie 커스텀 확장 왕복: 릴리스 노트 확인과 실제 조직 왕복 실험.
- Denodo skill 승인 단계와 권한 전파, exporter 왕복 보존: 9.6 제품 문서 권한 장 확인.
- Databricks와 Snowflake의 서울 리전 데이터 거주지: 계정 단위 geo와 cross-region inference 설정 확인.
- Google Knowledge Catalog export 경로: 공식 문서에서 export API 존재 여부 확인.
- 각 벤더 정확도 수치의 독립 검증: 여전히 벤더 자체 측정이 대부분이라 내부 평가셋으로 다시 재야 한다.

## 종합

공식 문서를 따라가 보니 미확인의 절반은 닫혔고, 남은 절반은 문서가 아니라 실측과 계약 확인으로만 닫힌다. 공통 패턴은 같다. 정의는 꺼낼 수 있어도 승인 상태와 권한까지 따라가는지는 문서가 보장하지 않고, preview와 GA가 한 제품 이름 아래 섞여 있으며, 서울 리전은 geo 단위 설명 뒤에 숨어 있다. 실사에서는 문서 확인 다음 단계로 왕복 실험과 계정 단위 리전 확인을 넣어야 한다.
