---
type: Analysis
status: approved
updated: 2026-12-28
owner: Knowledge Hub (제안)
---

# 참조 링크 심층 확인: 개념·분석 페이지

개념과 분석 페이지에 인용된 링크 중 한 줄 언급에 그쳤던 것들을 원문으로 다시 확인했다. 이미 항목별 분석이 있는 자료(Boundary, OntologyBench, Knowledge Compiler, 벤더 공식 발표 등)는 제외했다.

## DataHub OKF 문서

주장은 OKF 0.3이 2026-11-18 최종본이며, 필수 필드는 type 하나뿐이고 신뢰는 저장하지 않고 소비자가 계산한다는 것이다. verified 시각이 generated 시각보다 오래되면 그 검토는 역사 기록으로 떨어지고, team 이름은 사람 검토로 치지 않는다. 근거는 공식 규격 인용과 도구 목록이며, DataHub 가져오기가 OKF 메타데이터를 자기 문서 상태나 권한으로 바꾸지 않는다는 점까지 밝혔다. 한계는 DataHub 문서가 0.2 기준으로 쓰인 부분이 있어 0.3 수용은 코드 근거로만 확인된다는 것이다.

바뀌어야 할 페이지: concepts/okf-ossie.md에 신뢰 등급이 저장값이 아니라 계산값이라는 점과 team 검토의 취급을 넣어야 한다. concepts/llm-wiki.md의 승인 상태 서술도 같은 기준으로 다듬을 필요가 있다.

출처: https://docs.datahub.com/docs/standards/okf

## DataHub Apache Ossie 대조 문서

주장은 Ossie가 질의 엔진이 아니라 교환 형식이며, 기존 Semantic Layer를 유지한 채 이동할 때만 쓴다는 것이다. dbt는 0.1.x만 읽고 0.3.0.dev0을 읽지 않으며, LookML 방향 변환기는 없고 Ossie에서 LookML로만 간다. 변환기는 conversion metric, private metric, window·grain·offset 의미가 있는 지표를 버리고, Cube의 fan-out 보정은 Ossie 식으로 옮길 수 없다. 근거는 각 도구 공식 문서와 변환기 저장소이며 마지막 확인 날짜가 붙어 있다. 한계는 2026-12-08 확인 기준이라 이후 변화는 반영되지 않았다는 것이다.

바뀌어야 할 페이지: concepts/okf-ossie.md에 방향별 변환 가능 여부와 버려지는 지표 종류를 표로 넣어야 한다. analysis/contradictions.md의 이식성 판정도 이 근거로 강해진다.

출처: https://docs.datahub.com/docs/standards/apache-ossie-vs-metricflow-lookml-cube

## BankyBluePrints OKF 해설

주장은 OKF가 pre-1.0이라 minor 버전에도 breaking change가 들어 있고, 저장소는 두 번 옮겨졌으며, Google이 여전히 유지하고 독립 거버넌스 기구가 없다는 것이다. Attested Computation은 정의 검토와 실행 증명을 분리하고, receipt 형식과 attester 샌드박싱은 v0.3에서 미뤄졌다. 근거는 규격 본문과 저장소 이력 대조다. 한계는 제3자 해설이라 규격 해석이 갈리면 원문이 우선한다는 것이다.

바뀌어야 할 페이지: concepts/okf-ossie.md에 거버넌스 상태와 Attested Computation의 미결 항목을 명시해야 한다. analysis/research-gaps.md의 표준 논의 항목도 이 상태로 갱신할 수 있다.

출처: https://www.bankyblueprints.com/ai/open-knowledge-format/

## MetricGuild Apache Ossie 해설

주장은 0.3.0.dev0이 미출시 초안이라 운영 의존을 피해야 하고, 0.1.1과 초안은 서로 바꿔 쓸 수 없다는 것이다. 가장 눈에 띄는 차이는 문서 루트 구조로, 0.1.1은 semantic_model 목록으로 감싸고 초안은 모델 하나를 루트에 둔다. 변환기 완성도는 저장소가 밝히지 않아 호환성 표 전체가 미검증으로 표시된다. 근거는 프로젝트 저장소와 다운로드 페이지다. 한계는 튜토리얼 사이트라 자체 고정 커밋 기준이라는 것이다.

