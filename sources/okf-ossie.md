# OKF와 Apache Ossie로 비즈니스 지표를 모델링하기 분석

출처: Google Cloud Blog, Using OKF with Apache Ossie to model business metrics (2026-12-10)
https://cloud.google.com/blog/products/data-analytics/using-okf-with-apache-ossie-to-model-business-metrics?hl=en

## 무슨 이야기인가

Agent가 지표 보고에서 틀리는 지점은 숫자가 아예 없는 맥락도, 정확히 모델링된 지표도 아니다. 글로만 설명된 지표다. "Health score는 사용량, 티켓, 임원 참여도를 섞은 값" 같은 설명은 계산할 수 있어 보이지만 join과 임계값이 비어 있어 Agent가 그 빈칸을 지어낸다. 결과는 그럴듯하지만 검증할 수 없고 재무 정의와 어긋난다.

Google의 답은 둘로 나눈다. 계산식은 Apache Ossie semantic model에, 맥락과 가드레일은 OKF(Open Knowledge Format) concept 파일에 둔다. Ossie는 데이터셋, 관계, 필드, 지표 식을 정확히 정의해 숫자가 매번 같은 방식으로 계산되게 하고, OKF는 왜 그렇게 정의했는지, 어떤 분해가 오해를 부르는지, 어떤 필드가 개인정보 정책으로 제한되는지, 누가 승인했는지를 담는다.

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
  │  OKF는 실행하지 않는다. 질의 생성과 실행은 기존 층이 맡는다
  ▼
