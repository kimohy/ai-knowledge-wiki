---
type: Entity
title: Databricks
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# Databricks

플랫폼 네이티브 진영의 대표 주자다. 사람이 모델링한 지식과 사용에서 학습한 지식을 한 층에 두고, 순위를 매겨 Agent에 준다.

## 제품 구성
- modeled knowledge: Unity Catalog 안의 metric views, domains, Pages. 사람이 정의하고 steward가 인증한 쪽이 권위를 갖는다.
- learned knowledge: 대시보드, SQL, 노트북 사용에서 자동 추출한 snippet. 긴 꼬리를 덮지만 인기가 곧 권위는 아니다.
- OntoRank: 권위, 인증 여부, 최신성으로 맥락 순위를 매긴다.
- Genie와 Genie One MCP 서버: 외부 Agent(Claude, ChatGPT, 자체 harness)가 Ontology 도구 다섯 개로 같은 정의를 검색한다.
- OntoBricks(오픈소스, databrickslabs): Unity Catalog 테이블을 OWL, R2RML, SPARQL 지식그래프로 바꾸고 MCP로 노출한다. 산업 표준 Ontology(FIBO, CDISC, IOF, HL7 FHIR) 가져오기와 human-in-the-loop 생성 위저드 지원.

## 시간순 변화
- 2026-11: Genie Ontology GA 보도. 정확도 52%에서 84.5%로 올랐다는 수치는 벤더 자체 벤치마크다.
- 2026-12-10: Genie for Financial Services GA. 신용 리스크, 자금세탁방지 등 다섯 영역마다 패키징된 Ontology를 제공한다. 제조, 유통, 헬스케어는 2027-01 예정. 질문이 빈 Ontology 구축에서 패키지 정의를 어디까지 덮고 누가 승인할지로 옮겨갔다.
- 2026-12-16: Unity Ontology 발표. Genie Ontology를 Unity Catalog 안으로 확장하고 Ontology Manager는 GA, 핵심 구현은 Unity Catalog OSS로 공개한다고 밝혔다.
- 2026-12-23: Genie Search가 Unity Search로 이름 변경. 기존 Genie 사용자는 마이그레이션할 것이 없다고 정리됐다.
- 2026-12-17 보도: 40억 달러 조달 자금을 Unity Ontology와 Genie Agent 개발에 쓰겠다고 밝혔다.

## 승인과 권한 기본값
- Agent가 기여한 맥락은 초안으로 두고 사람이 게시 여부를 정하는 구조라고 발표했지만, 기본값은 다르다. MANAGE PAGES가 기본으로 모든 계정 사용자에게 모든 도메인에 부여되고, 이 권한으로 발행한 Page를 Genie One이 권위 있는 정의로 취급한다는 지적이 있다. 도입 순서는 기능 안내보다 도메인별 권한 회수와 steward 지정이 먼저다.
- 외부 MCP 클라이언트가 draft Page를 쓸 수 있다. 정의가 외부로 나가는 경계도 함께 정해야 한다.
- 외부 Power BI에서 가져온 snippet은 원본 접근권과 무관하게 계정 전체에 보인다.
- Page는 전역 복제 가능성과 고객 관리 키(CMK) 미지원 때문에 규제 데이터를 넣는 자리가 아니다.
- 등록된 MCP의 모든 도구가 기본 노출돼 관리자가 골라야 하며, 승인 정책은 Beta다.
- 학습된 snippet은 직접 고칠 수 없다. 원본 자산을 고치거나 modeled knowledge로 덮거나 접근을 막아야 한다.

## 이식성과 export
- 보도자료는 RDF, OWL, OKF, Apache Ossie import/export 지원을 쓰지만 공식 블로그는 같은 기능을 coming soon으로 표기한다. 문서 기준 Ontology export가 명시되지 않았다는 대조도 있다.
- 오픈소스 구현은 Unity Catalog OSS의 ontology 브랜치 prototype이다. 이름 붙인 구성 요소 12개 중 데이터 모델, Pages API, bulk-ingestion API, MCP 도구, 경량 UI 다섯 개가 브랜치에 있고 태그된 릴리스에 들어간 것은 아직 없다. 자동 snippet 학습, OntoRank, Unity Search 같은 품질 장치의 오픈 상태는 명시되지 않았다.
- OWL import/export는 상용 Ontology Manager GA에서도 아직 제공되지 않는다는 코드 감사 결과가 있다.

## 리전과 프리뷰 경계
- Context Engine은 Beta 미리보기 두 개를 켜야 한다는 감사 지적이 있다. Genie Ontology snippet에 CMK가 없다.
- 서울 리전 지원 여부: 미확인.

## 주장과 한계
- Turing과 만든 벤치마크 91% 대 45%, 58%는 시뮬레이션 환경의 벤더 보고다.
- SNOMED CT 정확도 63%에서 86% 수치는 Genie Ontology가 아니라 Delta 테이블에 합성 환자를 쓴 벤더 테스트다.
- Atlan 반론은 Genie Ontology를 클래스, 공리, 추론 없는 검색 저장소로 분류한다. 형식적 Ontology인지 여부는 정의에 따라 갈린다.
- 승격 검토를 맡을 owner와 steward가 없으면 낡은 메타데이터 프로젝트가 될 위험이 지적됐다.

## 실사 질문
1. MANAGE PAGES 기본 권한을 도메인별로 회수하고 steward를 지정했는가.
2. 태그된 릴리스에 들어간 오픈소스 범위와 품질 장치의 위치는 어디인가.
3. RDF, OWL, OKF, Ossie export가 지금 GA인가, 왕복에서 권한과 승인 상태가 보존되는가.
4. 외부에서 가져온 snippet의 노출 범위와 CMK 지원 계획은 무엇인가.

수치와 정확도 주장은 벤더 자체 측정인 경우가 많으니 [벤더 실사](../playbooks/vendor-due-diligence.md) 기준으로 읽는다. 근거는 날짜순 스크랩(sources/scan.md)에 있다.
