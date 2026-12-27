---
type: Concept
title: MCP
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# MCP

외부 Agent가 데이터베이스에 직접 SQL을 추측해 던지는 대신, 이미 정의된 의미 모델을 도구로 탐색하고 질의는 정의 쪽이 컴파일해 실행하며, 권한은 로그인한 사용자의 것을 상속하는 통로다. Agent 소유권과 정의 소유권을 분리하는 접점이 MCP다.

먼저 버전부터 바로잡는다. MCP 2.0이라는 스펙 버전은 없다. 프로토콜 버전은 날짜로 표기하고 현행은 2026-07-28이며 다음은 2027-03-30 예정이다. 2.x 숫자는 SDK와 레퍼런스 서버 패키지 버전을 가리킨다(2026-12-27 대조).

## 현행 스펙의 모양

- stateless 코어: initialize 핸드셰이크와 세션 헤더가 사라지고 각 요청이 프로토콜 버전과 클라이언트 정보를 실어 스스로 설명한다.
- 헤더 라우팅: Mcp-Method와 Mcp-Name 헤더로 게이트웨이가 본문을 읽지 않고 라우팅과 인가를 할 수 있다.
- 서버가 클라이언트에 묻는 sampling과 elicitation은 Multi Round-Trip Requests로 바뀌었다.
- 인가: issuer 검증과 Client ID Metadata Documents로의 이동이 들어갔다.

전사 설계에서 MCP로 연다는 말은 세 가지를 같이 적어야 한다. 어느 스펙 버전을 기준으로 하는지, 세션이 없을 때 승인 대기와 결정 기록 같은 상태가 어디에 명시적 핸들로 남는지, 게이트웨이가 헤더만으로 인가할 때 토큰의 audience 검증을 누가 하는지다.

## 사례: Looker Semantic Layer

Google이 2026-12-19에 발표한 ChatGPT Work Data agent용 Looker 플러그인이 대표 사례다.

```
사용자 질문
  ↓
외부 Agent (ChatGPT Work, Claude, Gemini CLI, IDE)
  ↓ MCP 클라이언트가 질문을 도구 호출로 변환
Looker-managed MCP server (인스턴스 URL/mcp)
  ↓ OAuth 2.1, 관리자가 켠 도구만 노출
LookML Semantic Layer (Model → Explore → Dimension / Measure)
  ↓ 지표 정의, join 관계, 계산 로직
Looker 쿼리 컴파일러
  ↓ SQL 컴파일 + 사용자 권한, role filter, 행 수준 정책
데이터베이스
  ↓
결과 → Agent가 차트와 대시보드로 렌더링
```

- 외부 Agent는 질문을 이해하고 도구를 고를 뿐 지표 정의를 만들지 않는다. 있는 정의 중에서 골라야 한다.
- 기본값은 모든 도구 비활성화이고 관리자가 명시적으로 켠 도구만 보인다. 도구 목록에는 LookML 개발 도구와 인스턴스 점검 도구도 있어, 어떤 도구를 켜는지가 곧 Agent 권한 범위를 정한다.
- 질의 흐름은 Explore 찾기, Dimension과 Measure 확인, 질의 실행, 결과 렌더링 순서다. SQL 작성 주체가 Agent가 아니라 Looker라 join 추측이 사라지고 권한 필터가 컴파일 단계에서 붙는다.
- 한계: OAuth scope 단위 세밀한 권한은 아직 없고 통제는 전역 도구 allowlist와 사용자 기본 권한에 의존한다. 동적 클라이언트 등록 미지원, 도구 목록 변경 시 재연결 필요, 미리보기 고정 용량으로 피크 타임아웃 가능, 도구 호출이 API 쿼터를 소모한다. 정확도는 LookML 정의 품질에 달렸고 정의가 틀리면 모든 Agent가 일관되게 틀린다.

## 벤더별 통제 기본값

