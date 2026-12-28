---
type: Analysis
status: approved
updated: 2026-12-28
owner: Knowledge Hub (제안)
---

# 공개 문서 파일 조사

Wiki 아이템마다 공개된 문서 파일(PDF, Word, PPT, 슬라이드, 백서)이 있는지 확인했다. 논문은 arXiv PDF가 기본이고, 벤더는 백서 PDF가 일부 있으며, Word·PPT 원본 파일이 공개된 경우는 거의 없었다. 아래 링크는 검색으로 확인한 것만 적었고, 확인되지 않은 것은 없다고 명시했다.

## 논문·사례

### OntologyBench
- 형식: 논문 PDF (arXiv:2612.10226, 2026-12-07 제출)
- 링크: https://arxiv.org/abs/2612.10226?context=cs
- 요약: 기업 데이터 109개 단위와 Apache Ossie 형식 gold Ontology, 질문 311개로 구축·활용·수정 루프를 평가한다. 코드와 데이터셋 링크도 논문에 있다.
- 슬라이드·Word·PPT: 확인되지 않음.

### Boundary (From Assistants to Coworkers)
- 형식: 논문 PDF (arXiv:2612.27320, 2026-12-16 제출)
- 링크: https://arxiv.org/abs/2612.27320
- 요약: Agent 자체는 접근권을 갖지 않고 Connection 단위 승인과 도구 호출별 모델 밖 검사를 제안한다. 합성 환경 수치의 조건을 함께 봐야 한다.
- 슬라이드·백서: 확인되지 않음. 해설 영상과 요약 글은 있으나 공식 슬라이드는 없음.

### Tencent Subtext
- 형식: 논문 PDF (arXiv:2612.21432, 2026-12-14 제출)
- 링크: https://arxiv.org/abs/2612.21432
- 요약: WeData에서 18개월 운영, 870만 테이블 보강. 네 층 지식 구조와 단계별 제공이 핵심이다. 내부 벤치마크 WeSQL 수치는 저자 보고다.
- 슬라이드·백서: 확인되지 않음.

### QwenPaw-Data 2.0
- 형식: 기술 보고서 PDF (arXiv:2612.20375, 2026-12-13 제출, 12-19 v2)
- 링크: https://arxiv.org/abs/2612.20375
- 요약: Ontology 기반 DataBridge, Skill-Hub, Self-Judge, 경험 재사용 구조. 벤치마크 수치는 저자 보고이며 동료 심사는 확인되지 않았다.
- 슬라이드·Word·PPT: 확인되지 않음.

### Netflix Ontology-Driven Observability
- 형식: 발표 영상·transcript (InfoQ), 기술 블로그 글 (2026-10-16)
- 링크: https://www.infoq.com/presentations/netflix-observability-aiops-ontology-scale/
- 요약: MELT 신호를 RDF/OWL/SHACL/SPARQL 기반 Observability Ontology와 Knowledge Graph로 잇고 AutoRCA가 조회한다.
- PDF 슬라이드 파일: 공식 배포본은 확인되지 않음. InfoQ 페이지에서 발표와 transcript를 볼 수 있다.

### Netflix Agent 격리·승인 피로
- 형식: 기술 블로그 글 (2026-12-15)
- 요약: deny-by-default 승인 운영이 승인 피로로 무너져 플랫폼 중앙 정책으로 옮긴 사례.
- PDF·슬라이드·백서: 확인되지 않음.

## 벤더·표준

### Palantir Ontology
- 형식: 백서 PDF 여러 건
- 링크: https://ia601509.us.archive.org/28/items/palantir-papers/Palantir_Privacy_and_Governance_Whitepaper__1_.pdf (Privacy and Governance Whitepaper, 2024)
- 링크: https://ia801509.us.archive.org/28/items/palantir-papers/Enabling_Interoperability_and_Embracing_Openness_with_Foundry.pdf (Interoperability 백서, 2022. Ontology 정의 JSON 저장과 RDF/OWL import/export 주장이 들어 있어 현재 문서와 대조할 가치가 있다)
- 요약: 오래된 백서라 현재 제품 상태의 근거로 쓰면 안 되고, 주장의 변화 추적용으로만 쓴다.

