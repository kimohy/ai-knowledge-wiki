---
type: Analysis
title: LLM Wiki 프로토타입
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# LLM Wiki 프로토타입

문서가 쌓이는 것 자체는 문제가 아니다. 문제는 질문이 올 때마다 원본을 다시 뒤져야 하고, 그때마다 같은 단어가 다른 뜻으로 읽히는 것이다. 이 프로토타입은 개인 문서를 건드리지 않고, 이미 있는 Wiki 문서 여섯 건을 샘플로 삼아 Concept, Entity, Metric, Decision, Playbook, Source 여섯 가지 페이지 유형으로 나눠 돌려본 결과다. 원본 여섯 건은 수정하지 않았고, 분류와 검토 큐와 변환 손실만 이 문서에 남긴다.

먼저 분명히 해 둘 것이 있다. 아래 템플릿은 확정된 전사 표준이 아니라 돌려보기 위한 골격이다. 검토 큐에 남은 페이지는 확정된 정의로 승격하지 않으며, OKF로 내보낼 때 빠지거나 의미가 달라지는 항목은 숨기지 않고 목록으로 남긴다.

## 폴더 구조

원본 층과 Wiki 층을 나눈다. 원본은 바꾸지 않고, Wiki 페이지는 원본을 가리키며 컴파일된 지식만 담는다. 탐색은 폴더를 뒤지는 일이 아니라 frontmatter 색인과 링크를 따라 좁히는 일이다.

```
wiki/
  index.md                  전체 색인과 운영 규칙
  concepts/                 Concept 페이지
  entities/                 Entity 페이지 (벤더, 시스템, 제품, 조직)
  metrics/                  Metric 페이지
    models/                 Apache Ossie semantic model 파일 (.ossie.yaml)
  decisions/                Decision 페이지
  playbooks/                Playbook 페이지
  sources/                  Source 페이지와 원본 요약
  analysis/                 근거 지도, 대조, 보고서 같은 분석 층
  review-queue.md           검토 큐 (승인 전 페이지와 이유)
```

현재 Wiki는 `vendors/`와 `proposal/` 폴더를 쓰고 있어 위 구조와 이름이 다르다. 프로토타입에서는 폴더를 옮기지 않고, 페이지 유형은 frontmatter의 `type`이 정한다는 원칙만 확인했다. 폴더 이름보다 `type`과 `status`가 탐색과 승인의 기준이다.

각 페이지는 같은 골격을 쓴다. frontmatter가 기계가 읽는 부분이고 본문이 사람이 읽는 부분이다. 공통 키는 `type`, `title`, `owner`, `status`, `updated`, `sources`, `links`이며, `status`는 `draft`, `approved`, `stale`, `deprecated` 중 하나다. Agent는 초안까지 쓸 수 있고, `approved`로 바꾸는 것은 사람이다.

## 여섯 가지 템플릿

### Concept

용어와 의미가 사는 자리다. 같은 단어를 두고 두 팀이 다른 숫자를 들고 오는 장면에서, 그 단어가 무엇을 가리키고 무엇과 연결되며 어떤 제약 아래에서 어떤 결론까지 도출할 수 있는지를 적는다.

```yaml
---
type: Concept
title: Ontology
owner: Knowledge Hub (제안)
status: draft
updated: 2026-12-27
sources: [원본 링크]
links: [관련 Concept, Entity, Playbook]
---
```

본문에는 한 줄 구분 기준, 구성 요소, 확인된 근거와 그 한계, 반론, 실사 질문을 둔다. 근거 수치는 출처 성격을 붙여 쓴다. 벤더 자체 측정인지, 독립 벤치마크인지, 개인 경험인지가 빠지면 숫자는 보고에 실을 수 없다.

### Entity

고객, 제품, 시스템, 벤더처럼 정체성이 있는 대상이다. 같은 대상이 두 이름으로 갈리는 문제는 여기서 잡는다. 벤더 페이지가 이 유형의 실물이다.

```yaml
---
type: Entity
title: Databricks
owner: Knowledge Hub (제안)
status: draft
updated: 2026-12-27
sources: [공식 발표와 문서 링크]
links: [관련 Concept, 대조 페이지]
---
```

본문에는 제품 구성, 시간순 변화, 승인과 권한 기본값, 이식성과 내보내기 상태, 프리뷰와 GA의 구분을 둔다. 발표 문구와 기본값이 어긋나는 지점이 이 페이지에서 가장 중요하다. 확인하지 못한 항목은 미확인으로 적고 비워 두지 않는다.

### Metric

지표 정의가 사는 자리다. 계산식은 본문에 글로 쓰지 않고 Apache Ossie semantic model 파일에 두며, Metric 페이지는 그 파일을 가리키고 맥락과 금지 규칙을 담는다. 파일이 둘로 나뉘는 것이 핵심이다. 구조화 YAML을 Markdown 안에 넣지 않는다.

