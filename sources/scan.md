# AI 온톨로지·시맨틱 레이어 자료 스크랩

Threads와 X를 중심으로 AI 최신 자료를 스캐닝합니다. 특히 지식화, 온톨로지, 시맨틱 레이어, 지식그래프를 우선합니다.
X는 직접 연결된 계정이 없어 공개 웹 검색으로 x.com 게시물을 함께 확인합니다. 초기 스캔에서는 x.com 원문이 직접 검색되지 않아, Threads 게시물과 그 논의가 가리키는 웹 자료를 함께 정리했습니다.

## 2026-12-12 초기 스캔

### 핵심 흐름
- 온톨로지 = 무엇이 존재하고 어떻게 연결되는가, 지식그래프 = 실제 데이터가 채워진 연결, 시맨틱 레이어 = 지표가 어떻게 계산되는가로 역할을 나누는 설명이 반복됩니다.
- Vector DB/RAG만으로는 부족하고, Knowledge Graph → Context Graph → State Graph로 확장해 근거, 권한, 상태, 실행까지 관리하려는 프레임이 한국 Threads에서 활발합니다.
- 에이전트가 온톨로지를 읽기만 하는 단계에서, provenance와 승인 절차를 두고 에이전트가 지식그래프에 쓰기까지 하는 방향이 등장하고 있습니다.

### Threads
- 2026-12-11, 치와와 AI Lab (@chihuahua_ai.lab): Ontology Anything 오픈소스 소개. 텍스트·문서·이미지·오디오·비디오를 검증 가능한 온톨로지로 바꾸고 provenance를 남기는 Rust 기반 도구로 설명됩니다. https://www.threads.com/@chihuahua_ai.lab/post/Dgy9d-oExGC
- 2026-12-11, BryanAIstartupCommunity (@bryanaiphd_): 온톨로지를 회사 데이터의 지도로 설명. 목록은 검색하고, 지도는 관계를 따라간다는 비유. https://www.threads.com/@bryanaiphd_/post/Dg0FtMjICnL
- 2026-12-11, BryanAIstartupCommunity (@bryanaiphd_): 온톨로지 전문가의 사고법. Knowledge Graph(사실), Context Graph(신뢰 맥락), State Graph(현재와 다음), 객체-관계-액션-권한, 출처·로그·인간 최종 승인 체크리스트. https://www.threads.com/@bryanaiphd_/post/DgyTwDZEgZ7
- 2026-12-12, CAPSTONE (@id.capstone): 온톨로지로 AI 성능을 높이는 입문 캐러셀. 온톨로지와 RAG의 관계, 개인은 질문 하나와 두 항목 연결부터, 기업은 워크플로 하나와 공식 출처·담당자 정의부터. https://www.threads.com/@id.capstone/post/Dg0922_jNA-
- 2026-11-20, 평범한 직장인이 사는 세상 (@aaron_place_h): AWS Context Ontology Accelerator 소개. 기업 데이터의 의미·관계·비즈니스 규칙을 지식그래프와 온톨로지로 연결해 AI 에이전트가 이해하게 돕는 프로젝트. https://www.threads.com/@aaron_place_h/post/Df-RNxUkruB
- 2026-11-28, Taeyoung Kim (@tykimo): ANA로 온톨로지를 구축하고 생성 샘플 60개를 장시간 검토한 실무 기록. 자동 생성보다 규칙 위반 검토와 수정이 중요하다는 사례. https://www.threads.com/@tykimo/post/DgR8x0ND6Ot
- 안일혁 (@ilhyukahn): Ontology·Knowledge Graph Threads 인기 글과 제조 AI 기사를 거의 매일 큐레이션하는 계정. 최근 목록에는 솔트룩스 온톨로지 기반 AI Agent Universe, T3Q EDPP, 일루니-현대건설 온톨로지 기반 피지컬 AI, Microsoft GraphRAG, NVIDIA Auto Ontology 등이 포함됐습니다. https://www.threads.com/@ilhyukahn/post/DggKyGtE9IV

### 웹 자료 (Threads 논의와 연결되는 최신 글)
- 2026-12-09, ADLAB: 데이터 에이전트에게 온톨로지, 시맨틱 레이어, 지식그래프 중 무엇이 필요한지, 구축 순서를 용어집 → 시맨틱 레이어 → 가벼운 온톨로지 → 필요한 곳에만 지식그래프로 제안. https://www.adlabsolutions.com/insights/ontology-semantic-layer-knowledge-graph/
- 2026-12-11, Strategy: Mosaic Ontology 출시. 시맨틱 레이어를 비즈니스 개념·역할·관계로 확장하고, 지식그래프를 Ontology Studio에서 다듬어 RDF/OWL 가져오기·내보내기와 접근 제어를 지원한다고 설명. https://software.strategy.com/blog/december-2026-deep-dive-explorer-mosaic-ontology
- 2026-12, FlowX.AI DOME 기술 논문: 에이전트가 provenance와 confidence를 남기며 지식그래프에 안전하게 쓰기까지 하는 active governed memory 제안. https://www.flowx.ai/research/mneme.pdf
- 2026-12, DEV Community: AWS Context Ontology Accelerator 해설. AI가 온톨로지 초안을 만들고 전문가가 승인한 것만 지식그래프에 들어가며, MCP 서버로 에이전트가 사용. https://dev.to/onepoint/context-ontology-accelerator-teaching-your-ai-agents-what-your-data-actually-means-1h84
- 2026-11-19, Mactores: 온톨로지·지식그래프·시맨틱 레이어의 역할 차이와 표준 동향(RDF 1.2, Apache Ossie) 정리. https://mactores.com/pov/ontology-vs-knowledge-graph?hs_amp=true

### 계속 지켜볼 출처
- @ilhyukahn: 온톨로지·지식그래프 Threads 큐레이션
- @bryanaiphd_: Knowledge/Context/State Graph 프레임 인포그래픽
- @chihuahua_ai.lab: 온톨로지 오픈소스 도구 소개

## 2026-12-12 보완 스캔 (X·웹)

X는 site:x.com 공개 검색을 다시 확인했지만 원문이 직접 검색되지 않았습니다. 대신 초기 스캔에 없던 최신 웹 자료 2건을 추가합니다.

- 2026-12-11, codecentric: Databricks Genie Ontology 분석. 사람이 정의한 시맨틱 모델(metric views, domains, Pages)을 신뢰 코어로 두고, 대시보드·SQL·노트북 사용에서 자동 추출한 learned knowledge가 긴 꼬리를 덮는 구조. 충돌 시 OntoRank가 권위·인증·최신성으로 순위를 매기며, 자주 쓰이는 개념을 거버넌스 정의로 승격하는 루프가 핵심. 단, 승격 검토를 맡을 owner/steward가 없으면 낡은 메타데이터 프로젝트가 될 위험과 플랫폼 종속성을 지적. https://www.codecentric.de/en/knowledge-hub/blog/genie-ontology-and-semantic-layer-from-frozen-models-to-learned-context
- 2026-12-08 갱신, databrickslabs/ontobricks 0.9.4: Unity Catalog 테이블을 OWL·R2RML·SPARQL 기반 지식그래프로 바꾸고 MCP로 에이전트에 노출하는 오픈소스. 0.9.4에서 OWL propertyChain·inverseOf 추론과 SWRL/Decision Table 규칙 결과의 실체화가 강화됨. 산업 표준 온톨로지(FIBO, CDISC, IOF, HL7 FHIR) 가져오기와 human-in-the-loop 생성 위저드 지원. https://github.com/databrickslabs/ontobricks

### 시사점
- 흐름이 "온톨로지를 먼저 설계"에서 "사용에서 학습한 지식을 거버넌스로 승격"으로 이동 중입니다. Genie Ontology의 learned→modeled 승격 루프와 OntoBricks의 human-in-the-loop 생성이 같은 방향을 가리킵니다.

## 2026-12-12 10:24 스캔

Threads 최근 검색(온톨로지 AI, semantic layer AI)과 social.search(2026-12-12 이후)에서는 이미 보고한 글과 무관한 노이즈만 확인됐고, site:x.com 공개 검색에서도 X 원문은 검색되지 않았습니다. 대신 공개 웹에서 이전에 보고하지 않은 관련 자료 2건을 추가합니다.

- 2026-12-09, Aline Menin 외: "Beyond Repository Search: Using Knowledge Graphs to Support Semantic Discovery of Machine Learning Resources" (arXiv:2612.15608). Hugging Face 데이터셋·모델 메타데이터 위에 OWL 온톨로지와 작업 중심 SKOS 시소러스를 결합한 시맨틱 레이어(Datalens)를 얹고, 이를 RDF 지식그래프로 구현해 작업·출처·사용 지표·외부 링크를 명시적으로 표현한 연구. ML 자원 탐색을 키워드 검색에서 관계 기반 탐색으로 바꾸는 사례로, 메타데이터 자체의 불완전성이 한계로 드러난 점도 중요합니다. https://arxiv.org/abs/2612.15608v1
- 2026-12-02, Sergey Gromov (Medium): "Semantic Layer, Ontology, Knowledge Graph: What Does Your AI Actually Need?" 지연 배송 시나리오 하나로 세 개념의 역할을 분리합니다. 지식그래프는 어떤 주문 라인이 실제로 영향받는지 관계 증거를, 시맨틱 레이어는 영향 금액을 어떤 정의·입자·스냅샷으로 계산할지를, 온톨로지는 '고객'·'배송일' 같은 개념 충돌을 해소합니다. OWL 추론과 SHACL 검증은 별개 문제라는 지적과, 가장 작은 모델부터 만들라는 실무 기준이 유용합니다. https://medium.com/@grom_65116/semantic-layer-ontology-knowledge-graph-what-does-your-ai-actually-need-2dee2eed1f6b

## 2026-12-12 빅테크·데이터 플랫폼 리서치

사용자 요청으로 Threads/X 외에 빅테크와 데이터 플랫폼 회사들의 온톨로지·시맨틱 레이어·지식그래프 동향을 조사했습니다.

### 핵심 결론
- 2026년 주요 플랫폼이 모두 같은 결론에 도달했습니다. AI 실패 원인은 모델이 아니라 비즈니스 의미를 알려주는 층의 부재이며, 그래서 각자 context layer / ontology / semantic layer를 제품으로 내놓고 있습니다.
- 접근은 세 갈래입니다. (1) 플랫폼 네이티브: Databricks Genie Ontology, Snowflake Business Ontology·Cortex Sense, Microsoft Fabric IQ. (2) 운영 온톨로지: Palantir Foundry/AIP, Salesforce Agentforce+Data 360, ServiceNow. (3) 카탈로그 기반 컨텍스트: Google Knowledge Catalog, AWS Context.
- 공통 패턴은 "AI가 초안·추론, 사람이 승인, 승인된 정의만 에이전트에 제공"이며, MCP로 외부 에이전트에도 여는 방향입니다.
- 표준화 움직임으로 Open Semantic Interchange(OSI, 현재 Apache Ossie incubating)가 Snowflake·Salesforce·dbt Labs 주도로 진행 중입니다.

### 회사별
- Microsoft Fabric IQ: OneLake 데이터 위에 Ontology(엔터티·관계·규칙·액션, 프리뷰)와 Power BI semantic model을 결합. 분석용 시맨틱 모델과 운영용 온톨로지를 분리하고 MCP로 외부 에이전트에 개방. https://blog.fabric.microsoft.com/en-us/blog/introducing-fabric-iq-the-semantic-foundation-for-enterprise-ai
- Google Knowledge Catalog: Dataplex를 발전시킨 컨텍스트 엔진. dbt·Snowflake·Databricks·Looker·SAP의 시맨틱 모델을 하나의 context graph로 가져오고, Gemini로 메타데이터·용어집을 자동 보강. 2026-10 시맨틱 모델 지원 확대 발표. https://www.aktiver.ai/post-google-knowledge-catalog-agent-context
- AWS Context + Context Ontology Accelerator: Glue·SageMaker 등 기존 데이터에서 지식그래프를 자동 추론하는 관리형 서비스(2026-06 프리뷰)와, AI가 온톨로지 초안을 만들고 전문가가 승인하는 오픈소스 가속기. 승인된 온톨로지는 W3C 표준 지식그래프에 저장되고 MCP로 제공되며, Iceberg로 내보내 종속성을 줄이는 점을 강조. https://futurumgroup.com/press-release/aws-and-the-end-of-the-naive-agent-collapsing-the-semantic-divide/
- Databricks Genie Ontology: Unity Catalog의 사람이 모델링한 지식(metric views, domains, Pages)과 대시보드·SQL·노트북 사용에서 학습한 지식을 결합. OntoRank로 권위·인증·최신성 순위를 매김. 2026-11 GA 보도. https://trial.futurumgroup.com/insights/the-end-of-manual-data-modeling-why-self-learning-ontologies-are-the-next-frontier-in-data-infrastructure/
- Snowflake Business Ontology + Cortex Sense + Semantic Views: 2026-11-03 발표. Cortex Sense가 추론, Business Ontology가 공식 의미 승인·소유자 지정, Semantic Views가 계산 실행. 승인된 정의만 에이전트에 제공. https://www.snowflake.com/en/blog/ai-agents-governance-ai-security-cost-control/
- Palantir Ontology: 객체·링크·액션 타입과 함수로 조직의 운영 층/디지털 트윈을 구성. 명사(데이터)에 동사(액션)와 보안을 결합해 에이전트가 읽고 쓰기까지 수행. https://terencekok.com/blog/rivals-can-rent-your-model-not-your-ontology/pdf/
- Salesforce/Tableau Knowledge Engine: 약 3,300만 개 시맨틱 모델 기반, semantics(의미)·ontology(구조/제약)·knowledge graph(관계)를 런타임 지식 엔진으로 통합. MCP로 외부 환경 호출 지원. https://www.tableau.com/blog/knowledge-engine-how-we-built-trustworthy-agentic-analytics
- SAP Knowledge Graph: Joule 에이전트를 거버넌스된 데이터 제품과 SAP Knowledge Graph에 grounding. Reltio 인수로 마스터 데이터 강화 보도. https://www.bast.ai/market/
- 표준: Open Semantic Interchange(OSI) → Apache Ossie. Snowflake·Salesforce·dbt Labs 등이 주도하는 벤더 중립 시맨틱 모델 교환 규격. ai_context 필드로 에이전트용 지시를 모델에 포함. https://www.salesforce.com/blog/ending-semantic-drift-unified-business-logic-foundation/?bc=OTH

### 주의점
- 벤더 정확도 수치(예: Snowflake 47%→83%, Databricks 52%→84.5%, Google 약 4배)는 자체 벤치마크이며 질문셋이 공개되지 않은 경우가 많습니다.
- 많은 제품이 프리뷰 단계이며, 플랫폼마다 정의가 갈라져 두세 플랫폼을 쓰면 competing definition 문제가 생깁니다.
- 실제 차별점은 제품 유무가 아니라 누가 정의를 소유·승인하는지, 다중 홉 관계 추적과 설명 가능성, 플랫폼 간 이식성입니다.

## 2026-12-12 저녁 보완

- 2026-12-12 갱신, 7wData: 9월 말~10월 말 한 달 사이 Microsoft(Fabric IQ 온톨로지 초안 에이전트), Dell(시맨틱 레이어·엔터프라이즈 지식그래프, NVIDIA Auto-Ontology 내장), Oracle(Business Semantic Layer), SAP(Ontology Manager), Zoho(Analytics 시맨틱·온톨로지 레이어), NVIDIA(Auto Ontology 오픈소스) 여섯 벤더가 같은 의미 레이어로 움직였다고 정리. 핵심은 승인 주체 열: NVIDIA만 비즈니스 전문가가 테스트·정제·인증한다고 명시하고, Oracle·SAP는 자사 팀이 정의·구축한다고 하며, Microsoft·Dell·Zoho는 발표에서 승인 주체를 설명하지 않음. NVIDIA 90% 단축 수치는 자사 테스트이며 정확도 점수는 아직 공개되지 않음. https://7wdata.be/data-governance/semantic-layer-for-ai-agents-who-signs-off/
- 시사점: 오전 빅테크 리서치의 결론(차별점은 누가 정의를 소유·승인하는가)을 벤더 발표 원문 대조로 뒷받침한다. 다음 관전 포인트는 독립 정확도 결과, 승인 워크플로 자체, Apache Ossie로 정의가 플랫폼 간 이동하는지 여부다.

## 2026-12-13 아침 보완

- 2026-12-12경, Brian Curry (Medium): 가상의 전력회사 자산 그래프에 같은 48개 질문을 던진 실험. 지식그래프만으로는 18/48, 작은 온톨로지를 얹으면 36/48, 시맨틱 레이어가 SAIDI(정전 지수) 정의를 고정하면 48/48. 지식그래프=사실, 온톨로지=범주·관계의 의미와 규칙(심어 둔 데이터 오류 12건도 전부 탐지), 시맨틱 레이어=지표 계산 정의라는 역할 분리를 수치로 보여줌. 단, 합성 데이터·단일 도메인 실험이라 일반화에는 한계. https://medium.com/@brian-curry-research/ontology-vs-knowledge-graph-vs-semantic-layer-what-each-one-lets-an-ai-agent-answer-tested-in-68a9a5472ed5
- 2026-12-10 발표, Solid AI Modeling Agent: 데이터 팀이 비즈니스 지식을 발견하고 시맨틱 모델을 대화형으로 만들고·다듬고·정확도를 평가하며, 실패 원인을 조사해 사람 검토용 개선안을 제안하는 도구. 2026년 12월 말 출시 예정으로, 아직 발표 단계이며 실제 효과는 출시 후 검증 필요. Snowflake·Databricks·BigQuery·Redshift·Fabric 등과 연동하고 MCP로 컨텍스트를 노출한다고 설명. https://www.thisisfrontier.ai/news/solid-ai-modeling-agent-enterprise-meaning-layer
- 시사점: 어제 두 제안(삼성 DX, 전사 AX)의 공통 주장인 "의미 층이 에이전트 정확도를 결정한다"를 뒷받침하는 정량 실험이 나왔고, 동시에 시맨틱 모델 구축 자체를 에이전트가 맡는 제품이 늘고 있어 구축 비용 논쟁이 "만드는 비용"에서 "승인·평가 운영"으로 이동 중입니다.

## 2026-12-13 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, semantic layer AI)과 social.search(2026-12-12 이후, 지켜볼 계정 @ilhyukahn·@bryanaiphd_·@chihuahua_ai.lab 포함)를 확인했습니다. 지켜볼 계정에서는 새 관련 글이 검색되지 않았고, site:x.com 공개 검색에서도 X 원문은 검색되지 않았습니다. 아래는 이전에 보고하지 않은 자료만 골랐습니다.

### Threads
- 2026-12-12, 김소희 (@soheekim_kr): 오픈소스 에이전트 메모리 Hindsight 소개. 단순 벡터 검색이나 지식그래프 대신 기억을 사실·경험·관찰·멘탈 모델로 나누고, 의미·키워드(BM25)·그래프·시간 네 경로로 조회해 순위를 합치는 구조로 설명됩니다. 2026-12-10 v1.3.2 릴리스와 MIT 라이선스도 확인됩니다. 지식그래프 중심 설계와 대비되는 "학습하는 메모리" 대안으로 볼 만합니다. https://www.threads.com/@soheekim_kr/post/Dg2KojokqEl / https://github.com/hindsightai/hindsight
- 2026-12-13, Esto Liu (@leesult): 빅스터의 온톨로지 기반 판단 AI 달핀통(DalpinTong)을 소개하며, 데이터 생성보다 근거와 인과적 설명이 가능한 지능 체계를 지향한다고 설명. 국내 벤더의 온톨로지 포지셔닝 신호이나, 게시물 자체는 홍보성이고 성능·구축 방식의 검증 자료는 제시되지 않았습니다. https://www.threads.com/@leesult/post/Dg3oc4ekv4a

### 빅테크·데이터 플랫폼
- 2026-12-11, Databasin (DEV Community): 2026-12-09~10 사이 Databricks Genie, Snowflake Cortex Sense, Microsoft Fabric IQ Sharing 확장을 공식 문서 기준으로 대조한 감사 글. 핵심은 출시보다 경계입니다. Databricks Context Engine은 Beta 미리보기 두 개를 켜야 하고 Genie Ontology 스니펫에 고객 관리 키(CMK)가 없으며, SNOMED CT 정확도 63%→86% 수치는 Genie Ontology가 아니라 Delta 테이블 4개에 합성 환자 10,000명을 쓴 벤더 테스트입니다. Snowflake Cortex Sense는 메타데이터만 스캔하고 PDF·Word·Excel을 읽지 않으며 2027-01-15까지 단계 롤아웃되고, 승인된 피드백이 Business Ontology 정의를 즉시 덮어쓸 수 있어 거버넌스 게이트 설계가 중요합니다. Microsoft Fabric IQ Sharing(프리뷰)은 Fabric Data Agent를 지원하지 않고 Korea South를 포함한 12개 리전이 제외되며, OneLake 보안 규칙과 Purview 레이블이 소비자 테넌트로 전파되지 않습니다. http://dev.to/databasin/how-genie-ontology-cortex-sense-fabric-iq-work-2b3f
- 2026-12-11, TechTarget: 2026-12-07 Microsoft·OpenAI·Nvidia·Notion이 Interoperable Context 워킹그룹을 만들었다는 보도 분석. MCP·Agent Skills 등 기존 표준을 채택·확장해 지식베이스·스킬·지시를 에이전트 간 이동 가능하게 하겠다는 선언이지만, 아직 명세·일정·거버넌스가 없고 에이전트 메모리·대화 이력·개인화는 이동 범위에서 빠져 있습니다. Anthropic·AWS·Databricks·Google·Snowflake·Salesforce·ServiceNow 참여 여부가 실효성을 가른다는 지적이 핵심입니다. https://www.techtarget.com/news/move-to-standardize-context-for-ai-is-significant-but-just-a-start/877046/
- 2026-12-01, AWS 공식 발표: AWS Quick이 AWS Context의 거버넌스된 컨텍스트 레이어를 소비할 수 있게 됐습니다. 관리자 설정 후 Quick 에이전트 상호작용 전체에 적용되며 사용자별 끄기도 가능합니다. 다만 제공 리전은 US East (N. Virginia), US West (Oregon), Europe (Ireland) 세 곳으로 제한됩니다. https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-in-aws-quick/

### 시사점
- 플랫폼 의미 레이어는 "출시" 단계에서 "프리뷰 경계·보안 전파·승인 게이트"를 따져야 하는 단계로 넘어갔습니다. 특히 Fabric IQ Sharing의 Korea South 제외와 Purview 미전파, Cortex Sense 피드백의 즉시 반영은 도입 검토 시 먼저 확인할 항목입니다.
- 표준화는 두 갈래로 갈립니다. 시맨틱 모델 교환은 Apache Ossie, 에이전트 컨텍스트 이동은 Interoperable Context가 맡는 모양새이나, 후자는 메모리 제외와 명세 부재로 아직 선언 단계입니다.
- Hindsight 같은 학습형 메모리는 지식그래프를 대체한다기보다, 사실·관찰·멘탈 모델을 분리해 에이전트 세션 간 맥락을 잇는 보완 층으로 보는 편이 정확합니다.

## 2026-12-13 저녁 보완

- 2026-12-13 16:13 KST, Sidharth Mittal (Medium): "Treat Your Ontology Like Code: A Governed Path from OWL to a Production Knowledge Graph". Ontology 파일이 메일로 오가고 SHACL 규칙이 문서 어딘가에 있으며 적재 스크립트를 한 사람만 아는 상태에서는, Agent가 틀린 답을 내도 어떤 Ontology 버전으로 운영 그래프가 만들어졌는지, 데이터가 검증을 통과했는지 답할 수 없다는 문제에서 출발합니다. OWL Ontology, SHACL 규칙, OWL→LPG 매핑, 그래프 데이터 자체를 코드처럼 다루는 Knowledge Layer Manager(KLM)를 GitHub 지식 저장소와 그래프 데이터베이스 사이에 두는 구현 사례입니다. 모든 Ontology 변경은 pull request로, 모든 그래프 적재는 SHACL 검증 증거를 남기고, 운영 환경은 Beta에서 검증한 것과 동일하게 맞추는 방식입니다. 개인 구현 경험을 쓴 글이라 일반화된 검증 자료로 보기는 어렵지만, 의미 자산을 문서가 아니라 버전·리뷰·릴리스·롤백이 있는 운영 자산으로 다루는 방향을 구체적으로 보여줍니다. https://medium.com/@sidharthmittal25/treat-your-ontology-like-code-a-governed-path-from-owl-to-a-production-knowledge-graph-8e886959e5e9
- 시사점: 오늘 정리한 다섯 조직 역할과 바로 맞물립니다. 전사 Knowledge Hub가 정의 승인만 맡는 게 아니라 변경 이력과 릴리스를 남기고, Data Integrity의 품질 게이트가 통과 여부를 증거로 남기며, DataWorks의 Catalog가 어떤 버전이 운영에 올라갔는지 추적할 수 있어야 한다는 쪽입니다. 조직 경계를 정한 다음 단계로 "정의 변경을 코드 변경처럼 운영하는 규칙"이 필요하다는 신호입니다.

## 2026-12-14 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, 시맨틱 레이어, semantic layer AI)과 social.search(2026-12-13 이후, 지켜볼 계정 @ilhyukahn·@bryanaiphd_·@chihuahua_ai.lab 포함)를 확인했습니다. @ilhyukahn과 @chihuahua_ai.lab에서는 새 관련 글이 검색되지 않았고, site:x.com 공개 검색에서도 X 원문은 검색되지 않았습니다. 빅테크·데이터 플랫폼(Microsoft, Google, AWS, Databricks, Snowflake, Palantir, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)도 공개 웹으로 확인했으나 2026-12-13 이후 새 공식 발표는 찾지 못했습니다. 2026-12-13자 Dell 보도는 2026-10-06 발표(Unified Semantic Layer·Enterprise Knowledge Graph, 2027년 상반기 출시 예정)의 재보도라 제외했습니다.

