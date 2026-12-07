<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12&height=260&section=header&text=Kim%20Kijae&fontSize=70&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI%20Engineer%20%C2%B7%20LLM%20%26%20RAG%20%C2%B7%20AI%20Backend&descAlignY=58&descSize=22" width="100%" />

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=2E9EF7&center=true&vCenter=true&width=600&lines=AX%EC%8B%9C%EB%8C%80%2C+%EB%A7%90%EC%9D%B4+%ED%86%B5%ED%95%98%EB%8A%94+%EA%B0%9C%EB%B0%9C%EC%9E%90;LLM+%2F+RAG+Application+Engineer;AI+Backend+Engineer+(FastAPI);Evaluate+first%2C+improve+with+numbers" alt="Typing SVG" /></a>

<br>

<a href="https://kijae-kim.github.io"><img src="https://img.shields.io/badge/Portfolio-222222?style=for-the-badge&logo=githubpages&logoColor=white" /></a>
<a href="https://kiitstudy.tistory.com"><img src="https://img.shields.io/badge/Blog-FC4C02?style=for-the-badge&logo=tistory&logoColor=white" /></a>
<a href="mailto:99hakssun@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<img src="https://komarev.com/ghpvc/?username=kijae-kim&style=for-the-badge&color=2E9EF7&label=VIEWS" />

</div>

<br>

## 📌 Contents

