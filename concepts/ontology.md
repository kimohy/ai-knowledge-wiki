---
type: Concept
title: Ontology
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# Ontology

객체, 관계, 제약, 그리고 그 위에서 도출할 수 있는 결론의 구조다. 라벨만 붙이면 annotation이고, 규칙과 사실에서 적어주지 않은 결론을 꺼낼 수 있어야 Ontology라고 부를 만하다.

## 확인된 것
- 형식적 Ontology 없이도 Semantic Layer와 승인 큐로 운영되는 사례가 있다. Ontology가 항상 필요한 것은 아니다.
- 자동 구축한 Ontology는 품질이 낮으면 오히려 답을 해친다. 사람이 검증한 정의가 먼저다.
- action이 Ontology 안에서 트랜잭션으로 실행되는 제품은 Palantir가 대표적이고, 나머지는 설명은 Ontology가, 실행은 옆의 Agent와 도구가 맡는다.

## 실사 질문
1. 적어주지 않은 결론을 도출하는가.
2. 그 결론으로 업무를 바꿀 때 권한, 트랜잭션, 로그가 Ontology 안에 남는가.
3. 우리 실패 중 규칙 위반으로 표현 가능한 비율이 얼마인가.

관련: [Semantic Layer](semantic-layer.md) · [Knowledge Graph](knowledge-graph.md) · [실패 유형 진단](../playbooks/failure-diagnosis.md)
