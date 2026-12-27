---
type: Playbook
title: 실패 유형 진단
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# 실패 유형 진단

Ontology가 필요한지 묻기 전에 실패가 어느 종류인지 가른다.

- 숫자가 세션마다 다르다 → 계산 문제 → [Semantic Layer](../concepts/semantic-layer.md)
- 계산은 맞는데 규칙을 놓쳐 행이 틀리다 → 맥락 문제 → [Context Layer](../concepts/context-layer.md)
- 같은 대상이 두 이름으로 갈린다 → 정체성 문제 → [Ontology](../concepts/ontology.md)와 [Knowledge Graph](../concepts/knowledge-graph.md)
- 답은 맞는데 실행이 위험하다 → 권한과 승인 관문 문제

전사에 균일하게 깔지 말고, 관계 사슬과 실행 제약이 반복되는 곳에 집중한다.
