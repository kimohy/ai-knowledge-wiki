---
type: Concept
title: OKF와 Apache Ossie
status: approved
updated: 2027-01-02
owner: Knowledge Hub (제안)
---

# OKF와 Apache Ossie

Agent가 지표 보고에서 틀리는 지점은 숫자가 없는 맥락도, 정확히 모델링된 지표도 아니다. 글로만 설명된 지표다. Health score가 사용량, 티켓, 임원 참여도를 섞은 값이라는 설명은 계산할 수 있어 보이지만 join과 임계값이 비어 Agent가 빈칸을 지어낸다. 결과는 그럴듯하지만 검증할 수 없고 재무 정의와 어긋난다(Google Cloud Blog, 2026-12-10).

Google의 답은 둘로 나눈다. 계산식은 Apache Ossie semantic model에, 맥락과 가드레일은 OKF(Open Knowledge Format) concept 파일에 둔다.

## 구조

```
OKF concept (Markdown + YAML 헤더)
  │  semantic_model: 모델 파일 경로
  │  semantic_model_version: 검토된 버전의 SHA-256 해시
  │  본문: 정의 이유, 금지 분해, 개인정보 규칙, 승인자
  │  (2단계) approved query surface: 허용 Dimension 목록
  ▼
Apache Ossie semantic model
  │  데이터셋, 관계, 필드, 지표 식
  ▼
기존 Semantic Layer와 쿼리 도구
  │  OKF는 실행하지 않는다
  ▼
데이터베이스
```

- 1단계: concept를 검토된 모델 버전에 묶는다. 해시가 어긋나면 승인 이후 모델이 바뀌었다는 것을 소비자가 안다. Agent는 SQL을 쓰지 않고 모델에 정의된 이름으로 지표와 그룹, 필터 필드를 요청한다.
- 2단계: 핵심 지표에만 approved query surface를 선언한다. 그 지표를 그룹, 필터, 정렬할 수 있는 Dimension의 완전한 목록이다. net revenue retention을 월별로 자르는 요청은 코호트 비율이라 거부되고, 직원 이름으로 자르는 요청은 개인정보 규칙으로 거부되며, 거부 사유가 concept 본문에 적혀 설명과 함께 돌아온다.
- 도입 순서: 모델 전체에 1단계 concept 하나를 먼저 두고, 자주 묻는 핵심 지표 한두 개에만 2단계를 얹는다.

## 파일이 어떻게 맞물리는가

Ossie YAML을 Markdown 안에 넣지 않는다. 파일이 둘로 나뉜다.

- `revenue.ossie.yaml`: 데이터셋, 관계, 필드, 지표 식이 구조화 YAML로 들어간다.
- `net-retention.md`: 본문에 맥락과 금지 규칙을 쓰고, 맨 위 YAML frontmatter에 구조화된 참조를 둔다.

```yaml
---
type: Metric
title: Net revenue retention
semantic_model: /domains/revenue/models/revenue.ossie.yaml
semantic_model_version: sha256:9f3c1a...
metric: net_revenue_retention
dimensions: [account.segment, account.region, date_dim.fiscal_quarter]
default_time_dimension: date_dim.fiscal_quarter
---
```

본문에서는 fragment 링크로 모델 내부 엔티티를 가리킨다. `#metric:net_revenue_retention`, `#field:employee.full_name` 같은 형태다. fragment를 모르는 소비자는 파일 전체로 폴백하니 기존 Markdown 렌더러도 깨지지 않는다.

즉 Markdown 파일이 세 층으로 읽힌다. frontmatter YAML이 기계가 읽는 참조와 허용 목록, 본문이 사람이 읽는 맥락, 링크 fragment가 모델 내부 주소다.

## 왜 중요한가

- 정의와 맥락의 분리: Looker에서는 LookML 하나가 계산식과 정의를 함께 들고 있었다. 여기서는 계산식과 맥락, 승인, 금지 규칙이 파일 수준에서 갈린다. 정의 소유권 논의가 제품 기능이 아니라 파일 형식으로 내려온 셈이다.
- 버전 해시로 승인 고정: 승인된 concept가 어떤 모델 버전을 검토했는지 해시로 남는다. Ontology를 코드처럼 다루자는 운영 규칙, Catalog의 운영 버전 추적과 같은 방향이다.
- 거부가 설계에 들어감: 허용 목록 밖 요청은 조용히 잘못 계산되는 대신 사유와 함께 거부된다. 승인 게이트가 질의 표면 자체에 박힌 형태다.
- 실행 층은 그대로: 새 쿼리 엔진이 필요 없어 기존 Semantic Layer 위에 얹을 수 있다는 주장이다.

## 표준 상태와 변환 손실