### Threads
- 2026-12-13 23:22 KST, 평범한 직장인이 사는 세상 (@aaron_place_h): OntologyBench 소개. 기업 데이터 에이전트가 Ontology를 만들고(construct), 쓰고(utilize), 고치는(refine) 전 과정을 평가하는 벤치마크입니다. 원 논문(2026-12-07, arXiv:2612.10226)은 기업 데이터 단위 109개에 사람이 검증한 Apache Ossie 형식 gold Ontology를 붙이고 분석 질문 311개로 평가했습니다. 핵심 결과는 둘로 갈립니다. gold Ontology를 주면 모든 solver가 원본 데이터 대비 8.2~13.2점 오르지만, 자동 구축 Ontology는 객관 점수 최대 0.59에 그치고 downstream 유의미한 개선이 없으며 물리 품질·join 정확도가 낮으면 negative transfer를 일으킵니다. 전용 구축 도구보다 범용 코딩 에이전트가 높았고, 실패 피드백으로 고쳐도 held-out 질문으로 일반화되지 않았습니다. 단, gold Ontology가 질문과 스키마를 보고 Claude 초안에서 출발해 선택적으로만 사람 검토를 받았다는 비판적 리뷰도 있어, 수치의 인과 해석에는 한계가 있습니다. https://www.threads.com/@aaron_place_h/post/Dg5FVZzEnrV / https://arxiv.org/abs/2612.10226?context=cs
- 2026-12-14 08:44 KST, 데이토 (DATO) (@ai.data.official): 오늘 2026-12-14 20:00 KST 전문가 세션 공지. 김진환(위니브 데이터 리드)이 실무 AX Ontology와 RAG 워크플로우 설계·구축 사례를 다룹니다. 스터디 신청자만 참석 가능합니다. 국내 실무 사례가 Ontology를 RAG 설계와 묶어 다루는 흐름을 보여줍니다. https://www.threads.com/@ai.data.official/post/Dg6FnyTlo0X
- 2026-12-14 07:47 KST, BryanAIstartupCommunity (@bryanaiphd_): 국내외 AI 연구 과제·조달 공고를 상태별로 정리한 보드를 공개했습니다. 본체는 공고 큐레이션이지만, 같은 데이터를 분야·공고·기관을 잇는 Knowledge Graph, 자산과 액션을 잇는 Context Graph, 공고별 현재 단계를 보여주는 State Graph 세 관점으로 나눈 점이 이전 프레임의 실제 적용 사례입니다. 링크를 직접 확인하고 출처 간 불일치를 uncertain으로 표시한 방법론도 함께 밝혔습니다. https://www.threads.com/@bryanaiphd_/post/Dg5_GW8EiCt

### 웹 자료
- 2026-12-13, StudioX AI: W3C SHACL과 SKOS 지원 발표. Ontology가 무엇이 존재하고 어떻게 연결되는지를 정한다면, SHACL은 각 레코드가 갖춰야 할 조건(예: 라우터에는 사이트가, 서비스에는 고객이 있어야 하고 상태는 합의된 목록 중 하나여야 함)을 검사하고, SKOS는 시소러스·코드 목록의 상위·하위 개념과 다국어 구조를 그대로 Agent 어휘에 싣는 역할입니다. 어제 저녁 보완의 SHACL 검증 증거 주제와 같은 방향으로, 정의와 검증을 분리하는 표준 조합이 제품 기능으로 들어오고 있습니다. 단, EINPresswire 보도자료의 신디케이션이라 독립 검증은 없습니다. https://www.ustimesgazette.com/article/959551919-studiox-ai-adds-w3c-shacl-and-skos-to-keep-ai-agent-data-true-to-the-model

### 시사점
- OntologyBench는 "의미 층이 정확도를 올린다"와 "자동 구축만으로는 그 층이 생기지 않는다"를 같은 실험에서 보여줍니다. 전사 AX 제안의 승인·검증 게이트와 Data Integrity 역할에 직접 쓸 수 있는 근거이며, 동시에 자동 생성 Ontology를 검증 없이 운영에 올리는 설계에 대한 반증입니다.
- SHACL(레코드 검증)과 SKOS(어휘 구조)처럼 Ontology 바깥의 표준이 붙기 시작했습니다. 정의(Ontology)·검증(SHACL)·어휘(SKOS)·계산(Semantic Layer)을 나눠 소유하는 그림이 더 선명해집니다.

## 2026-12-15 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, semantic layer AI)과 social.search(2026-12-14 이후)를 확인했습니다. 지켜볼 계정 중 @ilhyukahn에서 새 큐레이션이 나왔고, @bryanaiphd_·@chihuahua_ai.lab에서는 새 관련 글이 검색되지 않았습니다. site:x.com 공개 검색에서는 X 원문이 검색되지 않았습니다. 빅테크·데이터 플랫폼(Microsoft, Google, AWS, Databricks, Snowflake, Palantir, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)도 공개 웹으로 확인했으며, 아래는 이전에 보고하지 않은 자료만 골랐습니다.

### Threads
- 2026-12-15, 안일혁 (@ilhyukahn): Ontology·Knowledge Graph Threads 화제 글 Top 5 큐레이션. Graphify(코드베이스를 Knowledge Graph로 변환), OGDA(Ontology 기반 데이터 레이크 분석 Agent), Darkstar(OWL 2 RL Ontology 에디터), AI Agent 컨텍스트를 직접 관리해야 하는 이유, AI·데이터 채용공고 모음이 목록입니다. 댓글에서 Graphify는 Tree-sitter AST 파싱으로 코드·문서·PDF·SQL 스키마를 임베딩·Vector DB 없이 로컬에서 Knowledge Graph로 바꾸고, 간선을 EXTRACTED/INFERRED로 구분하며 Claude Code·Codex·Cursor 등 20개 이상 AI 코딩 도구를 지원한다고 설명됩니다. 코드 자산 자체를 의미 그래프로 만드는 개발 도구 흐름이 국내 논의에 들어온 신호입니다. https://www.threads.com/@ilhyukahn/post/Dg8fWLXH_R4
- 2026-12-15 09:17 KST, 작은상자 (@darkstar_11e): 직접 만들어 배포 중인 Ontology 에디터 Darkstar 소개와 한국어 위키 링크. 위 Top 5에도 오른 도구로, OWL 2 RL 기반이라는 점이 큐레이션에서 확인됩니다. 국내 개인 개발자가 Ontology 편집 도구를 공개 배포하는 사례입니다. https://www.threads.com/@darkstar_11e/post/Dg8uM9HjwJw / https://github.com/tsarkr/darkstar/wiki/KO-Home
- 2026-12-14~15, JaewonLee (@hyeyum_people): 응용 Ontology와 콘셉트 기반 소프트웨어 디자인을 연결하는 실험. 결제 완료와 실제 상품 할당 확인이 갈리는 사례를 Neo4j Knowledge Graph로 조회해, 근거가 없으면 Agent가 판단할 수 없다고 답하는 프로토타입(LOGIFY)을 보여줬고, 응용 Ontology가 엄밀해 정적이고 코드에 직접 적용하기 어렵다는 한계를 경량 Ontology를 정형 명세로 다루는 방식으로 풀어보려 한다고 밝혔습니다. 아직 테스트·논문 준비 단계라 효용 검증은 남아 있습니다. https://www.threads.com/@hyeyum_people/post/Dg62fVzky1W / https://www.threads.com/@hyeyum_people/post/Dg8zHw5DWXW

### 빅테크·데이터 플랫폼
- 2026-12-14 보도(2026-12-10 GA), Databricks Genie for Financial Services: Genie for Industries의 첫 제품으로, 신용 리스크·재무/자금·자금세탁방지·인수심사·투자 리서치 다섯 영역마다 패키징된 Ontology를 갖춘 Genie Context Engine을 제공합니다. 지표 정의·도메인 지식 페이지·벤치마크 질문을 기업 자체 데이터에 매핑하는 구조이며, 제조·유통·헬스케어 버전은 2027-01 예정입니다. 분석가 지적대로 패키지는 출발점일 뿐, 기업마다 다른 정의·프로세스를 자동 매핑으로 다 해결할 수 있는지는 데이터 준비도에 달렸습니다. Ontology가 플랫폼 기능에서 산업별 패키지 상품으로 이동하는 신호입니다. https://www.techtarget.com/news/databricks-launches-first-industry-specific-genie-more-to-come/877298/
- 2026-12-10 게시·2026-12-14 갱신, Modus: AWS Context(GA), Databricks Genie Ontology(GA), Snowflake Business Ontology(프리뷰)로 플랫폼 네이티브 컨텍스트 레이어가 갖춰진 뒤의 질문은 그 이해를 어디에 두고 누가 소유하느냐라고 정리합니다. 정의가 바뀐 시점을 모르면 숫자가 다 맞아도 결론이 틀리는 사례, 원본 권위·지식 소유·컨텍스트 구성의 구분, 단일 플랫폼이면 네이티브로 충분하지만 지식이 여러 시스템에 흩어지고 Agent 실행 환경이 여럿이면 독립 레이어를 검토하라는 판단 기준과 10~20개 실제 사례 테스트를 제안합니다. 단, 독립 Context Warehouse를 파는 벤더의 글이라 결론에는 이해관계가 있습니다. https://www.getmodus.com/blog/your-data-platform-now-has-a-context-layer/

### 웹 자료
- 2026-12, Fanghua (Joshua) Yu (Medium): Ontology를 Semantic Gravity Anchor로 보는 글. 같은 제조 문서를 Agent마다 Equipment/Machine/ProcessingTool처럼 다르게 추출하는 의미 불안정성을 문제로 잡고, 목표 온도·관측 온도·허용 상한을 구분하지 못하면 추출값이 다 맞아도 추론이 틀어지는 사례를 듭니다. Ontology를 정체성·의미·분류·관계·공리/제약을 정하는 의미 계약으로 보고, Foundational·Domain·Application 세 층으로 나눠 안정성과 변화를 분리하자는 제안입니다. 개인 시리즈 글이지만 제조 도메인 예시가 구체적입니다. https://medium.com/@yu-joshua/the-semantic-gravity-anchor-why-genai-needs-an-ontology-97e93ebcfddc

### 시사점
- 국내 Threads 논의가 개념 설명에서 도구로 옮겨가고 있습니다. Graphify(코드→Knowledge Graph), Darkstar(OWL 2 RL 에디터), LOGIFY(근거 없으면 판단 보류)처럼 직접 만들어 쓰는 사례가 같은 날 모였습니다.
- Databricks의 산업별 패키지 Ontology는 구축 논쟁을 다시 바꿉니다. 빈 Ontology를 만들 것인가가 아니라, 패키지 정의를 우리 정의로 어디까지 덮고 누가 승인할 것인가가 질문이 됩니다. Modus 글의 소유권 구분과 함께 보면, 전사 AX 제안의 Knowledge Hub 역할은 패키지·플랫폼 정의를 받아들이는 기준을 정하는 쪽으로 더 구체화할 수 있습니다.

## 2026-12-15 오후 보완

- 2026-12-11 프리뷰, Snowflake Composable Semantic Views: `IMPORTS` 절로 다른 Semantic View의 logical table·관계·fact·dimension·metric을 가져와 새 뷰를 만드는 기능이 공식 문서에 올라왔습니다. 공통 정의는 한 번만 작성해 여러 뷰가 재사용하고, 필요한 계산만 골라 가져올 수 있으며, 가져온 엔터티 정의와 관계 키는 하위 뷰에서 바꿀 수 없습니다. AI용 지시와 질문 분류는 기본으로 상속되지만 검증된 질의(verified queries)는 기본으로 상속되지 않고 명시적으로 켜야 합니다. 같은 날 프리뷰로 나온 caller's-rights Semantic View는 조회하는 역할의 권한으로 실행되는 방식이라, 정의를 재사용할 때 누구의 권한이 적용되는지도 함께 정해야 합니다. 단, 프리뷰 단계이고 가져온 정의는 조회 시점에 원본을 따라가는 late binding이라 원본에서 객체가 사라지면 하위 뷰 질의가 실패합니다. https://docs.snowflake.cn/en/user-guide/views-semantic/composable-semantic-views

### 시사점
- 전사 공통 정의와 도메인 정의를 나누는 일이 조직 합의에서 제품 기능으로 내려왔습니다. 예를 들어 고객·제품·달력 같은 공통 엔터티와 매출 같은 핵심 지표는 Knowledge Hub가 소유한 원본 뷰에 두고, 영업·재무 같은 도메인은 이를 가져다 쓰면서 자기 지표만 얹는 식입니다. 하위에서 원본 정의를 몰래 바꿀 수 없다는 점이 승인 게이트와 맞물립니다.
- 반대로 verified queries를 기본으로 물려주지 않는 설계는, 검증된 질의가 특정 도메인 맥락에서는 틀린 답의 근거가 될 수 있다는 판단으로 읽힙니다. 정의를 재사용하는 것과 검증 사례를 재사용하는 것은 분리해서 승인해야 합니다.
- late binding은 원본 변경이 하위 전체에 즉시 퍼진다는 뜻이라, Data Integrity의 게이트는 변경 전 영향 범위 확인(어떤 뷰가 이 정의를 가져다 쓰는가)까지 맡아야 합니다.

## 2026-12-16 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, semantic layer AI)과 social.search(2026-12-15 이후, 지켜볼 계정 @ilhyukahn·@bryanaiphd_·@chihuahua_ai.lab 포함)를 확인했습니다. @chihuahua_ai.lab에서는 새 관련 글이 검색되지 않았고, @bryanaiphd_의 2026-12-15 글은 이미 다룬 Jev의 유튜브 링크 홍보라 제외했습니다. site:x.com 공개 검색에서는 X 원문이 검색되지 않았습니다. 빅테크·데이터 플랫폼(Microsoft, Google, AWS, Databricks, Snowflake, Palantir, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)도 공개 웹으로 확인했으며, 아래는 이전에 보고하지 않은 자료만 골랐습니다.

### Threads
- 2026-12-16 07:07 KST, 안일혁 (@ilhyukahn): Ontology·Knowledge Graph Threads 화제 글 Top 5 (12/16) 큐레이션. 목록은 Palantir·Zeta Global Ontology 기반 파트너십 확대, 2027년 RAG·GraphRAG 시스템 설계 학습 계획, 주역 구조를 Ontology화해 AI에 적용한 사례, 기존 콘텐츠의 숨은 구조를 찾아 AI 활용하기, Umanitek의 Knowledge Graph 기반 AI 활용입니다. 댓글로 확인된 상세는 첫 항목뿐이라, 나머지는 제목 수준으로만 기록합니다. https://www.threads.com/@ilhyukahn/post/Dg_EG6CH9mY

### 빅테크·데이터 플랫폼
- 2026-12-15 발표, Zeta Global·Palantir: Tealium을 포함한 전략 파트너십 확대. 고객이 선택하면 Tealium의 실시간 first-party 고객 데이터를 Foundry 환경에 연결해 사람과 Agent 워크플로에 쓰고, 향후 Palantir Ontology로 구조화된 자사 데이터로 open-weight 모델을 post-training해 고객이 소유하는 모델을 만드는 기능을 계획 중이라고 밝혔습니다. Ontology의 역할이 추론 시점 grounding을 넘어, 모델 학습 데이터의 구조와 소유권까지 확장되는 신호입니다. 단, post-training은 계획 단계이며 실제 제공 시점과 조건은 발표에 없습니다. https://investors.zetaglobal.com/news/news-details/2026/Zeta-Global-and-Palantir-Expand-Strategic-Partnership-to-Include-Tealium-Advancing-Customer-Data-and-AI-Sovereignty/default.aspx
- 2026-12-15, Foundry News: 위 발표와 같은 날 공개된 Secure Trace Curation 슬라이드를 함께 읽어, Palantir가 Ontology에 쌓인 의사결정 trace를 평가와 post-training으로 이어 고객 소유 모델을 만드는 루프를 구축 중이라고 정리했습니다. 배경으로 Model Studio의 open-weight fine-tuning(2026-12-07 주, 전 enrollment), Thinking Machines Lab Tinker 연동(2026-12-10, 고객이 fine-tuned weights 소유), user-scoped Ontology MCP server(2026-12-03부터, 외부 Agent가 로그인 사용자의 Foundry 권한과 OAuth scope 안에서 객체 조회·액션 실행)를 들었습니다. 독립 매체의 해석이며 Secure Trace Curation은 아직 슬라이드 수준이라 문서와 실제 제공 범위는 확인이 필요합니다. https://foundrynews.org/posts/palantir-extends-its-own-the-model-loop-to-trace-curation-and-tealium-data

### 웹 자료
- 2026-12-15 16:39 UTC, NexusOne (Medium): Snowflake Business Ontology, Databricks Genie Ontology, Microsoft IQ가 15일 안에 잇달아 나왔지만 각 Ontology는 자기 플랫폼이 볼 수 있는 범위까지만 학습하므로, 여러 시스템에 걸친 정의는 플랫폼마다 부분 정의로 갈라진다는 주장입니다. 도입 전 테스트로 어디서 학습하는지, 누가 정의를 승인하는지, 권한이 의미를 따라가는지, export해 다른 곳에 복원할 수 있는지, 어디서 실행되는지를 제시했습니다. 자사 control plane을 파는 벤더의 글이라 결론에는 이해관계가 있고, 인용한 dbt Labs 수치와 Gartner 전망도 벤더·기관 발표 기준입니다. 다만 다섯 가지 테스트 자체는 플랫폼 Ontology 실사 체크리스트로 쓸 만합니다. https://nx1.medium.com/the-war-over-ontology-why-every-data-vendor-wants-to-define-your-business-4eed244281f8

### 시사점
- 오늘의 핵심은 Ontology의 쓰임이 두 방향으로 넓어진다는 점입니다. 하나는 Palantir처럼 Ontology로 구조화된 데이터와 의사결정 trace로 모델 자체를 post-training해 소유하는 방향이고, 다른 하나는 NexusOne 글처럼 플랫폼 Ontology의 부분 정의와 종속성을 경계하며 정의 소유권을 따지는 방향입니다.
- 전사 AX 제안에 대면, Knowledge Hub의 역할은 정의 승인에 더해 어떤 trace를 학습·평가 데이터로 승격할지, 플랫폼에 맡긴 정의와 학습 결과를 어떤 형식으로 회수할 수 있는지까지 정하는 쪽으로 구체화할 수 있습니다. 특히 export 복원 테스트는 어제 Snowflake Composable Semantic Views의 재사용 논의와 짝을 이뤄, 재사용과 이식성을 분리해 검증해야 한다는 점을 보여줍니다.

## 2026-12-16 오후 보완

오전 스캔의 확인 대상 목록에 없던 Denodo 발표를 추가로 확인했습니다.

- 2026-12-14 발표, Denodo Platform 9.6: 분산된 데이터 소스 위에 metric view, 확장된 Knowledge Graph, extensible metadata, agent skills를 얹어 업무 정의·규칙·작업 지시를 MCP로 Agent에 제공하는 구조입니다. agent skills는 Data Marketplace에 등록해 중앙에서 문서화·거버넌스하고, 외부 Agent도 MCP로 skill과 관련 업무 맥락에 접근할 수 있습니다. Apache Ossie importer로 지원되는 Semantic·metric 정의를 가져와 재사용할 수 있다고 밝혔습니다. https://www.denodo.com/en/press-release/2026-12-14/denodo-platform-96-expands-business-understanding-enterprise-ai

### 시사점
- 오늘 오전 NexusOne이 제시한 다섯 가지 테스트 중 export·복원에 대해, Ossie importer는 "정의가 플랫폼 안으로 들어올 수 있는가"의 한 방향만 확인해 줍니다. 공식 발표는 importer만 명시하므로, Denodo에서 만든 정의를 Ossie로 내보내 다른 곳에 복원할 수 있는지는 별도로 확인해야 합니다. 재사용(Snowflake Composable Semantic Views)과 이식성을 분리해 검증하자는 오전 결론과 같은 방향입니다.
- agent skills를 Marketplace에서 중앙 거버넌스한다는 점은 Knowledge Hub의 범위가 정의 승인에 그치지 않고, 작업 지시(skill)의 등록·승인·버전 관리까지 넓어질 수 있음을 보여줍니다. 다만 이는 벤더 발표 기준이며, skill 승인 워크플로와 권한 전파의 실제 동작은 문서 확인이 필요합니다.

## 2026-12-17 아침 보완

오늘 10:24 스캔 전에 미국 시간 2026-12-16 발표와 어제 Denodo 항목의 확인 결과를 먼저 정리했습니다.

- 2026-12-16 발표, Databricks Unity Ontology: Genie Ontology를 Unity Catalog 안의 Unity Ontology로 확장해 Genie뿐 아니라 다른 벤더의 Agent도 MCP·API로 같은 정의를 쓰게 하고, Ontology Manager는 GA, 핵심 데이터 모델·Domains/Pages/Snippets API·Ontology MCP는 Unity Catalog OSS로 공개한다고 밝혔습니다. Agent가 기여한 맥락은 초안으로 두고 사람이 게시 여부를 정하며, Snippets와 Metric Views는 Unity Catalog 권한을 따릅니다. https://www.databricks.com/company/newsroom/press-releases/databricks-introduces-unity-ontology-open-governed-context-every / https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai
- 이식성 표기에는 온도 차가 있습니다. 보도자료는 RDF·OWL·OKF·Apache Ossie import/export를 지원한다고 쓰지만, 공식 블로그는 같은 기능을 "(coming soon)"으로 표기합니다. 오픈소스 구현도 Unity Catalog OSS의 branch에 올린 initial implementation이라, "소유할 수 있다"는 주장과 지금 실제로 꺼내 복원할 수 있는 범위는 나눠 봐야 합니다. Turing과 만든 벤치마크의 91% 대 45%·58% 수치도 벤더 발표 기준입니다.
- Denodo 정정: 어제 오후 보완에서 공식 발표에 exporter 언급이 없다고 적었으나, Denodo 공식 What's New 페이지는 "Apache Ossie importer/exporter"로 명시해 지원되는 Semantic·metric 정의를 교환할 수 있다고 설명합니다. 들어오는 방향만 확인됐다는 어제 서술은 이 페이지 기준으로 정정합니다. 다만 어떤 정의 요소까지 왕복에서 보존되는지는 여전히 문서·실증 확인이 필요합니다. https://www.denodo.com/en/denodo-platform/whats-new

### 시사점
- 어제 NexusOne의 export·복원 테스트에 대면 두 벤더의 위치가 갈립니다. Denodo는 importer/exporter를 현재 기능으로 표기하고, Databricks는 보도자료의 소유권 주장과 블로그의 coming soon 표기가 함께 있어 시점 확인이 먼저입니다.
- 실사 질문은 "표준을 지원하는가"에서 한 단계 더 들어가야 합니다. 지금 GA인 것은 무엇이고 coming soon은 무엇인지, export한 정의를 다른 플랫폼에 복원했을 때 권한·승인 상태·출처까지 따라가는지를 각각 확인해야 합니다.

## 2026-12-17 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, semantic layer AI)과 social.search(2026-12-16 이후, 지켜볼 계정 @ilhyukahn·@bryanaiphd_·@chihuahua_ai.lab 포함)를 확인했습니다. @chihuahua_ai.lab에서는 새 관련 글이 검색되지 않았고, site:x.com 공개 검색에서도 X 원문은 검색되지 않았습니다. 빅테크·데이터 플랫폼도 공개 웹으로 확인했으며, 오늘 아침 보완에서 다룬 Databricks Unity Ontology 발표 자체는 반복하지 않고 그 이후의 검증 자료와 다른 회사 소식을 골랐습니다.

### Threads
- 2026-12-17 07:08 KST, 안일혁 (@ilhyukahn): Ontology·Knowledge Graph Threads 화제 글 Top 5 (12/17) 큐레이션. RAG·GraphRAG 엔지니어 인터뷰 준비 교재, Agent 분석을 위한 Semantic Layer와 메모리, 생물학 Ontology 확장, LLM Ontology의 한계와 AI 출력의 피상성 주장, Ontology 기반 그래프 검색으로 추론 비용 절감이 목록입니다. 원문 링크 확인을 거쳤다고 밝힌 큐레이션이나, 게시물 본문은 제목 수준이라 각 항목의 근거는 원문 확인이 필요합니다. https://www.threads.com/@ilhyukahn/post/DhBo_ken809
- 2026-12-17 07:37 KST, BryanAIstartupCommunity (@bryanaiphd_): 모델은 빌려 쓸 수 있어도 결정 구조는 빌릴 수 없다는 문제의식으로, Ontology 없는 Agent를 권한 없는 직원에 비유했습니다. 근거로 든 Palantir MCP Hub의 권한 통제와 backing dataset 없는 Ontology object type은 아래 빅테크 항목에서 따로 확인했습니다. https://www.threads.com/@bryanaiphd_/post/DhBsT_XEhOy
- 2026-12-17 08:05 KST, BryanAIstartupCommunity (@bryanaiphd_): HIV 환자의 CD4 검사에 Knowledge Graph(환자·검사·검사법), Context Graph(HIV RNA·투약·검사 품질), State Graph(접수부터 의료진 검토까지)를 결합하는 연구 구상. 수치만이 아니라 수치가 만들어진 과정까지 확인하자는 제안이며, 본인이 밝힌 대로 아직 실증 전 연구모델입니다. https://www.threads.com/@bryanaiphd_/post/DhBvgbHEq7H

