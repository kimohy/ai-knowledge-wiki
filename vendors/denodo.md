---
type: Entity
title: Denodo
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# Denodo

분산된 데이터 소스 위에 의미 층을 얹는 독립 벤더다. 표준 형식 교환을 현재 기능으로 표기하는 점이 대조군과 갈린다.

## 제품 구성
- Denodo Platform 9.6: metric view, 확장된 Knowledge Graph, extensible metadata, agent skills를 MCP로 Agent에 제공한다.
- agent skills는 Data Marketplace에 등록해 중앙에서 문서화, 거버넌스한다. 외부 Agent도 MCP로 skill과 관련 업무 맥락에 접근한다.
- 업무 정의, 규칙, 작업 지시를 함께 제공하는 구조라 Knowledge Hub 범위가 정의 승인에서 작업 지시의 등록, 승인, 버전 관리까지 넓어질 수 있음을 보여준다.

## 시간순 변화
- 2026-12-14: Denodo Platform 9.6 발표.

## 승인과 권한 기본값
- skill 승인 워크플로와 권한 전파의 실제 동작은 문서 확인이 필요하다. 기본 권한: 미확인.

## 이식성과 export
- Apache Ossie importer와 exporter가 공식 What's New 페이지에 명시돼 있다. 처음 스크랩에서는 importer만 확인된 것으로 적었다가 공식 페이지 기준으로 정정했다.
- 어떤 정의 요소까지 왕복에서 보존되는지, 권한과 승인 상태와 출처가 따라가는지는 미확인이다.
- 대조군인 Databricks는 export가 coming soon 표기라, Denodo는 지금 교환 가능하다고 표기하는 쪽이다.

## 리전과 프리뷰 경계
- GA 여부와 서울 리전, 국내 지원 형태: 미확인.

## 주장과 한계
- 벤더 발표 기준이며 독립 검증 자료는 없다.
- 정확도 수치: 미확인.

## 실사 질문
1. Ossie 왕복에서 무엇이 보존되고 무엇이 빠지는지 경고 목록을 받을 수 있는가.
2. agent skill 승인 워크플로와 기본 권한은 어떻게 동작하는가.
3. 국내 리전과 지원 형태는 무엇인가.
4. action 실행은 어디서 일어나고 기록은 어디에 남는가.

수치와 정확도 주장은 벤더 자체 측정인 경우가 많으니 [벤더 실사](../playbooks/vendor-due-diligence.md) 기준으로 읽는다. 근거는 날짜순 스크랩(sources/scan.md)에 있다.