데이터베이스
```

1단계는 concept를 검토된 모델 버전에 묶는 것이다. 해시가 어긋나면 승인 이후 모델이 바뀌었다는 것을 소비자가 안다. Agent는 SQL을 쓰지 않고 모델에 정의된 이름으로 지표와 그룹·필터 필드를 요청한다.

2단계는 핵심 지표에만 approved query surface를 선언하는 것이다. 그 지표를 그룹·필터·정렬할 수 있는 Dimension의 완전한 목록이다. 예시에서 net revenue retention을 월별로 자르는 요청은 거부된다. 코호트 비율이라 월별 조각이 노이즈이고 월별 백분율 평균이 분기 값과 다르기 때문이다. 직원 이름으로 자르는 요청도 개인정보 규칙으로 거부된다. 거부 사유가 concept 본문에 적혀 있어 설명과 함께 돌아온다.

## 왜 중요한가

- **정의와 맥락의 분리**: Looker에서는 LookML 하나가 계산식과 정의를 함께 들고 있었다. 여기서는 계산식(Ossie)과 맥락·승인·금지 규칙(OKF)이 파일 수준에서 갈린다. 정의 소유권 논의가 제품 기능이 아니라 파일 형식으로 내려온 셈이다.
- **버전 해시로 승인 고정**: 승인된 concept가 어떤 모델 버전을 검토했는지 해시로 남는다. 모델이 바뀌면 해시 불일치로 드러난다. Ontology를 코드처럼 다루자는 운영 규칙, Catalog의 운영 버전 추적과 같은 방향이다.
- **거부가 설계에 들어감**: 허용 목록이 완전한 목록이라, 목록 밖 요청은 조용히 잘못 계산되는 대신 사유와 함께 거부된다. 승인 게이트가 질의 표면 자체에 박힌 형태다.
- **점진 도입**: 모델 전체에 1단계 concept 하나를 먼저 두고, 자주 묻는 핵심 지표 한두 개에만 2단계를 얹는 순서다. 전사에 균일하게 까는 대신 실패가 반복되는 곳에 집중하자는 Atlan 반론, Netflix 사례와 같은 결이다.
- **실행 층은 그대로**: 새 쿼리 엔진이 필요 없다. 기존 Semantic Layer가 실행을 맡고 OKF는 의미와 승인 범위를 문서화한다. 그래서 Looker, Snowflake, Databricks 어느 쪽이든 얹을 수 있다는 주장이다.

## 한계와 확인할 것

- OKF v0.3와 첫 use case 가이드 단계다. 표준이라기보다 Google이 제안하는 관례에 가깝고, 다른 벤더가 concept 파일을 실제로 존중하는지는 별도 확인이 필요하다.
- 해시는 변경을 드러낼 뿐 막지 않는다. 해시가 어긋났을 때 질의를 거부할지 경고만 할지는 소비 쪽 구현에 달렸다.
- approved query surface의 완전한 목록은 유지 비용이 있다. Dimension이 늘 때마다 목록을 갱신하지 않으면 정당한 질의까지 거부된다. 누가 목록을 승인하고 얼마나 자주 손보는지가 운영 병목이 된다.
- 개인정보 규칙이 concept 본문에 적힌다고 집행되는 건 아니다. 실제 행 수준 정책은 실행 층이 강제해야 한다. Looker 사례에서 권한 상속이 컴파일 단계에서 붙었던 것과 대비된다.
- 지표가 아닌 관계 사슬 질문, 즉 Ontology가 필요한 multi-hop 추적은 이 구조의 범위 밖이다. 이 글은 지표 보고 문제에 한정된다.

## 누가 정하나

Looker 논의와 같은 답이다. 지표 의미와 금지 분해는 지표 소유자와 도메인이 정하고, Ossie 모델 파일과 OKF concept는 그 합의를 파일로 옮긴 것이다. 달라진 점은 승인 증거가 해시와 허용 목록으로 파일에 남는다는 것, 그리고 그 파일이 벤더 제품 밖에서도 읽힌다는 것이다.

다섯 조직으로 옮기면 Knowledge Hub가 concept 승인 기준과 해시 정책을 쥐고, 도메인이 자기 지표 concept를 책임지고, Data Integrity가 해시 불일치와 거부 로그를 감시하고, DataWorks가 concept와 모델의 등록·탐색을 맡고, AI Ready Data가 도메인이 concept를 스스로 쓰게 돕는 그림이 된다.

## OKF Markdown에 Ossie YAML을 어떻게 넣나

넣지 않는다. 파일이 둘로 나뉜다.

- `revenue.ossie.yaml`: Ossie semantic model 본체. 데이터셋, 관계, 필드, 지표 식이 구조화 YAML로 들어간다.
- `net-retention.md`: OKF concept. Markdown 본문에 맥락과 금지 규칙을 쓰고, 맨 위 YAML frontmatter에 구조화된 참조를 둔다.

frontmatter가 연결 지점이다.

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

본문에서는 fragment 링크로 모델 내부 엔티티를 가리킨다.

```markdown
[`net_revenue_retention`](/domains/revenue/models/revenue.ossie.yaml#metric:net_revenue_retention)은
다운그레이드를 이미 차감하므로 원본 확장 산술보다 이 지표를 쓴다.
[`employee.full_name`](/domains/revenue/models/revenue.ossie.yaml#field:employee.full_name)은
개인정보 정책으로 보고에 쓸 수 없다.
```

즉 OKF Markdown은 세 층으로 읽힌다. frontmatter의 YAML이 기계가 읽는 참조와 허용 목록, 본문 Markdown이 사람이 읽는 맥락, 링크 fragment가 모델 내부 엔티티 주소다. Ossie YAML 자체는 별도 파일로 bundle 안에 함께 들어가고, concept는 경로와 해시로 그 파일을 가리킨다.

한계도 있다. Ossie 파일 하나에 모델이 여러 개 들어갈 수 있는데 concept의 `semantic_model`은 파일만 가리키고 내부 모델을 고르지 못해, 모델당 파일 하나로 쪼개야 한다. 이름에 점이 들어가면 fragment 주소가 모호해진다.

## 문서가 산더미처럼 쌓이면 어떻게 탐색하게 하나

파일이 많아지는 순간 문제는 저장이 아니라 탐색이다. Agent에게 폴더 전체를 읽히는 방식은 규모가 커지면 무너진다. 필요한 건 문서를 세 겹으로 색인해 단계적으로 좁혀 가는 구조다.

### 1. 구조 색인: frontmatter를 카탈로그로

모든 concept의 frontmatter를 수집해 카탈로그 테이블로 만든다. type, title, semantic_model 경로, 해시, metric, dimensions, 소유자, 승인 상태가 열이 된다. 파일 본문을 읽지 않고도 "승인된 Metric concept 중 revenue 모델을 가리키는 것" 같은 질의가 가능하다. DataWorks Catalog가 맡을 자리다.

### 2. 링크 그래프: concept와 모델 엔티티를 노드로

본문의 fragment 링크를 파싱하면 concept, metric, field, dataset이 노드이고 링크가 간선인 그래프가 된다. 지표 하나에서 관련 concept, 금지 필드, 같은 모델의 다른 지표로 한 홉씩 이동할 수 있다. Knowledge Graph가 여기서 생긴다. 문서를 다 읽는 대신 그래프를 타고 필요한 곳만 연다.

### 3. 의미 검색: 본문 임베딩과 키워드

맥락 문장은 임베딩과 BM25로 색인한다. 다만 검색 결과는 후보일 뿐이고, 최종 선택은 구조 색인의 승인 상태와 해시 일치 여부로 거른다. 검색이 그럴듯한 옛 문서를 올려도 해시가 어긋나면 계산에 쓰지 않는다.

### Agent 탐색 흐름

1. 질문에서 지표 후보를 의미 검색으로 찾는다.
2. 구조 색인에서 승인 상태, 소유자, 해시 일치를 확인한다.
3. 링크 그래프로 관련 concept와 금지 규칙을 한 홉 확장한다.
4. 선택된 concept 본문과 Ossie 모델의 해당 metric만 읽는다.
5. approved query surface 안에서만 질의를 구성한다.

전체를 읽지 않고 후보 → 검증 → 확장 → 실행으로 좁히는 것이 요지다. MCP 도구로 노출하면 `search_concepts`, `get_concept`, `get_metric_surface`, `check_model_version` 같은 작은 도구 집합이 된다. Looker MCP가 Model → Explore → Dimension으로 좁혀 갔던 것과 같은 패턴이다.

### 운영에서 갈리는 것

- 색인은 파일에서 자동 생성하되, 승인 상태와 소유자는 frontmatter에 사람이 책임지고 적는다. 색인이 낡으면 탐색이 틀어지므로 파일 변경 시 재색인이 자동이어야 한다.
- 중복 concept가 쌓이면 검색 순위가 아니라 승인 상태가 이겨야 한다. 같은 지표에 concept가 둘 있으면 하나는 폐기 표시가 필요하다.
- 해시 불일치 문서는 검색에서 숨기지 말고 stale로 표시한다. 숨기면 왜 답이 안 나오는지 알 수 없고, 표시하면 재검토 큐가 된다.
- 탐색 로그를 남긴다. 어떤 concept가 자주 선택되고 어떤 질문에서 후보가 없었는지가 다음 문서화 우선순위가 된다.

다섯 조직으로 옮기면 DataWorks가 카탈로그와 색인, Knowledge Hub가 승인 상태와 중복 정리, Data Integrity가 해시 불일치와 stale 감시, AI Ready Data가 도메인의 concept 작성 지원, Data FDE가 Agent 탐색 흐름 검증으로 갈린다.
