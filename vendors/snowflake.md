---
type: Entity
title: Snowflake
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# Snowflake

추론, 거버넌스, 계산을 세 부품으로 나눈 구조다. 승인된 정의가 추론보다 우선한다는 원칙이 분명하다.

## 제품 구성
- Cortex Sense: 메타데이터를 스캔해 맥락을 추론한다.
- Business Ontology: 공식 의미, 소유자, 승인 상태를 거버넌스한다.
- Semantic Views: 계산을 실행한다.
- Composable Semantic Views: IMPORTS 절로 다른 뷰의 logical table, 관계, fact, dimension, metric을 가져와 재사용한다. 가져온 정의와 관계 키는 하위 뷰에서 바꿀 수 없다.
- Horizon Catalog: Apache Ossie로 Semantic View를 import/export하고 OpenLineage와 MCP 도구 노출을 붙인다.

## 시간순 변화
- 2026-11-03: Business Ontology, Cortex Sense, Semantic Views 발표.
- 2026-12-09: Cortex Sense public preview 시작. 전 계정 롤아웃은 2027-01-15까지 단계적으로 진행된다.
- 2026-12-11: Composable Semantic Views 프리뷰. 같은 날 caller's-rights Semantic View도 프리뷰로 나왔다.
- 2026-12-18: Horizon Catalog와 Ossie 교환을 설명한 공식 엔지니어링 블로그. Ossie 교환과 Horizon Context는 작성 시점 public preview였다.

## 승인과 권한 기본값
- 승인된 정의만 Agent에 제공한다는 원칙이지만, 승인된 피드백이 Business Ontology 정의를 즉시 덮어쓸 수 있어 승인 관문 설계가 중요하다.
- AI용 지시와 질문 분류는 Composable Semantic Views에서 기본 상속되지만, 검증된 질의는 기본 상속되지 않고 명시적으로 켜야 한다. 정의 재사용과 검증 사례 재사용을 분리한 설계다.
- MCP는 도구별 권한과 역할 기반 접근을 쓴다. 호출 역할의 권한으로 실행된다.
- caller's-rights 뷰는 조회하는 역할의 권한으로 실행되므로, 정의를 재사용할 때 누구의 권한이 적용되는지 함께 정해야 한다.

## 이식성과 export
- Apache Ossie 주도 축 중 하나다. Horizon Catalog의 Ossie import/export는 public preview 단계다.
- Business Ontology 자체의 export 가능 여부는 문서 대조에서 명시되지 않았고 Unverified로 남아 있다.
- Ossie 가져오기에서 식 없는 필드와 지표가 조용히 빠지는 사례가 보고됐다. 변환 손실이 오류가 아니라 침묵으로 나타난다.
- Snowflake 쪽 주장은 테이블 형식보다 카탈로그 control plane(권한, 행/열 정책, 자격 증명, 커밋, 이름, lineage)의 종속성이 더 위험하다는 것이다. 실사 질문을 권한, 정책, lineage가 함께 이동하는지로 넓혀야 한다.

## 리전과 프리뷰 경계
- Cortex Sense는 메타데이터만 스캔하고 PDF, Word, Excel을 읽지 않는다.
- Composable Semantic Views는 프리뷰이며 late binding이라 원본 변경이 하위 전체에 즉시 퍼지고, 원본 객체가 사라지면 하위 질의가 실패한다.
- 서울 리전 지원 여부: 미확인.

## 주장과 한계
- 정확도 47%에서 83%로 올랐다는 수치는 벤더 자체 벤치마크이며 질문셋이 공개되지 않았다.
- Atlan 반론은 Business Ontology를 수식이 계산이 아니라 문서인 거버넌스 용어집으로 분류한다.
- Snowflake 문서 스스로 Business Ontology가 operational action layer가 아니라고 밝힌다. 실행은 옆의 Agent와 도구가 맡는다.
- Sense가 닿는 범위는 Snowflake 안쪽이라 다른 곳에 있는 정의는 별도 설계가 필요하다.

## 실사 질문
1. 피드백 승인이 정의를 즉시 덮는 경로에 어떤 관문과 기록이 있는가.
2. Business Ontology export가 지금 가능한가, 무엇이 함께 이동하는가.
3. late binding 변경 전 영향 범위 확인을 누가 맡는가.
4. 문서 파일(PDF 등)의 맥락은 어디서 보완하는가.

수치와 정확도 주장은 벤더 자체 측정인 경우가 많으니 [벤더 실사](../playbooks/vendor-due-diligence.md) 기준으로 읽는다. 근거는 날짜순 스크랩(sources/scan.md)에 있다.