- Apache Ossie는 구 Open Semantic Interchange로 Snowflake, Salesforce, dbt Labs 등이 주도하고 Microsoft가 2026-10에 합류했다. 그러나 Apache 릴리스는 아직 없고 스펙 릴리스는 0.1.1 하나뿐이며, Ossie는 실행 엔진이 아니라 파일 형식이다(Motley 대조, 2026-12-22 갱신).
- 변환 손실은 침묵으로 나타난다. Snowflake 가져오기는 해당 방언 식이 없는 필드와 지표를 조용히 건너뛰고, unique key와 커스텀 확장이 빠지는 사례가 확인됐다(OWOX, 2026-12-17). ohi LinkML처럼 옮기지 못한 부분을 경고 목록으로 보고하는 태도가 실사에서 요구할 형태다(2026-12-18).
- 벤더 표기가 갈린다. Databricks 보도자료는 RDF, OWL, OKF, Ossie import/export 지원을 쓰지만 공식 블로그는 coming soon으로 표기한다(2026-12-17 확인). Denodo는 importer와 exporter를 문서에 명시한다. 문서 기준 export가 명시된 플랫폼은 Oracle과 Microsoft뿐이라는 대조도 있다(MithraLens, 2026-12-17). MCP로 물을 수 있는 것과 정의를 꺼내 갈 수 있는 것은 다른 성질이다.

- 왕복 실측이 버전 문제를 드러냈다. Snowflake 네이티브 SQL 0.1.1, Fabric Semantic Views preview 0.2.0.dev0, 오픈소스 변환기 0.3.0.dev0이 동시에 살아 있고, DAX 식 392개 중 SQL로 옮겨진 것은 57개, 행 수준 보안은 stash에만 남으며, 재무 지표가 NULL로 바뀌는 사례가 보고됐다(Databasin 왕복 감사, 2026-12-05). 실사에서는 표준 지원 여부가 아니라 어느 버전을 어느 방향으로 변환하며 손실 목록을 경고로 받는지를 고정해야 한다.

## 한계와 확인할 것

- OKF v0.3와 첫 use case 가이드 단계다. 표준이라기보다 Google이 제안하는 관례에 가깝고, 다른 벤더 소비자가 concept 파일을 실제로 존중하는지는 별도 확인이 필요하다.
- 해시는 변경을 드러낼 뿐 막지 않는다. 해시 불일치 시 질의를 거부할지 경고만 할지는 소비 쪽 구현에 달렸다.
- approved query surface의 완전한 목록은 유지 비용이 있다. Dimension이 늘 때마다 갱신하지 않으면 정당한 질의까지 거부된다. 누가 목록을 승인하고 얼마나 자주 손보는지가 운영 병목이다.
- 개인정보 규칙이 본문에 적힌다고 집행되는 건 아니다. 실제 행 수준 정책은 실행 층이 강제해야 한다. Looker에서 권한 상속이 컴파일 단계에서 붙었던 것과 대비된다.
- 지표가 아닌 관계 사슬 질문, 즉 multi-hop 추적은 이 구조의 범위 밖이다.
- Ossie 파일 하나에 모델이 여러 개 들어갈 수 있는데 concept는 파일만 가리키고 내부 모델을 고르지 못해 모델당 파일 하나로 쪼개야 한다. 이름에 점이 들어가면 fragment 주소가 모호해진다.

## 누가 정하나

지표 의미와 금지 분해는 지표 소유자와 도메인이 정하고, Ossie 모델 파일과 OKF concept는 그 합의를 파일로 옮긴 것이다. 달라진 점은 승인 증거가 해시와 허용 목록으로 파일에 남고, 그 파일이 벤더 제품 밖에서도 읽힌다는 것이다.

다섯 조직으로 옮기면 Knowledge Hub가 concept 승인 기준과 해시 정책을 쥐고, 도메인이 자기 지표 concept를 책임지고, Data Integrity가 해시 불일치와 거부 로그를 감시하고, DataWorks가 등록과 탐색을 맡고, AI Ready Data가 도메인이 concept를 스스로 쓰게 돕는다.

## 실사 질문

1. concept 파일을 실제로 존중하는 소비자가 있는가. 해시 불일치 시 거부하는가, 경고만 하는가.
2. 허용 목록을 누가 승인하고 어떤 주기로 갱신하는가. 거부 로그는 누가 보는가.
3. Ossie 왕복 변환에서 무엇이 조용히 빠지는가. 손실 경고 목록이 산출되는가.
4. 개인정보 규칙의 집행은 어느 층이 맡는가.

관련: [Semantic Layer](semantic-layer.md) · [LLM Wiki](llm-wiki.md) · [상세 분석](../sources/okf-ossie.md)

## 2027-01-02 보강: 파일은 정의이지 권한이 아니다

BOAZ Research의 Ossie 정리(2027-01-01)와 Classifyre 제품 문서(2027-01-01 갱신)가 같은 경계를 양쪽에서 확인한다. Ossie의 hidden 속성은 접근 제어가 아니며, 행동 논의 초안은 "Ossie describes an operation. It does not execute, authorize, or orchestrate it"로 범위를 긋고 0.3.0 이후로 미뤄졌다. Classifyre는 "내보낸 파일은 정의이지 권한이 아니다"라고 적는다. 형식에는 누가 볼 수 있는지를 적는 말이 없고 마스킹·행 규칙은 데이터를 제공하는 시스템에 남으므로, 이식성 평가는 정의 파일 이동과 권한 이동을 분리해서 재야 한다. 스펙은 0.3.0.dev0으로 아직 바뀌고 있고, 한 실무자 시험에서는 지표 16개 중 12개를 Ossie SQL로 표현하지 못했으며 도구별 지원 버전이 갈렸다. 도입 판단은 파일럿 범위에서, 사용하는 도구의 최신 문서 대조를 전제로 한다.