같은 MCP라도 거버넌스가 갈린다.

- Palantir: user-scoped Ontology MCP server가 로그인 사용자의 Foundry 권한과 OAuth scope 안에서만 객체 조회와 action 실행을 허용하고, PII marking을 허용 목록에서 빼 Agent를 사람보다 좁게 묶을 수 있다(2026-12-20경 대조).
- Databricks: 등록된 MCP의 모든 도구가 기본 노출돼 관리자가 골라야 하며 승인 정책은 Beta다. workspace endpoint는 Unity Gateway 추적 밖에 있다는 지적도 있다(2026-12-21 대조). 외부 MCP 클라이언트가 draft Page를 쓸 수 있어 쓰기 경계도 정해야 한다.
- Snowflake: 도구별 권한과 역할 기반 접근을 쓰고, 호출 역할 권한으로 실행된다.
- Microsoft Fabric IQ MCP: 자연어 답변 Agent가 아니라 로그인 사용자 권한으로 메타데이터 조회와 DAX 실행을 여는 읽기 전용 도구 층이다(2026-12-15 공식 블로그). 2026-12-23 문서 기준 Fabric IQ MCP는 GA지만 Ontology와 data agent는 아직 지원하지 않는다.
- Denodo: metric view, Knowledge Graph, agent skills를 MCP로 제공하고 skill은 Data Marketplace에서 중앙 거버넌스한다(2026-12-14 발표). skill 승인 흐름과 권한 전파의 실제 동작은 문서 확인이 필요하다.
- Starbucks 사례에서는 MCP 도구 연결이 데이터 권한을 자동으로 주지 않는다고 분리했다(2026-12-19). 연결과 권한은 다른 문제다.

## 보안에서 확인된 것

- 2026-12의 실제 움직임은 스펙이 아니라 패치였다. 레퍼런스 서버가 세 번 나왔고 보안 권고 35건 중 치명이 5건이며 대부분 mcp-server-git에 몰렸다는 집계가 있다(제3자 집계, 공식 대조 필요).
- 레퍼런스 서버 v2.10.0(2026-12-25)은 오류 메시지 경로의 자격증명 유출을 막았다. 정상 출력은 이미 가려져 있었지만 오류는 Git 메시지를 그대로 모델에 넘겼고 원격 URL의 토큰이 함께 나갔다. 가림이 성공 경로에만 있었다는 점이 교훈이다.
- 같은 릴리스에서 Python 최소 버전이 올라가, 옛 환경에서는 패키지 관리자가 조용히 취약한 옛 버전을 계속 설치하는 함정이 생겼다. 패치를 적용했다는 주장과 실제 설치된 버전이 패치 버전인지는 별개다.

Semantic Layer나 Ontology를 MCP로 노출할 때도 정상 응답만 검사하면 부족하다. 오류 메시지와 로그가 정의와 자격증명을 그대로 흘리는지까지 실사 항목에 넣어야 한다.

## 실사 질문

1. 어느 스펙 버전을 기준으로 하는가. 세션 방식인가 stateless 방식인가.
2. 기본 노출 범위는 어디까지인가. 등록된 도구가 전부 열리는가, 관리자가 골라 켜는가.
3. 호출 신원은 누구인가. 사용자 권한을 상속하는가, 공유 API key인가, 자동화 owner인가. 감사 로그에 누구 이름이 남는가.
4. 외부 Agent의 쓰기가 draft에 머무는가, 승인 없이 게시되는가.
5. 오류 경로와 로그에서 자격증명과 정의가 가려지는가. 설치된 서버 버전이 패치 버전인지 검증하는가.
6. 승인 대기와 결정 기록 상태는 어디에 남는가.

관련: [Semantic Layer](semantic-layer.md) · [Context Layer](context-layer.md) · [Looker MCP 구조 상세](../sources/looker-mcp.md) · [벤더 실사](../playbooks/vendor-due-diligence.md)
