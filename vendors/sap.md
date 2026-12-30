---
type: Entity
title: SAP
status: approved
updated: 2026-12-30
owner: Knowledge Hub (제안)
---

# SAP

스크랩에서 확인된 범위가 가장 좁은 벤더다. 확인된 것과 미확인을 나눠 적는다.

## 제품 구성
- SAP Knowledge Graph: Joule Agent를 거버넌스된 데이터 제품과 Knowledge Graph에 grounding한다고 설명된다.
- Ontology Manager: 2026년 가을 벤더 비교에서 SAP 제품으로 언급됐고, 2026-12-29 E3 Magazine의 SAP TechEd 2026 정리에서는 SAP Business Data Cloud Ontology Manager가 2027년 제공 예정이라고 전한다. Knowledge Graph를 고객 고유 정보와 비SAP 소스까지 넓히는 기반이라는 설명이며, SAP 공식 문서 대조는 남아 있다.
- Reltio 인수로 마스터 데이터를 강화한다는 보도가 있다.

## 시간순 변화
- 2026-09 말에서 10월 말 사이 여섯 벤더가 의미 레이어로 움직인 시기에 SAP Ontology Manager가 포함됐다.
- 2026-12-29: TechEd 정리 기준 Ontology Manager 2027년 예정. Joule Studio와 n8n 연동, governance·audit·human-in-the-loop가 함께 언급됐다. 많은 사용 기업이 S/4HANA 전환과 마스터 데이터 정제 단계에 있어 Agent 기술만으로는 부족하다는 지적이 붙었다.

## 승인과 권한 기본값
- 7wData 대조에서 SAP는 자사 팀이 정의, 구축한다고 설명하는 쪽으로 분류됐다. 고객 도메인 소유자가 승인하는 구조인지, 기본 권한이 무엇인지는 미확인이다.

## 이식성과 export
- Google Knowledge Catalog가 SAP semantic model을 가져오는 대상으로 언급된다. SAP 쪽 export 형식과 왕복 보존 범위는 미확인이다.
- Apache Ossie 지원 여부: 미확인.

## 리전과 프리뷰 경계
- GA 여부와 서울 리전 지원: 미확인.

## 주장과 한계
- 확인 출처가 시장 정리, 벤더 비교, 전문지 TechEd 정리 수준이라 제품 상태의 공식 문서 대조가 남아 있다. 2027년 일정은 전문지 정리 기준이다.
- 정확도 수치: 미확인.

## 실사 질문
1. Ontology Manager와 Knowledge Graph의 GA 상태와 리전은 어디까지인가.
2. 정의는 누가 만들고 누가 승인하는가.
3. Ossie 등 표준 형식 export가 가능한가.
4. Joule Agent의 실행 권한과 감사 기록은 어디에 남는가.

수치와 정확도 주장은 벤더 자체 측정인 경우가 많으니 [벤더 실사](../playbooks/vendor-due-diligence.md) 기준으로 읽는다. 근거는 날짜순 스크랩(sources/scan.md)에 있다.
