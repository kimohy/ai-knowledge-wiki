---
type: Entity
title: Palantir
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# Palantir

운영 Ontology 진영의 기준점이다. 다른 플랫폼이 의미 정의와 맥락 제공에 머무는 동안, action까지 Ontology 안에서 트랜잭션으로 실행한다.

## 제품 구성
- Ontology: 객체, 링크 같은 semantic element와 action, function, dynamic security 같은 kinetic element를 함께 든다. 명사에 동사와 보안을 결합한 운영 층, 디지털 트윈으로 설명된다.
- Foundry와 AIP: Agent가 객체를 읽고 action을 실행하는 실행 환경.
- Agent SDK와 Agent Manager: TypeScript로 만든 Agent를 버전 있는 Foundry 자원으로 게시하고 Ontology 객체 조회, 함수 호출, 액션 실행에 연결한다. 세션을 이어가며 사람 검토 대기가 가능하다.
- user-scoped Ontology MCP server: 외부 Agent가 로그인 사용자의 Foundry 권한과 OAuth scope 안에서만 객체를 읽고 action을 실행한다. PII marking을 허용 목록에서 빼 Agent를 사람보다 좁게 묶을 수 있다.
- Foundry Automate: 조건 평가와 action 효과가 자동화 owner의 권한으로 실행되고 감사 로그에도 owner가 남는다. 알림만 수신자 각자의 권한을 따른다.

## 시간순 변화
- 2026-12-03부터: user-scoped Ontology MCP server.
- 2026-12-07 주: Model Studio open-weight fine-tuning 전 enrollment.
- 2026-12-10: Thinking Machines Lab Tinker 연동. 고객이 fine-tuned weights를 소유한다. Zeta Global, Tealium 파트너십 확대 발표도 같은 시기다.
- 2026-12-15: backing datasource 없는 Ontology object type GA. 빈 backing dataset 없이 action만으로 채워지는 객체를 만들 수 있다. 대신 object security policy가 필수이고 primary key도 여전히 필요하다. 같은 날 Agent SDK, Agent Manager GA.

## 승인과 권한 기본값
- 객체마다 security policy를 두는 구조라 dataset에서 상속받던 권한의 빈틈을 정책으로 메워야 한다.
- Automate owner는 고정값이 아니라 편집, 저장 과정에서 바뀔 수 있다. 누구의 권한으로 실행되고 누구 이름으로 기록되는지가 설정 항목이다.
- Ontology에 쌓인 의사결정 trace를 평가와 post-training으로 이어 고객 소유 모델을 만드는 루프(Secure Trace Curation)가 슬라이드 수준으로 공개됐다. 문서와 실제 제공 범위는 확인이 필요하다.

## 이식성과 export
- SDK, API 경유만 있고 개방 형식이 없다는 문서 대조가 있다. 정의를 꺼내 다른 플랫폼에 복원하는 경로는 미확인이다.
- 모델 가중치는 고객이 소유할 수 있게 됐지만, 결정 기록과 Ontology 자체의 이식성은 별개 문제다.

## 리전과 프리뷰 경계
- 서울 리전과 국내 제공 형태: 미확인.
- post-training 기능은 계획 단계이며 제공 시점과 조건이 발표에 없다.

## 주장과 한계
- 미국 상업 매출 148% 성장은 회사 실적 기준이다.
- 확인 출처 상당수가 Palantir 발표를 정리한 Foundry News이며 공식 문서 원문 대조가 남아 있는 항목이 있다.
- 실행까지 Ontology 안에 넣는 구조는 결정 기록이 객체 이력에 남는 대신 플랫폼 종속이 깊어진다.

## 실사 질문
1. Ontology 정의를 개방 형식으로 export해 복원할 수 있는가.
2. Automate owner 변경 이력과 실행 주체 기록이 감사에 어떻게 남는가.
3. trace를 학습 데이터로 승격하는 기준과 고객 소유 범위는 어디까지인가.
4. 국내 리전과 폐쇄망 제공 형태는 무엇인가.

수치와 정확도 주장은 벤더 자체 측정인 경우가 많으니 [벤더 실사](../playbooks/vendor-due-diligence.md) 기준으로 읽는다. 근거는 날짜순 스크랩(sources/scan.md)에 있다.