```yaml
---
type: Metric
title: Net revenue retention
owner: 지표 소유자 (도메인)
status: draft
updated: 2026-12-27
semantic_model: /metrics/models/revenue.ossie.yaml
semantic_model_version: sha256:<검토된 모델 버전의 해시>
metric: net_revenue_retention
dimensions: [account.segment, account.region, date_dim.fiscal_quarter]
default_time_dimension: date_dim.fiscal_quarter
okf_version: "0.3"
ossie_version: "0.3.0.dev0"
sources: [정의 합의 기록]
links: [관련 Concept, Decision]
---
```

`dimensions`는 approved query surface, 즉 이 지표를 그룹과 필터와 정렬로 자를 수 있는 Dimension의 완전한 목록이다. 목록 밖 요청은 조용히 잘못 계산되는 대신 본문에 적힌 사유와 함께 거부된다. 본문에는 왜 이렇게 정의했는지, 어떤 분해가 왜 금지인지, 개인정보 규칙, 승인자를 적는다. 본문에서는 `#metric:net_revenue_retention`, `#field:employee.full_name` 같은 fragment 링크로 모델 내부 항목을 가리킨다.

누가 정하는지도 템플릿에 박아야 한다. 지표의 의미와 금지 분해는 지표 소유자와 도메인이 정하고, 모델 파일과 Metric 페이지는 그 합의를 파일로 옮긴 것이다. 의미를 정하는 사람, 파일로 옮기는 사람, 승인하는 사람, 값이 정의대로 나오는지 확인하는 사람이 갈리므로 `owner` 하나로 뭉개지 말고 본문에 나눠 적는다.

### Decision

결정과 그 이유, 날짜, 결정자가 남는 자리다. 어디에도 적혀 있지 않은 결정이 쌓이는 층이라, 나중에 왜 이렇게 정했는지를 되찾는 일이 여기서 된다.

```yaml
---
type: Decision
title: 결정 제목
owner: 결정권자
status: draft
updated: 2026-12-27
decided_on: 2026-12-27
sources: [근거 문서]
links: [영향받는 Concept, Metric, Playbook]
---
```

본문에는 결정 내용, 대안과 버린 이유, 결정이 늦어질 때 생기는 일, 다시 열어야 하는 조건을 둔다. 아직 정해지지 않은 항목은 결정인 척 쓰지 않고 검토 큐에 남긴다. 침묵은 승인도 거절도 아니다.

### Playbook

반복 작업의 절차와 금지 사항이다. 층을 제품 이름이 아니라 실패 유형으로 고르는 진단처럼, 순서가 있는 판단이 여기 들어간다.

```yaml
---
type: Playbook
title: 실패 유형 진단
owner: Knowledge Hub (제안)
status: draft
updated: 2026-12-27
sources: [근거 사례]
links: [관련 Concept]
---
```

본문은 절차를 순서대로 쓰고, 각 단계에서 누가 먼저 움직이고 무엇을 넘기며 어떤 증거가 남는지를 적는다. 잘못된 소유자가 움직이거나 단계를 건너뛰면 무엇이 깨지는지도 함께 쓴다. 표는 요약일 뿐이고, 사례가 경계를 보여 준다.

### Source

원본 자료의 요약과 출처다. 원본 자체는 바꾸지 않는다. 스크랩이 이 층의 실물이다.

```yaml
---
type: Source
title: 원본 제목
owner: 수집 담당
status: draft
updated: 2026-12-27
source_url: 원본 링크
published_on: 2026-12-27
evidence_grade: A | B | C | D | E
links: [이 원본이 바꾼 Wiki 페이지]
---
```

본문에는 핵심 주장, 근거 등급, 한계를 적는다. 공식 발표인지, 실구축 사례인지, 벤더 자체 측정인지, 개인 경험인지, 큐레이션인지에 따라 쓸 수 있는 자리가 다르므로 등급을 페이지에 남긴다.

## 샘플 문서 분류 결과

기존 Wiki 문서 여섯 건을 골라 여섯 유형에 대입해 봤다. 원본은 수정하지 않았다.

