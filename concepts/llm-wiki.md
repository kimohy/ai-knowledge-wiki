---
type: Concept
title: LLM Wiki
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# LLM Wiki

질문이 올 때마다 원본 문서를 다시 뒤지는 대신, 원본 자료를 Agent가 읽을 수 있는 지식 페이지로 계속 컴파일해 두는 구조다. 이 Wiki가 그 실물이다. 날짜순 스크랩이 원본 층이고, 개념과 벤더와 판단 기준 페이지가 Wiki 층이다.

파일 기반 지식층은 이제 컨설팅 관점 글에서도 Semantic Layer를 시작할 정식 경로로 다뤄진다. D ONE 글(2026-12-21 공개)은 시작 자리로 데이터 계약, 코드, 테이블 설명과 함께 Google OKF와 Karpathy LLM Wiki를 명시했다. 다만 그 글의 Knowledge Graph 벤치마크 인용은 2023년 수치라 현재 비교로 읽으면 안 된다.

## 기본 그림

```
원본 층 (Raw)
  문서, 회의록, 티켓, 코드, 데이터 모델, 외부 자료
  │  수집: 요약, 엔티티 추출, 링크 연결
  ▼
Wiki 층
  개념, 엔티티, 지표, 결정 기록, 플레이북 페이지
  각 페이지: YAML frontmatter + Markdown 본문 + 링크
  │  색인: 구조 카탈로그, 링크 그래프, 의미 검색
  ▼
탐색 층 (MCP 도구)
  search, get_page, expand_links, check_freshness
  │
  ▼
Agent와 사람
  질문, 실행, 피드백 → 다시 Wiki 갱신
```

## 페이지 규약

모든 페이지가 같은 골격을 쓴다. frontmatter가 기계가 읽는 부분, 본문이 사람이 읽는 부분이다.

```yaml
---
type: Concept | Entity | Metric | Decision | Playbook | Source
title: ...
owner: ...
status: draft | approved | stale | deprecated
updated: 2026-12-27
sources: [원본 링크]
links: [관련 페이지]
---
```

- Concept: 용어와 의미. OKF concept가 여기 들어간다.
- Entity: 고객, 제품, 시스템처럼 정체성이 있는 대상. 같은 대상이 두 이름으로 갈리는 문제를 여기서 잡는다.
- Metric: 지표 정의. Ossie 모델 참조와 approved query surface를 frontmatter에 둔다.
- Decision: 결정과 그 이유, 날짜, 결정자. 어디에도 적혀 있지 않은 결정이 남는 층이라 memory를 knowledge와 분리한 구분(Thinkia, 2026-12-24)과 맞닿는다.
- Playbook: 반복 작업 절차와 금지 사항.
- Source: 원본 자료의 요약과 출처. 원본 자체는 바꾸지 않는다.

## 세 가지 운영 흐름

- 수집: 새 원본이 들어오면 Agent가 요약과 링크 초안을 만들고, 기존 내용과 충돌하면 표시한다. 사람이 승인하면 status가 approved가 된다. 자동 수집과 사람 승인을 분리하는 것이 핵심이다.
- 질의: 구조 색인과 의미 검색으로 후보를 찾고, 승인 상태와 최신성을 확인하고, 링크를 한 홉 확장한 뒤 선택된 페이지만 읽어 답한다. 답에 쓴 페이지가 인용으로 남는다.
- 점검: 깨진 링크, 중복 페이지, 오래된 status, 출처 없는 주장, 해시가 어긋난 모델 참조를 주기적으로 찾아 재검토 큐로 만든다.

문서가 산더미처럼 쌓이면 탐색이 문제다. frontmatter를 카탈로그로 수집하는 구조 색인, 본문 링크를 파싱한 링크 그래프, 본문 임베딩과 키워드 검색 세 겹으로 색인해 후보, 검증, 확장, 실행 순으로 좁힌다. 검색 결과는 후보일 뿐이고 최종 선택은 승인 상태와 해시 일치로 거른다. 해시 불일치 문서는 숨기지 말고 stale로 표시해야 재검토 큐가 된다.

