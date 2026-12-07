<div align="center">

# 김기재 · Kim Kijae

### AX시대, 말이 통하는 개발자

개발자와 고객 사이에서 대화하며 문제를 찾고, 코드로 해결하는 **주니어 AI 엔지니어**입니다.<br>
LLM · RAG · AI 백엔드(FastAPI)를 중심으로, **평가 기준을 먼저 세우고 수치로 개선**합니다.

<a href="https://kijae-kim.github.io"><img src="https://img.shields.io/badge/Portfolio-kijae--kim.github.io-222222?style=flat-square&logo=githubpages&logoColor=white" /></a>
<a href="https://kijae-kim.notion.site/AI-Developer-326d9c7707bc80a385b9deb1670a38eb"><img src="https://img.shields.io/badge/Notion-Portfolio-000000?style=flat-square&logo=notion&logoColor=white" /></a>
<a href="https://kiitstudy.tistory.com"><img src="https://img.shields.io/badge/Blog-Tistory-FC4C02?style=flat-square&logo=tistory&logoColor=white" /></a>
<a href="mailto:99hakssun@gmail.com"><img src="https://img.shields.io/badge/Email-99hakssun%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" /></a>

</div>

---

## 🙋 About

- 🎯 **지원 직무**: AI 엔지니어 · LLM/RAG 애플리케이션 · AI 백엔드 · Forward Deployed Engineer
- 🔍 **문제를 먼저 찾습니다**: 서비스 로그 분석으로 "카테고리를 고른 유저가 사용량 10배"임을 발견해 자동 추천 기능을 제안·구현했습니다.
- 📏 **평가 세트를 먼저 만듭니다**: 19문항 평가 세트를 설계해 의도 분류 정확도를 **58% → 100%** 로 끌어올렸습니다.
- 🧩 **규모에 맞게 단순하게 설계합니다**: 팀 프로젝트에서 Kafka를 걷어내고 ETL 워커 하나로 파이프라인을 줄였습니다.
- 🎓 신문방송학·경영학 전공 → KDT → 이어드림스쿨 → Slork AI 엔지니어 인턴 → **SSAFY 16기 (진행 중)**

---

## 🚀 Featured Projects

### 📄 [Paper Agent](https://github.com/kijae-kim/Paper_Agent) — 논문 옆에 붙어 있는 로컬 AI 학습 도우미
`개인 프로젝트` `2026.02 – 2026.05` `macOS 앱 배포`

- BM25(키워드) + FAISS(의미) **하이브리드 검색 RAG**, 답변마다 출처 페이지 표시, 감시 폴더 PDF 자동 인덱싱
- 6가지 질문 의도에 따라 처리 경로를 나누는 **LangGraph 기반 에이전트 구조**
- 19문항 평가 세트를 스크립트로 자동 실행하며 v1 → v3.1 반복 개선
  - 의도 분류 정확도 **58% → 100%**, 범위 밖 질문 차단 **1/3 → 3/3**
  - 범위 밖 질문 환각 답변 **17,435자 → 0자**, 요약 품질 **1점 → 5점**
- 로컬 모델 4종 비교 후 qwen2.5:7b 채택, 필요 시 OpenAI · Claude · Gemini 선택 가능
- py2app `.dmg` 패키징, GitHub Actions 자동 릴리스

**Stack** · LangChain · LangGraph · FastAPI(SSE) · BM25 · FAISS · Ollama · pywebview

### ✍️ [Sentencify](https://github.com/kijae-kim/sentencify-mvp) — 개인화 문장교정 추천 솔루션
`이어드림스쿨 기업연계 (Bookend)` `2025.10 – 2025.12` `팀 5명` `🏆 최우수상`

