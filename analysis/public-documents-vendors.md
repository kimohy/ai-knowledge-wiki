---
type: Analysis
status: approved
updated: 2026-12-28
owner: Knowledge Hub (제안)
---

# 벤더 공개 문서 파일

각 벤더의 Ontology, Semantic Layer, Knowledge Graph 관련 공개 문서 파일(PDF 등 다운로드 가능한 공식 문서)을 찾은 결과다. 공식 백서와 아키텍처 가이드, 발표 자료를 우선했고, 웹 문서만 있고 파일이 없는 벤더는 없다고 명시했다.

## Databricks

- [The Agentic Supply Chain](https://www.databricks.com/jp/sites/default/files/2026-07/2026-05-eb-the-agentic-supply-chain.pdf) — PDF, 2026-05. Semantic Context와 Knowledge Graph 층을 둔 에이전트 공급망 아키텍처. Unity Ontology 자체의 백서는 찾지 못했다.
- [Healthcare and Life Sciences Forum 발표 자료](https://microsites.databricks.com/sites/default/files/dais/2026/D26S4237IND.pdf) — PDF, 2026-06-17. Genie Ontology 수치와 Semantic Layer 구성이 들어간 행사 발표 자료.

## Snowflake

- [Semantic View: Unlocking Efficient and Trusted AI-powered BI](https://db.cs.washington.edu/events/database_day/2026/slides/li-gao.pdf) — PDF 발표 자료, 2026-03-13, Snowflake 작성. Semantic View 개념과 SQL 인터페이스, OSI 상태. 대학 행사에 공개된 자료다.
- Business Ontology와 Cortex Sense 전용 백서는 찾지 못했다. 발표와 문서 웹페이지가 중심이다.

## Microsoft Fabric IQ

- 공식 백서 PDF는 찾지 못했다. Microsoft Learn 문서와 커뮤니티 블로그가 중심이다. 커뮤니티 첨부 PDF는 파트너 자료라 공식 문서로 세지 않았다.

## Google

- Knowledge Catalog와 OKF 전용 백서 PDF는 찾지 못했다. 공식 블로그, 문서, GitHub 저장소가 중심이다.

## AWS

- AWS Context 전용 백서 PDF는 찾지 못했다. 공식 문서와 Prescriptive Guidance 웹페이지가 중심이다.

## Palantir

- [Palantir Privacy and Governance Whitepaper](https://ia601509.us.archive.org/28/items/palantir-papers/Palantir_Privacy_and_Governance_Whitepaper__1_.pdf) — PDF, 2024. Ontology를 데이터, 로직, action의 의미 층으로 설명한다. 아카이브 사본이다.
- [Enabling Interoperability and Preventing Lock-In with Foundry](https://ia801509.us.archive.org/28/items/palantir-papers/Enabling_Interoperability_and_Embracing_Openness_with_Foundry.pdf) — PDF, 2022. Ontology 정의의 JSON 저장과 RDF/OWL import/export 주장이 들어 있어, 현재 문서의 export 부재와 대조할 가치가 있다. 아카이브 사본이다.
- [Integrated Automotive Quality Management](https://www.palantir.com/assets/xrfr7uokpv1b/7yOD6DpqcVhFqbE4RAch5Q/be331660688a4a89ab22b0f9443f6fc8/QMOS_Whitepaper_F.pdf) — PDF, 2022, Palantir 공식. 품질 Ontology 사례.

## Salesforce/Tableau

- Knowledge Engine 전용 백서 PDF는 찾지 못했다. Tableau 블로그와 Salesforce 제품 페이지가 중심이다.

## SAP

- Knowledge Graph와 Ontology Manager 전용 공식 백서 PDF는 찾지 못했다. SAP News, Architecture Center, 커뮤니티 블로그가 중심이다.

## Denodo

- [Semantics-First Enterprise Data Architecture](https://cdn.www.denodo.com/system/files/document-attachments/WP-Semantics-FirstEnterpriseDataArchitecture-01.pdf) — PDF 백서, 2026. 의미와 저장을 분리하는 아키텍처 제안.
- [Logical Data Fabric](https://www.denodo.com/en/system/files/document-attachments/wp-logicaldatafabric-2022-01_0.pdf) — PDF 기술 백서, 2022. 확장 메타데이터를 가진 Semantic Layer 구성.

## ServiceNow

- [ServiceNow's Blueprint for Agentic Business: The Technical Foundation](https://www.servicenow.com/content/dam/servicenow-assets/public/en-us/doc-type/brief/servicenow-blueprint-for-agentic-business-the-technical-foundation.pdf) — PDF, 2026, 공식. Context Engine과 CMDB가 운영 현실을 세우는 구조.

## IBM

- [Conversational GUI for Semantic Automation Layer](https://ceur-ws.org/Vol-3632/ISWC2023_paper_514.pdf) — PDF 논문, ISWC 2023, IBM Research. watsonx.data Semantic Automation Layer의 네 구성 요소. 제품 백서가 아니라 연구 논문이다.

## Oracle

- [Oracle Database 11g Semantic Technologies](https://www.oracle.com/technetwork/database/semantic11g-dataint-twp-133062.pdf) — PDF 백서, 2009-09, 공식. RDF/OWL 저장과 추론. Enterprise Ontologies 전용 최신 백서는 찾지 못했다.

## dbt Labs

- Semantic Layer와 Apache Ossie 전용 백서 PDF는 찾지 못했다. 공식 문서와 릴리스 노트가 중심이다.

## 읽는 법

파일 문서가 있는 벤더는 Denodo, ServiceNow, Palantir처럼 아키텍처를 문서로 파는 쪽이고, Databricks와 Snowflake는 행사 발표 자료가 그 자리를 대신한다. Microsoft, Google, AWS, Salesforce/Tableau, SAP, dbt Labs는 웹 문서 중심이라, 실사에서는 문서 파일보다 공식 문서의 기본값과 릴리스 노트를 봐야 한다. 오래된 백서(Palantir 2022, Oracle 2009)는 현재 제품 상태의 근거가 아니라 주장의 변화 추적용이다.
