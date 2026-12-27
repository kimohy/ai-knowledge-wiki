---
type: Entity
title: AWS
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# AWS

관리형 맥락 층과 오픈소스 가속기가 함께 있다. 기본 정책에서 검토 없이 게시되는 변경이 많다는 점이 가장 먼저 확인할 지점이다.

## 제품 구성
- AWS Context: Glue, SageMaker 등 기존 데이터에서 Knowledge Graph를 자동 추론하는 관리형 서비스. 거버넌스된 컨텍스트 레이어를 Agent에 제공한다.
- Context Ontology Accelerator: AI가 Ontology 초안을 만들고 전문가가 승인한 것만 지식그래프에 들어가는 오픈소스 프로젝트. 승인된 Ontology는 W3C 표준 지식그래프에 저장되고 MCP로 제공된다.
- AWS Quick 연동: 관리자 설정 후 Quick 에이전트 상호작용 전체에 맥락 층이 적용되며 사용자별 끄기도 가능하다.
- Bedrock Knowledge Bases GraphRAG: 추출 스키마 고정, 사람 승인 관문 부재가 제약으로 지적됐다.

## 시간순 변화
- 2026-06: AWS Context 프리뷰.
- 2026-12-01: AWS Context GA와 AWS Quick 연동 발표. 제공 리전은 US East (N. Virginia), US West (Oregon), Europe (Ireland) 세 곳이다.

## 승인과 권한 기본값
- 기본 큐레이션 정책에서 그라운딩 제안과 추적 분석 제안만 사람 검토로 돌리고, 가져오기, 문서 추출, 엔티티 해소 병합, 직접 수정은 검토 없이 바로 게시한다. 문서에서 유도한 Ontology만 계정 수준 초안으로 남는다.
- verified query는 Agent가 참고하는 정의일 뿐 저장된 SQL을 그대로 실행하는 장치가 아니다. 결정적 실행을 기대하면 어긋난다.
- 관리형 지표 컴파일러와 관리형 Apache Ossie 지원은 아직 비어 있는 자리로 지적됐다.

## 이식성과 export
- Iceberg로 내보내 종속성을 줄이는 점을 강조한다. Ontology 정의 자체의 표준 형식 export 범위는 미확인이다.
- MCP로 접근은 열려 있어도 Ontology 자체의 플랫폼 간 이식성은 풀리지 않았다는 지적이 있다.

## 리전과 프리뷰 경계
- 2026-12-15 기준 AWS Context와 Bedrock KB GraphRAG는 서울 리전에 없다.
- Quick 연동은 세 리전으로 제한된다.

## 주장과 한계
- 독립 벤치마크(Paper Trail v2.1, 실제 기업 문서 9,832건, 150개 과제)에서 단일 문서 조회와 조항 읽기는 강했지만 전체 코퍼스를 세는 과제에서는 무너져 원본을 그대로 훑는 방식보다 낮았다. 유도된 Ontology는 72개 클래스, 127개 객체 속성으로 잘 만들어졌으나 추출 결과가 청크 위 엔터티 언급 그래프라 결정적 필터, 집계, 완전성 보장이 없다. 각 행은 단일 실행이고 비교 제품 행에는 이해관계가 있다.
- Ontology가 있어도 집계와 완전성 질문은 별도 결정적 질의 경로가 필요하다.

## 실사 질문
1. 변경 유형별 검토 여부를 기본 정책 표로 받을 수 있는가.
2. 서울 리전 제공 시점은 언제인가.
3. verified query가 참고 정의인지 결정적 실행인지 계약에 명시되는가.
4. Ontology 정의를 표준 형식으로 꺼내 복원할 수 있는가.

수치와 정확도 주장은 벤더 자체 측정인 경우가 많으니 [벤더 실사](../playbooks/vendor-due-diligence.md) 기준으로 읽는다. 근거는 날짜순 스크랩(sources/scan.md)에 있다.
