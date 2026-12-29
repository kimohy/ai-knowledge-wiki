---
type: Concept
title: Semantic Layer
status: approved
updated: 2026-12-29
owner: Knowledge Hub (제안)
---

# Semantic Layer

순매출 숫자가 세션마다 달라지는 장면이 출발점이다. Semantic Layer는 지표를 어떤 정의, 입자, 스냅샷으로 계산하는지 한 번 고정해 모든 질의가 같은 방식으로 숫자를 내게 하는 층이다. 계산이 틀리는 실패를 막는 층이지, 맥락 탐색이나 정체성 문제를 푸는 층이 아니다.

## 확인된 근거

- Brian Curry 실험(2026-12-12경): Knowledge Graph 18/48, Ontology 추가 36/48, Semantic Layer가 SAIDI 정의를 고정하면 48/48. 세 층이 각각 막는 오류가 다르다는 역할 분리를 수치로 보여주지만 합성 데이터 기준이다.
- AtScale 분석(2026-12-22): BIRD-Interact 답 가능한 업무 질문 309개에서 모델 단독 57.9%, Ontology 추가 59.2%, AtScale Semantic Layer 추가 92.9%라고 보고했다. 자체 분석이며 Ontology 개선분은 통계적으로 유의하지 않다고 스스로 밝혔고(p=0.73), 자사 제품을 파는 벤더 글이라 결론에 이해관계가 있다. BIRD 팀 공개 리더보드는 410개 과제 기준 55.61%로 별도 조건이다.
- 벤더 정확도 주장: Snowflake 47%에서 83%, Databricks 52%에서 84.5%, Google 약 4배 같은 수치는 자체 벤치마크이며 질문셋이 공개되지 않은 경우가 많다. 내부 KPI로 쓰면 안 된다.
- Starbucks China Starling(2026-12-19): 8,000개 이상 매장의 자연어 분석 Agent가 Semantic Layer를 다섯 종류 지식 자산으로 나누고 답변 근거를 표준 근거, 통제된 파생, 미확인 정의 세 상태로 표시한다. 지표 라이브러리는 99개에서 22개 도메인 268개로 자랐고, 피드백은 자동 사실화가 아니라 지식 책임자가 승인한다. 형식적 Ontology 없이 Semantic Layer와 harness로 운영되는 사례다.
- 전자상거래 운영 Agent 사례(2026-12-25): 핵심 KPI는 dbt Semantic Layer 정의로 고정하고, 환불과 취소 같은 상태 변경은 승인 큐를 거친다. 개인 구현 사례라 효과 검증은 없지만 계산 고정과 실행 통제가 한 Agent에 붙은 형태다.
- Harbor Credit 비교(2026-12-28 갱신, 단일 세션): 같은 아홉 질문에서 데이터베이스 직접 접근 3/9, Ontology·Knowledge Graph 병용 7/9, Semantic API 전용 9/9였다. 그래프를 쓴 Agent는 두 그룹 명단이 다르면 검토가 필요하다는 정책을 놓쳤고 단위를 잘못 읽었지만, Semantic API는 정책과 단위를 질의 경로에서 집행했다. 규칙을 Agent가 읽어 적용하는 구조와 서비스가 모든 클라이언트에 적용하는 구조의 차이다. 지표 요청에 관계 기준일(as_of)과 기록 마감(cutoff)을 따로 받고, 원천 신선도가 부족하면 해당 보고만 보류한다. SHACL 단위 규칙은 누락은 막지만 잘못된 단위는 통과하므로 정답 사례 테스트가 따로 필요하다.

## 누가 정하나

결국 사람이 정한다. Agent는 정의를 소비할 뿐 만들지 않는다.

- 의미를 정하는 사람: 지표 소유자, 도메인 담당자, 의미 담당자. 매출에 취소와 환불을 빼는지, 어느 시점 기준인지는 업무 결정이라 도구 밖에서 합의돼야 한다.
- 코드로 옮기는 사람: LookML 개발자나 analytics engineer. Dimension 초안은 스키마에서 자동 생성할 수 있지만 Measure는 테이블에 없는 집계라 사람이 만들어야 한다.
- 승인하는 사람: 공통 정의는 Knowledge Hub, 도메인 정의는 도메인 소유자. 리뷰에서 의미, 구현, 검증 증거를 분리해 승인한다.
- 검증하는 쪽: 값이 정의와 맞는지 경계 사례로 대조한다. 문법 검증은 업무 의미가 맞는지를 보장하지 않는다.

