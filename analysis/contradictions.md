---
type: Analysis
title: 모순과 판정
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# 모순과 판정

스크랩을 쌓다 보면 자료끼리 어긋나는 지점이 생긴다. 이 페이지는 그 지점을 모아, 어느 쪽 근거가 더 강한지 판정한다. 판정 기준은 출처의 성격이다. 공식 문서와 코드 감사가 보도자료보다 강하고, 독립 실험이 벤더 자체 벤치마크보다 강하며, 이해관계가 있는 글의 결론은 그 이해관계를 감안해 읽는다. 판정이 서지 않는 것은 미해결로 남긴다.

## Ontology가 정확도를 올리는가

가장 크게 갈리는 수치다. Brian Curry 실험에서는 Knowledge Graph만으로 18/48, Ontology를 얹으면 36/48, Semantic Layer까지 갖추면 48/48이었다. OntologyBench에서는 사람이 검증한 gold Ontology를 주면 모든 solver가 8.2~13.2점 올랐지만, 자동 구축 Ontology는 객관 점수 최대 0.59에 downstream 개선이 없었고 품질이 낮으면 negative transfer까지 일으켰다. AtScale 분석에서는 모델 단독 57.9%, Ontology 추가 59.2%로 개선분이 통계적으로 유의하지 않았고(p=0.73), Semantic Layer 추가에서 92.9%로 뛰었다. NVIDIA Auto-Ontology의 절대 점수는 BIRD-Interact 24.9%, BEAVER 14.1%로 낮다.

판정: 어긋나 보이는 수치들은 조건이 다르다. Curry 실험은 합성 데이터에 규칙을 심어 둔 구조라 층별 역할 분리를 보여주는 데는 강하지만 실무 정확도로 읽으면 안 된다. OntologyBench가 가장 강한 근거다. 기업 데이터 단위 109개와 질문 311개로, 검증된 Ontology는 값을 하고 자동 구축은 그렇지 않다는 두 결론을 한 실험에서 냈다. 다만 gold Ontology가 질문과 스키마를 보고 만든 초안에서 출발했다는 비판이 있어 인과 해석에는 한계가 있다. AtScale 수치는 자사 Semantic Layer를 파는 벤더의 자체 분석이라 방향 참고용이다. 종합하면 "Ontology가 정확도를 올린다"는 검증된 정의일 때만 성립하고, 계산 고정이 필요한 질문에서는 Semantic Layer가 먼저다.

## 벤더 정확도 수치를 믿을 수 있는가

Snowflake 47%에서 83%, Databricks 52%에서 84.5%, Google 약 4배, Databricks와 Turing의 91% 대 45% 같은 수치가 발표마다 나온다. 질문셋이 공개되지 않은 경우가 많고, SNOMED CT 63%에서 86% 수치는 Genie Ontology가 아니라 Delta 테이블에 합성 환자를 쓴 별도 테스트였다는 감사 지적이 있다. AWS Context의 독립 벤치마크에서는 단일 문서 조회는 강했지만 전체 코퍼스를 세는 과제에서 원본을 훑는 방식보다 낮았다.

판정: 벤더 수치는 제품 간 비교 근거로 쓸 수 없다. 조건이 다르고 질문셋이 닫혀 있다. 쓸 수 있는 것은 수치의 방향이 아니라 실패 양상이다. 집계와 완전성 질문에서 무너진다는 독립 벤치마크 결과처럼, 어디서 틀리는지를 보여주는 자료가 더 강하다. 내부 KPI로 벤더 수치를 가져오면 안 된다.

## 오픈소스라는 말의 범위

Databricks Unity Ontology는 핵심 구현을 Unity Catalog OSS로 공개한다고 발표했지만, 코드 감사와 구성 요소 대조에서는 구현이 main이 아닌 ontology 브랜치 prototype에 있고, 이름 붙인 12개 중 다섯 개만 브랜치에 있으며 태그된 릴리스에 들어간 것은 아직 없다. 자동 snippet 학습, OntoRank, Unity Search 같은 품질 장치의 오픈 상태는 명시되지 않았다. Dnotitia AKB도 오픈소스로 소개됐지만 실제로는 Business Source License 1.1이라 규모와 호스팅 조건에 따라 상업 라이선스가 필요하다.

판정: 감사 쪽이 강하다. 발표의 "오픈소스"는 방향 선언이고, 지금 손에 잡히는 범위는 브랜치와 릴리스가 정한다. 실사 질문은 "오픈소스인가"가 아니라 "태그된 릴리스에 들어갔는가, 품질 장치는 어디에 있는가, 라이선스 조건은 무엇인가"로 나눠야 한다.

## export가 되는가

Databricks 보도자료는 RDF, OWL, OKF, Apache Ossie import/export 지원을 쓰지만 공식 블로그는 coming soon으로 표기하고, 코드 감사는 상용 Ontology Manager GA에서도 OWL import/export가 아직 없다고 한다. Denodo는 처음 스크랩에서 importer만 확인된 것으로 적었다가 공식 What's New 페이지가 importer/exporter를 명시해 정정했다. Snowflake Business Ontology export는 문서 대조에서 명시되지 않아 Unverified로 남았고, 문서 기준 export가 명시된 쪽은 Microsoft와 Denodo, 그리고 대조군인 Oracle뿐이라는 정리가 있다.