### 빅테크·데이터 플랫폼
- 2026-12-15 발표, Palantir Foundry: backing datasource 없는 Ontology object type이 GA가 됐습니다. 빈 backing dataset이나 restricted view 없이 action만으로 채워지는 object type을 만들 수 있고, 기존 object type도 datasource를 제거해 전환할 수 있습니다. 대신 dataset에서 상속받던 권한을 대신할 object security policy가 필수이고 primary key도 여전히 필요합니다. Ontology가 원본 테이블의 그림자에서, action으로 상태가 쌓이는 운영 객체 쪽으로 한 걸음 더 이동한 셈입니다. 단, 확인한 출처는 Palantir 문서를 정리한 Foundry News이며 공식 문서 원문 대조는 남아 있습니다. https://foundrynews.org/posts/palantir-foundry-object-types-no-longer-need-a-backing-dataset
- 2026-12-16, Foundry News: Palantir 미국 상업 매출 148% 성장(3분기 9억 8,400만 달러) 보도와 함께, Palantir·Databricks·Snowflake가 모두 Agent를 권한과 Ontology 뒤에 두는 구조로 수렴했다고 정리했습니다. Palantir의 user-scoped Ontology MCP server는 로그인 사용자의 Foundry 권한과 OAuth scope 안에서만 외부 Agent가 객체를 읽고 action을 실행합니다. 매출 수치는 회사 실적 기준이고, 세 회사 비교는 매체의 해석입니다. https://foundrynews.org/posts/take-palantirs-u-s-commercial-revenue-rises-148-as-mcp-hub-governs-agents
- 2026-12-16, Databasin: Unity Ontology 발표 당일 Unity Catalog OSS 코드와 Databricks 문서를 감사한 글. 오픈소스 구현은 main이 아니라 prototype인 ontology branch에 있고, OWL import/export는 상용 Ontology Manager GA에서도 아직 제공되지 않으며, OntoRank와 자동 학습은 상용 쪽에 남아 있다고 지적합니다. 또 MANAGE PAGES 기본값이 전체 계정 사용자이고 외부 MCP 클라이언트가 draft Page를 쓸 수 있어, 도입 전 기본 권한부터 검토해야 한다고 봅니다. 아침 보완에서 짚은 보도자료와 블로그의 온도 차를 코드 수준에서 확인한 자료입니다. https://www.databasin.ai/news/databricks-unity-ontology-oss-audit/

### 웹 자료
- 2026-12-16 공개, IndustriAgents/OntoLab: 문서에서 Ontology와 Knowledge Graph를 만드는 오픈소스 워크스페이스. 모델이 클래스·매핑·사실을 제안하고 사람이 수락·거절·수정해야 버전으로 저장되며, 저장된 Ontology가 Knowledge Graph 추출을 안내하고 문서가 다시 Ontology 보완으로 이어지는 두 워크플로를 한 프로젝트에 둡니다. 로컬 CLI·Ollama·API 제공자를 쓸 수 있고 MIT 라이선스입니다. 공개 직후라 실제 사용 검증은 아직 없습니다. https://github.com/IndustriAgents/OntoLab

### 시사점
- 오늘 자료는 한 방향으로 모입니다. Ontology의 가치가 정의 자체보다, 누가 어떤 권한으로 객체를 읽고 action을 실행하며, Agent가 제안한 맥락을 누가 게시로 승인하는가에 있다는 점입니다. Palantir의 security policy 필수화, Databricks의 draft Page 기본 권한, OntoLab의 사람 승인 후 버전 저장이 같은 질문의 다른 답입니다.
- 전사 AX 제안에 대면 Knowledge Hub의 승인 규칙에 기본값 검토가 추가돼야 합니다. 어떤 권한이 기본으로 열려 있는지, 외부 Agent의 쓰기가 draft에 머무는지, 승인 없는 객체 생성이 가능한지를 제품별로 확인하는 항목이 실사에 필요합니다.

## 2026-12-18 아침 보완

오늘 10:24 스캔 전에, 어제 결론인 권한·승인 기본값과 바로 이어지는 자료를 먼저 정리했습니다.

- 2026-12-15 기준 제품 사실을 정리한 AWS 소속 저자의 개인 글(공식 입장 아님): AWS Context는 기본 큐레이션 정책에서 그라운딩 제안과 추적 분석 제안만 사람 검토로 돌리고, 가져오기·문서 추출·엔티티 해소 병합·직접 수정은 검토 없이 바로 게시합니다. 문서에서 유도한 Ontology만 계정 수준 초안으로 남습니다. 또 AWS Context의 verified query는 Agent가 참고하는 정의일 뿐 저장된 SQL을 그대로 실행하는 장치가 아니고, 2026-12-15 기준 AWS Context와 Bedrock KB GraphRAG는 서울 리전에 없습니다. 관리형 지표 컴파일러와 관리형 Apache Ossie 지원도 아직 비어 있는 자리로 지적합니다. https://bits-bytes-nn.github.io/insights/data-architecture/2026/12/15/aws-semantic-layer-graphrag-internals.html
- 2026-12-17, NVIDIA Technical Blog: Auto-Ontology의 네 가지 오픈 툴킷(Build·Answer·Eval·Exchange)을 정리했습니다. 스키마·키·메타데이터·질의 이력에서 Ontology 초안을 만들고 전문가가 검토·인증한 뒤 MCP·REST로 Agent에 제공하며, schema-only 기준선과 비교하는 평가 툴킷과 Apache Ossie 교환을 함께 제공합니다. BIRD-Interact 24.9%(2위), BEAVER 14.1%(1위)는 2026-12-10 기준 리더보드 제출 수치로, 절대 점수가 낮아 Ontology를 얹어도 어려운 질의의 대부분은 여전히 틀린다는 점을 함께 봐야 합니다. https://forums.developer.nvidia.com/t/ground-agents-in-business-context-with-nvidia-auto-ontology/392685/1
- 2026-12-16, Google BigQuery release notes: conversational analytics agent editor의 recommendation hub가 GA가 됐습니다. 시스템이 만든 개선 권고를 검토해 Agent 지시, knowledge source, verified query, glossary term에 적용하는 구조라, 학습 결과를 자동 반영하지 않고 권고 검토 단계로 분리한 사례입니다. https://docs.cloud.google.com/bigquery/docs/release-notes

### 시사점
- 어제 Palantir·Databricks에서 본 기본값 문제가 AWS에서는 더 직접적으로 드러납니다. 어떤 변경이 검토 없이 게시되는지, verified query가 참고 정의인지 결정적 실행인지, 서울 리전에서 실제로 쓸 수 있는지를 분리하지 않으면 같은 Ontology라는 이름 아래 전혀 다른 운영 위험을 사게 됩니다.
- NVIDIA와 Google 사례는 반대 방향의 설계입니다. 초안·권고는 기계가 만들되 인증·적용은 사람이 하고, 효과는 schema-only 기준선이나 적용 전후로 평가합니다. 전사 AX 제안의 Knowledge Hub 승인 규칙에 기본 정책 표(변경 유형별 검토 여부)와 평가 기준선을 함께 넣어야 하는 이유입니다.

## 2026-12-18 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, semantic layer AI)과 social.search(2026-12-17 이후, 지켜볼 계정 @ilhyukahn·@bryanaiphd_·@chihuahua_ai.lab 포함)를 확인했습니다. @bryanaiphd_·@chihuahua_ai.lab에서는 새 관련 글이 검색되지 않았고, site:x.com 공개 검색에서도 X 원문은 검색되지 않았습니다. 빅테크·데이터 플랫폼(Microsoft, Google, AWS, Databricks, Snowflake, Palantir, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)도 공개 웹으로 확인했으며, 오늘 아침 보완에서 다룬 AWS·NVIDIA·Google 자료는 반복하지 않았습니다. Dell Unified Semantic Layer·Enterprise Knowledge Graph의 2026-12-18 보도는 2026-10 발표(2027년 상반기 출시 예정)의 행사 재보도라 제외했습니다.

### Threads
- 2026-12-18 07:08 KST, 안일혁 (@ilhyukahn): Ontology·Knowledge Graph Threads 화제 글 Top 5 (12/18) 큐레이션. AI Agent로 개인 Knowledge Graph 자동 구축, 코딩 Agent용 마크다운 지도 Ontology Atlas, 디피니트 DARVIS 제조 Ontology AI, DNA Knowledge Graph로 작업공간 시각화, Knowledge Graph 도입 전 먼저 봐야 할 것이 목록입니다. 본문은 제목 수준이라 각 항목 근거는 원문 확인이 필요합니다. https://www.threads.com/@ilhyukahn/post/DhENznbn4A9
- 2026-12-18 07:09 KST, 안일혁 (@ilhyukahn): 디피니트 DARVIS 소개. ERP·MES 데이터와 비정형 문서를 Ontology Knowledge Graph로 구조화해 원가·공급망/재고·품질불량 세 Agent가 의사결정을 지원하고, 온프레미스 GPU·폐쇄망을 지원한다고 설명합니다. 데이터 탐색 32시간 이상에서 1.5시간 이내, 매출 효과 시뮬레이션 같은 수치는 벤더·큐레이션 기준이며 독립 검증은 없습니다. https://www.threads.com/@ilhyukahn/post/DhEN6gIny94
- 2026-12-18 08:10 KST, @restatolabs: ohi LinkML이 Neo4j Ontology 형식(OGS)의 빈 변환기를 채웠다는 글과 상세 노트. OWL·SHACL·Apache Ossie를 LinkML 중간 모델 허브로 거쳐 Neo4j 형식으로 바꾸고, 옮기지 못한 부분은 경고 목록으로 보고합니다. Ontology를 찾고 버전을 고정하는 패키지 매니저(ohi)와 변환 엔진이 한 도구라는 점, 관계 속성을 속성 그래프 모양으로 접는 규칙이 핵심입니다. 단, Neo4j OGS 자체가 2026-11-05 발표된 어린 규격이고 ohi도 작은 프로젝트라 규격 변경 추종과 Ontology별 라이선스 확인이 필요합니다. https://www.threads.com/@restatolabs/post/DhEU2tHMIIo / https://notes.restatolabs.com/ohi-linkml-2026-12-18.html

### 빅테크·데이터 플랫폼
- 2026-12-15 GA, Palantir Agent SDK·Agent Manager: TypeScript로 만든 Agent를 버전 있는 Foundry 자원으로 게시하고 Ontology 객체 조회·함수 호출·액션 실행에 연결하며, 세션을 무기한 이어가며 사람 검토 대기가 가능합니다. 같은 날 backing datasource 없는 object type GA와 2026-12-10 Workflow Lineage 업데이트(누가 무엇을 왜 볼 수 있는지 표시)도 함께 정리됐습니다. Databricks가 Ontology를 맥락 층으로 두고 실행은 Unity Gateway로 분리하는 반면, Palantir는 객체·함수·액션·보안 정책을 한 Ontology 안에 둔다는 대비가 핵심입니다. 확인 출처는 Palantir 발표를 정리한 Foundry News입니다. https://foundrynews.org/posts/palantir-makes-agent-sdk-generally-available-as-databricks-open-sources-unity
- 2026-12-17 보도, Databricks 40억 달러 조달: 2026-12-16 조달 자금을 Unity Ontology와 Genie Agent 개발에 쓰겠다고 밝혔습니다. Unity Ontology 자체는 어제 다뤘고, 오늘 새로 볼 부분은 분석가들이 보안·가격·확장성·통합과 AWS·Microsoft·Snowflake 경쟁을 리스크로 짚었다는 점입니다. https://www.techtarget.com/news/databricks-adds-4b-in-funding-to-fuel-genie-advance-ontology-layer/886205/
- 2026-12-01 Snowflake 공식 블로그에서 확인한 표준 동향: Microsoft가 2026-10 Apache Ossie(incubating) 커뮤니티에 합류했습니다. 같은 글에서 Microsoft 365 Copilot federated connector(GA)로 Teams·Copilot에서 Snowflake Cortex Agent를 MCP로 질의하고, Cortex AI Gateway의 Work IQ로 Outlook·SharePoint·OneDrive·Teams 맥락을 역할 권한 안에서 쓰는 구조도 설명합니다. 발표 자체는 12월 초라 새 소식은 아니지만, Ossie에 Microsoft까지 들어온 사실은 이식성 논의의 전제를 바꿉니다. https://www.snowflake.com/en/blog/snowflake-microsoft-ignite-2026-recap/

### 웹 자료
- 2026-12-17, MithraLens: Snowflake·Databricks·Microsoft·AWS·Google·Oracle·Palantir·ServiceNow·Salesforce 아홉 플랫폼 Ontology를 벤더 문서 기준으로 비교하고, 별도 글로 import/export 이식성만 따로 정리했습니다. 문서 기준 export가 명시된 쪽은 Oracle(표준 RDF)과 Microsoft Fabric IQ(RDF·Turtle)뿐이고, Databricks Unity Ontology와 Snowflake Business Ontology는 Ontology export가 문서에 없으며, Palantir는 SDK·API 경유만 있고 개방 형식이 없습니다. MCP로 물을 수 있는 것과 정의를 꺼내 갈 수 있는 것은 다른 성질이라는 구분, 이동 시 규칙·데이터 바인딩·버전 이력·승인 기록이 빠지기 쉽다는 지적이 실사에 바로 쓸 만합니다. 단, 자사 제품(MithralCore)을 파는 쪽의 글이라 결론에는 이해관계가 있고, Databricks 보도자료의 import/export 주장과는 어제 확인한 coming soon 표기 차이로 함께 봐야 합니다. https://mithralens.com/blog/enterprise-ontologies-compared / https://mithralens.com/blog/ontology-portability-open-standards

### 시사점
- 오늘 자료는 이식성 하나로 모입니다. MithraLens의 문서 대조, ohi LinkML의 손실 경고, Microsoft의 Ossie 합류가 모두 "정의를 만들 수 있는가"에서 "옮길 때 무엇이 빠지는지 아는가"로 질문을 옮깁니다. 변환기가 버린 목록을 경고로 주는 ohi의 태도가, 플랫폼 export 실사에서 요구해야 할 형태와 같습니다.
- Palantir와 Databricks의 대비도 선명해졌습니다. 실행까지 Ontology 안에 넣는 쪽과 맥락만 Ontology에 두고 실행을 분리하는 쪽 중 어느 구조를 택하든, Agent 세션·승인 대기·권한 표시가 제품 기능으로 들어왔으므로 전사 AX 제안의 실행 통제 항목은 이 수준을 기준으로 잡아야 합니다.

## 2026-12-19 아침 보완

어제 스캔 뒤에 나온 반론 성격의 자료 하나를 따로 적어 둡니다. 지금까지 스크랩이 벤더 발표를 따라가며 Ontology를 어떻게 만들 것인가를 모아 왔다면, 이 글은 애초에 Ontology가 필요한 경우를 좁혀 보자는 쪽입니다.

- 2026-12-18 무렵 공개·갱신이 확인된 Atlan(Context and Chaos), "The World Is Lying to You About Ontology": 2025년 이후 Ontology·Knowledge Graph·context graph 이름으로 나온 제품 39개를 각 벤더 문서 기준으로 다시 분류했더니, 형식적·타입 있는 모델로 볼 수 있는 것은 11개뿐이고 나머지는 Semantic Layer·용어집의 이름 교체(8개), 카탈로그·메타데이터 그래프(8개), AI가 추출한 그래프·메모리(12개)였다고 합니다. Databricks Genie Ontology는 클래스·공리·추론 없는 검색 저장소, Snowflake Business Ontology는 수식이 계산이 아니라 문서인 거버넌스 용어집이라는 식입니다. 또 Uber·Meta·OpenAI·Anthropic 등 59개 회사의 공개된 분석 Agent 68개(구성을 확인할 수 있는 51개) 중 형식적 Ontology 위에 만든 것은 하나도 없었고, 실제로는 테이블·컬럼 설명(20개), 거버넌스 지표(17개), 정리된 문서·스킬(15개), 과거 쿼리·예시 SQL(12개)에 기대고 있었다고 정리합니다. Ontology가 값을 하는 경우로는 데이터 모델을 처음부터 다시 짜는 경우와, 길이를 미리 알 수 없는 관계 사슬을 따라가는 multi-hop 질문(공급사 장애 파급, 인수합병을 거친 계정 롤업 같은 경우) 두 가지를 듭니다. https://atlan.com/context-and-chaos/issue/the-world-is-lying-to-you-about-ontology/

### 시사점
- 이 글의 결론을 그대로 받으면 안 되는 이유가 두 가지 있습니다. Atlan 자체가 카탈로그·컨텍스트 쪽 제품을 파는 회사라 "지표·스킬·파일로 충분하다"는 결론에 이해관계가 있고, 68개 표본은 공개된 분석 Agent 중심이라 Palantir식 객체·액션·보안 정책을 묶어 실행까지 맡는 Agent는 표본에 거의 들어 있지 않습니다. 질문에 답하는 Agent와 업무를 실행하는 Agent는 필요한 의미 구조가 다릅니다.
- 그래도 전사 AX 제안에 남길 부분은 분명합니다. Ontology를 전사에 균일하게 깔겠다는 그림 대신, 실패 사례를 먼저 모아 분류하는 순서가 필요합니다. 실제 질문 25개쯤을 돌려 실패가 지표 정의인지, 업무 규칙인지, 용어인지, 관계 사슬인지 나눠 보면, 대부분은 지표·문서·스킬로 닫히고 Ontology 투자는 관계 사슬과 실행 제약이 반복되는 도메인에 집중할 수 있습니다. 벤더 실사 질문도 두 개로 압축됩니다. 그 Ontology를 무엇으로 정의하는지(개념·타입 있는 관계·기계가 검사할 규칙이 있는지, Agent가 읽을 뿐이면 검색을 사는 것), 그리고 우리 Agent의 어떤 실패를 어떤 기준선 대비 고치는지 증거를 달라는 것입니다.

## 2026-12-19 10:24 스캔

Threads Recent 검색(온톨로지 AI, semantic layer AI)과 social.search(2026-12-18 이후, 지켜볼 계정 @ilhyukahn·@bryanaiphd_·@chihuahua_ai.lab 포함)를 확인했습니다. @chihuahua_ai.lab에서는 새 관련 글이 검색되지 않았고, site:x.com 공개 검색에서도 X 원문은 검색되지 않았습니다. 빅테크·데이터 플랫폼(Microsoft, Google, AWS, Databricks, Snowflake, Palantir, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)도 공개 웹으로 확인했으나 2026-12-18 이후 새 공식 발표는 찾지 못했고, 아래는 이전에 보고하지 않은 자료만 골랐습니다.

### Threads
- 2026-12-19 07:08 KST, 안일혁 (@ilhyukahn): Ontology·Knowledge Graph Threads 화제 글 Top 5 (12/19) 큐레이션. Graph RAG에서 그래프 DB 모델링·Cypher·Ontology로 지식을 저장하는 방법 두 건, Ontology Atlas v2.17.3의 코드베이스 맵 Markdown 저장, Microsoft GraphRAG의 엔티티·관계 추출과 커뮤니티 요약 6단계 색인, Obsidian·BFO·Neo4j로 429개 노드·583개 관계 Knowledge Graph를 구축해 Agent 연결을 준비하는 사례가 목록입니다. 본문은 제목 수준이라 각 항목 근거는 원문 확인이 필요합니다. https://www.threads.com/@ilhyukahn/post/DhGylLrn5a7
- 2026-12-19 09:45 KST, Esto Liu (@leesult): 가상 제조회사의 공정·설비 유지보전 규정 문서와 5개 설비의 시간 단위 수치 데이터를 구조화·연결해 자연어 질문에 근거 있는 답을 하는 LLM Agent 실습 강의 후기. 핵심은 강의 리뷰에서 나온 반문입니다. 시계열 수치 데이터를 이용한 Ontology 판단 AI가 기존 ML 예측모델보다 무엇이 더 좋은지 모르겠다는 지적이 현장에서 나왔다는 점으로, 오늘 아침 Atlan 반론과 같은 질문이 국내 실무 강의에서도 제기됐습니다. https://www.threads.com/@leesult/post/DhHEn9yAfL8
- 2026-12-19 01:38 KST, 평범한 직장인이 사는 세상 (@aaron_place_h): AI가 Knowledge Graph를 만들고 갱신하는 도구 동향을 Open Knowledge Graphs 뉴스레터 기준으로 7개 영역으로 나눈 정리 글 링크. 콘텐츠 지식 추출부터 Agent 장기 메모리까지를 한 지도로 보는 자료입니다. https://www.threads.com/@aaron_place_h/post/DhGM5aMEjxU
- 2026-12-18, BryanAIstartupCommunity (@bryanaiphd_): 피지컬 AI에 Ontology가 없으면 몸만 있고 뇌가 없다는 제안. 센서 입력 위에 Vector DB·Knowledge Graph·Context Graph·State Graph를 얹고, 키워드 검색이 컵을 무작위로 나열하는 반면 Ontology는 머그컵의 위치·손잡이 방향·용도·재질·상태를 장면 맥락으로 필터링해 추천한다는 예시를 듭니다. 실증이 아닌 제안 인포그래픽입니다. https://www.threads.com/@bryanaiphd_/post/DhE0cy4oE_b

### 웹 자료
- 2026-12-16경, vanmahajan.de: KumoRFM·NVIDIA Auto-Ontology·OntoBricks·Fabric IQ·GraphRAG·Foundry IQ를 관계 그래프(행=노드), 의미 그래프(개념=노드, Ontology), 텍스트 추출 그래프 세 종류로 나눠 비교한 글. Fabric IQ는 OneLake 미러링으로 Azure Databricks 데이터에 닿지만 Databricks 쪽 정의(metric views, Unity Ontology)는 넘어오지 않아 두 번째 정의 집합을 유지해야 하고, Fabric과 Databricks를 함께 쓰면 정의마다 권위 있는 집을 하나로 정해야 한다는 실무 결론이 핵심입니다. 개인 분석 글이며 일부 바인딩은 직접 테스트가 필요하다고 스스로 밝힙니다. https://vanmahajan.de/posts/2026/12/knowledge-graphs-for-agents/
- 2026-12-17, Othor AI: Semantic Layer·Ontology·비즈니스 모델은 결국 "매출"을 한 번만 정의하자는 같은 아이디어이며, 진짜 차이는 누가 그 정의를 참으로 유지하느냐라는 글. Snowflake·dbt는 사람이 SQL·모델링 프로젝트로 정의를 쓰고, Microsoft는 사람이 만든 모델에서 생성하며, Databricks는 층이 스스로 추출·갱신하는 방향이라고 대조합니다. 자사 Business Model을 파는 벤더 글이라 결론에는 이해관계가 있습니다. https://othor.ai/blog/semantic-layer-ontology-business-model
- 2026-12-17, OWOX: Apache Ossie 해설. Ossie는 실행 엔진이 아니라 Semantic Layer 정의를 YAML·JSON 파일로 교환하는 형식이며, Snowflake 가져오기는 SNOWFLAKE·ANSI_SQL 식이 없는 필드·지표를 조용히 건너뛰고, 실제 가져오기에서 unique key와 Salesforce·dbt 커스텀 확장이 빠지는 사례를 보여줍니다. 어제 ohi LinkML의 손실 경고와 같은 방향으로, Ossie 지원 여부보다 왕복에서 무엇이 조용히 빠지는지를 봐야 한다는 근거입니다. https://www.owox.com/blog/articles/apache-ossie

### 시사점
- 오늘은 새 벤더 발표보다 반문과 대조가 중심입니다. 제조 강의 현장의 "ML 예측모델보다 무엇이 더 좋은가", Othor의 "누가 정의를 참으로 유지하는가", vanmahajan의 "정의마다 권위 있는 집을 하나로"가 모두 같은 지점을 가리킵니다. Ontology의 가치는 구조 자체가 아니라, 기존 방법 대비 나아지는 실패 유형과 정의 소유·유지 책임을 특정할 때만 성립합니다.
- 이식성 논의도 한 단계 구체화됐습니다. Ossie 가져오기에서 식 없는 지표가 조용히 빠지는 것처럼, 변환 손실은 오류가 아니라 침묵으로 나타나는 경우가 많아 실사에서는 경고 목록 산출 여부를 명시적으로 요구해야 합니다.

## 2026-12-19 오후 보완

오전 스캔에서 찾지 못한 Google 공식 발표를 추가로 확인했습니다.

- 2026-12-19 공개, Google Cloud: ChatGPT Work의 Data agent용 Looker 플러그인을 발표했습니다. ChatGPT Work가 Looker Semantic Layer에 직접 연결돼, 질문이 Looker가 관리하는 MCP 서버를 거쳐 관련 Explore와 LookML dimension·measure를 확인하고, Looker가 LookML로 SQL을 컴파일해 실행하는 구조입니다. 순매출·이탈·매출총이익 같은 핵심 지표는 중앙 BI 팀이 LookML에 한 번 정의해 재사용하고, 모든 쿼리는 기존 Looker 사용자 권한·역할 필터·행 수준 접근 정책을 상속합니다. OpenAI 조직 관리자가 활성화하면 Data agent의 Business Intelligence 플러그인으로 쓸 수 있습니다. https://cloud.google.com/blog/products/business-intelligence/looker-governed-metrics-for-the-data-agent-in-chatgpt-work

### 시사점
- 오늘 아침 Atlan 반론, 즉 공개된 분석 Agent가 형식적 Ontology가 아니라 거버넌스 지표와 정리된 문서에 기대고 있다는 지적과 같은 방향의 제품 사례입니다. 외부 Agent인 ChatGPT조차 원본 테이블에 SQL 조인을 추측하는 대신, 승인된 Semantic Layer를 MCP로 빌려 쓰고 정의와 권한은 Looker 쪽에 남습니다. Agent 소유권과 정의 소유권을 분리하는 그림이 빅테크 제품으로 확인된 셈입니다.
- 전사 AX 제안에 대면 Knowledge Hub의 역할이 모든 Agent를 직접 만드는 데 있지 않다는 점이 분명해집니다. 외부 Agent가 승인된 정의와 권한 상속을 전제로 접속하는 접점을 설계하고, 어떤 정의가 어떤 Agent에 어떤 권한으로 노출되는지를 관리하는 쪽이 핵심입니다.
- 한계도 분명합니다. 벤더 발표라 정확도 수치나 실제 사용 검증은 없고, 일관성은 LookML 정의 자체가 정확하고 유지될 때만 성립합니다. 정의 유지 책임이 사라지는 것이 아니라 Semantic Layer로 모이는 구조입니다.

