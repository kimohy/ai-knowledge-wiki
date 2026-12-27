# Looker Semantic Layer와 MCP 아키텍처

## 한 줄로

외부 Agent가 데이터베이스에 직접 SQL을 추측해 던지는 대신, Looker 안에 이미 정의된 의미 모델(LookML)을 MCP 도구로 탐색하고, 질의는 Looker가 컴파일한 SQL로 실행되며, 권한은 로그인한 사용자의 것을 그대로 상속한다.

## 구성

```
사용자
  │  자연어 질문
  ▼
외부 Agent (ChatGPT Work Data agent, Claude, Gemini CLI, IDE 등)
  │  MCP 클라이언트. 질문을 도구 호출로 바꾼다
  ▼
Looker-managed MCP server  (인스턴스 URL 뒤 /mcp)
  │  OAuth 2.1 인증, 관리자가 켠 도구만 노출
  ▼
Looker Semantic Layer (LookML)
  │  Model → Explore → Dimension / Measure / Filter
  │  지표 정의, join 관계, 계산 로직
  ▼
Looker 쿼리 컴파일러
  │  LookML 정의를 데이터베이스 방언 SQL로 컴파일
  │  사용자 권한, role filter, 행 수준 접근 정책 적용
  ▼
데이터베이스 연결 (BigQuery, Spanner, AlloyDB, Lakehouse 등)
  │
  ▼
결과 반환 → Agent가 차트·대시보드로 렌더링
```

## 층별로 맡는 일

- **외부 Agent**: 질문을 이해하고 어떤 도구를 부를지 정한다. 지표 정의를 만들지 않는다. 정의가 없으면 만들 수 없고, 있는 정의 중에서 골라야 한다.
- **MCP server**: Looker 플랫폼 안에 내장된 게이트웨이. 별도 미들웨어를 운영하지 않아도 된다. 기본값은 모든 도구 비활성화이고, 관리자가 명시적으로 켠 도구만 클라이언트에 보인다. 클라이언트는 OAuth로 등록해야 하며, 인증한 사용자의 역할과 접근 권한을 상속한다.
- **LookML Semantic Layer**: 지표와 차원의 정의가 사는 곳. Model은 어떤 테이블을 어떻게 join하는지, Explore는 질의의 출발점, Dimension은 그룹·필터 기준, Measure는 집계 계산을 정한다. 중앙 BI 팀이 net revenue, churn, gross margin 같은 핵심 지표를 한 번 정의하면 모든 Agent가 같은 정의를 재사용한다.
- **쿼리 컴파일러**: Agent가 고른 Explore·Dimension·Measure·Filter 조합을 SQL로 바꾼다. SQL 작성 주체가 Agent가 아니라 Looker라는 점이 핵심이다. join 추측이 사라지고, 권한 필터가 컴파일 단계에서 붙는다.
- **데이터베이스**: 기존 Looker 연결을 그대로 쓴다. BigQuery 같은 분석 플랫폼부터 Spanner, AlloyDB 같은 운영 데이터베이스까지.

## 질의 흐름 사례

"지난 분기 EMEA enterprise net retention이 왜 떨어졌나"라는 질문이 들어오면:

1. Agent가 MCP 도구로 관련 Explore를 찾는다 (`get_models`, `get_explores`).
2. 그 Explore의 Dimension과 Measure 목록을 확인한다 (`get_dimensions`, `get_measures`, `get_filters`).
3. 질문에 맞는 지표와 차원, 필터 조합으로 질의를 실행한다 (`query`). 필요하면 생성된 SQL이나 Looker 링크도 받을 수 있다 (`query_sql`, `query_url`).
4. Looker가 LookML 정의로 SQL을 컴파일하고, 로그인 사용자의 권한·role filter·행 수준 정책을 적용해 데이터베이스에서 실행한다.
5. 결과가 Agent로 돌아오고, Agent가 차트나 대시보드로 그린다. 저장된 Look이나 Dashboard를 만들 수도 있다 (`make_look`, `make_dashboard`).

읽기만 있는 게 아니다. 도구 목록에는 LookML 파일을 만들고 고치는 개발 도구(`dev_mode`, `create_project_file`, `update_project_file`)와 인스턴스 상태 점검 도구도 있다. 그래서 관리자가 어떤 도구를 켜는지가 곧 Agent의 권한 범위를 정한다.

## 거버넌스와 한계

