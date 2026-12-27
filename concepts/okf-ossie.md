---
type: Concept
title: OKF와 Apache Ossie
status: approved
updated: 2026-12-27
owner: Knowledge Hub (제안)
---

# OKF와 Apache Ossie

계산 파일과 맥락 파일의 분리다. Ossie YAML이 데이터셋, 관계, 지표 식을 담고, OKF Markdown이 왜 그렇게 정의했는지, 어떤 분해를 금지하는지, 누가 승인했는지를 담는다. frontmatter의 경로와 해시가 둘을 잇는다.

- 1단계: concept가 모델 파일과 검토된 버전 해시를 가리킨다.
- 2단계: 지표마다 허용 Dimension 목록을 선언해 목록 밖 요청을 거부한다.
- 한계: OKF는 아직 관례 단계이고, 해시는 변경을 드러낼 뿐 막지 않으며, 허용 목록 유지 비용이 든다. Apache Ossie는 아직 릴리스가 없고 스펙 0.1.1 하나뿐이다.

상세: [OKF·Ossie 분석](../sources/okf-ossie.md)
