# 범용 LLM Wiki 기반 구성

## 기본 그림

LLM Wiki는 문서를 모아 두는 저장소가 아니라, 원본 자료를 Agent가 읽을 수 있는 지식 페이지로 계속 컴파일해 두는 구조다. 질문이 올 때마다 원본을 다시 뒤지는 대신, 이미 정리된 페이지를 탐색한다.

```
원본 층 (Raw)
  문서, 회의록, 티켓, 코드, 데이터 모델, 외부 자료
  │  수집(ingest): 요약, 엔티티 추출, 링크 연결
  ▼
Wiki 층
  개념 페이지, 엔티티 페이지, 지표 페이지, 결정 기록, 플레이북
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
updated: 2026-12-20
sources: [원본 링크]
links: [관련 페이지]
---
```

- **Concept**: 용어와 의미. OKF concept가 여기 들어간다.
- **Entity**: 고객, 제품, 시스템처럼 정체성이 있는 대상. 같은 대상이 두 이름으로 갈리는 문제를 여기서 잡는다.
- **Metric**: 지표 정의. Ossie 모델 참조와 approved query surface를 frontmatter에 둔다.
- **Decision**: 결정과 그 이유, 날짜, 결정자. 왜 그렇게 정했는지가 남는다.
- **Playbook**: 반복 작업 절차와 금지 사항.
- **Source**: 원본 자료의 요약과 출처. 원본 자체는 바꾸지 않는다.

## 세 가지 운영 흐름

**수집(ingest)**. 새 원본이 들어오면 Agent가 요약을 만들고, 관련 엔티티와 개념 페이지를 찾아 링크를 걸고, 기존 내용과 충돌하면 표시한다. 사람이 승인하면 status가 approved가 된다. 자동 수집과 사람 승인을 분리하는 것이 핵심이다.

**질의(query)**. 질문이 오면 구조 색인과 의미 검색으로 후보 페이지를 찾고, 승인 상태와 최신성을 확인하고, 링크를 한 홉 확장한 뒤, 선택된 페이지만 읽어 답한다. 답에 쓴 페이지가 인용으로 남는다.

**점검(lint)**. 주기적으로 깨진 링크, 중복 페이지, 오래된 status, 출처 없는 주장, 해시가 어긋난 모델 참조를 찾는다. 점검 결과가 재검토 큐가 된다.

## 규모별 구성

- **작게 시작**: Git 저장소 하나, Markdown 파일, frontmatter 규약, index 페이지 하나. 검색은 파일 grep과 링크로 충분하다.
- **팀 규모**: frontmatter 카탈로그 자동 생성, 임베딩 검색, MCP 도구로 탐색 노출, 수집 파이프라인 자동화.
- **전사 규모**: 도메인별 Wiki를 연합하고 공통 개념만 중앙에서 승인한다. 색인은 통합하되 소유는 도메인에 남긴다. 권한은 페이지 단위 ACL과 실행 층 정책으로 나눈다.

## 거버넌스

- 누가 페이지를 승인하는가: 도메인 소유자. 중앙은 규약과 공통 개념만 쥔다.
- 무엇이 stale인가: 원본이 바뀌었거나, 모델 해시가 어긋났거나, 검토 기한이 지난 페이지. 숨기지 말고 표시한다.
- 중복은 어떻게 하나: 검색 순위가 아니라 승인 상태가 이긴다. 진 페이지는 deprecated로 남겨 링크가 깨지지 않게 한다.
- Agent 쓰기 권한: 초안 작성까지 허용하고, approved 전환은 사람이 한다. 실행 행동은 Wiki가 아니라 실행 층의 승인 게이트가 맡는다.

## 다섯 조직으로 옮기면

DataWorks가 카탈로그와 색인, Knowledge Hub가 규약과 공통 개념 승인, Data Integrity가 lint와 stale 감시, AI Ready Data가 도메인의 수집·작성 지원, Data FDE가 현장 질의 사례로 탐색 품질을 검증한다. OKF와 Ossie는 이 구조 안에서 Metric 페이지의 한 형식으로 들어간다.
