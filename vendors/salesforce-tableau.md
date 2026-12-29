---
type: Entity
title: Salesforce/Tableau
status: approved
updated: 2026-12-29
owner: Knowledge Hub (제안)
---

# Salesforce/Tableau

시맨틱 모델 자산을 런타임 지식 엔진으로 묶는 쪽이다. 표준화 주도 축이라는 점이 함께 봐야 할 부분이다.

## 제품 구성
- Tableau Knowledge Engine: 약 3,300만 개 semantic model 기반이라고 설명되며, semantics(의미), Ontology(구조와 제약), Knowledge Graph(관계)를 런타임 지식 엔진으로 통합한다.
- Agentforce와 Data 360: 운영 Ontology 진영으로 분류된다.
- MCP로 외부 환경 호출을 지원한다.
- Agent Identity와 Scoped Access(2026-12-03 발표, 2026-12-08 GA): Agent마다 직원과 다른 신원을 주고 접근·행동 범위를 정한다. 직원을 대신하는 Agent는 그 직원의 권한을 넘지 않는다. 조직을 대신하는 서드파티 Agent용 Headless Toolkit은 2027년 초 예정이다.
- Agent Memory(2026-12-03 GA): Data 360 위에 Knowledge Graph와 공유 거버넌스 메모리를 얹어 Agent가 얻은 사실·선호·학습을 권한에 따라 다른 Agent와 나눈다. Context Assembly는 신원과 권한 기준으로 작업에 필요한 맥락만 골라 모델에 보낸다. Intelligent Context, Salesforce Catalog도 같은 날 GA다.

## 시간순 변화
- Open Semantic Interchange(OSI)가 Apache Ossie(incubating)로 이어지는 표준화를 Snowflake, dbt Labs와 함께 주도한다. ai_context 필드로 Agent용 지시를 모델에 포함하는 규격이다.
- 2026-12-03: Agent Identity와 Agent Memory 공식 발표. 이전 스캔에서 놓쳐 2026-12-29에 공식 원문으로 확인했다.

## 승인과 권한 기본값
- 정의 승인 주체와 기본 권한: 미확인. Ossie 가져오기에서 Salesforce 커스텀 확장이 빠지는 사례가 보고돼, 확장 요소의 왕복 보존을 확인해야 한다.
- Agent 신원은 직원과 분리되지만 권한 상한은 위임한 직원에 묶인다. 연결 단위 승인과 인자 출처 검사(Boundary 참조 설계)는 별도 설계가 필요하다.
- 공유 메모리의 쓰기 거버넌스는 발표에 설명이 없다. 잘못 기록된 사실을 누가 발견·정정·삭제하는지, Agent 학습이 어떤 승인을 거쳐 다른 Agent의 근거가 되는지 미확인이다.

## 이식성과 export
- 표준을 주도하는 쪽이라 Ossie 교환 자체는 방향이 맞지만, Knowledge Engine 내부 정의의 export 범위와 왕복 손실은 미확인이다.
- Apache Ossie는 아직 릴리스가 없고 스펙 0.1.1 하나뿐이다. 표준이 있어도 버전과 변환 손실은 도구마다 다르다.

## 리전과 프리뷰 경계
- Knowledge Engine의 GA 여부와 서울 리전 지원: 미확인.
- Agent Memory와 Agent Identity는 GA이나 가격·패키징 변경 가능성과 리전별 가용성 차이가 발표에 명시돼 있다.

## 주장과 한계
- 3,300만 개 semantic model 수치는 벤더 설명 기준이다.
- 정확도 수치의 독립 검증 자료: 미확인.
- Agent Memory의 작업 성공 32% 증가, 비용 22% 절감은 Salesforce 내부 벤치마크이며 과제와 기준선이 공개되지 않았다. 초기 도입 100곳 이상과 자사 Coworker 약 80,000건 대화 맥락 공급도 벤더 보고다.

## 실사 질문
1. Knowledge Engine은 GA인가, 어느 리전에서 쓸 수 있는가.
2. 정의 승인과 기본 권한은 어떻게 동작하는가.
3. Ossie 왕복에서 커스텀 확장과 승인 상태가 보존되는가.
4. action 실행은 Ontology 안인가, 옆의 Agent인가.
5. 공유 메모리에 Agent가 쓴 사실은 어떤 승인을 거쳐 다른 Agent의 근거가 되는가. 정정·삭제와 만료는 어떻게 동작하는가.
6. Agent 신원과 Scoped Access 위에 연결 단위 승인과 인자 출처 검사를 겹칠 수 있는가.

수치와 정확도 주장은 벤더 자체 측정인 경우가 많으니 [벤더 실사](../playbooks/vendor-due-diligence.md) 기준으로 읽는다. 근거는 날짜순 스크랩(sources/scan.md)에 있다.