## 사례

- Dnotitia Agent Knowledge Base(2026-12-25 소개): Markdown 본문에 YAML frontmatter를 붙이고 type, status, depends_on, related_to를 메타데이터로 올려 그래프 조회가 바로 되며, vault 하나가 Git 저장소 하나이고 MCP 도구로 Agent가 화면 없이 읽고 쓴다. 저장소는 이 파일 모델이 Google OKF v0.1과 같고 스펙 전에 독립적으로 도달했다고 밝힌다. 자동 병합과 요약과 주기적 정리를 코어에 넣지 않고 모든 쓰기가 이벤트를 발행하면 운영자가 판단하게 해 저장, 검색 층과 정리 판단 층을 분리했다. 한계는 Business Source License 1.1이라 규모와 호스팅 조건에 따라 상업 라이선스가 필요하고, LongMemEval Recall@5 98.4%는 자사 측정이라는 점이다.
- ontology-reference 스킬(2026-12-24): 과거 결정과 규칙을 출처와 날짜와 함께 되찾는 개인 Agent 사용 사례다. 결정 기록을 출처, 날짜와 함께 되찾는 일이 개인 사용에서도 같은 형태로 나타난다.
- 이 Wiki 자체: 스크랩 원본 층 위에 개념, 벤더, 판단 기준, 전사 AX 제안 페이지를 두고 매일 스캔이 영향받는 페이지를 고친 뒤 GitHub 공개 저장소에 반영한다.

## 규모별 구성

- 작게 시작: Git 저장소 하나, Markdown 파일, frontmatter 규약, index 페이지 하나. 검색은 파일 grep과 링크로 충분하다.
- 팀 규모: frontmatter 카탈로그 자동 생성, 임베딩 검색, MCP 도구로 탐색 노출, 수집 파이프라인 자동화.
- 전사 규모: 도메인별 Wiki를 연합하고 공통 개념만 중앙에서 승인한다. 색인은 통합하되 소유는 도메인에 남긴다. 권한은 페이지 단위 접근 제어와 실행 층 정책으로 나눈다.

## 거버넌스

- 누가 승인하는가: 도메인 소유자. 중앙은 규약과 공통 개념만 쥔다.
- 무엇이 stale인가: 원본이 바뀌었거나, 모델 해시가 어긋났거나, 검토 기한이 지난 페이지. 숨기지 말고 표시한다.
- 중복은 어떻게 하나: 검색 순위가 아니라 승인 상태가 이긴다. 진 페이지는 deprecated로 남겨 링크가 깨지지 않게 한다.
- Agent 쓰기 권한: 초안 작성까지 허용하고 approved 전환은 사람이 한다. 실행 행동은 Wiki가 아니라 실행 층 승인 게이트가 맡는다.
- 승인 피로: 중앙 팀이 전부 검토하는 구조는 이해하지 못한 채 approve를 누르는 상시 승인 피로로 무너질 수 있다. 위험 등급별 검토 규칙이 필요하다.
- 다섯 조직으로 옮기면 DataWorks가 카탈로그와 색인, Knowledge Hub가 규약과 공통 개념 승인, Data Integrity가 점검과 stale 감시, AI Ready Data가 도메인의 수집과 작성 지원, Data FDE가 현장 질의 사례로 탐색 품질 검증을 맡는다.

## 실사 질문

1. 쓰기 이벤트를 받아 승인, 병합, 폐기 판단을 내리는 규칙과 책임자가 정해져 있는가.
2. 중복 페이지가 쌓일 때 승인 상태가 검색 순위를 이기는가.
3. stale 표시와 재검토 큐가 실제로 도는가. 탐색 로그가 다음 문서화 우선순위가 되는가.
4. 라이선스와 자체 호스팅 전제가 우리 규모에 맞는가.

관련: [OKF와 Apache Ossie](okf-ossie.md) · [Knowledge Graph](knowledge-graph.md) · [MCP](mcp.md) · [구성안 상세](../sources/llm-wiki-architecture.md)