- Agent는 인증한 사용자가 볼 수 없는 데이터와 모델에 접근할 수 없다. VPC Service Controls, CMEK, IP allowlist 같은 기존 경계도 그대로 적용된다.
- 모든 Agent 행동은 System Activity와 Cloud Audit Logs에 남는다.
- 다만 OAuth scope 단위의 세밀한 권한은 아직 지원되지 않는다. 통제는 전역 도구 allowlist와 사용자 기본 권한에 의존한다.
- 동적 클라이언트 등록은 지원되지 않고, 도구 목록을 바꿔도 연결된 클라이언트에 자동 반영되지 않아 재연결이 필요하다.
- 미리보기 단계라 고정 용량으로 운영되며 피크 시간대 타임아웃이 있을 수 있다. 도구 호출은 인스턴스 API 쿼터를 소모한다.
- 정확도는 결국 LookML 정의 품질에 달렸다. 정의가 틀리면 모든 Agent가 일관되게 틀린다. 일관성과 정확성은 다른 문제다.

## 다섯 조직 그림에 대면

- Knowledge Hub에 해당하는 자리가 LookML 모델 소유자다. 정의 승인·변경 이력이 여기서 갈린다.
- DataWorks Catalog에 해당하는 탐색·등록은 Explore와 Model 목록으로 드러난다.
- Data Integrity의 품질 게이트는 Looker 안에 직접 대응물이 약하다. 정의가 값과 맞는지는 별도 검증이 필요하다.
- Data FDE는 외부 Agent를 붙이는 쪽, AI Ready Data는 도메인이 LookML 모델을 갖추도록 돕는 쪽으로 읽힌다.
- Agent 소유권과 정의 소유권이 분리된다는 점이 이 구조의 요지다. Agent는 갈아끼울 수 있고, 정의와 권한은 Looker 쪽에 남는다.

## 출처

- Google Cloud Blog, Looker governed metrics for the Data agent in ChatGPT Work (2026-12-19): https://cloud.google.com/blog/products/business-intelligence/looker-governed-metrics-for-the-data-agent-in-chatgpt-work
- Google Cloud Documentation, Looker-managed MCP server: https://docs.cloud.google.com/looker/docs/mcp
- Google Cloud Documentation, MCP 도구 목록: https://docs.cloud.google.com/looker/docs/connect-ide-to-looker-using-mcp-toolbox#ai-tools

## Measure와 Dimension은 누가, 어떻게 정하나

결국 사람이 정한다. Agent는 정의를 소비할 뿐 만들지 않는다. 다만 정하는 일이 두 층으로 갈린다.

- **의미를 정하는 사람**: 지표 소유자, 도메인 담당자, 의미 담당자다. 매출에 취소와 환불을 빼는지, 어느 시점 기준인지, 어느 조직이 공식 숫자로 쓸지를 정한다. 이건 기술 결정이 아니라 업무 결정이라, Looker 밖에서 합의돼야 한다.
- **코드로 옮기는 사람**: LookML 개발자, 보통 analytics engineer나 중앙 BI 팀이다. 합의된 정의를 view 파일의 dimension과 measure로 작성하고, model 파일에서 join 관계와 Explore를 구성한다.

작업 방식은 코드 개발과 같다.

1. 처음에는 데이터베이스 스키마에서 view를 자동 생성할 수 있다. 테이블 컬럼이 dimension 초안이 된다. 그러나 measure는 테이블에 없는 집계라 사람이 만들어야 하고, 자동 생성된 dimension도 이름·타입·숨김 여부를 다듬어야 한다.
2. 개발자는 Development Mode에서 자기 브랜치로 작업한다. 운영 환경에 영향 없이 Explore에서 결과를 미리 본다.
3. LookML 검증과 데이터 테스트로 오류를 확인하고, Git pull request로 리뷰를 받는다. 지표 정의 변경이 코드 변경과 같은 이력을 남기는 지점이다.
4. 승인되면 production에 배포되고, 그때부터 모든 사용자와 Agent가 같은 정의를 쓴다.

AI가 초안을 만들 수는 있다. MCP 개발 도구로 Agent가 LookML 파일을 작성·수정할 수 있지만, 그건 Development Mode 안의 초안이고 production 반영은 여전히 사람의 리뷰와 배포를 거친다. OntologyBench에서 자동 구축 Ontology가 검증 없이 운영에 오르면 성능을 깎았다는 결과와 같은 구조다. 초안 생성은 싸졌고, 승인 운영이 병목이 된다.

현업 사용자가 즉석에서 만드는 table calculation이나 custom field도 있지만, 그건 개인 분석용이라 governed definition이 아니다. 전사 지표로 쓰려면 LookML에 들어가 리뷰를 거쳐야 한다.

그래서 다섯 조직 그림으로 옮기면, Knowledge Hub가 의미 합의와 승인 기준을 쥐고, 도메인 의미 담당자가 자기 지표의 정의를 책임지고, LookML 개발자가 그걸 코드로 옮기며, Data Integrity가 값이 정의와 맞는지 검증하고, AI Ready Data가 도메인이 이 과정을 스스로 할 수 있게 돕는 구조가 된다.

## 사례로 보면: 순매출 Measure 하나가 공식 정의가 되는 과정