| 샘플 문서 | 현재 위치와 type | 프로토타입 분류 | 판정 |
|---|---|---|---|
| Ontology | `concepts/ontology.md`, Concept | Concept | 그대로 맞는다. 구분 기준, 근거와 한계, 반론이 한 페이지에 있다 |
| Databricks | `vendors/databricks.md`, Entity | Entity | 그대로 맞는다. 폴더 이름은 vendors지만 type이 Entity라 탐색 기준은 type 쪽이 옳다 |
| OKF와 Apache Ossie | `concepts/okf-ossie.md`, Concept | Concept와 Metric으로 분리 필요 | 구조 설명은 Concept이지만, approved query surface와 해시 규칙은 Metric 템플릿의 재료다. 한 페이지가 두 유형을 겸하고 있다 |
| 결정 요청과 열린 반영안 | `proposal/decisions.md`, Proposal | Decision | 유형 이름이 다르다. 결정 요청 여섯 가지와 반영 기록이 한 페이지에 섞여 있어, 결정마다 페이지를 나누는 편이 낫다 |
| 실패 유형 진단 | `playbooks/failure-diagnosis.md`, Playbook | Playbook | 그대로 맞는다. 진단 순서와 반론이 절차 형태로 있다 |
| 근거 지도 | `analysis/evidence-map.md`, Analysis | Source의 등급 기준 | 원본 한 건이 아니라 주장별 등급표라 Source 페이지가 아니다. Source 템플릿의 `evidence_grade` 기준 문서로 쓰는 자리가 맞다 |

여섯 건 중 세 건은 그대로 맞았고, 세 건은 유형이 겹치거나 이름이 어긋났다. 이 어긋남이 프로토타입의 수확이다. 실제 문서에서는 한 페이지가 두 유형을 겸하는 일이 흔하므로, 분류는 폴더 이동이 아니라 `type` 지정과 분리 판단으로 다뤄야 한다.

## 검토 큐에 남는 페이지

아래 항목은 확정된 정의로 승격하지 않고 검토 큐에 남긴다. 큐에 있다는 것은 틀렸다는 뜻이 아니라, 승인할 사람과 근거가 아직 정해지지 않았다는 뜻이다.

- **OKF와 Apache Ossie 페이지의 Metric 부분**: approved query surface와 해시 규칙을 Metric 템플릿으로 옮기는 일은 했지만, 실제 지표 소유자가 승인한 Metric 페이지는 아직 없다. 샘플 지표로 만든 템플릿을 운영 정의로 읽으면 안 된다.
- **결정 요청 여섯 가지**: 플랫폼 목표 재정의, 거버넌스 위원회, 소유자 지정, Agent 신원과 승인 관문 의무화, 의미 자산 소유와 이식성, 첫 파일럿 도메인은 결정권자가 정해야 하는 항목이다. 2026-12-27에 열린 반영안 네 가지는 자율 반영으로 기록됐지만, 결정 요청 자체는 여전히 열려 있다.
- **근거 지도의 등급 판정**: 주장별 등급은 분석 판단이지 승인된 기준이 아니다. 보고에 실을 때는 등급과 한계를 함께 옮겨야 한다.
- **Databricks 페이지의 기본값 지적**: MANAGE PAGES 기본 부여와 외부 snippet 노출은 제3자 감사와 문서 대조에 기대고 있어, 실제 워크스페이스에서 확인하기 전에는 도입 전제로 확정하지 않는다.
- **Ontology 페이지의 구분 기준**: 라벨, 계산, 도출로 가르는 한 줄 기준은 실사의 첫 질문이지 판정 규칙이 아니다. 파생 지표와 규칙 엔진도 입력하지 않은 결론을 내놓을 수 있다.

검토 큐 운영 규칙은 단순하다. 큐에 남은 페이지는 `status: draft`로 두고, 검색 결과에서는 후보로만 취급하며, 최종 선택은 승인 상태와 해시 일치로 거른다. 오래된 페이지는 숨기지 말고 `stale`로 표시해 재검토 큐가 되게 한다. 중복이 생기면 검색 순위가 아니라 승인 상태가 이기고, 진 페이지는 `deprecated`로 남겨 링크가 깨지지 않게 한다.

## OKF 내보내기에서 빠지거나 의미가 달라지는 항목

Wiki 페이지를 OKF concept 파일로 내보낼 때 그대로 옮겨지지 않는 것들이다. 변환 손실은 대개 침묵으로 나타나므로, 빠지는 항목을 목록으로 남기는 것 자체가 운영 장치다.

