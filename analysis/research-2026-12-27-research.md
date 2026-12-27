---
type: Analysis
title: 추가 리서치 개별 분석 (논문·표준·오픈소스)
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# 추가 리서치 개별 분석 (2026-12-27)

seen 목록에 없던 항목만 골랐다. 각 항목은 방법, 수치와 그 조건, 재현 가능성, 한계, 전사 AX 제안에 주는 함의 순으로 분석한다. 핵심 용어는 원문 표기를 유지한다.

## 1. NEF: 텍스트에서 Knowledge Graph를 만드는 neuro-symbolic 파이프라인

- 출처: A Neuro-Symbolic Framework for Knowledge Graph Construction from Text, arXiv:2612.04731, 2026-12-02 제출, KGSWC 2026 Best Paper. https://arxiv.org/abs/2612.04731
- 방법: 네 단계로 나눈다. LLM이 triple을 추출하고, 결정적 entity linking이 표면형 인덱스로 개체를 고정하고, embedding 기반 predicate retrieval이 Ontology에서 술어를 찾고, Ontology-aware disambiguation이 검증된 후보 중 최종 triple을 고른다. 핵심은 생성을 LLM에 맡기되 고정(grounding)을 결정적 절차로 분리한 것이다.
- 수치와 조건: Text2KGBench의 DBpedia-WebNLG 과제에서 macro F1 0.628로, 같은 조건의 GPT-4o six-shot 기준선과 비교 대상 시스템을 모두 앞섰다. 단, 이 수치는 이미 Ontology와 Knowledge Graph가 존재하는 벤치마크에서, 주어진 텍스트 안의 triple을 복원하는 과제다. 스키마가 없는 기업 문서에서 개념 자체를 발견하는 과제가 아니다.
- 재현 가능성: 벤치마크가 공개돼 있어 같은 조건 재현은 가능하다. 다만 논문 요약만으로는 모델 버전과 프롬프트 세부까지 확인되지 않아, 절대 수치보다 단계 분리 구조가 재현 대상이다.
- 한계: Ontology가 이미 있다는 전제가 크다. 기업에서는 그 Ontology를 누가 만들고 승인하는지가 병목인데, 이 논문은 그 앞단계를 다루지 않는다. F1 0.628은 나머지 약 37%가 틀리거나 빠진다는 뜻이기도 해서, 자동 적재 후 사람 검토 없이 운영 그래프에 넣을 수준은 아니다.
- AX 함의: Knowledge Graph 구축 파이프라인 설계 원칙으로 반영할 만하다. 추출은 확률적으로, 개체·술어 고정은 결정적으로, 최종 확정은 승인 게이트로. Data Integrity의 검증 증거와 Knowledge Hub의 승인 경계가 파이프라인 단계에 그대로 대응한다.

## 2. The Ontology Bound: 평가가 잡을 수 있는 오류는 Ontology가 정한다

- 출처: The Ontology Bound, arXiv:2612.40776v1, 2026-12-22 제출. https://arxiv.org/abs/2612.40776v1
- 방법: Evalogy라는 공개 도구로, 구조·행동·Governance를 담은 typed Ontology에서 고정 규칙으로 테스트 묶음을 도출하고, field-level lineage를 가진 합성 조직을 만들어 Agent를 결정적으로 채점한다. Ontology를 줄이거나 낡게 만들면 탐지 가능한 오류가 얼마나 사라지는지를 무작위 제거 대조군과 비교해 측정한다.
- 수치와 조건: 손으로 쓴 기존 테스트에서는 17개 모델 구성 중 8개가 strict pass^3 100%에 닿아 변별력이 없었고, 도출된 299개 probe에서는 고정 전략들이 무시한 요소가 지배하는 영역에서만 실패했다. 사전 등록된 5개 모델 패널에서는 Ontology를 Agent에 주는 것만으로는 유의한 이득이 없었고, 채점기 결함을 고친 탐색적 재채점에서야 3개 모델이 11~16점 이득을 보였다.
- 재현 가능성: 도구가 공개됐고 합성 조직이라 재현 설계는 좋다. 다만 채점기 결함이 결론을 뒤집었다는 사실 자체가, 평가 도구 검증이 결과만큼 중요하다는 증거다.
- 한계: 합성 조직이라 실제 기업의 정의 충돌, 권한, 예외를 얼마나 닮았는지는 별도 검증이 필요하다. 사전 등록 결과와 탐색적 재채점 결과가 다르므로, 이득 수치는 확정 근거로 쓰면 안 된다.
- AX 함의: 평가 세트를 Ontology에서 도출한다는 발상이 중요하다. 제안의 평가 하네스를 질문 목록이 아니라 정의·규칙·권한에서 기계적으로 뽑아내면, Ontology가 낡을 때 평가가 무엇을 못 잡는지도 함께 드러난다. Ontology 유지보수의 가치를 측정 가능하게 만드는 장치다.