바뀌어야 할 페이지: concepts/okf-ossie.md의 버전 고정 규칙에 루트 구조 차이와 변환기 완성도 미검증을 넣어야 한다.

출처: https://metricguild.com/learn/what-is-apache-ossie

## TVA Semantic Layer 글

주장은 Ontology가 인가 메커니즘이 아니므로 권한은 데이터 경계에서 강제해야 한다는 것이다. 행 제한은 열 제한이 아니고, 집계 답과 캐시와 내보내기도 따로 평가해야 하며, 신선한 타임스탬프가 도착 완전성을 증명하지 않는다. 근거는 PostgreSQL 행 보안 문서와 dbt 문서 인용이며 실측 수치는 없다. 한계는 컨설팅 성격의 설계 지침이라 사례 검증이 없다는 것이다.

바뀌어야 할 페이지: concepts/semantic-layer.md와 concepts/context-layer.md에 권한 강제 위치와 신선도·완전성 구분을 넣어야 한다.

출처: https://www.tva.sg/insights/semantic-layer-enterprise-data-ai

## Shirokoff Knowledge Graph 해설

주장은 RDF 1.2가 Candidate Recommendation Draft, SPARQL 1.2와 SHACL 1.2가 Working Draft라 구축 기준은 여전히 1.1과 2017 SHACL이라는 것이다. OWL은 추론하고 SHACL은 검증한다는 구분, owl:sameAs는 OWL을 아는 저장소만 동작한다는 점, RDF와 property graph의 선택 기준을 사례로 풀었다. 근거는 W3C 문서 인용과 개인 실무 경험이다. 한계는 단일 저자 해설이라 성능 수치가 없다는 것이다.

바뀌어야 할 페이지: concepts/knowledge-graph.md와 concepts/ontology.md에 표준 성숙도 날짜와 sameAs 동작 조건을 넣어야 한다.

출처: https://shirokoff.ca/blog/knowledge-graphs-semantic-web

## GraphOWL 표준 문서

주장은 표준 준수를 날짜와 함께 행마다 밝히는 방식 자체가 근거라는 것이다. SHACL은 구현했지만 sh:closed와 qualifiedValueShape 등은 미구현이고, 생성된 Ontology 모델이 쓴 shape 일부는 엔진이 강제하지 않는다. RDF 1.2 정렬은 rdf:reifies 방출이 아직 없다. 근거는 제품 저자의 자기 신고이며 인증된 준수가 아니라고 스스로 밝힌다. 한계는 자기 신고라 W3C 테스트 통과 여부는 알 수 없다는 것이다.

바뀌어야 할 페이지: playbooks/vendor-due-diligence.md에 표준 준수 주장의 날짜와 미구현 목록을 묻는 질문을 추가할 근거가 된다. concepts/ontology.md의 SHACL 서술에도 강제 범위 확인이 필요하다.

출처: https://docs.graphowl.app/reference/standards/

## AI-Ready Data 네 축 글

주장은 카탈로그, Semantic Layer, Knowledge Graph, Ontology와 SHACL의 역할 구분과, 검증 여부와 확률적 경계라는 두 설계 기준이다. 매핑 Knowledge Graph와 추출 Knowledge Graph의 신뢰도 차이, BEAVER에서 기업 데이터 정확도가 크게 떨어지고 암묵적 조인과 도메인 지식이 병목이라는 인용이 근거다. 저자는 AWS 소속이며 개인 의견임을 밝힌다. 한계는 합성 보험 사례 중심이고 인용 수치는 원논문 조건을 함께 봐야 한다는 것이다.

바뀌어야 할 페이지: concepts/context-layer.md와 concepts/knowledge-graph.md에 매핑·추출 구분과 확률적 경계 기준을 넣어야 한다. analysis/evidence-map.md에는 인용 수치의 출처 성격을 표시해야 한다.

출처: https://bits-bytes-nn.github.io/insights/data-architecture/2026/07/27/ai-ready-data-semantic-layer-knowledge-graph.html