## 2026-12-20 아침 보완

오늘 10:24 스캔 전에, 스크랩에 없던 빅테크 실구축 사례 하나를 먼저 정리했습니다. 어제 Atlan 반론이 "형식적 Ontology가 값을 하는 경우는 길이를 미리 알 수 없는 관계 사슬을 따라가는 질문"이라고 좁혔는데, 이 사례는 그 조건에 정확히 들어가는 쪽입니다.

- 2026-10-16 공개, Netflix Technology Blog, "Ontology-Driven Observability": 홈 화면 렌더링이 1.5초 느려진 회귀의 원인 조사에 약 4시간이 걸렸고, 대부분은 어려운 계산이 아니라 각 시스템이 이미 알던 관계를 사람이 다시 잇는 시간이었다고 합니다. Atlas(텔레메트리), Radar(알림), incident.io, PagerDuty, Spinnaker가 같은 대상을 application·service·cluster로 다르게 부르고 이름 규칙도 달라, 매핑을 머릿속에 든 사람이 병목이 됐습니다. 해법으로 RDF·OWL·SHACL·SPARQL W3C 스택 위에 Observability Ontology를 만들고, 자체 RDF 그래프 DB QuipuDB에 Knowledge Graph로 저장했습니다. https://medium.com/@netflixtechblog/ontology-driven-observability-building-an-end-to-end-knowledge-graph-at-netflix-scale-421392cf5adf
- 운영 규칙이 구체적입니다. 범용 Service 타입을 거부하고 모든 애플리케이션을 약 49,000개 항목의 소프트웨어 카탈로그로 검증한 뒤에만 엔티티를 만들며, 검증 안 된 문자열은 엔티티가 되지 못합니다. LLM 요약·퍼지 매칭 같은 비결정적 도구는 타입 시스템으로 출력 공간을 좁혀 결정적 triple만 내게 하고, 상관 엔진은 13개 신호 유형에서 인과·상관 사슬을 찾되 신뢰도 0.6 미만은 버리고 근거 기록과 함께 가설로만 저장합니다. 그 위에 AutoRCA 전문 Agent들이 Ontology를 공용 인터페이스로 삼아 findings를 triple로 주고받습니다.
- 한계도 스스로 밝힙니다. 초기 단계라 순위 매긴 가설이 틀릴 때가 있고, 그래서 가설마다 근거를 붙입니다. Ontology가 흡수한 것은 맥락 조립에 쓰던 1~2시간이지 판단과 수정 자체가 아닙니다. 향후 계획인 Upper(Unified Data Architecture의 도메인 모델링 언어) 통합도 아직 PoC 단계입니다.

### 시사점
- 어제 두 자료와 나란히 놓으면 경계가 선명해집니다. 지표 질문은 Looker처럼 승인된 Semantic Layer를 MCP로 빌려 쓰는 것으로 충분하고(Atlan 표본의 분석 Agent도 그랬습니다), 형식적 Ontology 투자는 Netflix처럼 원인이 몇 홉 downstream에 있는지 모르는 관계 사슬 질문, 즉 장애 파급·영향 범위·소유 관계 추적에서 값을 합니다. 전사 AX 제안에서도 Ontology 범위를 이 실패 유형으로 좁혀 잡는 근거가 됩니다.
- 정의 소유권 논의도 같은 답으로 모입니다. Netflix의 원칙 목록은 "엔티티 종류마다 권위 있는 카탈로그 하나로 정체성부터", "Ontology를 코드처럼 버전·리뷰·테스트하고 변경은 PR로", "Agent는 제안하고 사람은 승인"입니다. 어제 Looker 순매출 사례에서 정리한 의미 합의→구현→검증→리뷰→배포 순서와 같은 구조라, Semantic Layer든 Ontology든 병목은 생성이 아니라 정체성 확정과 승인 증거라는 점이 빅테크 실구축에서도 확인됩니다.

## 2026-12-20 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, semantic layer AI)과 social.search(2026-12-19 이후, 지켜볼 계정 @ilhyukahn·@bryanaiphd_·@chihuahua_ai.lab)를 확인했습니다. social.search에서는 지켜볼 계정의 새 글이 잡히지 않았지만, threads-cli에서는 @ilhyukahn의 오늘자 큐레이션이 확인됐습니다. @bryanaiphd_·@chihuahua_ai.lab의 새 관련 글은 확인되지 않았습니다. site:x.com 공개 검색에서는 X 원문이 검색되지 않았습니다. 빅테크·데이터 플랫폼(Microsoft, Google, AWS, Databricks, Snowflake, Palantir, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)도 공개 웹으로 확인했으나 2026-12-19 이후 새 공식 발표는 찾지 못했고, 아래는 이전에 보고하지 않은 자료만 골랐습니다. 오늘 아침 보완의 Netflix 사례는 반복하지 않았습니다.

### Threads
- 2026-12-20 07:08 KST, 안일혁 (@ilhyukahn): Ontology·Knowledge Graph Threads 화제 글 Top 5 (12/20) 큐레이션. B2B 세일즈에서 Ontology·context graph라는 말보다 팀의 암묵지를 인코딩한다는 표현이 구매자에게 통했다는 사례, 대규모 데이터 분석에 Ontology를 쓰는 NVIDIA·Databricks 언급, 건강 설계 5계층 제안, RAG Ontology 효과 체감, 바이브코딩으로 지식그래프를 구축하는 교육이 목록입니다. 댓글로 확인된 상세는 첫 두 항목뿐이라 나머지는 제목 수준으로만 기록합니다. 용어 자체보다 구매자가 이해하는 문제 언어로 바꿔야 한다는 첫 항목이, 내부 보고에서도 Ontology를 기술 명칭이 아니라 위임·판단 문제로 풀어야 한다는 신호입니다. https://www.threads.com/@ilhyukahn/post/DhJXX1lnyO3
- 2026-12-20 09:30 KST, 신성철 (@holylucidwater): Zep의 이중 시간축(bitemporal) 지식그래프 설명. 사실마다 세상에서 참이 된 시각·참이 아니게 된 시각·시스템이 기록한 시각·만료시킨 시각 네 가지를 붙여, "그날 실제로 어디에 살았는가"와 "그날 시스템은 어디에 산다고 믿었는가"를 가릅니다. 바뀐 사실을 지우지 않고 종료 시각을 붙이는 방식입니다. LongMemEval 수치는 전체 문맥보다 높았지만 이중 시간축 덕분인지를 가르는 실험은 없다고 스스로 밝힙니다. 정의 변경 이력과 당시 판단 근거를 함께 남겨야 하는 Knowledge Hub 운영에 직접 닿는 설계입니다. https://www.threads.com/@holylucidwater/post/DhJnpjuE4p2
- 2026-12-20 08:53 KST, doctorx (@illustrator_doctorx): 은행 대상 아키텍처에서 AI 위임 범위, 멱등키, 보안 게이트웨이를 어느 계층에 둘지가 고민의 중심이 됐고, Agentic 설계와 Ontology 설계에 집중하던 흐름에서 위임 범위와 방법 설계로 무게가 실린다는 실무 관찰입니다. 댓글 한 건의 개인 경험이라 일반화는 어렵지만, 아래 Palantir Automate의 실행 주체 문제와 같은 방향입니다. https://www.threads.com/@illustrator_doctorx/post/DhJjZnVE_Gw

### 빅테크·데이터 플랫폼
- 2026-12-19 실행, Balise Research: AWS Context를 Paper Trail v2.1(실제 기업 문서 9,832건, 150개 과제, 같은 모델·같은 하네스)로 측정한 결과입니다. 단일 문서 조회 98/100, 조항 읽기 94/100으로 오답이 없었고 Bedrock Knowledge Base(22.3)보다 전체 39.7로 앞섰지만, 전체 코퍼스를 세는 과제에서는 -30/100으로 무너져 원본 S3를 그대로 훑는 방식(77.3)보다도 낮았습니다. 유도된 Ontology 자체는 72개 클래스·127개 객체 속성으로 잘 만들어졌으나, 추출 결과가 타입 있는 문서 테이블이 아니라 청크 위 엔터티 언급 그래프라 결정적 필터·집계와 완전성 보장이 없고, 부분 회수가 자신 있는 오답으로 바뀐다는 진단입니다. 구조화 컨텍스트 레이어(93~96.7)와의 비교 행은 그쪽 벤더 제품이라 이해관계를 감안해야 하고, 각 행은 단일 실행입니다. 그래도 Ontology가 있어도 집계·완전성 질문은 별도 결정적 질의 경로가 필요하다는 점을 수치로 보여줍니다. https://baliseresearch.com/blog/aws-context-vs-bedrock-kb-s3-context-layer/
- 2026-12-19, Foundry News: Palantir Foundry Automate의 실행 주체 정리. 조건 평가와 action·Logic·function 효과는 모두 자동화 owner의 권한으로 실행되고, Ontology 편집 이력과 감사 로그에도 owner가 남으며, 알림만 수신자 각자의 권한을 따릅니다. owner는 고정값이 아니라 편집·저장 과정에서 바뀔 수 있고, 제3자 애플리케이션이 소유하면 서비스 사용자가 실행 주체가 됩니다. Palantir 문서를 정리한 독립 매체 글이라 공식 문서 원문 대조는 남아 있지만, Agent·자동화를 Ontology에 붙일 때 "누구의 권한으로 실행되고 누구 이름으로 기록되는가"를 설정 항목으로 봐야 한다는 점을 구체화합니다. https://foundrynews.org/posts/palantirs-foundry-automate-runs-actions-as-the-owner-notifications-as-each
- 2026-12-18, Latent Space (Richard MacManus): Databricks Unity Ontology 오픈소스를 context layer 경쟁으로 정리한 글. 조직 지식을 자동 학습하고 OntoRank로 권위를 매기는 구조를 검색엔진의 순위 매김에 비유했고, Genie를 넘어 다른 벤더 Agent도 MCP로 같은 정의를 쓰게 하려는 이름 변경의 이유를 짚었습니다. 발표 자체는 2026-12-17 아침 보완에서 다뤘고, 이 글은 새 사실보다 해석이 중심입니다. https://latent.space/p/databricks-unity-ontology/ (Threads @suresh4rl 경유 https://www.threads.com/@suresh4rl/post/DhJrSE5Eblu)

### 웹 자료
- 2026-12-18, McKinsey: Semantic Layer를 catalog·metric views·implied context·Ontology와 Knowledge Graph 네 접근의 조합으로 보고, 각각의 소유자를 나눈 글입니다. catalog는 데이터 거버넌스 리더, metric views는 analytics 리더, implied context는 플랫폼 팀이 추론하되 비즈니스 소유자가 받아들여야 자기 것이 되고, Ontology는 비즈니스가 소유하고 데이터 조직이 Knowledge Graph를 구현합니다. 자율 Agent일수록 Ontology의 권위 있는 가드레일이 필요하고, Semantic Layer는 무엇을 의미하는지를 정할 뿐 무엇을 할지는 agentic harness가 정한다는 경계, 공통 정의는 중앙 인증하고 충돌은 비즈니스·기술 리더 협의체와 스폰서 에스컬레이션으로 푸는 운영 모델, 여섯 달 방치하면 Agent가 기대대로 동작하지 않으니 상시 예산과 소유자를 두라는 제안이 핵심입니다. 컨설팅 회사의 프레임이라 자사 조사 수치와 사례는 그 기준으로 봐야 합니다. https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/tech-forward/how-to-build-business-meaning-so-ai-agents-act

### 시사점
- 오늘 자료는 "의미를 어떻게 만들 것인가"에서 "만든 의미로 무엇을 세고, 누구 권한으로 실행하며, 당시 무엇을 믿었는지 어떻게 남길 것인가"로 질문이 옮겨갑니다. AWS Context 벤치마크는 Ontology가 있어도 집계·완전성 질문에는 결정적 질의 경로가 따로 필요함을, Palantir Automate는 실행 주체와 감사 기록의 이름이 설정값임을, Zep의 이중 시간축은 사실의 유효 기간과 시스템이 믿은 기간을 분리해 남기는 방식을 보여줍니다.
- McKinsey의 소유자 구분은 전사 AX 제안의 다섯 조직 역할과 대조할 만합니다. 특히 implied context는 플랫폼이 만들되 비즈니스 소유자가 받아들이기 전에는 누구의 것도 아니라는 문장과, Ontology 소유는 비즈니스·구현은 데이터 조직이라는 분리가 Knowledge Hub와 도메인 조직의 경계를 정할 때 쓸 수 있는 기준입니다.

## 2026-12-20 저녁 보완

오전 스캔 뒤에 나온 글로, 오늘 자료들을 한 번에 가르는 기준이 있어 덧붙입니다. Nimrod Fisher가 12월 20일에 벤더 공식 페이지를 다시 확인해 쓴 글입니다. https://nimrodfisher.com/content/ontology-vs-semantic-layer-vs-context-layer-ai-agents

핵심은 제품 이름이 아니라 실패 유형으로 층을 나누는 것입니다. 순매출 숫자가 세션마다 달라지면 계산식이 고정되지 않은 것이니 Semantic Layer의 일이고, 계산식은 맞는데 환불 제외 규칙을 놓쳐 행이 틀리면 규칙·인증 소스·소유자를 지표 옆에 붙이는 context layer의 일이며, billing은 Customer라 부르고 warehouse는 Account라 불러 같은 대상이 두 답으로 갈리면 Ontology의 일입니다. Agent의 쓰기도 층마다 다릅니다. Semantic Layer에서는 새 계산식을 만들면 안 되고, context에서는 교정이 리뷰된 규칙이 되며, Ontology에서는 피드백이나 draft Page를 남기고 steward가 발행합니다.

도입 시점도 같은 기준으로 잡습니다. 한 팀이 정의를 쥐고 Agent가 하나면 git의 지표·맥락 파일로 충분하고, 두 도구가 같은 숫자를 내야 할 때 Semantic Layer를, 여러 Agent가 승인된 의미를 공유해야 하고 한 채팅의 교정이 다른 Agent에 닿지 않을 때 플랫폼 Ontology를 검토하라는 순서입니다. 개인 실무 경험에 기댄 글이고 벤더 기능 서술은 공식 페이지 대조가 전제라, 제품 평가가 아니라 분류 기준으로 읽는 편이 맞습니다.

오늘 자료와 겹쳐 보면 진단 순서가 됩니다. AWS Context 벤치마크의 집계 붕괴는 Ontology를 더 쌓을 문제가 아니라 결정적 계산 경로가 없다는 신호이고, Netflix 사례의 이름·정체성 혼선은 Ontology가 값을 하는 실패이며, McKinsey의 소유자 구분은 각 층에서 누가 교정을 발행할 수 있는지를 정하는 문제입니다. 보고에서 "Ontology가 필요한가"를 묻기 전에 "지금 틀리는 방식이 계산인가, 규칙인가, 정체성인가"를 먼저 가르면 투자 범위가 좁혀집니다.

## 2026-12-21 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, semantic layer AI)과 social.search(2026-12-20 이후, 지켜볼 계정 @ilhyukahn·@bryanaiphd_·@chihuahua_ai.lab 포함)를 확인했습니다. @ilhyukahn·@chihuahua_ai.lab의 새 관련 글은 검색되지 않았고, site:x.com 공개 검색에서도 X 원문은 검색되지 않았습니다. 빅테크·데이터 플랫폼(Microsoft, Google, AWS, Databricks, Snowflake, Palantir, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)도 공개 웹으로 확인했으며, 2026-12-20 이후 새 공식 발표는 찾지 못해 지난주에 놓친 공식 글과 실구축 사례를 함께 골랐습니다.

### Threads
- 2026-12-21 07:38 KST, BryanAIstartupCommunity (@bryanaiphd_): Ontology 없는 Agent를 권한 없는 직원에 비유하며, 모델을 바꿔도 결정 기록과 권한이 남지 않으면 회사 자산이 되지 않는다는 문제의식을 Palantir Agent SDK·backing datasource 없는 object type, Databricks Unity Ontology 발표와 연결했습니다. 새 사실보다 국내 논의의 초점이 의미 정의에서 권한 그래프와 결정 기록으로 옮겨간 신호로 기록합니다. https://www.threads.com/@bryanaiphd_/post/DhL_ouyklS9

### 빅테크·데이터 플랫폼
- 2026-12-15, Microsoft Fabric 공식 블로그: 하나의 거버넌스된 Power BI semantic model을 Microsoft 365 Copilot, Fabric data agent, Copilot in Power BI, Fabric IQ MCP server 네 진입점이 공유하는 구조입니다. Fabric IQ MCP는 자연어 답변 Agent가 아니라 로그인 사용자 권한으로 메타데이터 조회와 DAX 실행을 여는 읽기 전용 도구 층이며, 호출 Agent가 질의 구성과 설명을 맡습니다. 진입점마다 정의를 다시 만들지 않는 대신, 모호한 measure·이름·문서화되지 않은 규칙이 AI 답변으로 그대로 드러나므로 모델 품질과 소유자 테스트가 선행 조건이라는 점을 분명히 합니다. https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/One-semantic-model-four-ways-to-ask-Bringing-governed-Power-BI/ba-p/5425752
- 2026-12-18, Snowflake 공식 엔지니어링 블로그: 테이블 형식보다 카탈로그 control plane(권한·행/열 정책·자격 증명·커밋·이름·lineage)의 종속성이 더 위험하다는 주장과 함께, Horizon Catalog가 Apache Ossie로 Semantic View를 import/export하고 OpenLineage와 MCP 도구 노출을 붙이는 구조를 설명합니다. Ossie 교환과 Horizon Context 등은 작성 시점 public preview였습니다. Databricks Unity Catalog OSS와의 비교는 Snowflake의 경쟁사 평가이므로 그 기준으로 봐야 하지만, 실사 질문을 파일 형식이 아니라 권한·정책·lineage가 함께 이동하는지로 넓히는 근거입니다. https://www.snowflake.com/en/blog/engineering/built-in-the-open-iceberg-catalog/
- 2026-12-20경, Foundry News: Palantir·Databricks·Snowflake의 MCP 통제를 벤더 문서로 대조했습니다. Palantir는 사용자 Foundry 권한과 OAuth scope에 더해 PII marking을 허용 목록에서 빼 Agent를 사람보다 좁게 묶을 수 있고, Databricks는 등록된 MCP의 모든 도구가 기본 노출돼 관리자가 골라야 하며 승인 정책은 Beta, Snowflake는 도구별 권한과 역할 기반 접근을 씁니다. 독립 매체의 해석이지만, 기본 노출 범위와 사람 승인 단계의 성숙도를 제품별로 따로 확인해야 한다는 지난주 결론을 구체화합니다. https://foundrynews.org/posts/palantirs-agent-controls-carry-foundry-permissions-from-data-to-action

### 실구축·연구
- 2026-12-19, Starbucks China 데이터·AI 팀: 8,000개 이상 매장의 자연어 분석 Agent Starling 사례입니다. Semantic Layer를 다섯 종류 지식 자산으로 나누고, 답변 근거를 표준 근거·통제된 파생·미확인 정의 세 상태로 표시하며, MCP 도구 연결이 데이터 권한을 자동으로 주지 않는다고 분리했습니다. 지표 라이브러리는 99개에서 22개 도메인 268개로 자랐고, 피드백은 자동 사실화가 아니라 개인 습관·예외·기업 정의 변경을 가려 지식 책임자가 승인하는 구조입니다. 형식적 Ontology 없이도 Semantic Layer와 harness로 어디까지 가는지를 보여주는 운영 사례입니다. https://news.qq.com/rain/a/20261219A079R800
- 2026-12-14, Tencent WeData·Wuhan University·Peking University, Subtext (arXiv:2612.21432): 테이블·컬럼 보강 메타데이터, 값 프로파일, lineage 네 층 지식 베이스를 18개월 운영해 870만 테이블을 보강한 보고입니다. 과거 ad hoc SQL에서 비즈니스 의미를 합성하고, 증거 범주가 바뀔 때만 선택적으로 다시 계산합니다. 실행 정확도 평균 상대 개선 60.58%(내부 WeSQL)·52.08%(Spider 2.0 Lite)는 저자 보고이며 내부 벤치마크는 공개되지 않았습니다. Ontology보다 단계별 의사결정에 필요한 지식만 짧게 주는 설계가 핵심입니다. https://arxiv.org/abs/2612.21432
- 2026-12-13, Alibaba QwenPaw-Data 2.0 (arXiv:2612.20375): Ontology 기반 DataBridge가 비즈니스 개념·계산 정의를 물리 데이터와 사용자 맥락에 잇고, Skill-Hub·Host·Self-Judge와 범위 제한된 사람 검토·버전 릴리스를 거치는 자기개선 루프를 분리한 구조입니다. 벤치마크 수치는 저자 보고의 v1 논문이며 동료 검토 여부는 표시되지 않았습니다. 경험 재사용을 자동 학습이 아니라 평가·검토·릴리스로 거버넌스하는 점이 볼 부분입니다. https://arxiv.org/abs/2612.20375
- 2026-12-18, Guandata DecideX 릴리스 노트: 네이티브 비즈니스 Ontology의 import/export·대화 초안·버전 이력, Ontology 규칙·함수·분석 체인, 지식 거버넌스와 Agent/Skill 버전 관리(diff·복원·고정 버전)를 한 릴리스에 묶었습니다. 중국 BI 벤더의 제품 문서 기준이며 독립 검증은 없지만, Ontology·지식·Skill을 같은 버전 운영으로 다루는 방향이 미국 빅테크 밖에서도 확인됩니다. https://docs.guandata.com/product/decidex/decidex-release-notes

### 웹 자료
- 2026-12-20, AWS 소속 저자의 개인 글(공식 입장 아님), AI-Ready Data 파트 3: LLM이 문서에서 뽑은 Knowledge Graph의 세 결함으로 스키마 폭발, 그래프 단절, 정답 엔티티 약 3분의 1 누락을 연구 근거와 함께 정리하고, 마스터 ID 연결·사실 단위 provenance·이중 시간 버전 관리를 운영 장치로 제시합니다. Bedrock KB GraphRAG는 추출 스키마 고정·사람 승인 관문 부재·서울 리전 미지원을 제약으로 짚습니다. 토큰 예산과 판정자 편향을 맞추면 벡터 RAG와의 격차가 줄어든다는 점까지 포함해, GraphRAG 도입 전 실패 유형을 가르는 자료입니다. https://bits-bytes-nn.github.io/insights/data-architecture/2026/12/20/knowledge-graph-and-graphrag-complete-guide.html
- 2026-12-17, thearchitect.page: Ontology·Knowledge Graph·Semantic Layer의 정의를 공리 유무로 가르고, 2026-12-17 기준 W3C 표준 상태를 확인한 글입니다. RDF 1.2·SPARQL 1.2·SHACL 1.2는 아직 Recommendation이 아니며, SHACL 1.2 초안에는 Agent에게 보낼 텍스트 지시를 담는 sh:agentInstruction까지 들어갔습니다. OWL 추론은 데이터를 검사하지 않고 검사는 SHACL의 일이라는 구분, LPG에 Ontology를 얹는 세 방식의 한계가 실무 판단에 쓸 만합니다. 인용 수치는 원 논문 저자 기준이며 재현하지 않았다고 밝힙니다. https://www.thearchitect.page/_posts/2026-12-17-ontologies-knowledge-graphs-ai/
- 2026-12-20 마감, DataAgentX Data Agent Weekly(12/13–19): 위 Starbucks·Tencent·Alibaba·Guandata·Microsoft·Snowflake 항목을 찾는 데 쓴 주간 정리입니다. 18개 항목을 원 출처 링크와 함께 검증했다고 밝히며, 수치 대부분이 벤더·저자 보고라는 한계도 함께 적습니다. https://dataagentx.pages.dev/en/news/20261220-data-agent-weekly-2026-12-19/

### 시사점
- 오늘 자료는 미국 빅테크 발표의 반복이 아니라, 같은 구조가 다른 곳에서 운영으로 확인되는 쪽입니다. Starbucks의 근거 상태 표시, Tencent의 단계별 지식 공급, Alibaba의 검토 거치는 자기개선이 모두 "정의가 있는가"보다 "어떤 근거 상태로, 누구 승인으로, 어느 단계에 주는가"를 설계합니다.
- Microsoft와 Snowflake 글은 진입점과 카탈로그가 늘수록 정의 한 벌을 공유하는 일이 중요해진다는 점을 보여줍니다. 반대로 Foundry News 대조는 MCP 기본 노출과 승인 정책 성숙도가 벤더마다 달라, 공유 구조를 택해도 통제 기본값은 따로 실사해야 함을 보여줍니다.

## 2026-12-22 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, 시맨틱 레이어, semantic layer AI)과 social.search(2026-12-21 이후)를 확인했습니다. @bryanaiphd_·@chihuahua_ai.lab의 새 관련 글은 검색되지 않았고, site:x.com 공개 검색에서도 X 원문은 검색되지 않았습니다. 빅테크·데이터 플랫폼(Microsoft, Google, AWS, Databricks, Snowflake, Palantir, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)도 공개 웹으로 확인했으나 2026-12-21 이후 새 공식 발표는 찾지 못했습니다.