순매출 사례로 보면 순서는 의미 문장 고정, Dimension과 Measure 분리, 개발 모드 구현, 경계 사례 검증, 분리된 리뷰, production 배포 뒤 노출, 변경도 같은 길이다. 병목은 코드 작성 속도가 아니라 누가 의미를 정하고 어떤 증거로 승인하며 바뀔 때 누가 책임지는가다.

## 제품 형태와 상태

- Looker: LookML Model, Explore, Dimension, Measure가 정의를 들고, MCP로 외부 Agent가 빌려 쓴다. 자세한 구조는 [MCP](mcp.md)와 [Looker MCP 구조](../sources/looker-mcp.md)에 있다.
- Microsoft: 하나의 Power BI semantic model을 Microsoft 365 Copilot, Fabric data agent, Copilot in Power BI, Fabric IQ MCP server 네 진입점이 공유한다(2026-12-15 공식 블로그). 모호한 measure와 문서화되지 않은 규칙이 AI 답변으로 그대로 드러나므로 모델 품질과 소유자 테스트가 선행 조건이다. Fabric IQ Ontology와 semantic views는 프리뷰이고, Fabric IQ Sharing 프리뷰는 Korea South를 포함한 12개 리전을 제외하며 Purview 레이블이 소비자 테넌트로 전파되지 않는다는 감사 결과가 있다(2026-12-11).
- Snowflake: Semantic Views가 계산을 실행하고 Business Ontology가 공식 의미를 거버넌스한다. Composable Semantic Views(2026-12-11 프리뷰)는 공통 정의를 한 번 쓰고 도메인이 IMPORTS로 가져다 쓰며, 가져온 정의는 하위에서 바꿀 수 없다. AI 지시는 기본 상속되지만 verified queries는 명시적으로 켜야 상속된다. late binding이라 원본 변경이 하위 전체에 즉시 퍼지므로 변경 전 영향 범위 확인이 필요하다.
- 승인 소유의 공백: 2026년 9월 말에서 10월 말 사이 같은 방향으로 움직인 여섯 벤더 중 NVIDIA만 비즈니스 전문가가 테스트, 정제, 인증한다고 명시했고, Oracle과 SAP는 자사 팀이 정의한다고 했으며, Microsoft, Dell, Zoho는 발표에서 승인 주체를 설명하지 않았다(7wData, 2026-12-12 갱신). NVIDIA의 90% 단축 수치는 자사 테스트이고 정확도 점수는 공개되지 않았다.

## 반론과 한계

- 정의가 틀리면 모든 Agent가 일관되게 틀린다. 일관성과 정확성은 다른 문제다.
- 플랫폼마다 정의가 갈라져 두세 플랫폼을 쓰면 competing definition 문제가 생긴다. Fabric과 Databricks를 함께 쓰면 정의마다 권위 있는 집을 하나로 정해야 한다.
- verified query가 참고 정의인지 결정적 실행인지 제품마다 다르다. AWS Context의 verified query는 Agent 참고 정의일 뿐 저장된 SQL을 그대로 실행하는 장치가 아니라는 정리가 있다(2026-12-15 기준, 개인 글).
- 구축 도구가 늘고 있어 논쟁이 만드는 비용에서 승인, 평가 운영으로 이동 중이다. Solid AI Modeling Agent(2026-12-10 발표)는 대화형 모델 생성과 정확도 평가를 내세웠지만 발표 단계라 효과 검증이 남아 있다.

## 실사 질문

1. 핵심 지표의 소유자와 승인자가 제품 안에 명시되는가. 기본 권한은 누구에게 열려 있는가.
2. 피드백이 승인된 정의를 즉시 바꾸는가, 승인 관문을 거치는가. Snowflake Cortex Sense는 승인된 피드백이 Business Ontology 정의를 즉시 덮을 수 있어 관문 설계가 중요하다.
3. 우리 리전에서 GA인가, 프리뷰 제외 리전은 어디인가. 보안 레이블이 Agent 응답까지 전파되는가.
4. 정의를 표준 형식으로 export하면 권한, 승인 상태, 출처가 함께 이동하는가.
5. 정확도 수치는 누가 어떤 질문 집합으로 측정했는가.
6. 업무 정책이 Agent의 규칙 읽기가 아니라 질의 경로에서 집행되는가. as_of와 cutoff를 분리해 받는가.

관련: [Ontology](ontology.md) · [Context Layer](context-layer.md) · [OKF와 Apache Ossie](okf-ossie.md) · [정의 승인과 소유](../playbooks/definition-ownership.md)