## 3. AutoOntologyBench: Agent가 만든 Ontology는 전문가 기준에 13점 뒤진다

- 출처: AutoOntologyBench, arXiv:2611.27734, 2026-11-20 제출. https://arxiv.org/abs/2611.27734?context=cs
- 방법: 7개 도메인, 18개 실제 지식 출처, 19,947개 감사된 과제로 구성했고, 같은 지식 표현 조건에서 9개 frontier 모델 Agent를 비교했다. 적용, 수리, 조직, 구축 네 축으로 나눠 본다.
- 수치와 조건: retrieval 위에 Agent가 만든 Ontology를 얹으면 과제 성공률이 6.1점 오르지만, 전문가가 만든 기준 Ontology에는 13.0점 뒤진다. 과학 연구 과제 중심이라 기업 분석 질문과 성격이 다르다.
- 재현 가능성: 과제와 출처가 명시돼 있어 구조 재현은 가능하나, frontier 모델 세대 교체에 수치가 빠르게 낡는다.
- 한계: OntologyBench의 자동 구축 무개선 결과와 방향이 다르다. 차이는 과제 성격으로 보인다. 여기서는 지식을 조직하는 것 자체가 과제라 Ontology가 도움이 되고, OntologyBench에서는 정확한 join과 물리 매핑이 필요해 자동 구축의 오류가 그대로 손해가 됐다. 두 결과를 합치면, 자동 Ontology의 가치는 과제가 의미 조직인지 정확한 계산인지에 달려 있다.
- AX 함의: 자동 생성 Ontology를 전면 부정할 근거도, 전면 신뢰할 근거도 없다. 도메인별로 과제 유형을 나눠, 탐색·조직 과제에는 자동 초안을 넓게 쓰고, 계산·실행 과제에는 승인된 정의만 쓰게 하는 등급 구분이 제안에 필요하다.

## 4. What Does an Ontology Catch?: 검사자로서의 Ontology는 오탐을 만든다

- 출처: What Does an Ontology Catch?, arXiv:2610.37809. https://www.alphaxiv.org/abs/2610.37809
- 방법: Knowledge Graph 질문에 답하는 Agent의 SPARQL 쿼리를 Ontology에서 도출한 결정적 검사로 검증하고, 검사 자체를 평가 대상으로 삼았다. curated, LLM 생성, 데이터에서 도출한 세 종류 Ontology를 맥락 제공, 검사, 둘 다로 써서 비교했다. UniProt(약 4억 triple), Rhea, 약 10억 triple 규모의 비공개 기업 그래프를 썼다.
- 수치와 조건: UniProt에서 curated Ontology 검사는 데이터 도출이나 LLM 생성 Ontology보다 정답을 더 많이 오탐했다. 실제 Agent 답변에서는 curated 검사의 flag 정밀도가 무작위 flag보다 약간 나은 수준이었다. 이유는 공개된 Ontology가 자기 데이터를 다 설명하지 못하기 때문이다. 선언되지 않은 property를 쓴 정답 쿼리가 위반으로 잡힌다.
- 재현 가능성: 공개 그래프 부분은 재현 가능하나 기업 그래프는 비공개라 핵심 주장 일부는 검증할 수 없다.
- 한계: SPARQL 쿼리 구조 검사에 한정된 결과다. 값의 정확성이나 업무 규칙 위반 검사는 다루지 않는다. 그래도 검사 실패 양상, 즉 오탐이 Agent를 정답에서 오답으로 고치게 만드는 경로는 일반적이다.
- AX 함의: 실행 통제에서 Ontology 기반 차단은 단독 게이트로 쓰면 안 된다. 오탐률을 함께 측정하고, 차단이 아니라 재검토 큐로 보내는 설계, 그리고 Ontology가 데이터를 설명하지 못하는 구간을 Data Integrity가 상시 측정하는 운영이 필요하다. 승인 피로 문제와 같은 뿌리다. 틀린 경고가 쌓이면 사람은 경고를 무시한다.