### Threads
- 2026-12-22 07:08 KST, 안일혁 (@ilhyukahn): Ontology·Knowledge Graph Threads 화제 글 Top 5 (12/22). 버전 관리형 트레이딩 전략 메모리, 코딩 에이전트용 그래프 메모리 플러그인, 리서치 청킹 시 관계 설계, 에이전트 문제 로그와 로컬 패치, Obsidian 기록의 지식그래프 변환이 목록입니다. 댓글로 확인된 상세는 앞 두 항목뿐입니다. https://www.threads.com/@ilhyukahn/post/DhOhB7pHyjn
- 위 두 번째 항목의 원자료, 2026-12-07, Tomaz Bratanic (Towards Data Science): Claude Code용 relate-coding-memory. 세션 기록을 그대로 쌓지 않고 결정·사실·함정·규약만 골라, 파일·명령어·대체된 이전 지식에 연결한 그래프로 저장합니다. 파일 편집이나 실패한 명령 복구 뒤에만 작은 모델이 추출하고 기존 항목과 대조해 오래된 항목을 퇴역시키는 구조입니다. 작성자 본인의 실험이며 독립 검증은 없습니다. https://towardsdatascience.com/graph-memory-for-coding-agents-explained-with-a-claude-code-plugin/

### 웹 자료
- 2026-12-21, Nikos Broikos: Ontology를 객체·링크·액션 세 부분으로 보고, Agent는 원본 테이블이나 자유 SQL이 아니라 타입·검증·권한이 붙은 액션으로만 바꿔야 한다는 글입니다. Palantir는 액션 자체에 제출 조건과 로그를 두고, Microsoft Fabric IQ(프리뷰)는 Ontology MCP가 읽기 전용이며 실행은 사람이 승인한 뒤 생성자 권한으로 이뤄지는 구조라고 대조합니다. 중요한 한계도 분명히 밝힙니다. 액션 경유가 실제로 더 안전한지를 직접 비교한 공개 연구는 아직 없고, 근거는 prompt injection 방어 연구에서 온 설계 논증 수준입니다. https://www.broikos.gr/blog/ontology-for-ai-agents
- 2026-12-21 갱신, NexusOne: Agent가 읽는 Semantic Layer를 고르는 여섯 기준(시스템을 옮기지 않고 닿는가, 하나의 신원·정책으로 거버넌스되는가, lineage가 붙는가, Agent가 쓸 수 있는 업무 정의가 있는가, 개방 형식으로 주고받는가, 우리 환경에서 도는가)과 아홉 제품 대조입니다. 같은 MCP라도 Snowflake는 호출 역할 권한, Databricks workspace endpoint는 Unity Gateway 추적 밖, Atlan API key는 공유 신원처럼 거버넌스가 갈린다는 지적이 실사에 쓸 만합니다. 단, 자사 control plane을 파는 벤더 글이라 순위 결론에는 이해관계가 있고, 각 칸은 벤더 문서 확인 기준입니다. https://www.nx1.io/blog/best-semantic-layer-for-ai-agents
- 2026-12-21, 한국경제TV: 미소정보기술이 Agentic AI Connect 2026에서 장관상을 받았고, 멀티모달 플랫폼 SmartBIG에 문서 지식을 근거 추적 가능한 지식그래프로 바꾸는 Ontology 기술을 담았다는 보도입니다. 국내 벤더가 Ontology를 플랫폼 핵심 기술로 내세우는 신호이나, 수상 보도라 구축 방식과 효과의 독립 검증은 없습니다. https://www.wowtv.co.kr/NewsCenter/News/Read?articleId=A202612210037

### 시사점
- 오늘은 새 벤더 발표보다 실행 경계와 증거 수준을 따지는 자료가 중심입니다. Broikos 글은 액션 경유 설계를 지지하면서도 직접 비교 연구가 없음을 밝히고, NexusOne 대조는 MCP 연결 자체가 아니라 호출 신원과 추적 범위를 확인해야 함을 보여줍니다.
- Threads 쪽은 그래프 메모리가 코딩 에이전트 플러그인 형태로 구체화되는 흐름입니다. 무엇을 저장할지보다, 어떤 파일·명령어에 묶이고 언제 퇴역하는지를 그래프로 관리한다는 점이 전사 Knowledge Hub의 정의 수명 관리와 같은 질문입니다.

## 2026-12-22 저녁 보완

오전 스캔 뒤에 확인한 글로, 12월 20일 OKF·LLM Wiki 논의와 오늘 오전 액션 경계 논의가 한 그림에서 만나는 지점이 있어 덧붙입니다.

- 2026-12-21 공개(원문은 2026-10 D ONE 관점 글), Philipp Warmer·Grant Kalil, "Building an AI-Native Data Platform": Semantic Layer는 용어의 뜻을, Ontology는 업무 객체와 관계를 맡고 둘이 Knowledge Graph에서 만난다는 구도입니다. 눈여겨볼 부분은 세 가지입니다. 첫째, Semantic Layer를 시작할 자리로 데이터 계약·코드·테이블 설명과 함께 Google OKF와 Karpathy LLM Wiki를 명시해, 파일 기반 지식층이 컨설팅 관점 글에서도 정식 경로로 다뤄집니다. 둘째, Ontology 링크의 일을 실행(한도 안 승인), 탐지(중복 청구 표시), 추적(계약 변경이 닿는 열린 건 찾기)으로 나누고, 쓰기는 정책 관문을 거친 governed write-back으로만 플랫폼에 되돌립니다. 셋째, 정의는 버전 관리 안에서 기계가 초안을 쓰고 사람이 검토한 뒤에야 그래프에 들어가며, 출처·작성자·검토자가 정의마다 남습니다. 잘 만든 Data Vault의 hub와 link가 이미 업무 객체와 관계를 담고 있어 Ontology 출발점으로 재사용할 수 있다는 점도 실무적입니다. https://medium.com/d-one/building-an-ai-native-data-platform-ffadd87293dd

### 시사점
- 오늘 오전 Broikos의 액션 경계, NexusOne의 호출 신원·추적 기준과 나란히 놓으면 쓰기 경로의 그림이 완성됩니다. Agent가 바꾸는 것은 원본 테이블이 아니라 정책 관문을 지난 write-back이고, 그 기록이 다시 지식층으로 돌아와 다음 판단의 근거가 됩니다. 전사 AX 제안의 실행 통제는 읽기 권한만이 아니라 이 되돌아오는 기록까지 포함해야 합니다.
- 한계는 분명합니다. 데이터 플랫폼 컨설팅 회사의 관점 글이고, 인용된 Knowledge Graph 벤치마크(54% 대 16%)는 2023년 Sequeda 등의 오래된 수치라 현재 모델·제품 비교로 읽으면 안 됩니다. 또 상시 Agent가 정의를 보강하고 중앙 팀이 전부 검토하는 구조는, 어제 Netflix 노트에서 본 승인 피로가 그대로 재현될 수 있는 자리입니다. 검토를 전부 거치는 대신 위험 등급별로 나누는 규칙이 없으면 이 그림은 규모에서 무너집니다.

## 2026-12-23 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, 시맨틱 레이어, semantic layer AI)과 social.search(2026-12-22 이후, 지켜볼 계정 @ilhyukahn·@bryanaiphd_·@chihuahua_ai.lab 포함)를 확인했습니다. @ilhyukahn·@chihuahua_ai.lab의 새 관련 글은 검색되지 않았고, site:x.com 공개 검색에서도 X 원문은 검색되지 않았습니다. 빅테크·데이터 플랫폼(Microsoft, Google, AWS, Databricks, Snowflake, Palantir, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)도 공개 웹으로 확인했으나 2026-12-22 이후 새 공식 발표는 찾지 못했습니다.

### Threads
- 2026-12-23 07:51 KST, BryanAIstartupCommunity (@bryanaiphd_): 국내 AI 조달이 모델이 아니라 결정 구조를 사는 방향으로 옮겨간다는 인포그래픽입니다. 데이터안심활용 조달, Palantir와 Thinking Machines Lab의 고객 소유 모델, 의료·건설의 보안·성능 기준을 한 줄로 묶고, 발주처에서 과제·데이터·권한·결정 기록을 거쳐 고객 소유 모델로 이어지는 Knowledge Graph와, 공고에서 Ontology의 객체·링크·액션·권한을 거쳐 제안·로그·인간 최종 승인으로 이어지는 Context Graph를 제시합니다. 조달 일정과 개별 사례는 게시물 주장 수준이라 원공고 대조가 남아 있지만, 모델 가격이 내려갈수록 남는 자산은 결정 기록과 권한 구조라는 문제 설정이 핵심입니다. https://www.threads.com/@bryanaiphd_/post/DhRKxpnkj3t
- 2026-12-23 00:49 KST, kyu (@kyu.dev.sg): Ontology라는 말이 AI 글에 자주 보여 찾아본 뒤, RDB·Graph DB 위에 ERD·YAML·ORM·API 서빙을 얹은 추상화 계층을 그럴싸하게 포장한 것 아니냐는 회의론입니다. Ontology 기반 AX라는 표현이 대기업 임원에게 통할 것 같다는 지적까지 포함합니다. 기술 반박이라기보다, 기존 자산과 무엇이 달라지는지 설명하지 못하면 용어 자체가 포장으로 읽힌다는 현장 신호로 기록합니다. https://www.threads.com/@kyu.dev.sg/post/DhQab6no8US
- 2026-12-23 09:30 KST, 강동훈 (@ian_921206): Ontology는 맥락 주입이 중요한 AI 시대에 언어적 특성을 유지하는 정보 구조로 LLM의 약점을 보완하지만, 직관의 영역을 언어로 풀어내는 반복 작업이라 시간 비용이 크고, 같은 도메인에서도 구축 목적과 해결할 문제에 따라 형태가 크게 달라져 적용이 쉽지 않다는 논의입니다. 댓글에서는 표준화된 구축 방법론과 베스트 프랙티스가 오래 누적돼야 IT 실무자 사이에 자연스럽게 통용되며, 대기업은 이미 하고 있는 일을 Ontology로 검색하면 구체적 실체보다 AI로 만든 장표와 글이 먼저 나온다는 지적이 이어졌습니다. https://www.threads.com/@ian_921206/post/DhRWF_AkxTt (댓글 https://www.threads.com/@kyu.dev.sg/post/DhRYPJik5wD)

### 웹 자료
- 2026-12-22, AtScale, "Ontologies Give Context. Who Does the Math?": Ontology는 흩어진 맥락을 찾아 잇는 탐정이고 Semantic Layer는 계산기라는 구분입니다. BIRD-Interact의 답 가능한 업무 질문 309개에서 한 모델이 단독 57.9%, Ontology를 더하면 59.2%, AtScale Semantic Layer를 더하면 92.9%였다고 보고합니다. 다만 이 수치는 AtScale 자체 분석이며 Ontology의 개선분은 통계적으로 유의하지 않다고 스스로 밝힙니다(p=0.73). BIRD 팀이 독립 검증한 공개 리더보드 수치는 410개 과제 기준 55.61%로 별도 조건입니다. 자사 Semantic Layer를 파는 벤더 글이라 결론에는 이해관계가 있지만, Ontology가 맥락을 찾아도 grain과 계산식을 고정하지 않으면 Agent가 결국 SQL을 추측한다는 경계, 정의는 비즈니스 소유자가 쓰고 아키텍트가 Git 리뷰·테스트로 지키며 변경 때마다 회귀 테스트로 다시 재야 한다는 운영 그림은 쓸 만합니다. https://www.atscale.com/blog/does-ontology-improve-ai-accuracy/
- 2026-12-22 21:04 KST, 벤처스퀘어: 일루니의 AI 지식 디자인 솔루션 노바(Knova) v2026.10이 한국표준협회 AI+ 인증을 받았고, GraphRAG 적용 솔루션으로는 국내 처음이라는 회사 측 설명을 보도했습니다. 노바는 지식을 Ontology와 Knowledge Graph 구조로 설계·관리하고, 그래프를 시각화해 LLM과 대화하며 직접 수정하는 방식을 내세웁니다. 인증 보도는 국내 벤더가 Ontology·GraphRAG를 제품 핵심으로 내세우는 신호이지만, 구축 방식과 효과의 독립 검증은 아닙니다. https://www.venturesquare.net/1139438/
- 2026-12-22, DataVibe: Microsoft Fabric IQ와 Ontology를 BI 개발자 언어로 옮긴 해설입니다. Entity는 명사, Relationship은 동사, Metric과 텔레메트리는 거버넌스된 KPI로 놓고 Power BI의 Dimension·Fact 테이블, 테이블 관계, DAX Measure에 대응시킵니다. 핵심은 유효한 탐색 경로가 그래프 간선으로 명시되고 KPI 수식이 이미 올바른 Entity에 묶여 있어, Agent가 원본 테이블을 헤매지 않는다는 점입니다. 제3자 해설이라 제품 상태와 기능은 Microsoft 공식 문서 대조가 전제입니다. https://datavibe.co.uk/what-are-fabric-iq-and-ontologies-a-plain-english-guide-for-bi-developers/
- 2026-12-20경, Seattle Data Guy: Snowflake Business Ontology와 Databricks Unity Ontology를 학습된 맥락과 거버넌스된 정의의 배치로 대조한 글입니다. Databricks는 대시보드·SQL에서 뽑은 snippet 위에 사람이 관리하는 Metric View·Domain·Page를 얹고, Snowflake는 Cortex Sense가 추론한 맥락과 충돌을 steward가 풀게 하며 승인된 Business Ontology 정의가 추론보다 우선합니다. 두 제품 모두 결국 누가 정의를 승인하고 충돌을 해소하는지가 갈린다는 점을 보여줍니다. 개인 분석 글이며 제품 상태는 벤더 문서 확인이 필요합니다. https://www.theseattledataguy.com/ontologies-snowflake-vs-databricks/

### 시사점
- 오늘 Threads 논의와 AtScale 수치가 같은 지점에서 만납니다. Ontology라는 이름만으로는 기존 추상화 계층과 무엇이 다른지, 숫자를 누가 어떻게 계산하는지 답이 되지 않습니다. 회의론에 답하려면 개념 설명이 아니라 실패 유형, 즉 맥락 탐색인지 계산 고정인지 권한·결정 기록인지를 먼저 가르고 그 층이 실제로 막는 오류를 보여줘야 합니다.
- Bryan의 결정 구조 논의는 의미 층을 한 칸 넓힙니다. 정의가 맞아도 누가 승인했고 어떤 권한으로 실행됐으며 그 기록이 다음 학습과 감사에 어떻게 남는지가 없으면 조직 자산이 되지 않습니다. 전사 AX 제안에서는 Semantic Layer·Ontology와 함께 결정 기록의 소유와 재사용 경로를 같은 그림에 둬야 합니다.

## 2026-12-23 저녁 보완

오늘 오전 Threads의 "Ontology는 기존 추상화 계층의 포장 아니냐"는 회의론에 답할 국내 글이 있어 덧붙입니다. 요즘IT "10분 만에 온톨로지(Ontology) 이해하기"로, 원문은 2026-09-17 공개이고 오늘 갱신 표시가 붙은 글입니다. 새 발표가 아니라 구분 기준을 가져온 것입니다. https://yozm.wishket.com/magazine/detail/3951/

기준은 한 줄입니다. "이 시스템은 내가 직접 입력하지 않은 결론을, 규칙과 사실을 엮어 스스로 꺼내올 수 있는가." 오브젝트에 라벨만 붙이면 annotation, 정해준 공식대로만 계산하면 Semantic Layer, 규칙(예: 연매출 100만 달러 초과는 플래티넘)과 사실(특정 고객 매출 200만 달러)을 엮어 아무도 적어주지 않은 결론을 도출하면 Ontology라는 구분입니다. 도입 순서도 같은 방향이라, 핵심 지표는 Semantic Layer로 먼저 모으고 Ontology는 용어집 수준에서 도메인별로 키우라고 합니다.

### 시사점
- 이 기준을 그대로 대면 오늘 회의론이 절반은 맞습니다. 추론 없이 객체·링크·설명만 제공하는 제품은 이 글의 정의로는 annotation과 Semantic Layer의 조합이지 Ontology가 아닙니다. 12월 19일 Atlan 반론(형식적 모델은 소수)이 같은 지점을 수치로 짚은 셈입니다.
- 다만 기준 자체에도 한계가 있습니다. 파생 지표나 규칙 엔진도 "입력하지 않은 결론"을 내놓을 수 있어, 도출 여부만으로는 층이 깨끗하게 갈리지 않습니다. 실사에서는 도출이 어떤 규칙으로, 누구 승인으로, 어떤 근거 기록과 함께 나오는지를 같이 물어야 합니다. 보고에서는 이 한 줄을 판정 기준이 아니라 첫 질문으로 쓰는 편이 맞습니다.

## 2026-12-24 아침 보완

오늘 10:24 스캔 전에, 어제 저녁 기준(입력하지 않은 결론을 도출하는가)에 짝이 되는 두 번째 실사 질문을 정리했습니다.

- 2026-12-21 actions 행 재확인, ObjectOS, "Palantir Foundry vs Microsoft Fabric IQ: Enterprise Ontology Platforms Compared": 다섯 플랫폼(Fabric IQ, Unity Catalog, Snowflake, Looker, Palantir Foundry) 모두 업무 객체와 관계를 모델링하지만, action을 Ontology 안에 모델링하고 그 안에서 트랜잭션으로 실행하는 것은 Palantir뿐이라고 정리합니다. 나머지는 Ontology·Semantic Layer가 설명하고, 옆에 있는 Agent나 도구가 바꾼다(delegated)고 봅니다. Fabric IQ는 새 경험에서 규칙을 자연어로 적되 Ontology가 규칙을 데이터에 실행하지 않고 실행은 operations agent로 넘어갔고(구 경험은 2027-01-31 종료), Databricks는 action을 Unity Ontology의 새 구성 요소로 만들겠다고 발표했지만 아직 출시 전이며, Snowflake 문서는 Business Ontology가 "operational action layer"가 아니라고 스스로 밝힌다는 인용이 근거입니다. 저자는 이를 read–write line이라 부르고, 이전 판의 "다섯 중 셋이 action을 모델링한다"는 서술이 틀렸다고 스스로 정정했습니다. https://www.objectos.ai/en/blog/enterprise-ontology-platform-comparison/
- 2026-12-22~23, Anvax와 Muoro가 각각 Taxonomy·Ontology·Knowledge Graph·Semantic Layer 네 용어 구분 글을 냈습니다. 내용은 새롭지 않고 둘 다 2023년 벤치마크(16% 대 54%)를 다시 인용합니다. 다만 이틀 사이 같은 구분 글이 연달아 나온다는 것 자체가, 용어 혼선이 이제 벤더·컨설팅 영업 자료의 기본 소재가 됐다는 신호로 기록합니다. https://www.anvax.in/blog/ontology-vs-taxonomy-vs-knowledge-graph-semantic-layer https://muoro.io/blog/taxonomy-vs-ontology-semantic-layer-knowledge-graph

### 시사점
- 어제 기준과 합치면 실사 질문이 두 개로 정리됩니다. 첫째, 규칙과 사실에서 적어주지 않은 결론을 도출하는가(추론). 둘째, 그 결론으로 업무를 바꿀 때 action이 Ontology 안에서 권한·트랜잭션·로그와 함께 실행되는가, 아니면 옆의 Agent가 별도 도구로 실행하는가(실행 위치). 환불 승인이나 기사 출동 같은 사례로 물으면 답이 갈립니다. 전자는 누가 승인했고 무엇이 바뀌었는지가 객체 이력에 남고, 후자는 그 기록이 Agent 도구 쪽 로그에 흩어지므로 결정 기록을 따로 설계해야 합니다.
- 한계는 분명합니다. ObjectOS 표는 벤더 문서 인용 기반의 제3자 정리이고, Google 행은 발표문 한 건이 근거라 가장 약하다고 저자 스스로 밝힙니다. Snowflake Business Ontology의 export 가능 여부와 preview 시작일도 Unverified로 남아 있습니다. 제품 상태는 도입 검토 시점에 벤더 문서로 다시 확인해야 합니다.

## 2026-12-24 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, 시맨틱 레이어, semantic layer AI)과 social.search(2026-12-23 이후)를 확인했습니다. @bryanaiphd_·@chihuahua_ai.lab의 새 관련 글은 검색되지 않았고, site:x.com 공개 검색에서도 X 원문은 검색되지 않았습니다. 빅테크·데이터 플랫폼(Microsoft, Google, AWS, Databricks, Snowflake, Palantir, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)도 공개 웹으로 확인했으나 2026-12-23 이후 새 공식 발표는 찾지 못했습니다.

### Threads
- 2026-12-24 07:08 KST, 안일혁 (@ilhyukahn): Ontology·Knowledge Graph Threads 화제 글 Top 5 (12/24) 큐레이션입니다. 관계적 Ontology 사례, DB 어노테이션·Labeled Property Graph·도메인 식견의 3요건, Claude Code 병목 해소용 GitHub 프로젝트, RAG 핵심 논문과 GraphRAG 정리, Ontology Research 전자책 프로모션이 목록입니다. 이 중 두 번째 항목은 아래 실무 논의로 원문을 직접 확인했고, 나머지는 제목 수준으로만 기록합니다. https://www.threads.com/@ilhyukahn/post/DhTqlTdn8x7
- 2026-12-23 22:02~22:20 KST, @jaehun6172와 이현호 (@allday.posik)의 제조 데이터 논의입니다. 테이블·컬럼만으로는 업무 의미를 확정할 수 없어 DB 어노테이션, Labeled Property Graph와 표준 프로토콜 연결, 앞뒤 연계 시스템까지 아는 도메인 식견이 함께 필요하다는 지적에, ERP·QMS·LIMS를 다뤄 본 상대가 Ontology·Semantic Layer·Dependency Graph를 구축해 실험 중이며 명세서와 대표 업무 SQL을 추가로 주는 실험을 진행 중이라고 답했습니다. 개인 실험 수준이라 효과 검증은 없지만, 정의 파일만으로 부족해 대표 질의와 명세를 함께 줘야 의미가 고정된다는 현장 신호입니다. https://www.threads.com/@jaehun6172/post/DhSsIXqjrEd https://www.threads.com/@allday.posik/post/DhSuKAGmOSG

### 빅테크·데이터 플랫폼
- 2026-12-23 기준 문서 확인, DataAIArchitect: Databricks Unity Ontology와 Microsoft Fabric IQ를 같은 참조 구조에 놓고 대조한 설계 글입니다. Semantic Layer는 숫자를 계산 가능하게, context layer는 해석 가능하게 만든다는 구분 아래, Databricks는 modeled knowledge가 learned snippet보다 우선하고 Agent가 만든 페이지는 steward 승인 전 draft로 남으며, 외부 Power BI에서 가져온 snippet은 원본 접근권과 무관하게 계정 전체에 보인다는 caveat을 짚습니다. Fabric 쪽은 Fabric IQ MCP가 GA지만 Ontology와 data agent는 아직 지원하지 않고 Ontology·semantic views·query templates는 preview입니다. 오픈소스 Unity Ontology는 Unity Catalog 1.0 예정 prototype이고 Ossie import/export는 블로그 기준 coming soon이라, 발표 헤드라인보다 좁게 읽어야 한다는 정리가 실사에 쓸 만합니다. 제3자 설계 글이며 제품 상태는 2026-12-23에 읽은 벤더 문서 기준입니다. https://dataaiarchitect.com/lakehouse-context-layer-architecture-2027/
- 2026-12-23, The CODEW Storage & Data Management Watch: AWS Context, Databricks Genie Ontology, Snowflake Horizon Context를 context layer 경쟁으로 묶은 2차 정리입니다. 새 공식 발표는 없고, 인용된 Databricks Turing 벤치마크 수치(과제 성공 91% 등)는 시뮬레이션 환경에서 벤더가 제시한 값이라 독립 검증으로 읽으면 안 됩니다. 다만 MCP로 접근은 열려도 Ontology 자체의 플랫폼 간 이식성은 풀리지 않았다는 지적은, 정의를 어디에 쌓을지 정할 때 export 경로를 먼저 물어야 한다는 어제 결론과 이어집니다. https://www.thecodew.com/2026/12/storage-data-management-watch-december-23-2026.html

### 웹 자료
- 확인일 2026-12-24(페이지에 발행일 표시 없음), 박재홍의 실리콘밸리(WikiDocs), "온톨로지의 귀환": AI Engineer World's Fair의 Frank Coyle·Neo4j Emil Eifrem 발표를 정리한 국내 글입니다. 핵심은 Ontology가 타입·제약 위반은 잡지만 판단 오류는 잡지 못한다는 한계 설정입니다. OWL은 개방세계 가정이라 필수 필드 같은 닫힌 세계 검사는 SHACL의 일이라는 구분, Schema.org 같은 기존 어휘가 LLM 학습 데이터에 있어 구축 비용이 내려간 것이 부활의 이유라는 분석, Agent가 Ontology를 스스로 갱신하면 통제 대상이 통제 규칙을 고치는 순환이 된다는 지적이 들어 있습니다. 도입 전 질문으로 "우리 실패 사례 중 몇 퍼센트가 규칙으로 표현 가능한 위반인가"를 세어 보라는 제안이, 어제 회의론과 오늘 아침 실사 질문 두 개에 세 번째 질문을 더합니다. https://wikidocs.net/blog/@jaehong/27103/

### 시사점
- 오늘 자료는 새 발표가 아니라 경계 확인이 중심입니다. 제조 실무 논의는 정의만으로 의미가 고정되지 않아 대표 SQL과 명세가 함께 필요함을, DataAIArchitect 대조는 외부에서 가져온 맥락이 원본 권한을 따라가지 않는 지점과 preview·prototype의 실제 범위를, WikiDocs 글은 Ontology가 막는 오류가 논리 위반으로 좁다는 점을 각각 보여줍니다.
- 실사 질문이 세 개로 모입니다. 규칙과 사실에서 적어주지 않은 결론을 도출하는가, action이 Ontology 안에서 권한·로그와 함께 실행되는가, 그리고 우리 실패 사례 중 규칙 위반으로 표현 가능한 비율이 얼마인가입니다. 세 번째 비율이 낮으면 Ontology보다 검색·도구 선택·권한 설계가 먼저입니다.

