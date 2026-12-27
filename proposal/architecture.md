---
type: Proposal
title: 아키텍처
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# 아키텍처

```
에이전트 사용 층 (Data FDE 현장 구축)
  ↑
의미 운영층 (Knowledge Hub: Ontology, Semantic Layer, Knowledge Graph)
  ↑  Data Integrity 품질 관문이 이 경계를 지킨다
카탈로그 층 (DataWorks: 등록, lineage, 권한 연결)
  ↑
도메인 데이터 층
AI Ready Data는 전 층을 가로지르는 enablement다.
```

운영 규칙: Ontology를 코드처럼 다룬다. 정의 변경은 리뷰와 승인을 거치고, 그래프 적재와 품질 검증은 통과 증거를 남기며, 카탈로그는 운영 중인 정의와 데이터 버전을 추적한다.