판정: 공식 문서와 코드 감사가 보도자료보다 강하다. Databricks export는 지금 되는 기능이 아니라 약속으로 읽어야 한다. Denodo 정정은 공식 페이지 기준이라 받아들인다. 다만 export 가능 여부와 왕복 보존은 다른 문제다. Ossie 가져오기에서 식 없는 필드가 조용히 빠지고 커스텀 확장이 사라지는 사례가 있어, 어느 벤더든 권한과 승인 상태와 출처까지 따라가는지는 미해결이다.

## 사람이 승인한다는 말과 기본값

공통 패턴으로 "AI가 초안, 사람이 승인, 승인된 정의만 제공"이 반복되지만 기본값은 벤더마다 다르다. Databricks는 MANAGE PAGES가 전 계정 기본 부여라는 지적이 있고, Snowflake는 승인된 피드백이 정의를 즉시 덮으며, AWS는 변경 유형 다수가 검토 없이 게시된다. 반대로 Google BigQuery는 권고를 검토 단계로 분리했고, NVIDIA는 전문가 인증을 명시한 유일한 쪽이었다. 7wData 대조에서는 여섯 벤더 중 NVIDIA만 승인 주체를 명시했고 Microsoft 등은 발표에서 설명하지 않았다.

판정: 기본값 쪽이 강하다. 승인 구조는 발표 문구가 아니라 변경 유형별 검토 여부와 기본 권한 표로 확인해야 한다. 승인 피로 문제도 함께 봐야 한다. Netflix 사례에서는 상시 승인 피로로 정책이 커지기만 하는 allow-list가 됐고, 중앙 팀이 전부 검토하는 구조는 규모에서 무너진다는 지적이 있다. 승인이 필요하다는 결론과 승인을 전부 걸면 무너진다는 결론은 모순이 아니라 위험 등급별 검토 규칙이 필요하다는 하나의 설계 문제다.

## 형식적 Ontology가 필요한가

Atlan 반론은 Ontology 이름의 제품 39개 중 형식적 모델이 11개뿐이고, 공개된 분석 Agent 68개 중 형식적 Ontology 위에 만든 것이 하나도 없다고 정리한다. Databricks Genie Ontology는 검색 저장소, Snowflake Business Ontology는 거버넌스 용어집으로 분류된다. 반대로 Netflix는 관계 사슬을 따라가는 장애 조사에서 형식적 Ontology와 Knowledge Graph로 4시간 걸리던 맥락 조립을 줄였고, Palantir는 action과 보안까지 묶은 운영 Ontology로 실행 Agent를 돌린다. Starbucks China는 형식적 Ontology 없이 Semantic Layer와 승인 구조로 운영 사례를 만들었다.

판정: 양쪽 다 조건부로 맞다. Atlan 표본은 분석 Agent 중심이고 Atlan 자체가 카탈로그 제품을 파는 이해관계가 있어, 실행 Agent까지 일반화하면 안 된다. 지표 질문은 Semantic Layer로 충분하고, 길이를 미리 알 수 없는 관계 사슬과 실행 제약이 반복되는 곳에서 형식적 Ontology가 값을 한다. 이름이 아니라 실패 유형으로 가르는 것이 판정이다.

## 표준이 이식성을 보장하는가

Apache Ossie는 Snowflake, Salesforce, dbt Labs가 주도하고 Microsoft가 합류했지만 아직 릴리스가 없고 스펙 0.1.1 하나뿐이다. Interoperable Context 워킹그룹은 명세와 일정과 거버넌스가 없고 에이전트 메모리가 이동 범위에서 빠져 있다. 변환 도구 쪽에서는 ohi LinkML이 변환 손실을 경고로 주는 태도를 보였고, OKF는 파일 형식이라 이식성 주장이 강하지만 다른 벤더 소비자가 존중하는지는 미검증이다.

판정: 표준화는 방향이지 보장이 아니다. 지금 단계에서는 이식성을 로드맵 전제로 삼지 말고 옵션으로 두는 편이 맞다. 요구할 형태는 변환기가 버린 목록을 경고로 주는 것이고, 실사에서는 export한 정의를 다른 곳에 복원하는 테스트를 직접 해야 한다.

## MCP로 열면 통제가 따라오는가

MCP 개방은 공통 방향이지만 통제 기본값은 갈린다. Palantir는 사용자 권한과 OAuth scope에 PII 제외까지 가능하고, Google Looker는 컴파일 단계에서 권한을 상속하며, Snowflake는 도구별 권한을 쓴다. Databricks는 도구가 전부 기본 노출되고 승인 정책이 Beta다. MCP 자체도 오류 메시지가 토큰을 모델에 넘기는 유출이 패치됐고, 스펙 버전과 세션 방식이 바뀌는 중이다.

판정: MCP 연결 가능 여부는 통제 수준을 말해 주지 않는다. 기본 노출 범위, 승인 정책 성숙도, 오류 경로 가림, 설치 버전 검증을 제품별로 확인해야 한다. "MCP로 연다"는 말에 이 네 가지가 붙지 않으면 설계가 아니다.

## 미해결로 남는 것

- 왕복 변환에서 권한, 승인 상태, 출처가 보존되는 벤더가 있는지.
- SAP와 Salesforce/Tableau의 승인 기본값, 실행 위치, 리전 상태. 자료 자체가 부족하다.
- Apache Ossie 첫 릴리스 시점과 실제 채택 범위.
- action 경유가 실제로 더 안전한지 직접 비교한 공개 연구. 설계 논증 수준에 머물러 있다.
- X 원문 접근 한계. 공개 검색으로 확인되지 않은 논의가 있을 수 있다.