- **승인 상태의 강제력**: `status: approved`는 파일에 적힌 표시일 뿐이다. OKF를 읽는 소비자가 이를 존중하는지, 해시가 어긋날 때 질의를 거부하는지 경고만 하는지는 소비 쪽 구현에 달렸다. 해시는 변경을 드러낼 뿐 막지 않는다.
- **개인정보 규칙의 집행**: 본문에 적힌 금지 분해와 개인정보 규칙은 설명이지 집행이 아니다. 실제 행 수준 정책은 실행 층이 강제해야 하며, 내보낸 파일만으로는 권한이 따라가지 않는다.
- **근거 등급과 한계**: Source 페이지의 `evidence_grade`와 한계 서술은 OKF concept의 정해진 자리가 없어, 본문 글로 옮기면 기계가 읽는 등급으로는 사라진다.
- **검토 큐와 미결정 상태**: Decision 페이지의 열린 항목과 검토 큐 이유는 OKF에 대응하는 구조가 없다. 내보내면 결정된 것처럼 읽힐 위험이 있어, 미결정 항목은 내보내기에서 빼거나 본문에 명시해야 한다.
- **링크 그래프의 방향과 의미**: Wiki 링크는 관련성을 가리키지만, OKF fragment 링크는 모델 내부 항목의 주소다. 페이지 사이 링크를 fragment로 옮기면 의미가 달라지고, 이름에 점이 들어간 항목은 주소가 모호해진다.
- **모델 파일 내부 선택**: Apache Ossie 파일 하나에 모델이 여러 개 들어갈 수 있는데 concept는 파일만 가리키고 내부 모델을 고르지 못한다. 모델당 파일 하나로 쪼개지 않으면 참조가 어긋난다.
- **방언 식과 커스텀 확장**: 변환 과정에서 해당 방언 식이 없는 필드와 지표가 조용히 건너뛰어지고, unique key와 커스텀 확장이 빠지는 사례가 확인됐다. 옮기지 못한 부분을 경고 목록으로 보고받는 형태를 요구해야 한다.
- **시간순 변화와 폐기 기록**: Entity 페이지의 시간순 변화, `deprecated`로 남긴 옛 정의의 이유는 OKF concept의 현재 상태 중심 구조에 자리가 좁다. 이력이 필요하면 Wiki 쪽에 남겨야 한다.
- **소유자 구분**: 의미를 정한 사람, 파일로 옮긴 사람, 승인한 사람, 확인하는 사람의 구분은 OKF의 승인자 표기 하나로 뭉개지기 쉽다. 책임 소재가 필요한 조직에서는 이 손실이 가장 크다.

## 버전 고정 규칙

OKF와 Apache Ossie는 둘 다 아직 움직이는 중이다. 그래서 템플릿에 버전을 박아 둔다.

- **OKF 0.3 고정**: Metric 페이지와 OKF concept 파일은 `okf_version: "0.3"`을 명시한다. OKF는 v0.3와 첫 use case 가이드 단계로, 표준이라기보다 Google이 제안하는 관례에 가깝다. 1.0 이전에는 깨지는 변경이 있을 수 있으므로, 버전을 올릴 때는 concept 파일 전체를 다시 검토하고 해시를 갱신한다.
- **Apache Ossie 0.3.0.dev0 고정**: semantic model 파일은 `ossie_version: "0.3.0.dev0"`을 명시한다. 릴리스된 스펙은 0.1.1뿐이고 0.3.0.dev0은 미릴리스 초안이라 스키마가 바뀔 수 있다. Snowflake와 dbt Labs 문서는 구버전 0.1.x를 다루고 있어, 초안 형식으로 쓴 파일이 그쪽에서 열리지 않을 수 있다.
- **해시로 검토 버전 고정**: Metric 페이지는 `semantic_model_version`에 검토된 모델 파일의 SHA-256 해시를 남긴다. 모델이 바뀌어 해시가 어긋나면 페이지는 `stale`이 되고 재검토 큐로 간다. 자동 갱신으로 해시만 새로 쓰지 않는다. 승인은 특정 버전에 대한 것이기 때문이다.
- **버전 혼합 금지**: 한 Wiki 안에서 OKF와 Ossie 버전을 섞지 않는다. 벤더가 지원하는 스펙 버전을 실사에서 확인하고, 0.3.0-incubating 릴리스와 벤더 이동 여부를 관찰 항목으로 관리한다. 이식성은 파일 형식이 있다는 사실이 아니라 왕복 변환 실험으로만 검증된다.

## 돌려본 결론

여섯 유형 골격은 기존 문서에 대입해도 대체로 버텼다. 어긋난 세 건이 보여 준 것은 분류 실패가 아니라, 실제 문서가 유형을 겸한다는 사실과 결정과 등급 같은 판단 층이 페이지 유형 밖에 있다는 점이다. 그래서 운영의 무게는 템플릿 자체보다 검토 큐와 승인 상태, 해시와 버전 고정에 실린다.

다음에 확인할 것은 세 가지다. 실제 지표 하나로 Metric 페이지와 Ossie 모델 파일을 만들어 왕복 변환에서 무엇이 빠지는지 재는 일, 결정 요청 여섯 가지를 결정마다 페이지로 나누는 일, 그리고 OKF concept 파일을 실제로 존중하는 소비자가 있는지 확인하는 일이다. 그 전까지 이 프로토타입은 확정 표준이 아니라 돌려본 골격으로 남는다.

관련: [LLM Wiki](../concepts/llm-wiki.md) · [OKF와 Apache Ossie](../concepts/okf-ossie.md) · [근거 지도](evidence-map.md)