## 5. WiCER: LLM Wiki 컴파일은 사실을 버리고, 진단이 이를 되돌린다

- 출처: WiCER, arXiv:2605.07068, 2026-05-08 제출. https://arxiv.org/abs/2605.07068
- 방법: RepLiQA 17개 도메인, 6,800개 질문으로 LLM Wiki 컴파일의 정보 손실을 측정했다. WiCER는 컴파일된 Wiki를 진단 probe로 평가해 버려진 사실을 찾고, 다음 컴파일에서 그 사실의 보존을 강제하는 반복 알고리즘이다.
- 수치와 조건: 검증 없이 컴파일하면 5점 만점에 2.14~2.32점으로 원본 full-context 3.46점보다 크게 낮고, 치명적 실패율이 53~60%였다. WiCER 1~2회 반복으로 잃은 품질의 80%를 회복했고 치명적 실패는 상대적으로 55% 줄었다. 절제 실험에서 이득은 일반적 고정이 아니라 표적 진단에서 나왔다(+0.95 대 +0.16).
- 재현 가능성: 코드와 벤치마크를 공개했다고 명시한다. 다만 KV cache 추론이라는 특정 서빙 방식을 전제하므로, 파일 기반 Wiki 탐색과는 조건이 다르다.
- 한계: 단일 저자, arXiv 단계다. 질문이 미리 정해진 벤치마크에서는 진단 probe가 사실상 정답지를 보고 고치는 구조가 될 수 있어, 실제 운영 질문 분포와의 간격이 남는다.
- AX 함의: 우리 Wiki 운영에 직접 닿는다. 스크랩을 Wiki로 컴파일하는 과정 자체가 사실을 버릴 수 있으므로, 컴파일 후 원본 대조 probe, 즉 대표 질문으로 Wiki만 보고 답할 수 있는지 검사하는 lint가 필요하다. 지금 Wiki의 심층 분석 층이 얇다는 지적이 반복된 것도 같은 현상이다.

## 6. Apache Ossie: 아직 릴리스가 없고, 버전이 갈라져 있다

- 출처: DataHub 문서와 MetricGuild 정리, 2026-12 확인. https://docs.datahub.com/docs/standards/apache-ossie-vs-metricflow-lookml-cube , https://metricguild.com/learn/what-is-apache-ossie
- 방법: 표준 현황 조사다. Apache Ossie는 2026-06-22 Apache Incubator에 들어갔고, 릴리스된 스펙은 2025-12-11의 0.1.1뿐이며, 현재 개발 버전 0.3.0.dev0은 미릴리스 초안으로 스키마가 바뀔 수 있다고 명시돼 있다.
- 수치와 조건: Snowflake와 dbt는 구버전 0.1.x를 문서화하고 저장소는 0.3.0.dev0을 검증한다. 초안 형식으로 쓴 파일이 Snowflake나 dbt에서 안 열릴 수 있다. converter 패키지는 PyPI에 올라가지 않은 개발 패키지다.
- 재현 가능성: 버전 상태는 저장소와 벤더 문서로 직접 확인 가능하다.
- 한계: 제3자 정리에 의존한 부분이 있어, 도입 결정 전에는 저장소 원본 확인이 필요하다.
- AX 함의: Ossie를 이식성 보장의 근거로 로드맵에 박으면 안 된다. 지금 단계에서는 정의 파일의 소유와 내보내기 실험 대상으로 두고, 0.3.0-incubating 릴리스와 벤더 이동 여부를 관찰 항목으로 관리하는 것이 맞다. 벤더 실사 질문에 어떤 스펙 버전을 지원하는지 반드시 포함해야 한다.