- [🙋 About Me](#-about-me)
- [💼 Career](#-career)
- [🏆 Featured Projects](#-featured-projects)
- [🛠 Tech Stack](#-tech-stack)
- [📊 GitHub Stats](#-github-stats)
- [🎖 Achievements](#-achievements)
- [📫 Contact](#-contact)

<br>

## 🙋 About Me

```python
class KimKijae:
    def __init__(self):
        self.role = "Junior AI Engineer"
        self.focus = ["LLM / RAG", "AI Agent (LangGraph)", "AI Backend (FastAPI)"]
        self.location = "Seoul, Korea"
        self.education = "SSAFY 16기 (진행 중)"

    def how_i_work(self):
        return [
            "로그와 사용자 대화에서 문제를 먼저 찾는다",
            "평가 세트를 먼저 만들고, 숫자로 개선한다",
            "규모에 맞게 단순하게 설계한다",
        ]
```

> **"AX시대, 말이 통하는 개발자"**<br>
> 신문방송학·경영학을 전공하고 개발자가 되었습니다. 개발자와 고객 사이에서 대화하며 문제를 찾고, 코드로 해결합니다.

<br>

## 💼 Career

### 🧑‍💻 Slork (DANAYAD_AI) · **AI 엔지니어 인턴** (2025.07 – 2025.09)

- 👕 K-Fashion 이미지 **8.3만 장**, 어노테이션 **30.9만 건**을 COCO → YOLO 형식으로 변환하는 데이터 파이프라인 구축
- 🧹 겹친 박스 병합, 작은 박스 기준 강화(2% → 10%), 좌표 오류 제거로 **멈추던 학습 정상화**
- 📈 WandB Sweep으로 하이퍼파라미터 탐색 자동화 → **mAP50 0.62 · mAP50-95 0.52**
- 🤝 일정보다 먼저 업무를 마치고 LLM 생성 페르소나 정량 평가(다양성·일관성 지표) 지원

**핵심 기술** `PyTorch` `YOLOv8` `WandB` `RunPod` `COCO/YOLO`

<br>

## 🏆 Featured Projects

### ✍️ Sentencify · 개인화 문장교정 추천 솔루션

<a href="https://github.com/kijae-kim/sentencify-mvp"><img src="https://img.shields.io/badge/🥇_기업연계_최우수상-FFD700?style=flat-square" /></a>
<img src="https://img.shields.io/badge/Team-5명-2E9EF7?style=flat-square" />
<img src="https://img.shields.io/badge/2025.10_–_2025.12-555555?style=flat-square" />

**📋 개요** · 이어드림스쿨 × Bookend 기업연계 프로젝트. 글의 종류(기사·보고서·논문 등)에 맞춰 문장을 교정해 주는 LLM 서비스<br>
**🙋 역할** · 데이터 수집 · 기획 · LLM

**🔑 핵심 기능**
- 🔍 서비스 로그(Mixpanel) EDA로 **"카테고리를 고른 유저가 사용량 10배 · 접속일수 +20일"** 발견 → 카테고리 **자동 추천** 기능 제안
- 🧮 KoBERT 분류 + Qdrant 유사 문장 투표 + 문서 점수를 합친 **하이브리드 추천 점수** 설계
- 🗂 기사 24만 건, 보고서·논문 4천 건 수집·정제해 카테고리별 기준 데이터 구축
- 🧩 카테고리 6 × 강도 3 프롬프트를 코드와 분리, Redis 캐시로 항상 3안 응답
- ✂️ Kafka 의존 코드 **25곳 → 0**, ETL 워커 1개로 파이프라인 단순화

**📈 성과**
- 🥇 **기업연계 프로젝트 최우수상** (주최 중소벤처기업부)
- 👥 기자·마케터·공무원 7명 평가 **긍정 71% · 평균 4.0/5**

```
FastAPI · MongoDB · Qdrant · Redis · KoBERT · OpenAI / Gemini · Docker · Streamlit
```

---

### 📄 Paper Agent · 논문 옆에 붙어 있는 로컬 AI 학습 도우미

<a href="https://github.com/kijae-kim/Paper_Agent"><img src="https://img.shields.io/badge/📦_macOS_앱_배포-000000?style=flat-square&logo=apple&logoColor=white" /></a>
<img src="https://img.shields.io/badge/Solo-개인_프로젝트-2E9EF7?style=flat-square" />
<img src="https://img.shields.io/badge/2026.02_–_2026.05-555555?style=flat-square" />

**📋 개요** · PDF 논문을 읽으며 바로 질문하고 요약·개념 정리를 받는 로컬 RAG 데스크톱 앱

**🔑 핵심 기능**
- 🔎 BM25(키워드) + FAISS(의미) **하이브리드 검색**, 답변마다 출처 페이지 표시
- 🧭 6가지 질문 의도에 따라 경로를 나누는 **LangGraph 에이전트 구조**
- 🧪 19문항 **평가 세트를 먼저 설계**하고 스크립트로 자동 실행 → 수정 → 재평가 반복
- 🤖 로컬 모델 4종 비교 후 qwen2.5:7b 채택, 필요 시 OpenAI · Claude · Gemini 선택
- 🚀 py2app `.dmg` 패키징 + GitHub Actions 자동 릴리스

**📈 성과 (v1 → v3.1)**

| 지표 | Before | After |
|---|:---:|:---:|
| 의도 분류 정확도 | 58% | **100%** |
| 범위 밖 질문 차단 | 1/3 | **3/3** |
| 범위 밖 질문 환각 답변 | 17,435자 | **0자** |
| 요약 품질 | 1점 | **5점** |

```
LangChain · LangGraph · FastAPI (SSE) · BM25 · FAISS · Ollama · pywebview · GitHub Actions
```

<br>

<details>
<summary><b>📂 더 많은 프로젝트 보기</b></summary>

<br>

| 프로젝트 | 내용 | 성과 | 기술 |
|---|---|---|---|
| **[JBTI](https://github.com/kijae-kim/JBTI)**<br>2024.06 – 07 · 팀장 | MBTI 기반 직무 추천 웹앱 | 고용노동부 데이터 활용 공모전 참가 · AWS/GCP 배포 | FastAPI, KoBERT, OpenAI Embedding, MongoDB |
| **[AutoAware](https://github.com/kijae-kim/Auto_Aware)**<br>2024 | 실시간 얼굴 인식 운전자 보조 앱 | 졸음·주의력 저하 실시간 감지 | React, FastAPI, YOLO, RetinaFace |
| **[NÓS](https://github.com/kijae-kim/Nos)**<br>진행 중 | 둘이 함께 쓰는 커플 기록 웹앱 | 직접 실사용하며 개발 | Django, PWA |
| **[음악 장르 분류기](https://github.com/kijae-kim/music_Classify)** | MFCC 특징 기반 장르 분류 | 오디오 전처리 → 학습 → 예측 파이프라인 | Python, scikit-learn |

</details>

<br>

## 🛠 Tech Stack

**🤖 AI / LLM**<br>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" />
<img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" />
<img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/YOLOv8-111F68?style=for-the-badge&logo=yolo&logoColor=white" />

**⚙️ Backend**<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />

**🗄 Data / Vector DB**<br>
<img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
<img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white" />
<img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white" />

**🚀 DevOps / MLOps**<br>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/W%26B-FFBE00?style=for-the-badge&logo=weightsandbiases&logoColor=black" />
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" />

**📚 Learning Now**<br>
<img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Algorithm-2E9EF7?style=for-the-badge&logo=thealgorithms&logoColor=white" />

<br>

## 📊 GitHub Stats

<div align="center">

<a href="https://githubcard.com/kijae-kim/card?utm_source=github&utm_medium=readme"><img src="https://githubcard.com/kijae-kim.svg" alt="GitHub profile card" width="600" /></a>

<br>

<img src="https://github-readme-stats.vercel.app/api?username=kijae-kim&show_icons=true&theme=tokyonight&hide_border=true" height="165" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kijae-kim&layout=compact&theme=tokyonight&hide_border=true" height="165" />

<img src="https://streak-stats.demolab.com?user=kijae-kim&theme=tokyonight&hide_border=true" />

</div>

<br>

## 🎖 Achievements

```mermaid
graph LR
    A[🎓 건국대<br>신문방송·경영] --> B[💻 KDT<br>AI 챗봇·OCR]
    B --> C[🧠 이어드림스쿨<br>AI/ML]
    C --> D[🧑‍💻 Slork<br>AI 엔지니어 인턴]
    D --> E[🥇 Sentencify<br>최우수상]
    E --> F[📄 Paper Agent<br>앱 배포]
    F --> G[🚀 SSAFY 16기]
    style E fill:#FFD700,color:#000
    style F fill:#2E9EF7,color:#fff
```

- 🥇 **이어드림스쿨 기업연계 프로젝트 최우수상** · Sentencify (2025)
- 📜 **삼성 SW 역량 테스트 A형** (2026.11)
- 📜 **ADsP** 데이터분석 준전문가 (2025.11)
- 📜 **SQLD** (2024)

<br>

## 📫 Contact

<div align="center">

<a href="mailto:99hakssun@gmail.com"><img src="https://img.shields.io/badge/99hakssun@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://kijae-kim.github.io"><img src="https://img.shields.io/badge/Portfolio-222222?style=for-the-badge&logo=githubpages&logoColor=white" /></a>
<a href="https://kiitstudy.tistory.com"><img src="https://img.shields.io/badge/Tistory-FC4C02?style=for-the-badge&logo=tistory&logoColor=white" /></a>

<br><br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12&height=140&section=footer&text=Thank%20You!&fontSize=36&fontColor=ffffff&fontAlignY=65" width="100%" />

</div>
