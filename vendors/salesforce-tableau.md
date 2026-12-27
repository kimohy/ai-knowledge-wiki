---
type: Entity
title: Salesforce/Tableau
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# Salesforce/Tableau

시맨틱 모델 자산을 런타임 지식 엔진으로 묶는 쪽이다. 표준화 주도 축이라는 점이 함께 봐야 할 부분이다.

## 제품 구성
- Tableau Knowledge Engine: 약 3,300만 개 semantic model 기반이라고 설명되며, semantics(의미), Ontology(구조와 제약), Knowledge Graph(관계)를 런타임 지식 엔진으로 통합한다.
- Agentforce와 Data 360: 운영 Ontology 진영으로 분류된다.
- MCP로 외부 환경 호출을 지원한다.

## 시간순 변화
- Open Semantic Interchange(OSI)가 Apache Ossie(incubating)로 이어지는 표준화를 Snowflake, dbt Labs와 함께 주도한다. ai_context 필드로 Agent용 지시를 모델에 포함하는 규격이다.
- 그 외 날짜가 확인된 제품 변화: 미확인.

## 승인과 권한 기본값
- 정의 승인 주체와 기본 권한: 미확인. Ossie 가져오기에서 Salesforce 커스텀 확장이 빠지는 사례가 보고돼, 확장 요소의 왕복 보존을 확인해야 한다.

## 이식성과 export
- 표준을 주도하는 쪽이라 Ossie 교환 자체는 방향이 맞지만, Knowledge Engine 내부 정의의 export 범위와 왕복 손실은 미확인이다.
- Apache Ossie는 아직 릴리스가 없고 스펙 0.1.1 하나뿐이다. 표준이 있어도 버전과 변환 손실은 도구마다 다르다.

## 리전과 프리뷰 경계
- Knowledge Engine의 GA 여부와 서울 리전 지원: 미확인.

## 주장과 한계
- 3,300만 개 semantic model 수치는 벤더 설명 기준이다.
- 정확도 수치의 독립 검증 자료: 미확인.

## 실사 질문
1. Knowledge Engine은 GA인가, 어느 리전에서 쓸 수 있는가.
2. 정의 승인과 기본 권한은 어떻게 동작하는가.
3. Ossie 왕복에서 커스텀 확장과 승인 상태가 보존되는가.
4. action 실행은 Ontology 안인가, 옆의 Agent인가.

수치와 정확도 주장은 벤더 자체 측정인 경우가 많으니 [벤더 실사](../playbooks/vendor-due-diligence.md) 기준으로 읽는다. 근거는 날짜순 스크랩(sources/scan.md)에 있다.