## 7. RDF 1.2·SPARQL 1.2·SHACL 1.2: 현행 Recommendation은 아직 1.1과 2017년판이다

- 출처: 2026-12-22 기준 표준 상태 정리. https://shirokoff.ca/blog/knowledge-graphs-semantic-web , https://docs.graphowl.app/reference/standards/
- 방법: W3C 문서 상태 대조다. RDF 1.2 Concepts는 Candidate Recommendation Draft(2026-11-16), SPARQL 1.2 Query와 SHACL 1.2 Core는 Working Draft다. 구축 기준이 되는 Recommendation은 RDF 1.1(2014), SPARQL 1.1(2013), SHACL(2017), OWL 2(2012)다.
- 수치와 조건: RDF 1.2의 핵심은 triple term과 rdf:reifies로, 진술에 대한 진술, 즉 출처와 승인 상태를 그래프 안에 표준 형태로 적는 길이다. SHACL 1.2 Core에는 sh:agentInstruction 같은 Agent 지향 요소가 들어갔다는 보고도 있다.
- 재현 가능성: w3.org 원본으로 확인 가능하다.
- 한계: 제3자 정리가 여럿이라 세부 날짜는 원본 대조가 필요하다. 일정은 이미 밀린 적이 있어 Recommendation 시점을 예측 근거로 쓰면 안 된다.
- AX 함의: 지금 구축은 현행 Recommendation으로 하고, 1.2는 출처·승인 기록 형식의 후보로 관찰한다. 특히 결정 기록을 그래프에 남기는 설계는 RDF 1.2의 방향과 맞지만, 표준 확정 전에는 자체 필드로 기록하고 변환 경로만 열어 두는 편이 안전하다.

## 8. OKF v0.3: provenance와 lifecycle이 1급 필드가 됐다

- 출처: OKF v0.3 현황 정리, 2026-11~12 확인. https://docs.datahub.com/docs/standards/okf , https://www.bankyblueprints.com/ai/open-knowledge-format/
- 방법: 스펙 버전 추적이다. OKF는 2026-06-12 v0.1로 나왔고, v0.2에서 provenance, trust, freshness, lifecycle, attestation 필드가 들어갔으며, v0.3(2026-11-19 발표)에서 superseded_by, 번들 메타데이터, 확장 키 규칙이 추가되고 유지 주체가 독립 GitHub 조직으로 옮겨갔다.
- 수치와 조건: 여전히 1.0 이전이라 minor 버전에서 breaking change가 있었고 v0.3에도 두 건 있다. 필수 필드는 type 하나뿐이라는 느슨한 계약은 유지된다.
- 재현 가능성: 스펙 저장소와 validator가 공개돼 있다.
- 한계: Google 밖 도구의 실제 준수는 아직 초기다. 필드가 있다는 것과 소비자가 그 필드를 존중한다는 것은 다르다.
- AX 함의: 우리 Wiki frontmatter에 superseded_by와 provenance에 해당하는 필드를 맞추면 OKF 소비 도구와 호환되는 방향이다. 다만 스펙이 빠르게 바뀌므로, 필드명을 그대로 고정하기보다 변환 가능한 자체 규약을 유지하고 버전 선언을 남기는 편이 낫다.

## 9. Cosmos Semantic과 ibl.ai/ontology: 작은 오픈 구현이 보여주는 공통 골격

