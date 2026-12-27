---
type: Concept
title: Knowledge Graph
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# Knowledge Graph

실제 엔티티와 관계가 연결된 사실의 그래프다. Ontology가 구조라면 Knowledge Graph는 그 구조에 들어간 실제 데이터다.

## 주의
- 문서에서 자동 추출한 그래프는 스키마 폭발, 그래프 단절, 정답 엔티티 누락이 흔하다.
- 마스터 ID 연결, 사실 단위 출처, 시간 버전 관리가 운영 장치다.
- 같은 대상이 두 이름으로 갈리면 계산이 맞아도 행이 틀린다. 정체성 문제가 이 층의 일이다.

관련: [Ontology](ontology.md) · [실패 유형 진단](../playbooks/failure-diagnosis.md)