- Bookend 서비스 로그(Mixpanel) EDA로 **"카테고리를 고른 유저가 사용량 10배 · 접속일수 +20일"** 발견 → 카테고리 자동 추천 기능 제안
- 기사 24만 건, 보고서·논문 4천 건을 수집·정제해 카테고리별 기준 데이터 구축
- KoBERT 분류 + Qdrant 유사 문장 투표 + 문서 단위 점수를 합친 **하이브리드 추천 점수** 설계
- 카테고리 6 × 강도 3 프롬프트 가이드를 코드와 분리, Redis 캐시로 3안 응답
- Kafka 의존 코드 25곳 → 0, ETL 워커 1개로 파이프라인 단순화
- 기자·마케터·공무원 7명 평가: **긍정 71%, 평균 4.0/5**

**Stack** · FastAPI · MongoDB · Qdrant · Redis · Docker · OpenAI/Gemini

### 🧭 [JBTI](https://github.com/kijae-kim/JBTI) — MBTI 기반 직무 추천 웹앱
`2024.06 – 2024.07` `팀장` `고용노동부 데이터 활용 공모전`

- KoBERT · Soynlp · OpenAI 임베딩으로 성향과 직무 설명을 매칭하는 추천 서비스 배포 (AWS EC2 + GCP)

**Stack** · FastAPI · KoBERT · text-embedding-ada-002 · MongoDB

<details>
<summary><b>그 외 프로젝트</b></summary>

- **[NÓS](https://github.com/kijae-kim/Nos)** — 둘이 함께 쓰는 커플 기록 웹앱(PWA), 직접 실사용하며 개발 중 · Django, PWA
- **[AutoAware](https://github.com/kijae-kim/Auto_Aware)** — 실시간 얼굴 인식 운전자 보조 앱 · React, FastAPI, YOLO, RetinaFace
- **[음악 장르 분류기](https://github.com/kijae-kim/music_Classify)** — MFCC 특징 추출 + 머신러닝 분류
- **[MindGlow](https://github.com/kijae-kim/MindGlow)** — 심리상담 애플리케이션

</details>

---

## 💼 Experience

**Slork (DANAYAD_AI) · AI 엔지니어 인턴 (컴퓨터 비전)** · 2025.07 – 2025.09

- K-Fashion 이미지 **8.3만 장**, 어노테이션 **30.9만 건**을 COCO → YOLO 형식으로 변환하는 데이터 파이프라인 구축
- 겹친 박스 병합, 작은 박스 기준 강화, 좌표 오류 삭제로 학습이 멈추던 문제 해결
- WandB Sweep으로 하이퍼파라미터 탐색 자동화 → **mAP50 0.62, mAP50-95 0.52**
- 객체 탐지 업무를 일정보다 먼저 마치고 LLM 생성 페르소나 정량 평가(다양성·일관성 지표) 지원

---

## 🛠 Tech Stack

| 분야 | 기술 |
|---|---|
| **Language** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |
| **AI / LLM** | ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white) ![YOLOv8](https://img.shields.io/badge/YOLOv8-111F68?style=flat-square&logo=yolo&logoColor=white) ![HuggingFace](https://img.shields.io/badge/KoBERT-FFD21E?style=flat-square&logo=huggingface&logoColor=black) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) |
| **Data / Vector DB** | ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white) ![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white) |
| **DevOps / MLOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![WandB](https://img.shields.io/badge/W%26B-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) |
| **Learning now** | ![Vue](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) · 알고리즘 · AWS |

---

## 🎓 Education & Certifications

- **삼성 청년 SW·AI 아카데미 (SSAFY) 16기** · 2026.07 – 진행 중
- **이어드림스쿨** AI/ML 부트캠프 · 2025.04 – 2025.12
- **K-Digital Training** AI 챗봇 개발 및 OCR 전문가 과정 · 2024.03 – 2024.09
- **건국대학교 (글로컬)** 신문방송학 · 경영학 · 2018 – 2024
- 📜 삼성 SW 역량 테스트 **A형** (2026.11) · **ADsP** (2025.11) · **SQLD** (2024)