- 출처: Cosmos Semantic 0.7.0(2026-12-22), ibl.ai/ontology(MIT). https://cosmosdata.ai/semantic/ , https://github.com/iblai/ontology
- 방법: 두 구현 모두 Ontology를 중심에 둔 Semantic Layer를 표방한다. Cosmos Semantic은 SKOS 용어집, 소유자와 테스트가 붙은 버전 관리 업무 규칙, 팀·시스템·프로세스 Knowledge Graph를 묶고 dbt, Power BI, Cube, Apache Ossie에서 가져오고 내보낸다. ibl.ai/ontology는 기존 시스템을 업무 용어와 관계로 분해해 인증한 뒤 MCP 서버로 게시하고, 데이터는 조직 네트워크 안에 둔다.
- 수치와 조건: Cosmos Semantic은 BSL 1.1 source-available이라 오픈소스가 아니고, ibl.ai/ontology는 MIT지만 실제 서버 구동에 NVIDIA auto-ontology가 필요하다는 의존이 있다. 둘 다 실사용 검증 자료는 확인되지 않았다.
- 재현 가능성: 코드는 공개돼 있어 구조 확인은 가능하나, 성능 주장은 검증할 자료가 없다.
- 한계: 작은 프로젝트라 유지보수 지속성이 가장 큰 위험이다. 라이선스와 외부 의존을 확인하지 않고 도입 후보에 올리면 안 된다.
- AX 함의: 제품 자체보다 골격이 신호다. 용어집, 소유자 붙은 규칙, 테스트, MCP 게시, 가져오기/내보내기가 작은 구현에서도 기본 구성으로 수렴하고 있다. 제안의 의미 운영층 최소 구성요소를 이 골격과 대조해 빠진 것을 점검할 수 있다.

## 10. LLM Wiki 생태계: 개인 도구와 Agent 지식 층으로 갈라졌다

- 출처: LLM Wiki Ecosystem 정리, 2026-05 갱신본을 2026-12에 확인. https://github.com/unclehobbot/aiwiki/blob/HEAD/wiki/tools/llm-wiki-ecosystem.md , https://dev.to/taskade/llm-wiki-explained-2026-karpathys-pattern-googles-okf-and-when-a-folder-beats-rag-1c4m
- 방법: Karpathy 패턴의 오픈소스 구현 30여 개를 분류한 지도다. 개인 지식베이스 진영(Obsidian, Markdown, 로컬 우선)과 Agent 지식 층 진영(다중 Agent, 구조화 retrieval API, 명시적 lint)으로 갈라진다.
- 수치와 조건: 대부분의 구현이 벡터 임베딩 대신 index 파일과 LLM 탐색을 쓰며, 이는 수백 페이지 규모에서 성립하는 선택이다. 규모가 커지면 구조적 index와 검색이 필요해진다는 우리 Wiki 설계와 같은 결론이다.
- 재현 가능성: 구현 목록은 공개 저장소로 확인 가능하다.
- 한계: 2026-05 기준 지도라 최신 구현은 빠져 있을 수 있고, 별 수 같은 인기도 지표는 품질 근거가 아니다.
- AX 함의: 기업용은 개인 진영이 아니라 Agent 지식 층 진영의 문제, 즉 승인 상태, lint, 탐색 API, 권한 분리가 본체다. 우리 Wiki가 이미 그 방향으로 설계돼 있다는 확인이며, 다음 보강은 WiCER식 컴파일 검증과 OKF 필드 정합이다.

## 종합

이번 항목들이 공통으로 가리키는 것은 세 가지다. 첫째, 자동 생성은 초안까지만 믿을 수 있고 고정·검사·승인은 결정적 절차와 사람에게 남는다(NEF, AutoOntologyBench, OntologyBench와의 대조). 둘째, 검사와 평가 자체가 틀릴 수 있어 오탐과 탐지 범위를 측정해야 한다(What Does an Ontology Catch?, The Ontology Bound). 셋째, 표준은 방향은 맞지만 아직 확정되지 않았다(Ossie 미릴리스, RDF 1.2 초안, OKF 1.0 이전). 제안의 무게중심이 구축에서 승인과 검증으로 옮겨간 기존 판단과 일치하며, 새로 추가할 운영 장치는 Wiki 컴파일 검증 probe와 Ontology 검사 오탐률 측정이다.