아래는 특정 회사의 실제 운영이 아니라, 위 구조가 현장에서 어떻게 굴러가는지 보여 주는 가상의 사례다.

문제는 대개 숫자가 서로 다를 때 드러난다. 영업은 주문 금액을 매출로 보고, 재무는 취소와 환불을 뺀 금액을 보고, 고객지원은 배송 완료 건만 센다. 셋 다 자기 업무에서는 맞는 숫자지만, Agent에게 "이번 달 순매출"이라고 물으면 어느 정의를 골라야 하는지 알 수 없다. Looker가 해결하는 것은 이 합의 자체가 아니라, 합의된 정의를 모든 질의가 같은 방식으로 쓰게 만드는 일이다.

순서는 이렇게 잡는 편이 좋다.

1. **의미를 먼저 문장으로 고정한다.** 도메인 지표 소유자가 "순매출은 배송 완료 주문의 상품 금액에서 취소·환불 금액을 뺀 값이며, 기준일은 배송 완료일, 통화는 결제 통화 기준"처럼 적는다. 포함·제외 조건, 기준 시점, 소유자, 적용 범위를 함께 남긴다. 이 문장이 없으면 LookML 코드는 있어도 공식 정의라고 부르기 어렵다.
2. **Dimension과 Measure로 나눈다.** 배송 완료일, 지역, 제품군, 판매 채널은 Dimension이 되고, 순매출 금액과 주문 수는 Measure가 된다. 원본 컬럼에서 Dimension 초안을 만들 수는 있지만, 취소·환불을 어떤 join과 필터로 반영할지는 사람이 정해야 한다.
3. **LookML 개발자가 Development Mode에서 구현한다.** view 파일에 Dimension과 Measure를 쓰고, model 파일에서 주문·취소·환불 테이블의 join과 Explore를 구성한다. 이때 지표 이름만 만들지 말고 설명, 소유자, 기준 시점, 제외 조건을 메타데이터에 같이 넣어야 Agent와 사용자가 정의를 오해하지 않는다.
4. **값이 정의와 맞는지 따로 검증한다.** Data Integrity 역할은 코드가 문법적으로 맞는지만 보지 않는다. 특정 월의 재무 마감 숫자와 비교하고, 환불이 다음 달에 발생한 주문, 부분 취소, 통화 변환 같은 경계 사례를 골라 기대값과 대조한다. LookML 검증은 오류를 줄여 주지만 업무 의미가 맞는지는 보장하지 않는다.
5. **리뷰에서 의미와 코드를 분리해 승인한다.** 도메인 소유자는 정의 문장이 맞는지, LookML 개발자는 구현이 그 문장을 따르는지, Data Integrity는 검증 증거가 충분한지를 본다. Knowledge Hub는 전사 공통 지표인지, 도메인 전용 지표인지와 이름 충돌을 확인한다. 한 사람이 세 가지를 모두 승인하면 형식만 남기 쉽다.
6. **production 배포 뒤에야 MCP로 노출한다.** 배포 전 초안은 Agent가 공식 답에 쓰면 안 된다. 배포 후에는 관리자가 필요한 MCP 도구만 켜고, 사용자는 자기 권한 범위 안에서만 Explore와 Measure를 본다. Agent는 순매출 정의를 새로 만들지 않고 승인된 Measure를 골라 지역·기간 같은 Dimension으로 나눠 질의한다.
7. **변경도 같은 길을 거친다.** 환불 정책이 바뀌면 기존 Measure를 조용히 고치지 않는다. 정의 문장, LookML, 검증 사례, 변경 사유를 한 묶음으로 리뷰하고, 과거 숫자가 다시 계산되는지, 새 정의가 어느 시점부터 적용되는지를 밝힌다. 이 기록이 없으면 숫자가 바뀐 이유를 나중에 설명할 수 없다.

여기서 하지 말아야 할 일도 분명하다. 현업 사용자가 만든 table calculation을 곧바로 전사 지표로 부르지 않고, Agent가 제안한 LookML 초안을 리뷰 없이 production에 올리지 않으며, 이름이 같은 Measure를 도메인마다 따로 만들어 Agent가 임의로 고르게 두지 않는다. 반대로 모든 지표를 중앙 조직이 직접 만들 필요도 없다. 도메인이 자기 정의를 책임지고, Knowledge Hub는 공통 이름과 승인 기준을 지키며, AI Ready Data는 도메인이 이 과정을 반복할 수 있게 돕는 편이 병목을 줄인다.

결국 병목은 Measure를 코드로 쓰는 속도가 아니다. 누가 의미를 정하고, 어떤 증거로 승인하며, 바뀔 때 누가 다시 책임지는지가 병목이다. Looker와 MCP는 그 결정을 실행 가능한 형태로 고정해 줄 뿐, 결정 자체를 대신하지 않는다.