## 2026-12-25 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, 시맨틱 레이어, semantic layer AI)과 social.search(2026-12-24 이후)를 확인했습니다. @chihuahua_ai.lab의 새 관련 글은 검색되지 않았고, site:x.com 공개 검색에서도 X 원문은 검색되지 않았습니다. 빅테크·데이터 플랫폼도 공개 웹으로 확인했으나 2026-12-24 이후 새 공식 발표는 찾지 못했고, 아래 Databricks 커뮤니티 글과 Motley Ossie 대조는 그 전에 나왔으나 이번에 처음 확인한 보완 자료입니다.

### Threads
- 2026-12-25 07:08 KST, 안일혁 (@ilhyukahn): Ontology·Knowledge Graph Threads 화제 글 Top 5 (12/25) 큐레이션입니다. AI 안전·폐쇄모델 이해관계 재분석, GraphRAG로 기업 업무지식 축적 실전, NVIDIA Auto Ontology 오픈소스 소개, Gene Ontology 37,875개 트리 변환 시도, FDE 준비와 Ontology 5단계 로드맵이 목록입니다. 원문 링크까지 확인했다는 큐레이션이라 주제 흐름을 보는 용도이며, 각 항목의 주장은 원문 대조가 전제입니다. https://www.threads.com/@ilhyukahn/post/DhWPXcDH7oD
- 2026-12-25 07:41 KST, BryanAIstartupCommunity (@bryanaiphd_): 국내 AI 조달이 모델 성능보다 데이터·권한·결정 기록을 운영할 구조를 사는 방향으로 움직인다는 글입니다. 12월 24일 기준 데이터·SW 용역 사전규격 13건과 의견등록 마감 일정, Palantir AIPCon 12의 건설·의료 운영 성과를 묶고, 발주처에서 결정 기록으로 이어지는 Knowledge Graph와 공고에서 인간 최종 승인으로 이어지는 Context Graph를 제시합니다. 조달 건수와 일정은 게시물 주장 수준이라 원공고 대조가 남아 있지만, 어제 결정 기록 논의가 국내 조달 일정과 붙어 구체화되는 점이 핵심입니다. https://www.threads.com/@bryanaiphd_/post/DhWTJHTkq9O
- 2026-12-25 10:06 KST, Clicker_Brown (@clicker_brown): 전자상거래 운영 Agent 구현 사례입니다. 거대한 프롬프트 대신 LangGraph 상태 머신으로 흐름을 나누고, 핵심 KPI는 dbt Semantic Layer 정의에 맞춰 계산해 같은 지표의 계산 방식이 흔들리는 문제를 줄이며, ad-hoc 조회는 SQLGlot으로 SELECT 외 명령과 허용되지 않은 테이블 접근을 막고, 환불·주문 취소처럼 상태를 바꾸는 작업은 승인 큐에서 운영 관리자 승인을 거쳐야 실행됩니다. 개인 구현 사례라 효과 검증은 없지만, Semantic Layer(계산 고정)와 승인 큐(실행 통제)가 한 Agent 안에 같이 들어간 구체적 형태라는 점에서 기록합니다. https://www.threads.com/@clicker_brown/post/DhWjtYiAd6R
- 2026-12-24 19:50 KST, 담이아빠 (@sisungbi): 과거 요청·결정·규칙을 출처와 함께 찾아주는 ontology-reference 스킬 소개입니다. Ontology를 기록들 사이의 관계를 연결해 둔 지도로 설명하고, 기억에만 기대지 않고 파일과 날짜를 붙여 답하게 만드는 사용법을 제시합니다. 개인 스킬 소개 수준이지만, 결정 기록을 출처·날짜와 함께 되찾는 일이 개인 Agent 사용에서도 같은 형태로 나타난다는 신호입니다. https://www.threads.com/@sisungbi/post/DhVB1TPEWV7

### 빅테크·데이터 플랫폼
- 2026-12-24, Foundry News(Owen Hale): Palantir Ontology가 Microsoft Fabric IQ, Databricks Unity Ontology, Snowflake Business Ontology와 어떻게 다른지를 각 벤더 문서로 대조한 글입니다. Palantir는 객체·링크 같은 semantic element와 action·function·dynamic security 같은 kinetic element를 함께 들고 action이 Ontology 안에서 트랜잭션으로 실행되는 반면, 경쟁 제품은 의미 정의와 맥락 제공이 중심이라는 구도입니다. 어제 정리한 read–write line과 같은 결론을 벤더 문서 인용으로 다시 확인한 자료이며, 제3자 정리라 제품 상태는 도입 검토 시점에 다시 확인해야 합니다. https://foundrynews.org/posts/how-palantirs-ontology-differs-from-microsoft-databricks-and-snowflake
- 2026-12-23, Databricks Community: Genie Ontology가 Unity Ontology로, Genie Search가 Unity Search로 이름이 바뀌었고 기존 Genie 사용자는 마이그레이션할 것이 없으며, 달라진 점은 Claude·ChatGPT·자체 Agent harness 같은 외부 Agent가 Genie One MCP 서버의 Ontology 도구 다섯 개로 Ontology를 검색할 수 있게 된 것이라고 정리합니다. Ontology Manager는 GA, 오픈소스는 Unity Catalog OSS의 ontology 브랜치 prototype으로 1.0 예정, RDF·OWL·OKF·Ossie import/export는 coming soon이며, MCP로 Ontology를 읽는 비용은 사용량 제한 안에서 무료라고 밝힙니다. 커뮤니티 글이므로 가격·제한 조건은 공식 문서 대조가 전제입니다. http://community.databricks.com/t5/genie-hub/genie-ontology-is-now-unity-ontology-what-it-means-for-genie-and/td-p/181420
- 2026-12-22 갱신, Motley: Apache Ossie(구 Open Semantic Interchange) 지원 현황 대조입니다. Snowflake, dbt, Cube, Strategy Mosaic, Databricks가 모델을 Ossie로 변환하거나 Ossie에서 가져오지만, Apache 릴리스는 아직 없고 스펙 릴리스는 0.1.1 하나뿐이며, Ossie는 실행 엔진이 아니라 파일 형식이라는 점을 분명히 합니다. dbt는 v1.12에서 Ossie JSON을 manifest에 파싱하고 osi_document.json을 쓰며 쿼리는 MetricFlow로 실행됩니다. 벤더 문서와 Ossie ecosystem 페이지 대조 기준(2026-12-14 확인)이라, 표준이 있어도 버전과 변환 손실은 도구마다 다르다는 어제 결론의 근거로 쓸 만합니다. http://motley.ai/compare/ossie-semantic-layers

### 웹 자료
- 2026-12-24, 산바다로: Brian James Curry의 2026-12-12 실험을 한국어로 재구성하고 Python 시뮬레이션 전체를 직접 실행해 수치를 재현·검증한 글 두 편입니다. 가상 전력회사 자산 데이터 48문항에서 Knowledge Graph만으로는 18/48, Ontology를 얹으면 36/48, Semantic Layer까지 갖추면 48/48이라는 결과와 함께, Ontology 규칙 8개로 숨은 사실 1,016건을 찾고 SHACL 역할의 검증 규칙으로 데이터 오류 12건을 잡는 실습 코드를 제공합니다. 원실험 자체가 가상 데이터와 문자적 Agent 기준이라 실무 정확도로 읽으면 안 되지만, 세 층이 각각 막는 오류가 다르다는 것을 코드로 재현한 국내 자료라는 점이 쓸 만합니다. https://sanbadaro.com/articles/tech/ontology-knowledge-graph-semantic-layer-ai-agent/ https://sanbadaro.com/articles/tech/ontology-knowledge-graph-semantic-layer-python-lab/
- 2026-12-24, dltHub: Ontology, Semantic Layer, Knowledge Graph를 각각 무엇이 들어 있고 어떤 Agent 작업에 쓰이는지로 나눈 비교입니다. 분석 Agent는 승인된 지표 정의가 있는 Semantic Layer, 개체 탐색 Agent는 Knowledge Graph, 형식 추론이 필요하면 공리와 reasoner가 있는 Ontology가 필요하다는 작업 기준 구분이며, 시작점과 추가 시점을 표로 제시합니다. 벤더 블로그라 자사 도구 맥락이 있지만, 용어 정의가 아니라 작업으로 층을 고르는 기준은 어제 실사 질문과 같은 방향입니다. https://dlthub.com/discover/ontology-vs-semantic-layer-vs-knowledge-graph-for-ai-agents
- 2026-12-24 확인, Data Engineer Hub: Agent용 context layer를 catalog(무엇이 있고 믿을 수 있는가), Ontology(업무 개체가 무엇이고 어떻게 연결되는가), semantic model(지표를 어떤 grain과 join으로 계산하는가) 세 층으로 나눈 글입니다. 2026-12-24 확인 기준으로 Snowflake Cortex Sense의 public preview(2026-12-09 시작, 2027-01-15까지 전 계정 롤아웃)를 이 패턴의 벤더 버전으로 읽되, Sense가 닿는 범위는 Snowflake 안쪽이라 다른 곳에 있는 정의는 별도 설계가 필요하다는 경계를 밝힙니다. https://dataengineerhub.blog/articles/context-layer-ai-agents-semantic-ontology-data-catalog/
- 2026-12-24, Thinkia(David Alejano) 백서: Agent에게 필요한 층을 data, semantics, knowledge, memory 순서로 놓고, Semantic Layer 안에 Ontology·어휘·식별·지표·지도가 들어간다고 정의하며, Ontology는 타입 열 개 이하로 작게 시작하라고 제안합니다. 특히 memory를 출처가 말하는 knowledge와 분리해, 어디에도 적혀 있지 않은 결정이 남는 층으로 둔 구분이 결정 기록 논의와 맞닿습니다. 벤더 백서라 처방에는 이해관계가 있습니다. https://thinkia.com/thoughts/whitepapers/your-ai-does-not-know-what-a-customer-is/

### 시사점
- 오늘은 새 공식 발표가 없는 대신, 층 구분이 작업과 오류 기준으로 수렴하는 자료가 많았습니다. 산바다로 재현 실험, dltHub의 작업 기준 표, Data Engineer Hub의 세 층 질문이 모두 같은 말을 합니다. 어떤 층이 필요한지는 용어가 아니라 Agent가 틀리는 방식, 즉 맥락 탐색인지 계산 고정인지 개체 연결인지로 정해집니다.
- 실행 쪽에서는 Clicker_Brown 사례가 작은 실물입니다. dbt Semantic Layer로 계산을 고정하고 상태 변경은 승인 큐로 보내는 형태는, Ontology 안에 action이 있는 Palantir식과 달리 Semantic Layer와 승인 절차를 옆에 붙인 조합입니다. 전사 설계에서는 이 조합이 어디까지 버티고, 결정 기록이 Agent 도구 로그에 흩어지는 지점을 어떻게 메울지가 다음 질문입니다.

## 2026-12-25 저녁 보완

오전 스캔 뒤에 올라온 자료 하나를 따로 적어 둡니다. 12월 20일에 OKF의 구조화 YAML을 Markdown에 어떻게 잇고, 문서가 쌓이면 어떻게 탐색하게 할지, 범용 LLM Wiki에서는 어떻게 구성할지를 놓고 나눈 이야기의 실물에 가깝습니다.

- 2026-12-25 13:42 KST, 자랑터 (@jarangter): Dnotitia의 Agent Knowledge Base(AKB) 소개입니다. Git 저장소와 PostgreSQL 위에 지식베이스를 올리고 MCP 도구(akb_put, akb_search, akb_browse, akb_relations, akb_history, akb_grant)로 열어 Agent가 화면 없이 구조화 문서를 읽고 씁니다. 문서는 Markdown 본문에 YAML frontmatter를 붙인 파일이고 type(note·report·decision·spec·plan·session·task·reference), status(draft·active·archived·superseded), depends_on·related_to 같은 관계가 본문이 아니라 메타데이터로 올라가 그래프 조회가 바로 됩니다. 저장 단위 vault 하나가 Git 저장소 하나라 권한·백업·삭제가 그 단위로 움직이고, 검색은 의미 검색과 키워드 검색을 한 번의 호출로 합칩니다. https://www.threads.com/@jarangter/post/DhW8bjWk44t https://jarangter.co.kr/post/4c359d5d-321c-4e66-9c88-036cd6e3bca1 https://github.com/dnotitia/akb

### 시사점
- AKB 저장소는 vault가 `.md`와 YAML frontmatter 파일의 Git 트리이고 경로가 정체성이라는 점에서 Google OKF v0.1과 같은 모델이며, 스펙이 나오기 전에 독립적으로 도달했다고 밝힙니다. 12월 20일에 설계로 그렸던 파일 구조가 이미 돌아가는 제품으로 존재한다는 뜻이라, LLM Wiki 구성안을 검토할 때 파일 형식 자체보다 그 위에 얹는 운영 규칙이 차별점이 됩니다.
- 설계에서 일부러 비운 부분이 핵심입니다. 흩어진 문서를 합치거나 요약해 다시 저장하거나 주기적으로 손보는 자동 정리를 코어에 넣지 않고, 모든 쓰기가 이벤트를 발행하면 무엇을 할지는 운영자가 정하게 했습니다. 저장·검색 층과 정리 판단 층을 분리한 것으로, 승인 피로와 stale 감시를 다뤘던 Netflix 노트, 결정 기록을 memory 층으로 분리한 Thinkia 백서와 같은 방향입니다. 전사 설계로 옮기면 Knowledge Hub의 일은 문서를 대신 정리하는 것이 아니라 쓰기 이벤트를 받아 승인·병합·폐기 판단을 내리는 규칙과 책임자를 정하는 쪽에 가깝습니다.
- 한계도 분명합니다. 완전한 오픈소스가 아니라 Business Source License 1.1이라 사람 계정 100석 이상이거나 호스팅으로 제공하면 상업 라이선스가 필요하고, 실사용은 컨테이너 자체 호스팅이 전제입니다. LongMemEval 500문항 Recall@5 98.4%는 자사 측정 수치라 독립 검증으로 읽으면 안 됩니다.

## 2026-12-26 아침 보완

오늘 10:24 스캔 전에, 어제 저녁 보완 이후 확인한 자료 두 건을 먼저 적어 둡니다. 둘 다 새 공식 발표가 아니라, 발표를 어디까지 믿고 어디서부터 실사로 확인해야 하는지를 좁혀 주는 글입니다.

- 2026-12-25, Zan Digital: Databricks Unity Ontology 오픈소스 발표를 구성 요소 단위로 셉니다. 발표 자료가 이름 붙인 12개 중 데이터 모델, Pages API, bulk-ingestion API, MCP 도구, 경량 Ontology Manager UI 다섯 개가 Unity Catalog OSS의 ontology 브랜치에 있고, 태그된 릴리스에 들어간 것은 아직 없습니다. 최신 릴리스 0.8.0은 Ontology를 언급하지 않으며 README는 prototype이 1.0에 온다고 적습니다. 반대로 자동 snippet 학습, OntoRank, Unity Search처럼 어떤 맥락을 Agent에게 먼저 보여줄지 정하는 품질 장치는 오픈 상태가 명시되지 않았고, RDF·OWL·OKF·Ossie import/export는 약속 단계입니다. https://zandigital.in/databricks-unity-ontology-released-promised
- 2026-12-25, Certant(Dan Voyce): NVIDIA auto-ontology와 자사 Strata를 나란히 놓고, Ontology를 손으로 그리지 않고 얻는 길이 출발점에 따라 갈린다고 정리합니다. NVIDIA는 이미 있는 SQL 데이터베이스 카탈로그(테이블·컬럼·키·뷰·쿼리 이력)를 읽어 용어집과 인증된 SQL 지표를 초안으로 만들고 전문가가 인증하는 쪽이며, Apache Ossie YAML import/export를 지원합니다. Strata는 데이터베이스가 없는 PDF·스프레드시트·피드에서 표를 뽑아 모델을 도출하고, 사람이 고친 결정을 typed directive로 저장해 재합성 때마다 모델 없이 다시 적용합니다. 둘 다 모델이 의미 후보를 내고 결정적 단계가 데이터로 검증하며, 결과는 MCP로 Agent에 열립니다. http://certant.ai/blog/certant-strata-and-nvidia-auto-ontology-two-ways-to-get-an-ontology-without-drawing-one

### 시사점
- 오픈소스라는 말 자체는 실사 답이 되지 않습니다. Unity Ontology 사례에서는 형식과 접근 경로(데이터 모델·API·MCP)는 열려 있어도, 맥락 품질을 좌우하는 학습·랭킹·검색은 관리형 제품 쪽에 남아 있을 수 있습니다. 벤더 체크리스트에는 "오픈소스인가" 대신 "태그된 릴리스에 들어갔는가, 품질 장치는 어디에 있는가, 표준 형식으로 내보낼 수 있는가"를 각각 물어야 합니다.
- 자동 생성 쪽에서는 출발점이 선택 기준입니다. 선언된 키와 쿼리 이력이 있는 웨어하우스는 NVIDIA식 카탈로그 초안이 맞고, 보고서·공시·스프레드시트에 흩어진 표는 문서에서 모델을 도출하는 쪽이 맞습니다. 두 경우 모두 공통점은 생성된 정의가 초안일 뿐이며, 사람이 인증한 결정이 다음 재생성에서 뒤집히지 않게 남는 장치가 핵심이라는 점입니다. 정의 소유권 논의에서 승인 증거만큼이나 "수정이 재생성을 견디는가"를 물어야 하는 이유입니다.
- 한계도 분명합니다. Zan Digital의 12개라는 분모는 저자 그룹핑이라 나누는 방식에 따라 달라지고, Certant 글은 자사 제품과 비교하는 벤더 글이며 저자가 NVIDIA 코드를 직접 실행하지는 않았다고 밝힙니다.

## 2026-12-26 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, 시맨틱 레이어, semantic layer AI)과 social.search(2026-12-25 이후)를 확인했습니다. @chihuahua_ai.lab의 새 관련 글은 검색되지 않았고, site:x.com 공개 검색에서도 X 원문은 검색되지 않았습니다. 빅테크·데이터 플랫폼(Microsoft Fabric IQ, Google Knowledge Catalog, AWS Context, Databricks Unity Ontology, Snowflake Business Ontology·Cortex Sense, Palantir Ontology, Salesforce/Tableau Knowledge Engine, SAP Knowledge Graph, ServiceNow, IBM, Oracle, dbt Labs, Open Semantic Interchange/Apache Ossie)도 공개 웹으로 확인했으나 2026-12-25 이후 새 공식 발표는 찾지 못했습니다. 오늘 아침 보완에 적은 Zan Digital·Certant 분석이 그 범위에서 가장 최근 자료입니다.

### Threads
- 2026-12-26 07:08 KST, 안일혁 (@ilhyukahn): Ontology·Knowledge Graph Threads 화제 글 Top 5 (12/26) 큐레이션입니다. Ontology·RAG·LLM Wiki를 거쳐도 본질은 프롬프트라는 반론, 코딩 에이전트 그래프 메모리로 낡은 지식을 자동 퇴출시키는 방법, 디자인 도메인 Ontology 모델링 방법론 비교, 다중 그래프 파이프라인으로 구매 판단 Ontology를 설계하는 사례, LLM에 논문을 줘도 새 아이디어는 못 만든다는 논의가 목록입니다. 원문 링크까지 확인했다는 큐레이션이라 흐름 파악용이며, 각 주장은 원문 대조가 전제입니다. https://www.threads.com/@ilhyukahn/post/DhY0KeEH4BG
- 2026-12-26 08:52 KST, BryanAIstartupCommunity (@bryanaiphd_): Palantir가 고객에게 모델 가중치를 넘기기 시작하면서 Ontology에 남은 결정 기록이 진짜 자산으로 드러난다는 글입니다. Palantir와 Thinking Machines Lab이 12월 10일 상업 고객이 자기 결정 기록으로 학습하고 가중치를 소유할 수 있게 했다는 발표, 12월 15일 정식 출시된 Agent SDK·Agent Manager로 에이전트가 Ontology 안에서 객체를 읽고 액션을 적용한다는 점을 근거로 듭니다. 개별 발표는 게시물 주장 수준이라 공식 발표 대조가 남아 있지만, 모델 소유권보다 누가·왜·어떤 권한으로 결정했는가의 기록 소유가 먼저라는 문제 설정이 핵심입니다. https://www.threads.com/@bryanaiphd_/post/DhZAHmwkgJq
- 2026-12-26 10:00 KST, BryanAIstartupCommunity (@bryanaiphd_): AI 결과 한 건에 근거 자료, 검수자·승인자, 반려 사유, 사람 서명을 붙이는 실습 절차를 제시하고, 그 위에 단순검색(BM25), 벡터DB, Knowledge Graph, 맥락그래프, 상태그래프 순으로 층을 쌓는 그림을 얹은 글입니다. 층별 ROI 비교 수치는 게시물 스스로 예시 가정이며 실측이 아니라고 밝히므로 수치 자체는 근거로 쓰면 안 됩니다. 쓸 만한 부분은 층을 늘릴수록 결과·근거·책임자가 연결되고 마지막 판단은 사람이 한다는 운영 순서입니다. https://www.threads.com/@bryanaiphd_/post/DhZH5CzEgM4
- 2026-12-25 21:24 KST, AI 실무 툴랩 (@ai_work_lab_kr): 사내 문서와 DB를 붙여도 에이전트가 회사 규칙을 다르게 말하는 문제를, Ontology를 한 번에 짜지 말고 막힌 단계부터 붙일 오픈소스 여섯 곳으로 나눈 소개입니다. 문서에서 출처까지 뽑는 ontology-anything, DB 스키마 초안·인증의 NVIDIA auto-ontology, 데이터 그래프 helix-foundry, 카탈로그 권한·MCP의 Unity Catalog ontology 브랜치 프로토타입, 위험 점수·증명의 open-ontologies, 브라우저 입문용 Microsoft Ontology Playground를 단계별로 배치하고, 스택 부담 때문에 혼자라면 Playground부터가 안전하다고 정리합니다. 별 수와 라이선스는 게시물 기준이라 저장소 대조가 전제이지만, 구축 단위를 단계로 쪼개는 배치가 실무적입니다. https://www.threads.com/@ai_work_lab_kr/post/DhXxRVsCZmE

### 시사점
- 오늘 Threads는 새 벤더 발표 없이 결정 기록과 승인 책임으로 수렴합니다. Bryan의 두 글은 모델 가중치를 소유해도 결정 기록이 없으면 다음 모델을 가르칠 재료가 없고, 층을 쌓아도 마지막 서명은 사람이 한다는 같은 결론입니다. 어제 Clicker_Brown의 승인 큐, Thinkia의 memory 층 구분과 이어지는 흐름입니다.
- ai_work_lab_kr의 단계별 배치는 어제 Certant 글의 출발점 구분과 같은 방향입니다. 문서, 스키마, 그래프, 카탈로그 권한, 증명, 입문 도구가 각각 다른 막힘을 푸는 자리라, Ontology 도입을 하나의 제품 선택이 아니라 어느 단계에서 막혔는지의 진단으로 시작해야 한다는 근거가 하나 더 쌓였습니다.
- 한계는 분명합니다. ROI 수치는 예시 가정이고, Palantir 관련 발표와 오픈소스 별 수는 게시물 주장을 공식 자료로 대조하지 않았습니다. X 원문은 공개 검색으로 확인되지 않았고, 빅테크 새 공식 발표도 찾지 못했습니다.

## 2026-12-26 오후 보완

오늘 오전 스캔 뒤에 확인한 자료 하나를 덧붙입니다. 새 발표가 아니라, 아침에 본 Unity Ontology 오픈소스 범위 논의에 운영 쪽 함정을 붙이는 글입니다.

- 2026-12-26 확인(상태 기준일 2026-12-25), Bibhusisa Pattanaik, "The Ontology Your Agents Are Building Without You": Databricks Unity Ontology가 대시보드·쿼리·노트북에서 Ontology Snippet을 자동 학습하고 사용 빈도와 최신성으로 점수를 매기는 구조를, "활성 고객" 정의가 영업(90일 내 주문)·재무(12개월 내 결제 청구서)·마케팅(30일 내 이메일 열람) 세 가지로 갈리는 사례로 풉니다. 자주 열리는 대시보드가 재무 보고 정의와 같지 않으므로 인기가 곧 권위는 아니고, steward가 인증한 modeled knowledge(Page)가 학습된 지식을 이기는 override라는 정리입니다. https://medium.com/@pattanaikbibhusisa/the-ontology-your-agents-are-building-without-you-e3d6b5a90bbc

### 시사점
- 가장 먼저 확인할 함정은 기본 권한입니다. 글은 Databricks Pages 문서를 인용해 MANAGE PAGES가 기본으로 모든 계정 사용자에게 모든 도메인에 부여되며, 이 권한으로 Page를 편집·발행하면 Genie One이 이를 권위 있는 정의로 취급한다고 지적합니다. "사람이 결정한다"는 검토 흐름이 기본값에서는 "누구나 결정한다"가 되므로, 도입 순서는 기능 안내보다 먼저 도메인별로 권한을 회수해 이름 있는 steward에게만 주는 쪽입니다. 전사 설계로 옮기면 정의 소유권은 소유자 이름만이 아니라 발행 권한의 기본값까지 포함해야 합니다.
- 나머지 함정도 실사 질문으로 바로 쓸 수 있습니다. 학습된 snippet은 직접 고칠 수 없어 원본 자산을 고치거나 modeled knowledge로 덮거나 접근을 막아야 하고, 외부 Power BI에서 가져온 snippet은 원본 권한과 무관하게 계정 전체에 보이며, Page는 전역 복제 가능성과 CMK 미지원 때문에 규제 데이터를 넣는 자리가 아닙니다. MCP로 외부 Agent가 draft를 써 넣을 수 있게 된 뒤로는 정의 자체가 외부로 나가는 경계도 함께 정해야 합니다.
- 한계는 분명합니다. 제3자 해설이며 Larkfield Foods 사례는 저자가 만든 가상의 회사입니다. 기본 권한과 제품 상태는 글의 문서 인용 기준이라, 도입 검토 시점에 Databricks 공식 문서와 실제 워크스페이스 설정으로 다시 확인해야 합니다. 벤더 벤치마크 수치(91% 등)는 시뮬레이션 환경의 벤더 보고로 글 스스로 한계를 밝힙니다.

