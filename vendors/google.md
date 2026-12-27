---
type: Entity
title: Google
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# Google

카탈로그 기반 맥락과, 승인된 Semantic Layer를 외부 Agent에 빌려주는 구조가 함께 간다. 정의 소유권과 Agent 소유권을 분리한 사례가 가장 선명하다.

## 제품 구성
- Knowledge Catalog: Dataplex를 발전시킨 컨텍스트 엔진. dbt, Snowflake, Databricks, Looker, SAP의 semantic model을 하나의 context graph로 가져오고 Gemini로 메타데이터와 용어집을 자동 보강한다.
- Looker Semantic Layer: LookML에 핵심 지표를 한 번 정의하고, Looker가 관리하는 MCP 서버로 외부 Agent에 연다. Looker가 SQL을 컴파일하고 기존 사용자 권한, 역할 필터, 행 수준 접근 정책을 상속한다.
- BigQuery conversational analytics: recommendation hub가 시스템 권고를 검토해 Agent 지시, knowledge source, verified query, 용어집에 적용한다.
- OKF와 Apache Ossie 조합: 계산 파일과 맥락 파일을 나누는 Google 제안이다. 상세는 concepts/okf-ossie.md에 있다.

## 시간순 변화
- 2026-10: Knowledge Catalog의 semantic model 지원 확대 발표.
- 2026-12-10: OKF와 Apache Ossie로 업무 지표를 모델링하는 글 공개.
- 2026-12-16: BigQuery recommendation hub GA. 학습 결과를 자동 반영하지 않고 권고 검토 단계로 분리했다.
- 2026-12-19: ChatGPT Work의 Data agent용 Looker 플러그인 발표. 외부 Agent가 원본 테이블에 SQL 조인을 추측하는 대신 승인된 Semantic Layer를 MCP로 빌려 쓴다.

## 승인과 권한 기본값
- Looker 쿼리는 로그인 사용자의 권한, 역할 필터, 행 수준 정책을 컴파일 단계에서 상속한다. Agent가 볼 수 없는 데이터는 정의가 있어도 열리지 않는다.
- Knowledge Catalog는 Gemini 기본 활성화, preview 상태라는 정리가 있다. 자동 보강 결과를 누가 승인하는지는 미확인이다.
- BigQuery 권고는 자동 적용이 아니라 검토 후 적용이다. 초안은 기계, 적용은 사람이라는 설계다.

## 이식성과 export
- 여러 도구의 semantic model을 가져오는 방향은 확인되지만, Knowledge Catalog에서 정의를 꺼내 다른 곳에 복원하는 경로는 미확인이다.
- OKF는 파일 형식이라 이식성 주장이 강하지만, 다른 벤더 소비자가 concept 파일을 실제로 존중하는지는 검증이 남아 있다.
- Interoperable Context 워킹그룹에 Google 참여 여부는 실효성을 가르는 변수로 지적됐고, 참여 여부는 미확인이다.

## 리전과 프리뷰 경계
- Knowledge Catalog는 preview다. 서울 리전 지원 여부: 미확인.
- Looker 플러그인은 OpenAI 조직 관리자가 활성화해야 쓸 수 있다.

## 주장과 한계
- 약 4배 정확도 수치는 벤더 자체 벤치마크다.
- Looker 발표에는 정확도 수치나 실제 사용 검증이 없다. 일관성은 LookML 정의가 정확하고 유지될 때만 성립한다. 정의 유지 책임이 사라지는 것이 아니라 Semantic Layer로 모인다.
- action 실행은 Ontology 안이 아니라 옆의 Agent가 맡는 구조로 분류된다.

## 실사 질문
1. Knowledge Catalog 자동 보강의 승인 주체와 기본값은 무엇인가.
2. 가져온 semantic model을 다시 내보낼 때 무엇이 보존되는가.
3. 서울 리전 제공 시점은 언제인가.
4. 외부 Agent 노출 시 정의별, Agent별 권한 기록이 남는가.

수치와 정확도 주장은 벤더 자체 측정인 경우가 많으니 [벤더 실사](../playbooks/vendor-due-diligence.md) 기준으로 읽는다. 근거는 날짜순 스크랩(sources/scan.md)에 있다.