### Microsoft Fabric IQ
- 형식: 백서 PDF, 발표 슬라이드 PDF
- 링크: https://adoption.microsoft.com/files/agents/MicrosoftIQAgentDataPlatform.pdf (Microsoft IQ and the Agent Data Platform 백서)
- 링크: https://events.biapplications.com.ar/api/artifacts/fabric-iq-agent-365-identity-governance-and-tooling-for-microsoft-fabric/pdf/fabric_iq_%2B_agent_365_identity%2C_governance_%26_tooling_for_microsoft_fabric.pdf (FabCon 발표 슬라이드)
- 요약: Work IQ, Fabric IQ, Foundry IQ 구성과 Ontology 구축, Agent 365 통제 연계. 벤더 자료이므로 preview 경계는 공식 문서로 다시 확인한다.

### Databricks Unity Ontology
- 형식: 공식 발표 글, 제3자 백서 안내 글
- 링크: https://www.databricks.com/company/newsroom/press-releases/databricks-introduces-unity-ontology-open-governed-context-every
- 요약: 2026-12-16 발표. 공식 백서 PDF는 확인되지 않았고, 13쪽 제3자 백서는 커뮤니티 내부 배포로 보인다.

### Snowflake Business Ontology / Cortex Sense
- 형식: 공식 발표 글
- 링크: https://investors.snowflake.com/news/news-details/2026/Snowflake-Helps-Enterprises-Deploy-AI-Agents-with-Trusted-Business-Context-and-Built-In-Controls/default.aspx
- 요약: 2026-11-03 발표. 공식 백서 PDF·슬라이드는 확인되지 않음.

### AWS Context / Context Ontology Accelerator
- 형식: re:Invent 2026 세션 영상과 해설 글 (DAT449, ANT351)
- 링크: https://dev.classmethod.jp/en/articles/20261219-aws-reinvent-2026-dat449/
- 링크: https://dev.classmethod.jp/en/articles/20261223-aws-reinvent-2026-ant351-aws-context/
- 요약: COA 오픈소스와 AWS Context GA, Ontology preview 경계, 리전 제한이 세션에서 확인된다.
- 공식 슬라이드 PDF: 확인되지 않음.

### Apache Ossie / OKF
- 형식: 사양 문서 (Markdown, GitHub 저장소)
- 요약: Ossie는 릴리스 0.1.1과 초안 0.3.0.dev0이 갈라져 있고, OKF는 v0.3 사양이 저장소에 있다. PDF 백서 형태의 공식 문서는 확인되지 않음.

### Semantic Layer 일반
- 형식: 백서·논문 PDF
- 링크: https://g2o.com/wp-content/uploads/2026/07/G2O-AI-Ready-Data-Foundations-White-Paper-Q3-2026.pdf (AI-Ready Data Foundations 백서, 2026 Q3)
- 링크: https://rjlsol.com/assets/guides/RJL-Patterns-and-Product-Fit.pdf (Patterns and Product Fit 기술 가이드, 2026-12-15)
- 요약: Semantic Layer와 context layer 구분, 제품 적합성 대조. 컨설팅 자료라 이해관계를 감안하고 읽는다.

## 없는 것

Word(.docx)나 PPT(.pptx) 원본 파일이 공식 공개된 아이템은 이번 조사에서 확인되지 않았다. 대부분 PDF 논문·백서, 발표 영상·transcript, 웹 문서 형태다. 슬라이드가 필요하면 InfoQ와 FabCon 발표 자료가 가장 가깝고, 나머지는 논문 PDF의 그림을 쓰는 편이 낫다.