## 2026-12-27 아침 보완

밤사이 온 Medium 다이제스트에 "MCP 2.0: 가장 큰 업그레이드가 방금 나왔다"는 제목의 글이 실려 있어, 공식 쪽을 대조했습니다. 결론부터 말하면 MCP 2.0이라는 스펙 버전은 없습니다. 프로토콜 버전은 날짜로 표기하고, 현재 버전은 2026-07-28이며, 다음 버전은 2027-03-30으로 예정돼 있습니다. 2.x 숫자는 SDK와 레퍼런스 서버 패키지 버전을 가리킵니다.

- 2026-07-28, Model Context Protocol 공식 블로그: 현행 스펙의 핵심은 stateless 코어입니다. initialize 핸드셰이크와 Mcp-Session-Id 헤더가 사라지고, 각 요청이 프로토콜 버전과 클라이언트 정보를 _meta에 실어 스스로 설명합니다. Mcp-Method·Mcp-Name 헤더로 게이트웨이가 본문을 읽지 않고 라우팅과 인가를 할 수 있고, 서버가 클라이언트에 묻는 sampling·elicitation은 Multi Round-Trip Requests로 바뀌었습니다. 인가 쪽에서는 RFC 9207 issuer 검증과 Dynamic Client Registration에서 Client ID Metadata Documents로의 이동이 들어갔습니다. https://blog.modelcontextprotocol.io/posts/2026-07-28/
- 2026-12-18 기준 집계, AI Agents Info: 12월의 실제 움직임은 스펙이 아니라 패치였습니다. 레퍼런스 서버가 v2.7.0(12/5), v2.8.0(12/11), v2.9.0(12/18) 세 번 나왔고, 12월 보안 권고는 35건(치명 5건 포함)으로 대부분 mcp-server-git에 몰렸습니다. 스펙 자체는 움직이지 않았고, 12월에 열린 SEP 세 건은 아직 병합되지 않았습니다. https://www.aiagentsinfo.com/research/mcp-december-2026-security-advisories-registry-seps
- 2026-12-25, 레퍼런스 서버 v2.10.0: mcp-server-git 2026.12.25가 오류 메시지 경로의 자격증명 유출(GHSA-wmqp-mjqx-wrvr)을 막았습니다. git_remote 도구의 정상 출력은 이미 가려져 있었지만, 다른 도구나 프롬프트에서 난 오류는 Git의 메시지를 그대로 모델에 넘겼고, 원격 URL에 토큰이 들어 있으면 그 토큰이 함께 나갔습니다. 같은 릴리스에서 Python 서버들의 최소 버전이 3.11로 올라가, Python 3.10 환경에서는 pip가 조용히 취약한 옛 버전을 계속 설치하는 함정도 생겼습니다. http://unknownnode.com/news/mcp-reference-servers-v2-10-0-git-credential-leak-fix-december-2026

### 시사점
- 전사 설계에서 "MCP로 연다"는 말은 이제 세 가지를 같이 적어야 합니다. 어느 스펙 버전을 기준으로 하는지(2025-11-25의 세션 방식인지, 2026-07-28의 stateless 방식인지), 세션이 없을 때 승인 대기·결정 기록 같은 상태는 어디에 명시적 핸들로 남는지, 그리고 게이트웨이가 헤더만으로 인가할 때 토큰의 audience 검증을 누가 하는지입니다. 어제 Unity Ontology 기본 권한 논의와 같은 결로, 연결 방식의 기본값이 통제 수준을 정합니다.
- 보안 쪽 교훈은 가림(redaction)이 성공 경로에만 있었다는 점입니다. Semantic Layer나 Ontology를 MCP로 노출할 때도 정상 응답만 검사하면 부족하고, 오류 메시지와 로그가 정의·자격증명을 그대로 흘리는지까지 실사 항목에 넣어야 합니다. 패치를 적용했다는 주장과 실제 설치된 버전이 패치 버전인지는 별개라, Python 3.10 함정처럼 설치 결과 검증까지가 운영 규칙입니다.
- 한계도 적어 둡니다. 12월 권고 집계와 v2.10.0 설명은 제3자 정리를 거쳤고, 공식 릴리스 노트와 GHSA 원문 대조가 도입 검토 시점에 필요합니다. Medium 글 자체는 제목만 확인했고 본문 주장은 근거로 쓰지 않았습니다.

## 2026-12-27 10:24 스캔

Threads Recent 검색(온톨로지 AI, 시맨틱 레이어, semantic layer AI)과 social.search(2026-12-26 이후)를 확인했습니다. social.search에서는 새 관련 글이 나오지 않았고, 시맨틱 레이어·semantic layer AI 검색은 동음이의 노이즈가 대부분이었습니다. site:x.com 공개 검색에서도 X 원문은 검색되지 않았습니다. 빅테크·데이터 플랫폼(Microsoft Fabric IQ, Google Knowledge Catalog, AWS Context, Databricks Unity Ontology, Snowflake Business Ontology·Cortex Sense, Palantir Ontology, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)도 공개 웹으로 확인했으나, 2026-12-26 이후 새 공식 발표는 찾지 못했습니다. 아래는 그 범위에서 새로 확인한 자료입니다.

- 2026-12-27 07:07 KST, 안일혁 (@ilhyukahn): 해외 논의 큐레이션 중 온톨로지 파이프라인을 자사에서 직접 구축하는 흐름이 추세라는 언급을 전한 글입니다. 구체적인 방법론이나 도구명은 제시되지 않아, 벤더 제품 도입과 별개로 자체 구축 쪽 관심이 커지고 있다는 신호 수준으로만 읽어야 합니다. https://www.threads.com/@ilhyukahn/post/DhbY3m8H3KF
- 2026-12-26경 갱신, Babul Jack, "Business Context Layer for AI Agents": Databricks Unity Ontology(2026-12-16 발표)와 Snowflake Cortex Sense(2026-12-09 public preview, 전 계정 롤아웃 2027-01-15 완료 예정)를 근거로, Semantic Layer가 지표 계산 방식을 정한다면 context layer는 소유자·lineage·최신성·업무 규칙·인용 출처까지 얹는 층이라고 구분합니다. 지표 정의 자체가 갈라져 있으면 context layer는 모순을 자동화할 뿐이므로 먼저 정의를 맞추고, 한 도메인부터 시작해 Agent 답변에 출처 인용을 요구하라는 실무 순서가 핵심입니다. 제3자 해설이며 제품 상태는 벤더 문서 인용 기준입니다. https://babuljack.com/blog/business-context-layer-ai-agents
- 2026-12-23, Montella, "Shared business context for agents: AWS, Google and the rest of us": 이전 스캔에서 놓친 자료입니다. AWS Context GA(2026-12-01)와 Google Knowledge Catalog(Gemini 기본 활성화, preview)를 나란히 놓고, 둘 다 MCP로 Agent에 업무 맥락을 여는 구조이며 OpenAI·Microsoft·Notion·NVIDIA가 상호운용 맥락에 관한 공동 서한에 서명했다는 점을 전합니다. 플랫폼마다 맥락 층을 따로 만들수록 정의 이식성이 쟁점이 된다는 방향이라, 표준·export 확인이 도입 질문에 들어가야 합니다. 제3자 정리라 공동 서한 원문 대조가 남아 있습니다. https://montella.dev/blog/shared-business-context-for-agents

### 시사점
- 오늘은 새 공식 발표 없이, 층 구분을 다듬는 글과 자체 구축 신호가 중심입니다. Semantic Layer 위에 소유·lineage·인용을 얹는 context layer 구분은, 어제 Unity Ontology 기본 권한 논의와 합치면 "정의가 맞는가" 다음 질문이 "누가 소유하고 어디서 왔는지를 Agent가 답에 붙일 수 있는가"로 이동하고 있음을 보여 줍니다.
- 한계도 분명합니다. Threads 글은 방법론 없는 큐레이션 언급이고, 두 웹 글 모두 제3자 해설입니다. X 원문은 공개 검색으로 확인되지 않았습니다.

## 2026-12-28 추가 조사
- GoogleCloudPlatform/knowledge-compiler: 덱·PDF·문서·대화를 OKF v0.3 Markdown Wiki로 컴파일하는 Apache-2.0 도구. raw/wiki/index 층 분리, BM25+그래프 검색, lint, 사실 교정, 선택형 MCP. 자체 벤치마크 표본은 21노트 starter vault라 방향 신호로만 읽을 것. 분석은 wiki/analysis/knowledge-compiler.md. https://github.com/GoogleCloudPlatform/knowledge-compiler

## 2026-12-28 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, 시맨틱 레이어, semantic layer AI)과 social.search(2026-12-27 이후, 지켜보는 @ilhyukahn·@bryanaiphd_·@chihuahua_ai.lab 포함)를 확인했습니다. 지켜보는 세 계정의 새 관련 글은 검색되지 않았고, 시맨틱 레이어 검색은 동음이의 노이즈가 대부분이었습니다. site:x.com 공개 검색에서는 X 원문이 검색되지 않아, X 논의는 이번에도 확인 범위에 넣지 못했습니다. 빅테크·데이터 플랫폼(Microsoft Fabric IQ, Google Knowledge Catalog, AWS Context, Databricks Unity Ontology, Snowflake Business Ontology·Cortex Sense, Palantir Ontology, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)은 공개 웹으로 확인했으나 2026-12-27 이후 새 공식 발표는 찾지 못했습니다. 아래는 새로 확인한 자료입니다. 항목별 분석은 wiki/analysis/research-2026-12-28.md에 있습니다.

### Threads
- 2026-12-28 09:43 KST, 이승훈 (@kosena21): AX Agent 플랫폼 다음 단계로 Ontology를 제시하며, ERP·CRM·MES·DW에 흩어진 데이터의 맥락이 끊기면 원인과 영향 분석이 어렵다고 적고 Timbr.ai를 업무 개념·관계·규칙으로 연결하는 Ontology 기반 플랫폼으로 소개합니다. 이어진 글에서는 개념·관계 제안을 돕는 AI Ontology 엔지니어 SOLOMON과 자연어 분석 ASK를 홍보합니다. 국내 SI·벤더 홍보 글이므로 제품 주장은 검증 근거가 아니지만, 국내 시장에서도 "Agent 다음은 Ontology"라는 판매 문법이 자리 잡았다는 신호로 읽을 수 있습니다. https://www.threads.com/@kosena21/post/DhePjlDH5_o https://www.threads.com/@kosena21/post/DhePkjqH__w
- 2026-12-28 10:22 KST, ByungIl Kim (@bi1022.kim): 기존에 만든 의학 Ontology를 참고해 코딩 모델이 바이오 투자 미팅용 시연 화면을 빠르게 만들었다는 개인 경험입니다. Ontology가 분석 질의만이 아니라 시연·산출물 생성의 재료로 재사용되는 장면이며, 효과는 개인 보고 수준입니다. https://www.threads.com/@bi1022.kim/post/DheT8Vtnwva

### 웹·논문
- 2026-12-27, Mahdi Faraji, BASE Insights: 12월 16일 arXiv 논문 "From Assistants to Coworkers: AI Agents in the Enterprise"(arXiv:2612.27320)의 Boundary 설계를 해설합니다. Agent 자체는 전사 접근권을 갖지 않고, 권한은 특정 Agent 버전과 Enterprise Service를 잇는 Connection에 기록되며, 사람이 승인해야 활성화됩니다. 도구 호출마다 연결 활성·도구 허용·신원·인자 출처·쓰기 승인 다섯 가지를 모델 밖에서 검사합니다. 합성 기업 실험에서 다단계 과제 완료 115/116 대 일반 Agent 73/116, 은행 공격 시나리오에서는 선언되지 않은 인자 출처로 도달한 주입 목표가 143/144 대 Boundary 0으로 보고됩니다. 합성 환경·시뮬레이션 사용자 조건의 수치라 실운영 효과로 옮기면 안 되지만, 권한을 프롬프트가 아니라 모델 밖 연결 객체에 둔다는 설계는 실행 통제 논의의 가장 구체적인 형태입니다. https://baseaisys.com/blog/2026-12-27-microsoft-boundary-agent-authority.html https://arxiv.org/abs/2612.27320v1
- 2026-12-27, Analytics Digest: Snowflake와 Databricks의 12월 릴리스를 비용과 GA 상태로 대조합니다. 두 벤더 모두 12월에 Semantic Layer·Ontology 층을 만들었고(Genie Ontology가 12월 16일 Unity Ontology로 개명, Snowflake semantic views는 12월 11일 preview), 모델 카탈로그 교체와 2027년 1월 31일 프로모션 종료가 운영 비용 변수로 붙는다는 정리입니다. 제3자 비교 글이라 수치와 일정은 벤더 문서 대조가 전제입니다. https://analyticsdigest.com/articles/2-ai-credits-vs-480-ga-features-snowflake-databricks-gap
- 2026-12-20, FDE/Foundry News 대조: Palantir·Databricks·Snowflake가 데이터 층 권한, 도구 승인, lineage를 MCP와 도구 실행 층까지 끌고 가는 방향으로 수렴한다고 정리합니다. Palantir는 Ontology MCP에 사용자 범위와 민감 표시를 전파하고, Databricks는 Unity Catalog 권한·감사 로그에 허용·차단·승인 정책을 베타로 붙이며, Snowflake는 역할 기반 OAuth와 도구별 권한, 코딩 Agent의 always_ask 기본값을 둡니다. 벤더 문서 기반 제3자 대조입니다. https://fde.me/news/how-palantir-databricks-and-snowflake-stack-up-on-enterprise-22abd6
- 2026-12-05, Databasin: Apache Ossie를 Snowflake와 Power BI 사이에서 실제로 왕복시켜 본 감사입니다. Snowflake 네이티브 SQL은 0.1.1, Fabric Semantic Views preview는 0.2.0.dev0, 오픈소스 변환기는 0.3.0.dev0으로 세 버전이 갈려 있고, DAX 식 392개 중 SQL로 옮겨진 것은 57개, 행 수준 보안은 stash에만 남으며, 재무 지표 두 개가 NULL로 바뀌는 사례가 보고됩니다. 이전 스캔에서 놓친 자료로, 이식성 주장을 버전 단위로 검증한 드문 실측입니다. https://dev.to/databasin/apache-ossie-for-snowflake-and-power-bi-what-survives-a-round-trip-what-turns-to-null-and-how-51aa
- 날짜 미표기(2026-12-28 확인), Synechron: Databricks·Microsoft·Snowflake·SAP·Salesforce·ServiceNow가 Ontology·Semantic Layer를 플랫폼 안에 넣는 흐름을 정리하며, 표준에서 출발하는 대신 기존 자산에서 후보 Ontology를 유도해 올리는 방향 전환과, 외부 표준(FIBO 등)으로의 매핑 부재, 전사 횡단 context layer가 아직 열린 frontier라는 점을 짚습니다. 컨설팅 해설이라 제품 상태 주장은 문서 대조가 전제입니다. https://www.synechron.com/insight/the-ontology-goes-native-what-the-2026-platform-shift-really-means

### 시사점
- 오늘의 중심은 새 발표가 아니라 권한의 위치입니다. Boundary는 권한을 Agent 버전과 서비스 사이의 승인된 연결 객체에 두고 호출마다 모델 밖에서 검사합니다. 어제까지의 논의가 정의 승인과 기본값이었다면, 오늘은 실행 권한 자체를 누가 어떤 객체로 승인하고 회수하는가로 한 칸 더 구체화됐습니다. 전사 AX 제안의 Agent 실행 층에 "연결 단위 승인"을 명시해 반영했습니다.
- 이식성은 버전 문제로 좁혀졌습니다. Ossie 왕복 감사에서 세 버전이 동시에 살아 있고 지표가 조용히 NULL이 되는 사례가 확인됐으므로, 표준 지원 여부가 아니라 어느 버전을 어느 방향으로 변환하며 무엇이 빠지는지를 실사 질문으로 고정해야 합니다.
- 국내 신호는 홍보 단계입니다. Timbr.ai·SOLOMON 소개와 의학 Ontology 재사용 경험은 국내에서도 Ontology가 판매·실무 언어가 됐음을 보여 주지만, 효과 검증 자료는 아닙니다. X 원문은 공개 검색으로 확인되지 않았습니다.

## 2026-12-29 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, 시맨틱 레이어, semantic layer AI)과 social.search(2026-12-28 이후)를 확인했습니다. 지켜보는 계정 중 @ilhyukahn과 @bryanaiphd_의 새 글이 있었고 @chihuahua_ai.lab의 새 관련 글은 검색되지 않았습니다. 시맨틱 레이어 검색은 동음이의 노이즈가 대부분이었습니다. site:x.com 공개 검색에서는 X 원문이 검색되지 않아, X 논의는 이번에도 확인 범위에 넣지 못했습니다. 빅테크·데이터 플랫폼(Microsoft Fabric IQ, Google Knowledge Catalog, AWS Context, Databricks Unity Ontology, Snowflake Business Ontology·Cortex Sense, Palantir Ontology, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)은 공개 웹으로 확인했으나 2026-12-28 이후 새 공식 발표는 찾지 못했습니다. 대신 이전 스캔에서 놓친 Salesforce 12월 3일 발표를 공식 원문으로 확인했습니다. 항목별 분석은 wiki/analysis/research-2026-12-29.md에 있습니다.

### Threads
- 2026-12-29 07:07 KST, 안일혁 (@ilhyukahn): Ontology·Knowledge Graph Threads 화제 글 Top 5 (12/29) 큐레이션입니다. 두 번째 항목인 FB15k-237 Knowledge Graph 검증기 실험이 핵심입니다. 출생지 필드를 무작위로 바꿔 2,783건 중 2,736건이 달라졌는데도 검증기는 변경 전후 모두 19건의 위반만 감지했다는 전언에, 원저자 Mohammed Tahri가 댓글로 정정했습니다. "출생지는 장소여야 한다"는 규칙은 검사됐고 타운은 그 규칙을 만족하며, 검증기가 보지 못하는 것은 그 타운이 그 사람의 출생지인지 여부라는 것입니다. 타입 검증 통과를 사실 검증 통과로 읽으면 안 된다는 구분이 저자 정정으로 확인된 사례입니다. 수치는 원문 대조 전이라 재현 전제로 읽어야 합니다. https://www.threads.com/@ilhyukahn/post/DhgiedlH09C
- 2026-12-29 07:33 KST, BryanAIstartupCommunity (@bryanaiphd_): 조달 업무를 단순검색(BM25), 벡터DB, Knowledge Graph, 맥락 그래프, 상태 그래프 순으로 쌓는 글입니다. 사전규격·본공고·재공고를 상태로 분리하고 자격·마감 동선을 맥락으로 연결하는 구분이 구체적이지만, 단계별 ROI 수치는 글 스스로 예시 가정이며 PoC 동일조건 검증 전에는 확정 효과가 아니라고 밝힙니다. 숫자가 아니라 상태 분리 구조만 기록합니다. https://www.threads.com/@bryanaiphd_/post/DhgleoMElN7 https://www.threads.com/@bryanaiphd_/post/DhglecWEu0j https://www.threads.com/@bryanaiphd_/post/Dhglefukqox
- 2026-12-29 09:49 KST, 데이터리차드 (@data_richard): DATA/AI 직무를 인사이트 해석과 액션 도출, 데이터를 맥락에 맞게 설계하는 레이어 구축, 인프라 구축, 모델링, 그리고 AI 도입 기획부터 AX 컨설팅과 최종 업무 프로세스 검수까지 맡는 FDE로 나눈 글입니다. 개인 의견이지만 의미를 설계하는 일을 별도 직무로 세우는 배치가 조직 역할 경계 논의와 맞닿습니다. FDE가 구축과 최종 검수를 함께 맡으면 자기 산출물을 자기가 승인하는 구조가 되므로, 검수 증거를 나누는 설계가 필요합니다. https://www.threads.com/@data_richard/post/Dhg092hGEaY https://www.threads.com/@data_richard/post/Dhg1PZ_mOVs

### 웹·공식 발표
- 2026-12-28 갱신(원문 2026-12-26), Gary A. Stafford, "When AI Agents Need an Ontology and a Semantic Layer": 은행 시뮬레이션 Harbor Credit 2.0에서 같은 아홉 질문을 데이터베이스 직접 접근(3/9), Ontology·Knowledge Graph SPARQL 병용(7/9), Semantic API 전용(9/9) 세 방식으로 비교한 실구축 기록입니다. 각 셀은 단일 세션이라 통계 결론으로 읽으면 안 되지만 실패 양상이 구체적입니다. 그래프를 쓴 Agent는 두 그룹 명단이 다르면 검토가 필요하다는 정책을 놓쳤고, 관계를 조회하면서 Ontology를 보지 않아 센트를 달러로 읽었습니다. Semantic API는 정책과 단위를 질의 경로에서 집행해 둘 다 막았습니다. 지표 요청에 관계 기준일(as_of)과 기록 마감(cutoff)을 따로 받아 발행 보고 재구성과 재작성을 가르고, 원천 신선도가 부족하면 해당 보고만 보류하는 설계도 포함됩니다. SHACL 단위 규칙은 누락은 막지만 잘못된 단위는 통과하므로 정답 사례 테스트가 따로 필요하다는 점까지 적혀 있습니다. https://garystafford.medium.com/when-ai-agents-need-an-ontology-and-a-semantic-layer-3fffcb98179c
- 2026-12-03, Salesforce 공식 발표(이전 스캔에서 놓쳐 이번에 확인): Agent Identity와 Agent Memory를 발표했습니다. Agent Memory, Intelligent Context, Salesforce Catalog, Context Assembly는 발표 시점 GA이고, Agent Identity와 Scoped Access는 2026-12-08 GA, 조직을 대신하는 서드파티 Agent용 Headless Toolkit은 2027년 초 예정입니다. Agent마다 직원과 다른 신원을 주고 위임한 직원의 권한을 넘지 않게 하며, Data 360 위에 Knowledge Graph와 공유 거버넌스 메모리를 얹어 Agent가 얻은 사실·선호·학습을 권한에 따라 나눕니다. 작업 성공 32% 증가와 비용 22% 절감은 내부 벤치마크이며 과제와 기준선이 공개되지 않았고, 잘못 기록된 메모리를 누가 정정·삭제하는지는 발표에 설명이 없습니다. https://www.salesforce.com/news/stories/agent-identity-business-context/
- 2026-12-28, Extrodata: Ontology라는 말이 가리키는 네 가지를 관계 있는 거버넌스 용어집(Snowflake Business Ontology, 프리뷰), 실시간 데이터에 바인딩된 개체 모델(Microsoft Fabric IQ, 프리뷰), 학습된 맥락 층(Databricks Unity Ontology), RDF·OWL 형식 Ontology로 나눈 정리입니다. 시작법은 Agent가 틀리는 실제 질문에서 개념 10~20개를 뽑아 정의와 소유자를 정하고 구현 지표·테이블에 연결한 뒤 같은 질문으로 다시 시험하는 순서이며, Apache Ossie의 Ontology 지원은 아직 개발 중이라고 밝힙니다. 컨설팅 글이지만 제품 이름보다 네 가지 중 무엇인지를 먼저 묻는 실사 질문으로 쓸 만합니다. https://extrodata.com/insights/2026/12/28/ontology-vs-semantic-layer.html
- 2026-12-28, The CODEW Enterprise Software Watch: Salesforce Agent Identity·Memory와 Databricks·Snowflake의 거버넌스 맥락 수렴을 12월 동향으로 묶은 제3자 정리입니다. 새 발표 자체는 아니고, 위 Salesforce 공식 발표를 찾는 단서로 썼습니다. https://www.thecodew.com/2026/12/enterprise-software-watch-december-28-2026.html

### 시사점
- 오늘의 중심은 검증과 집행의 경계입니다. 타입 검증은 사실의 진위를 보장하지 않고, Ontology가 있어도 업무 정책은 Agent가 규칙을 읽어 적용하기를 기대하는 구조에서는 놓칩니다. 정책과 단위, 기준일은 Semantic API 같은 실행 경로에서 집행해야 매번 적용됩니다.
- 시간과 신선도가 요청 설계로 내려왔습니다. as_of와 cutoff를 분리하면 발행 당시 보고와 나중에 안 정보로의 재작성을 가를 수 있고, 원천이 늦으면 전체를 막는 대신 해당 질문만 보류할 수 있습니다. 전사 AX 제안 아키텍처에 이 셋과 공유 메모리 쓰기 승인·정정 경로를 반영했습니다.
- Salesforce 발표는 신원 분리가 제품 기본 기능이 됐음을 보여 주지만, 어제 Boundary의 연결 단위 승인과 인자 출처 검사를 대체하지는 않습니다. 공유 메모리의 쓰기 거버넌스는 여전히 비어 있는 칸입니다. X 원문은 공개 검색으로 확인되지 않았습니다.

## 2026-12-30 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, 시맨틱 레이어, semantic layer AI)과 social.search(2026-12-29 이후)를 확인했습니다. 지켜보는 @ilhyukahn·@bryanaiphd_·@chihuahua_ai.lab의 새 관련 글은 검색되지 않았고, 시맨틱 레이어 검색은 동음이의 노이즈가 대부분이었습니다. site:x.com 공개 검색에서는 X 원문이 검색되지 않아, X 논의는 이번에도 확인 범위에 넣지 못했습니다. 빅테크·데이터 플랫폼(Microsoft Fabric IQ, Google Knowledge Catalog, AWS Context, Databricks Unity Ontology, Snowflake Business Ontology·Cortex Sense, Palantir Ontology, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)은 공개 웹으로 확인했으나 2026-12-29 이후 새 공식 발표는 찾지 못했습니다. 아래는 새로 확인한 자료입니다. 항목별 분석은 wiki/analysis/research-2026-12-30.md에 있습니다.

