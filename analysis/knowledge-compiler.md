---
type: Analysis
status: approved
updated: 2026-12-28
owner: Knowledge Hub (제안)
---

# Google Knowledge Compiler 분석

GoogleCloudPlatform의 knowledge-compiler는 덱, PDF, 문서, 대화 기록을 OKF v0.3 Markdown Wiki로 컴파일해 AI 코딩 Agent에게 세션을 넘는 로컬 메모리를 주는 오픈소스 도구다. Apache-2.0이고 2026-11-04에 만들어져 v1.4.6까지 나왔다. 우리가 설계한 LLM Wiki 구조와 거의 같은 그림을 Google이 실제 구현으로 내놓았다는 점에서 중요하다.

## 구조

원본 증거를 두는 raw 층, 컴파일된 의미 노트를 두는 wiki 층, 점진적 탐색의 닻이 되는 루트 index를 나눈다. Agent는 약 500토큰짜리 루트 index를 먼저 읽고 1~2홉 링크를 따라가므로 컨텍스트를 통째로 채우지 않는다. 표, Mermaid 다이어그램, 각주 인용, 검증 신선도, 폐기 체인(status: deprecated와 superseded_by)을 보존하고, 공식 OKF 검증기를 오류 없이 통과한다고 밝힌다.

도구는 열 가지 Agent skill과 CLI로 나뉜다. 수집(vault-extract, SHA-256 캐시), 세션 증류, BM25와 그래프 확장 검색(vault-query), 엄격한 OKF lint(vault-lint), 사실 교정 sweep(vault-correct), 3D WebGL 그래프, 민감정보를 걷어낸 공유, DLP 검사, skill 평가, 생명주기 hook이다. MCP 서버는 기본으로 켜지지 않고 선택 사항이며, 로컬 stdio와 Cloud Run 배포 두 가지를 제공한다. 읽기 도구 다섯 개가 두 방식에서 같다.

## 근거와 수치

자체 벤치마크에서 그래프 확장을 붙인 검색이 Recall@1 96.8%, 다중 홉 100%를 기록했고, 평평한 Markdown BM25는 61.3%였다. 다만 표본은 자체 제작한 21개 노트 starter vault와 36개 질의라, 방향 신호로는 쓸 수 있어도 전사 규모 성능으로 읽으면 안 된다. 중복 검사의 F1 100%도 16건 기준이다. 토큰 절감 95.2% 역시 같은 표본이다.

## 우리 구조와 맞는 점, 다른 점

맞는 점이 많다. 원본 층과 Wiki 층 분리, index에서 시작하는 탐색, 해시로 원본을 고정하는 수집, 폐기된 개념을 지우지 않고 superseded_by로 잇는 방식, lint로 깨진 링크와 낡음을 잡는 운영이 우리 설계와 겹친다. 사실 교정 sweep이 현재 진실을 고치면서 원본 회의 기록은 건드리지 않는 것도 같은 원칙이다.

다른 점은 승인이다. 이 도구는 개인 로컬 메모리가 중심이라, 누가 정의를 승인하고 어떤 권한으로 Agent가 쓰는지는 다루지 않는다. 공유 전 민감정보 제거와 DLP 검사는 있지만, 전사 의미 자산의 승인 게이트와 결정 기록은 별도로 얹어야 한다. 또 OKF v0.3 확장은 x-kc-* 접두사로 분리해 표준과 도구 고유 항목을 가른 점이 참고할 만하다. 우리 Wiki도 표준 항목과 내부 운영 항목을 이렇게 나누면 이식성 논의가 쉬워진다.

## 함의

LLM Wiki는 더 이상 개념 제안이 아니라 Google이 유지하는 참조 구현이 있는 패턴이 됐다. 전사 AX 제안에서는 이 구현을 개인·팀 층의 기본 도구로 보고, 그 위에 Knowledge Hub의 승인, Data Integrity의 검증 증거, DataWorks의 등록과 발견을 얹는 그림이 현실적이다. 벤치마크 수치는 자체 표본임을 명시하고 내부 평가셋으로 다시 재야 한다.

출처: https://github.com/GoogleCloudPlatform/knowledge-compiler
