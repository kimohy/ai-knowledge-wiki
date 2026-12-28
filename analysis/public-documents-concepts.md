---
type: Analysis
status: approved
updated: 2026-12-28
owner: Knowledge Hub (제안)
---

# 개념별 공개 문서 파일

각 개념에 대해 공개된 PDF, Word, PPT 문서가 있는지 찾은 결과다. 표준 명세와 공식 가이드를 우선했고, 없으면 없다고 적었다. Word와 PPT 형식의 공식 문서는 어느 개념에서도 찾지 못했다. 대부분 PDF 백서이거나 웹·Markdown 명세다.

## Ontology

- Infosys, "The Case for Ontology as the Foundation of AI-driven Marketing", PDF 백서, 2026. 마케팅 영역에서 Ontology를 다섯 단계로 구축해 Knowledge Graph로 배포하는 과정. https://www.infosys.com/services/aster/documents/the-case-for-ontology.pdf
- TCG Digital, "Semantic Lakehouse with Integrated Ontology Layer", PDF 전략 백서, 2025. Ontology를 저장·처리 층에 짜 넣는 Semantic Lakehouse 구조. 벤더 백서다. https://tcgdigital.com/wp-content/uploads/SemanticLakehouse-with-Integrated-Ontology-Layer.pdf
- W3C OWL 2 명세는 PDF가 아니라 웹 문서로 공개된다. 별도 PDF 공식본은 찾지 못했다.

## Semantic Layer

- Alpha FMC, "Unlocking Investment Insights: Build First, Consume Better with Semantic Layers", PDF 백서, 2026-01. 자산운용 영역에서 Semantic Layer를 먼저 구축하자는 주장과 Ontology, Knowledge Graph와의 구분. https://alphafmc.com/wp-content/uploads/2026/01/Semantic-Layers-in-Finance-Build-First-Consume-Better_Final.pdf
- Colrows 기술 백서, PDF, 2026-01. Semantic Layer를 결정적 컴파일러로 보는 구조와 drift 탐지. 벤더 백서다. https://media.trustradius.com/product-downloadables/MM/O9/HH0K2TAXSKJK.pdf

## Knowledge Graph

- CONWEAVER, "Graph Mesh and Domain Knowledge Graphs", PDF 백서, 2026. 도메인 Knowledge Graph를 Graph Mesh로 잇는 전사 접근. https://www.conweaver.com/whitepaper-graph-mesh-2026
- Zorka Lab 백서, PDF, 2026-10-20. 조직마다 증거에 묶인 Knowledge Graph 하나를 두는 구조와 steward 역할. https://zorkalab.com/assets/pdf/whitepaper.pdf
- Vrin 백서, PDF, 2026-04. RAG를 추론 엔진으로 바꾸는 하이브리드 Knowledge Graph 구조. 정확도 수치는 자체 측정이다. https://www.vrin.cloud/vrin-whitepaper.pdf

## Context Layer

- Metacto, "The Context Layer: Where Enterprise AI Becomes Operational", PDF 백서, 2026. Context Layer의 여섯 구성 요소와 첫 구축 방법. https://46019532.fs1.hubspotusercontent-na1.net/hubfs/46019532/Whitepapers%20and%20Ebooks/The%20Context%20Layer%20-%20Metacto%20Whitepaper.pdf
- NStarX, "Enterprise Context: The Missing Operating Layer for Reliable AI", PDF 백서, 2026-08. 벤더 중립 참조 아키텍처와 결정 체크리스트. https://nstarxinc.com/wp-content/uploads/2026/08/Whitepaper-Enterprise-Context.pdf
- Matterbeam, "The Comprehension Gap", PDF 백서, 2026-08. 모델링된 데이터만 덮는 Context Layer의 한계와 다섯 요구 조건. https://mb-marketing-documents.s3.us-east-1.amazonaws.com/the_comprehension_gap__2026_08.pdf

## OKF / Apache Ossie

- PDF, Word, PPT 형식의 공식 명세 문서는 없다. OKF 0.3 명세는 Markdown으로, Apache Ossie 명세는 YAML·JSON 형식 정의와 웹 문서로 공개된다. 공식본을 파일로 받으려면 저장소의 명세 문서를 그대로 쓰는 것이 맞다.

## LLM Wiki

- PDF, Word, PPT 형식의 공개 문서는 찾지 못했다. 원형은 Karpathy의 gist와 이를 설명하는 글, Google Knowledge Compiler 저장소처럼 웹과 코드 형태로만 돌아다닌다.

## MCP

- Jim Manico, "Model Context Protocol (MCP) Security", PDF 발표 자료, 2026. MCP 아키텍처와 prompt injection, 인가, 배포 보안. https://handouts.secappdev.org/handouts/2026/jimmanico_model-context-protocol-mcp-security.pdf
- Frank Kovacs, "Architecting Context: An Introduction to Model Context Protocol", PDF 발표 자료. MCP 구성 요소와 실행 단계 입문. https://nyhackr.blob.core.windows.net/presentations/Architecting-Context-A-Introduction-to-Model-Context-Protocol_Frank-Kovacs.pdf
- MCP 공식 명세는 PDF가 아니라 웹 문서로 공개된다.

## 읽는 법

PDF 백서는 대부분 벤더나 컨설팅 회사의 주장 문서라 근거 등급은 낮게 둬야 한다. 표준 명세는 오히려 파일이 아니라 웹과 저장소에 있어, 버전 고정과 해시로 관리하는 편이 맞다.