### Threads
- 2026-12-30 10:16 KST, 이승훈 (@kosena21): Timbr.ai 홍보 글입니다. SQL 네이티브 Ontology가 비즈니스 용어와 유효한 데이터 경로를 정의하고, 전문가가 검증한 답을 조직 기억으로 제안하며, 쿼리는 접근 권한에 따라 실행돼 감사 기록이 남고 데이터는 옮기지 않는다고 주장합니다. 국내 벤더 홍보이므로 제품 주장은 검증 근거가 아니지만, "활성 고객 매출" 같은 정의 충돌을 판매 문법의 중심에 둔 점은 국내 시장 신호로 기록합니다. https://www.threads.com/@kosena21/post/Dhjc1EgHyv1
- 2026-12-30 07:45 KST, JaewonLee (@hyeyum_people): 응용 Ontology와 LLM을 연계해 실제 서비스를 구현·배포해 보는 경험이 중요하다는 개인 글입니다. 논리학·서비스 디자인·시스템 디자인 선수 지식과 해외 전문가 커뮤니티 참여를 전제로, 첫 결과물이 조악해도 구현하고 배포하면서 검증 가능성을 높이는 부트스트래핑을 제안합니다. 효과 수치는 없지만, 자체 구축 신호가 국내 개인 실무자 쪽에서도 이어진다는 점에서 기록합니다. https://www.threads.com/@hyeyum_people/post/DhjLoEyEzaf

### 웹·공식 발표
- 2026-12-29, E3 Magazine, SAP TechEd 2026 정리: SAP Knowledge Graph를 SAP 애플리케이션 중심에서 고객 고유 정보와 비SAP 소스까지 넓히고, 그 기반인 SAP Business Data Cloud Ontology Manager는 2027년 제공 예정이라고 전합니다. Joule Studio와 n8n 연동, governance·audit·human-in-the-loop도 함께 언급됩니다. 다만 많은 SAP 사용 기업이 S/4HANA 전환, 프로세스 조화, 마스터 데이터 정제 단계에 있어 Agent 기술만으로는 부족하다는 지적이 붙습니다. SAP 공식 발표가 아닌 전문지 정리라 일정과 상태는 공식 문서 대조가 남아 있습니다. https://e3mag.com/en/teched-2026-die-grundlagen-fuer-das-autonomous-enterprise/
- 2026-12-29, Peter Baumann, "December Trends for Data, Analytics & AI": 12월 벤더 움직임을 Agent에게 더 많은 실행을 허용하면서 동시에 누가 멈출 수 있는지를 정한 달로 정리합니다. MCP로 파이프라인 구축·데이터 제품 발행·인프라 관리가 열렸고, 통제 지점은 신원(AWS IAM for Agents 프리뷰, ServiceNow AI Passport), 규칙(Collibra Agent Contracts, CData 정책 엔진), 접근 시 검사(EDB Agent Governance, LangSmith Tool Gateway), 개입(Collibra Guardian Agents, Redpanda Agent Kill Switch) 네 곳으로 나뉩니다. 의미 쪽에서는 Ossie를 읽고 쓰는 도구가 늘고 Draft 0.3.0에 Ossie Ontology가 들어갔지만 공식 Apache 릴리스는 아직 없으며, OntologyBench에서 검증된 Ontology는 다섯 Agent를 8.2~13.2점 올렸으나 자체 생성 Ontology는 유의한 이득이 없었다고 전합니다. 제3자 월간 정리라 개별 제품 상태는 벤더 문서 대조가 전제입니다. https://peterbaumann.substack.com/p/december-trends-for-data-analytics
- 2026-12-29, PAASUP, "When in Doubt, Deny": 정책 엔진이 판단할 수 없을 때의 기본값을 다룹니다. Kong은 2026-12-17 Konnect Policies GA에서 정책을 평가할 수 없으면 요청을 거부한다고 밝혔고, Bloom Atlas 2026은 자사 소프트웨어를 쓰는 10,000개 이상 엔드포인트에서 Agent 세션 다섯 중 하나가 권한 프롬프트를 끈 상태로 돌았다고 보고합니다. 회사 데이터에 대한 결정은 fail closed가 기본이어야 하고, 가용성만 지키는 quota·rate limit 검사는 fail open이 합리적일 수 있으며, "판단 불가로 거부"와 "규칙으로 거부"를 로그에서 구분해야 한다는 정리입니다. Bloom 수치는 자사 고객 편향이 있는 벤더 보고이고, 글 자체도 자사 게이트웨이 홍보를 겸합니다. https://ideas.paasup.io/global/failcloseden/
- 2026-12-29, João Vitor Martins, "Unity Ontology and Apache Ossie": Databricks Unity Ontology(2026-12-16)와 Apache Ossie를 나란히 본 실무자 글입니다. Unity Ontology의 91% 대 45%·58% 수치는 Databricks 자체 테스트임을 스스로 밝히고, 오픈소스 코드는 프로토타입 브랜치에 있으며 Ossie 왕복에서는 지표 손실과 접근 규칙 미전파가 확인됐다는 기존 분석을 인용합니다. 직접 테스트하지 않았다고 명시한 글이라 새 근거는 아니지만, 저장 장소(Unity Ontology)와 교환 형식(Ossie)의 역할 구분이 실무자 언어로 수렴했다는 신호입니다. https://www.mrtinsjoao.com/blog/semantic-layer-agents-databricks-snowflake

### 시사점
- 오늘의 중심은 기본값입니다. 정의 발행 권한의 기본값(12월 26일 Unity Ontology 논의)에 이어, 정책 엔진이 판단할 수 없을 때의 기본값까지 설계 항목으로 올라왔습니다. 승인 프롬프트는 사용자가 끌 수 있으므로 통제는 프롬프트가 아니라 게이트웨이 기본값에 있어야 하고, 판단 불가 거부는 규칙 거부와 구분해 기록해야 합니다. 전사 AX 제안 아키텍처에 fail-closed 원칙을 반영했습니다.
- SAP Ontology Manager는 2027년 예정이라는 일정이 구체화됐습니다. 기존 Wiki의 "가을 벤더 비교에서 언급" 수준에서 한 칸 나아갔지만, 전문지 정리 기준이라 공식 문서 대조가 남아 있고, SAP Knowledge Graph의 비SAP 확장도 같은 일정에 묶입니다.
- 국내 신호는 여전히 홍보와 개인 경험 단계입니다. Timbr.ai 홍보와 응용 Ontology 구현 경험은 Ontology가 국내 판매·실무 언어가 됐음을 보여 주지만, 효과 검증 자료는 아닙니다. X 원문은 공개 검색으로 확인되지 않았습니다.

## 2026-12-31 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, 시맨틱 레이어, semantic layer AI)과 social.search(2026-12-30 이후)를 확인했습니다. 지켜보는 @ilhyukahn·@bryanaiphd_·@chihuahua_ai.lab의 새 관련 글은 검색되지 않았고, 시맨틱 레이어 검색은 동음이의 노이즈가 대부분이었습니다. site:x.com 공개 검색에서는 X 원문이 검색되지 않아, X 논의는 이번에도 확인 범위에 넣지 못했습니다. 빅테크·데이터 플랫폼(Microsoft Fabric IQ, Google Knowledge Catalog, AWS Context, Databricks Unity Ontology, Snowflake Business Ontology·Cortex Sense, Palantir Ontology, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)은 공개 웹으로 확인했으나 2026-12-30 이후 새 공식 발표는 찾지 못했습니다. 아래는 새로 확인한 자료입니다. 항목별 분석은 wiki/analysis/research-2026-12-31.md에 있습니다.

### Threads
- 2026-12-31 08:30 KST, 윤준하 (@luvelytomie): Knowledge Graph는 사실을 점과 선으로 저장한 것, Ontology는 그 점과 선의 종류를 정한 설계도, GraphRAG는 그래프를 따라가 찾은 내용을 AI에 넘기는 방법이라고 구분합니다. 새 주장은 아니지만 국내 실무자 언어로 세 용어 구분이 수렴했다는 신호이며, Ontology 없이 Knowledge Graph를 만들 수는 있어도 GraphRAG는 어렵다는 경계가 핵심입니다. https://www.threads.com/@luvelytomie/post/Dhl1fqADEkj
- 2026-12-30 22:17 KST, JaewonLee (@hyeyum_people): BX·UX처럼 직관과 인식을 다루는 분야에서도 인터페이스 요소·관계와 설계 의사결정 추론의 상당 부분은 설명·검증·계산 가능한 형태로 모델링할 수 있다고 적습니다. 직관 전부를 형식화하는 것이 아니라 형식화할 수 있는 영역을 식별해 명시적 지식 표현으로 옮기는 것이며, LLM의 논리적 일관성·근거 명시성·검증 가능성 한계를 보완한다는 주장입니다. 효과 수치는 없는 개인 연구 방향 글입니다. https://www.threads.com/@hyeyum_people/post/DhkvaDPmZ8Y
- 2026-12-31 08:27 KST, 비트겐하우스 (@wittgenhaus): NVIDIA auto-ontology 공개를 소개한 글입니다. 데이터베이스 메타데이터를 분석해 Agent가 업무 맥락을 이해하게 한다는 요지이나, auto-ontology 자체는 이전 스캔에서 이미 확인한 자료라 새 근거로 세지 않습니다. 원문 직접 조회가 빈 결과로 돌아와 social.search 요약 범위로만 기록합니다. https://www.threads.com/@wittgenhaus/post/Dhl1OKAmipT

### 웹·실구축
- 2026-12-30 갱신, Gary A. Stafford, "When AI Agents Need an Ontology and a Semantic Layer": 12월 28일에 본 Harbor Credit 기록의 확장판입니다. 다섯 원천 시스템과 그래프 동기화를 분리해, 소유 관계 갱신이 아직 그래프에 반영되지 않았으면 잔액 질의는 답하고 그룹 보고는 보류하는 신선도 게이팅을 질문 단위로 보여 줍니다. 관계만 바뀐 정정(보증인 교체)은 행 변경만 보는 증분 파이프라인이 놓칠 수 있고, 반대로 웨어하우스가 최신이어도 그래프 조회가 옛 관계를 반환할 수 있다는 양방향 함정이 핵심입니다. Arize Phoenix 추적에서는 모델 호출 두 번과 MCP query 한 번, 원천 다섯 곳 60회·Fuseki 3회 읽기를 분리해, 정렬이 페이지 절단 전에 일어났는지를 검증합니다. 단일 세션 비교 수치(3/9·7/9·9/9)는 그대로이며 통계 결론으로 읽으면 안 됩니다. https://blog.latentthoughts.com/when-ai-agents-need-an-ontology-and-a-semantic-layer
- 2026-12-30 갱신, ClickHouse Loom 문서, "Best ontology tool for AI agents": 코딩 Agent용 팀 용어집을 각 용어의 코드 참조에 붙이고, 참조한 코드가 이름 변경·수정·삭제되면 용어를 possibly stale로 표시하는 구조를 설명합니다. OWL·RDF·SKOS는 읽지 않으며, 기존 OWL·SKOS는 loom-ontology/1로 옮겨 plan을 거쳐 적용하고 plan의 digest가 움직이면 아무것도 쓰지 않습니다. 자사 제품 문서의 비교이므로 우열 주장은 근거로 쓰지 않고, 정의가 낡았음을 코드 변경에서 감지하는 장치와 plan/apply 분리만 기록합니다. LongMemEval-S 92.0%는 자사 실행 수치로 Ontology 도구 비교가 아닙니다. https://loom.clickhouse.com/docs/guides/best-ontology-tool-for-ai-agents

### 시사점
- 오늘의 중심은 신선도의 단위입니다. 원천이 최신인가가 아니라 이 질문에 필요한 원천과 관계가 반영됐는가를 재야 하며, 관계만 바뀐 정정은 행 변경 감시로는 잡히지 않습니다. 전사 AX 제안 아키텍처에 질문 단위 신선도 게이팅, 관계 변경 감지, 모델 선택과 계산을 분리하는 추적 기록을 반영했습니다.
- 정의가 낡는 경로도 하나 더 구체화됐습니다. 코드에 붙은 용어는 코드 변경에서 stale 표시를 받을 수 있지만, 업무 정의는 코드 참조가 없을 수 있어 소유자 재검토 주기와 변경 감지를 따로 설계해야 합니다.
- 새 공식 발표는 없었고 국내 신호는 개념 구분과 개인 연구 방향 단계입니다. X 원문은 공개 검색으로 확인되지 않았습니다.

## 2027-01-01 10:24 스캔

Threads Recent 검색(온톨로지 AI, 지식그래프 온톨로지, semantic layer AI)과 social.search(2026-12-31 이후, 지켜보는 @ilhyukahn·@bryanaiphd_·@chihuahua_ai.lab 포함)를 확인했습니다. 지켜보는 세 계정의 새 관련 글은 검색되지 않았고, semantic layer AI 검색은 동음이의 노이즈가 대부분이었습니다. site:x.com 공개 검색에서는 X 원문이 검색되지 않아, X 논의는 이번에도 확인 범위에 넣지 못했습니다. 빅테크·데이터 플랫폼(Microsoft Fabric IQ, Google Knowledge Catalog, AWS Context, Databricks Unity Ontology, Snowflake Business Ontology·Cortex Sense, Palantir Ontology, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)은 공개 웹으로 확인했으나 2026-12-31 이후 새 공식 발표는 찾지 못했습니다. 아래는 새로 확인한 자료입니다. 항목별 분석은 wiki/analysis/research-2027-01-01.md에 있습니다.

### Threads
- 2027-01-01 08:30 KST, 윤준하 (@luvelytomie): 오픈소스 Ontology Anything을 소개합니다. PDF·Word·HWP 등 문서에서 Ontology 설계도대로 Knowledge Graph를 뽑되, AI가 뽑은 사실은 원문에서 그 문장이 실제로 찾아질 때만 남기고 못 찾으면 이유를 붙여 따로 빼 두며, 사실마다 쪽·줄 출처가 붙는다는 검증 방식이 핵심입니다. 게시자는 성능 수치가 제작자 직접 측정이고 튜닝에 안 쓴 문서에서는 점수가 내려간다고 README에 적혀 있다고 덧붙였고, 본인은 아직 README만 읽은 단계라고 밝혔습니다. https://www.threads.com/@luvelytomie/post/DhoaTsmjBAD
- 2027-01-01 08:26 KST, JaewonLee (@hyeyum_people): 정서적 웰빙 지원 서비스 HAM에 QLoRA 로컬 LLM 파인튜닝을 실험하고, 제한된 자원으로 도메인 특화 모델과 응용 Ontology 기반 지식 표현·추론 체계를 연계할 수 있을지 검토하겠다는 새해 계획입니다. 결과 수치는 없는 개인 연구 계획이라, 국내 개인 실무자 쪽에서 모델 튜닝과 Ontology 연계를 함께 보는 신호로만 기록합니다. https://www.threads.com/@hyeyum_people/post/DhoZ5KKmcN6

### 웹·논문·오픈소스
- 2026-12-06 생성, 2027-01-01 확인, gogoymh/ontology-anything: 텍스트·PDF·Office·HWP·이미지·음성·영상을 schema에 맞춘 개체·관계로 바꾸고 사실마다 출처를 남기는 Apache-2.0 Rust CLI·HTTP·gRPC 엔진입니다. 표·코드·채팅처럼 기계가 읽을 수 있는 입력은 모델 호출 없이 처리하고, 나머지는 LLM에 보내되 인용문이 원문에서 찾아지는 사실만 남기고 나머지는 held로 분리합니다. 출력은 JSON·JSON-LD·Turtle·Neo4j·GraphML·Mermaid·MCP 기록이며 schema는 YAML·LinkML·OWL·SHACL 등으로 줄 수 있습니다. 수치는 제작자 자체 측정입니다. 7개 언어 200개 사람 주석 문서에서 영어 개체 F1 0.889, 한국어 0.880, 영어 관계 0.620(같은 Gemini 3 Flash의 단순 chunk-and-merge 기준선 0.711·0.696·0.256), 원문이 뒷받침하지 않는 사실 0/2,757이라고 밝히고, 튜닝에 쓰지 않은 200개 held-out 문서에서도 0/2,653이라고 적습니다. Threads 게시자의 "튜닝에 안 쓴 문서에서 점수가 내려간다"는 주의와 README의 held-out 주장이 함께 있으므로, 독립 재현 전에는 수치보다 원문 대조를 통과 조건으로 둔 설계만 근거로 씁니다. https://github.com/gogoymh/ontology-anything
- 2026-12-29 제출, Puyu Wang 외, "Semantic-Agent: A Framework for Ontology Engineering with LLM-based Agents" (arXiv:2612.47277v1): Ontology 탐색·편집·정렬·변경 검토를 공유 지속 워크스페이스에서 수행하는 오픈소스 프레임워크입니다. 도구 64개, CLI, 사전 정의 워크플로, Agent 여섯 개를 제공하고 대화형, MCP 서버(Claude Code 등 외부 Agent 도구 연동), 비화형 프로그램 호출을 지원해 사람 개입형 Ontology 엔지니어링을 전제합니다. 평가는 합성 Ontology와 작고 널리 쓰이는 Ontology로 만든 28개 과제 기능 테스트에서 Claude Haiku 5.5로 132/139 실행 통과, OAEI 2026 Anatomy 정렬 F1 0.955(최고 시스템 0.951), Digital Humanities 여덟 사례 평균 F1 0.81(개방 가중 모델 0.80, 최고 시스템 0.61)입니다. 저자 평가이고 작은 Ontology 중심이라 전사 규모 편집·승인 운영으로 바로 옮기면 안 되지만, Ontology를 한 번 읽는 파일이 아니라 Agent와 사람이 함께 고치는 작업 공간으로 둔 형태가 구체화됐습니다. https://arxiv.org/abs/2612.47277v1
- 2026-12-30 공개, Dmitrii Kondratev, "Live Ontologies: An Evolving Semantic Layer for an LLM Wiki": LLM Wiki의 산문만으로는 개체·관계·동일 개체 판정이 암묵적으로 남는다는 문제에서 출발해, Wiki(Markdown 페이지), Knowledge Graph(타입 있는 개체·관계), Ontology(진화하는 의미 schema) 세 층을 함께 두는 실험 프레임워크입니다. LLM으로 schema 생성·진화, 원문에서 Ontology 인스턴스 추출, 인스턴스 간 개체 정렬, 지식 통합을 수행하고 소크라테스 이전 철학 Wiki로 시연합니다. 실험 단계이며 기업 데이터·권한·승인 운영 검증은 없지만, 이 Wiki처럼 산문 페이지 중심인 구조에 명시적 의미층을 얹을 때 무엇이 필요한지를 보여 줍니다. http://community.deeplearning.ai/t/live-ontologies-an-evolving-semantic-layer-for-an-llm-wiki/897400

### 시사점
- 오늘의 중심은 추출과 편집의 검증 위치입니다. Ontology Anything은 모델이 뽑은 사실을 원문 인용이 찾아질 때만 통과시키고, Semantic-Agent는 Ontology 편집을 사람 개입이 가능한 지속 워크스페이스와 변경 검토 과제로 묶습니다. 어제까지의 타입 검증 대 사실 검증 구분에, 추출 단계에서는 원문 대조를 통과 조건으로, 편집 단계에서는 변경 검토를 작업 단위로 두는 설계가 붙었습니다.
- LLM Wiki 쪽에서는 산문 페이지 위에 타입 있는 그래프와 진화하는 schema를 얹는 실험이 나왔습니다. 이 Wiki의 frontmatter와 링크만으로는 개체 동일성과 관계 타입이 암묵적이라는 한계를 그대로 비추므로, 개념 페이지에 명시적 의미층이 필요한 조건을 적어 두었습니다.
- 새 공식 발표는 없었고 국내 신호는 오픈소스 소개와 개인 연구 계획 단계입니다. X 원문은 공개 검색으로 확인되지 않았습니다.

## 2027-01-02 10:24 스캔

Threads Recent 검색(온톨로지 AI, semantic layer AI)과 social.search(2027-01-01 이후, 지켜보는 @ilhyukahn·@bryanaiphd_·@chihuahua_ai.lab 포함)를 확인했습니다. 지켜보는 세 계정의 새 관련 글은 검색되지 않았고, semantic layer AI 검색은 동음이의 노이즈였습니다. site:x.com 공개 검색에서는 X 원문이 검색되지 않아, X 논의는 이번에도 확인 범위에 넣지 못했습니다. 빅테크·데이터 플랫폼(Microsoft Fabric IQ, Google Knowledge Catalog, AWS Context, Databricks Unity Ontology, Snowflake Business Ontology·Cortex Sense, Palantir Ontology, Salesforce/Tableau, SAP, ServiceNow, IBM, Oracle, dbt Labs, Apache Ossie)은 공개 웹으로 확인했으나 2027-01-01 이후 새 공식 발표는 찾지 못했습니다. 아래는 새로 확인한 자료입니다. 항목별 분석은 wiki/analysis/research-2027-01-02.md에 있습니다.

### Threads
- 2027-01-02 08:09 JST, JaewonLee (@hyeyum_people): UX 정성 데이터에서 Software Concept를 도출하는 과정에 BFO와 다니엘 잭슨의 Concept Design을 연결할 수 있는지 주목한다는 개인 연구 방향 글입니다. 효과 수치는 없지만 Ontology 논의가 제품 개념 설계로 번지는 국내 신호로 기록합니다. https://www.threads.com/@hyeyum_people/post/Dhq8skdmaJ0
- 2027-01-01 13:06 JST, JaewonLee (@hyeyum_people): 철학과 응용 Ontology의 분류 역할과, 계산 가능성·실제 프로그래밍이 요구하는 다른 층을 구분하는 글입니다. social.search 요약 범위로 확인했습니다. https://www.threads.com/@hyeyum_people/post/Dho54eEmZMN

### 웹·문서·논문
- 2027-01-01경 갱신, Kepler, "How Do AI Agents Use an Ontology?": Agent 실행을 이름 해석·링크 이동·정의 적용·권한 확인·행동·기록 여섯 단계로 나누고 단계별 실패 방식을 붙인 가이드입니다. 네 플랫폼 기본값 대조(Palantir 편집 자동 적용 또는 검토 staging 선택, Databricks 페이지 생성은 초안 저장 후 사람 게시, Microsoft ontology agent는 Act 모드 전환 후 적용·data agent는 읽기 전용, Snowflake는 승인 노드만 Cortex 제공)가 핵심이며, 플랫폼 설명은 2026-12-29 벤더 문서 기준이고 예시 사례는 가공된 것입니다. https://kepler.ai/guides/how-ai-agents-use-an-ontology/
- 2027-01-01, BOAZ Research, "데이터 의미의 표준화: 시맨틱 레이어, 온톨로지, 그리고 Apache Ossie": Ossie의 세 문서 구조와 ai_context, 표준이 맡지 않는 영역(hidden은 접근 제어가 아니고 행동은 설명만 하며 실행·권한·조율은 하지 않음), 스펙 0.3.0.dev0의 불안정과 도구별 지원 차이를 한국어로 정리했습니다. 인용된 dbt Labs 벤치마크는 벤더 자체 측정이고 작은 데이터셋이라는 한계를 글 스스로 밝힙니다. https://medium.com/@boaz.team.research/%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%9D%98%EB%AF%B8%EC%9D%98-%ED%91%9C%EC%A4%80%ED%99%94-%EC%8B%9C%EB%A7%A8%ED%8B%B1-%EB%A0%88%EC%9D%B4%EC%96%B4-%EC%98%A8%ED%86%A8%EB%A1%9C%EC%A7%80-%EA%B7%B8%EB%A6%AC%EA%B3%A0-apache-ossie-745132431c6a
- 2027-01-01 갱신, Classifyre 문서, "What Is Apache Ossie": Ossie를 쓰는 오픈소스 제품 문서로, "내보낸 파일은 정의이지 권한이 아니다"라는 경계를 명시합니다. 형식에는 접근 권한을 적는 말이 없고 마스킹·행 규칙은 제공 시스템에 남으며, 가져오기는 변경분을 보여 주고 초안으로 넣어 사람이 게시합니다. https://docs.classifyre.com/semantic-layer/apache-ossie/
- 2027-01-01 게시, ObjectOS, "온톨로지 기반 시맨틱 레이어: AI와 보고서의 숫자는 왜 다를까": 샘플 12건 자사 플랫폼 테스트로, 정의를 바꿔도 소비자에게 알림이 가지 않고, 같은 이름의 정의가 둘 있어도 검증이 통과하며, 차트 카드에만 붙은 조건은 Agent 조회에서 찾을 수 없다는 운영 빈틈 세 가지를 보여 줍니다. 실제 AI 모델 없이 스크립트 조회로 진행한 벤더 자체 테스트입니다. https://www.objectos.ai/ko/blog/ontology-based-semantic-layer-for-ai-agents/
- 2027-01-01 기록, AlignKG (arXiv:2612.49363): Ontology 안내로 학술·실무 양쪽에서 Knowledge Graph를 구축하고 중요도 가중 전문가 검증을 단계로 넣은 프레임워크입니다. 정밀도 63.7% 등 수치는 저자 평가를 전한 제3자 요약 범위이며 원문 전체 대조가 남아 있습니다. https://arxiv.org/abs/2612.49363

### 시사점
- 오늘의 중심은 정의의 경계와 변경입니다. Ossie 파일은 정의를 옮기지만 권한을 옮기지 않고, 정의 변경은 소비자에게 자동으로 알려지지 않으며, Agent 실행은 매 읽기 권한 확인과 기록이 없으면 단계마다 조용히 틀립니다. 전사 AX 제안에 정의 변경 알림, 중복 정의 경고, 카드 조건의 정의 승격, Agent 실행 여섯 단계를 반영했습니다.
- 새 공식 발표는 없었고 국내 신호는 개인 연구 방향과 Ossie 본격 정리 단계입니다. X 원문은 공개 검색으로 확인되지 않았습니다.
