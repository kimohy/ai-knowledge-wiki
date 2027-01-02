---
type: Index
title: AI 지식화 Wiki
status: approved
updated: 2027-01-02
owner: Knowledge Hub (제안)
---

# AI 지식화 Wiki

스크랩은 날짜순으로 쌓인다. 이 Wiki는 같은 자료를 개념, 벤더, 판단 기준으로 다시 엮은 층이다. 새 자료가 들어오면 스크랩에 원본 요약을 남기고, 여기서 해당 페이지를 고친다. 어느 페이지가 바뀌었는지가 그날의 지식 변화다.

## 개념
- [Ontology](concepts/ontology.md) — 무엇이 있고 어떻게 연결되며, 어떤 결론을 도출할 수 있는가
- [Semantic Layer](concepts/semantic-layer.md) — 지표를 어떻게 계산하는가
- [Knowledge Graph](concepts/knowledge-graph.md) — 실제 연결된 사실
- [Context Layer](concepts/context-layer.md) — 소유자, 출처, 규칙, 최신성
- [OKF와 Apache Ossie](concepts/okf-ossie.md) — 맥락 파일과 계산 파일의 분리
- [LLM Wiki](concepts/llm-wiki.md) — 이 Wiki 자체의 운영 방식
- [MCP](concepts/mcp.md) — Agent가 정의에 닿는 통로

## 벤더
- [Databricks](vendors/databricks.md) · [Snowflake](vendors/snowflake.md) · [Microsoft Fabric IQ](vendors/microsoft-fabric-iq.md) · [Google](vendors/google.md) · [AWS](vendors/aws.md) · [Palantir](vendors/palantir.md) · [Salesforce/Tableau](vendors/salesforce-tableau.md) · [SAP](vendors/sap.md) · [Denodo](vendors/denodo.md)

## 전사 AX 제안
- [제안 개요](proposal/index.md) · [로드맵](proposal/roadmap.md) · [다섯 조직](proposal/organizations.md) · [아키텍처](proposal/architecture.md) · [결정 요청](proposal/decisions.md)

## 심층 분석
- [인사이트 보고서](analysis/insight-report.md) · [LLM Wiki 프로토타입](analysis/llm-wiki-prototype.md) · [Google Knowledge Compiler 분석](analysis/knowledge-compiler.md) · [참조 심층 확인: 개념](analysis/reference-deepdive-concepts.md) · [벤더](analysis/reference-deepdive-vendors.md) · [논문·표준](analysis/reference-deepdive-research.md) · [공개 문서: 벤더](analysis/public-documents-vendors.md) · [개념](analysis/public-documents-concepts.md) · [논문·사례](analysis/public-documents-research.md)
- [근거 등급 지도](analysis/evidence-map.md) · [논의의 이동](analysis/timeline.md) · [벤더 대조](analysis/vendor-comparison.md) · [자료 간 모순 판정](analysis/contradictions.md) · [AX 제안에 대한 함의](analysis/implications.md) · [연구 공백](analysis/research-gaps.md) · [2027-01-02 스캔 분석](analysis/research-2027-01-02.md) · [2027-01-01 스캔 분석](analysis/research-2027-01-01.md) · [2026-12-31 스캔 분석](analysis/research-2026-12-31.md) · [2026-12-30 스캔 분석](analysis/research-2026-12-30.md) · [2026-12-29 스캔 분석](analysis/research-2026-12-29.md) · [2026-12-28 스캔 분석](analysis/research-2026-12-28.md) · [2026-12-27 추가 리서치: 소셜](analysis/research-2026-12-27-social.md) · [벤더](analysis/research-2026-12-27-vendors.md) · [논문·표준](analysis/research-2026-12-27-research.md)

## 판단 기준
- [실패 유형 진단](playbooks/failure-diagnosis.md) — 어느 층이 필요한지 가르는 순서
- [벤더 실사](playbooks/vendor-due-diligence.md) — 발표를 어디까지 믿을지 묻는 질문
- [정의 승인과 소유](playbooks/definition-ownership.md) — 누가 만들고 승인하고 유지하는가
- [열린 질문](playbooks/open-questions.md) — 아직 답이 없는 것

## 원본
- 날짜순 스크랩: [sources/scan.md](sources/scan.md)
- Looker MCP 구조: [sources/looker-mcp.md](sources/looker-mcp.md)
- OKF·Ossie 분석: [sources/okf-ossie.md](sources/okf-ossie.md)
- LLM Wiki 구성안: [sources/llm-wiki-architecture.md](sources/llm-wiki-architecture.md)

## 운영 규칙
- 페이지마다 frontmatter에 type, status, updated, owner를 둔다.
- 새 자료는 스크랩에 먼저 기록하고, 영향받는 Wiki 페이지를 같은 날 고친다.
- 벤더 수치는 주장으로 표시하고, 프리뷰와 GA를 구분한다.
- 낡은 내용은 지우지 않고 status를 stale로 바꾸거나 무엇이 바뀌었는지 적는다.
- 중복 페이지를 만들지 않는다. 같은 개념은 한 페이지에서 자란다.
