# 신현성 · Hyunseong Shin

웹 풀스택, 하드웨어·IoT, 데이터 분석 및 온디바이스 AI 프로젝트를 만듭니다.  
아래는 현재 포트폴리오에 정리된 **19개 프로젝트**를 **웹·서비스(11) · 하드웨어·IoT(3) · 데이터 분석·AI(5)** 세 영역으로 나누어 처음 보는 분도 빠르게 이해할 수 있게 정리한 목록입니다.

---

## 웹 · AI 서비스 (11)

| 기간 | 프로젝트 | 한 줄 소개 | 핵심 기술 | 저장소 · 링크 |
|---|---|---|---|---|
| 2026.11 – 진행 중 | **Pebble** | 고정 카메라 배드민턴 복식 영상에서 랠리 구간, 선수 2D 코트 좌표, 6종 타구를 자동 분석하는 컴퓨터 비전 시스템 | Python, PyTorch, YOLO11, TrackNetV3, FastAPI | 로컬 프로젝트 |
| 2026.10 – 2026.11 | **UsageScope** | ChatGPT·Claude Code·BizRouter 남은 한도를 Windows 상단 플로팅 위젯과 HTML 대시보드로 보여주는 앱 | PowerShell, WPF, C# COM, DPAPI | 로컬 프로젝트 |
| 2026.10 | **Dream Dictionary** | 꿈 상징 에피소드 JSON에서 원문 유사도 검사·AI 프롬프트·ASS 자막·FFmpeg 9:16 숏폼 영상을 생성하는 제작 도구 | Node.js, FFmpeg, sharp, SVG | 로컬 프로젝트 |
| 2026.09 – 2026.11 | **자동매매 봇** | 단일 전략 모듈(`strategy.py`)로 업비트 BTC 4시간봉 백테스트와 24시간 모의·실거래 안전장치를 운영하는 시스템 | Python, SQLite(WAL), Upbit API, Telegram | 로컬 프로젝트 |
| 2026.08 – 2026.11 | **MediRA** | PubMed·Crossref 논문 근거 검색과 연구 질문→가설→판정 다중 에이전트, 제로 의존성 연구 웹 V2 콘솔을 갖춘 의료 AI 연구 보조 시스템 | Python, FastAPI, SQLite FTS5, Vanilla ESM, SSE | 비공개 저장소 |
| 2026.08 – 2026.10 | **월릿 (financeApp)** | 월급 비율 예산으로 오늘 권장 소비액을 계산하고 Android 금융알림 자동 수집·월간 리포트·청년정책을 통합한 가계부 앱 | Flutter, Kotlin, Express 5, TypeScript, PostgreSQL | [Client](https://github.com/hyunsung213/financeApp_client) · [Backend](https://github.com/hyunsung213/financeApp_backend) |
| 2026.07 | **도담 (마음통화)** | 가족·연인과의 통화 기록을 업로드하면 AI 통화 일기·대화 온도·관계 피드백·선물 추천으로 정리하는 모바일 프레임 Next.js UI MVP | Next.js 16, TypeScript, Recharts, Framer Motion | [Live](https://call-rog-ai.vercel.app/) · [Repo](https://github.com/hyunsung213/call_rog_ai) |
| 2026.05 – 2026.06 | **이응 (Ieung)** | 외국인 학습자가 한국 문화 어휘로 작문하면 국립국어원 사전·말뭉치 RAG로 문법·의미를 교정하고 상황별 표현을 제안하는 AI 튜터 | Next.js 16, Express, PostgreSQL, Flask, ChromaDB, Gemini | [Live](https://culture-frontend-eosin.vercel.app/) · [Front](https://github.com/hyunsung213/culture_frontend) · [Back](https://github.com/hyunsung213/culture_backend) · [RAG](https://github.com/hyunsung213/RAG-LLM) |
| 2025.06 – 2025.11 | **코니 (Cony)** | 회원제·5인 자동 대진·Elo 레이팅(v1)에서 비회원 신청·입금 승인·Solapi 문자·Discord 알림(v2)으로 발전시킨 배드민턴 소셜 매칭 플랫폼 | Next.js 15, Express, Sequelize, PostgreSQL, Solapi | v2: [Client](https://github.com/hyunsung213/cony_client) · [Back](https://github.com/hyunsung213/cony_backend) / v1: [Client](https://github.com/hyunsung213/sport_client) · [Back](https://github.com/hyunsung213/sport_backend) |
| 2025.04 – 2025.05 | **EmergencyAlert** | 서울시 공공데이터 대피소·응급실 지도, 실시간 재난문자 Papago 자동 번역, 기상청 단기예보와 22종 행동요령을 4개 언어로 제공하는 모바일 앱 | Expo 53, React Native, TypeScript, Express, MongoDB | [App](https://github.com/hyunsung213/Emergency_Alert_Front) |
| 2025.03 – 2025.08 | **ESG 프로젝트** | 온실가스 배출 대시보드(GreenGauge), 뉴스 감성 기반 ESG 등급 예측(GS24), 공시 보고서 자동화(ESGWorks)까지 3단계로 확장한 ESG 플랫폼 | Next.js, Express, Spring Boot, Django, Kafka, PyTorch | [1차](https://github.com/esg-bitcamp-team3/front) · [2차](https://github.com/esg-bitcamp-team3/gs24-client) · [3차](https://github.com/esg-bitcamp-team3/esg-works-front) |

---

## 하드웨어 · IoT · 에지 AI (3)

| 기간 | 프로젝트 | 한 줄 소개 | 핵심 기술 | 저장소 · 링크 |
|---|---|---|---|---|
| 2026.10 – 2026.11 | **Office Node** | Raspberry Pi 4·ESP32-C3 기반 스마트팜 서보·펌프 웹 제어, 서명 티켓 스트림 게이트웨이, 정량 급수 및 개인 NAS 노드 | Raspberry Pi 4, ESP32-C3, Python, OpenCV, Ollama | 로컬 · Pi 배포 |
| 2026.09 | **SafeStep AI** | RDK X5 BPU와 단안 RGB 카메라로 지면 깊이·단차를 실시간 분석해 다음 세 걸음을 스마트폰 AR HUD로 안내하는 보행 보조 시스템 | Python, OpenCV, MiDaS(int8 BPU), RDK X5 | 로컬 · 에지 보드 |
| 2026.07 – 2026.11 | **소셜 식물 키우기 웹 (싹키워)** | 스마트팜 작물을 분양받아 서명 티켓 기반 실시간 카메라 영상·센서를 보고 성장 기록·Y-Farm 정량 급수를 요청하는 모바일 웹(PWA) | Next.js 16, Express, MongoDB, RDK X5, OpenCV | [Live](https://wave-root-client.vercel.app) · [Client](https://github.com/hyunsung213/wave_root_client) · [Backend](https://github.com/hyunsung213/wave_root_backend) |

---

## 데이터 분석 · 온디바이스 AI (5)

| 기간 | 프로젝트 | 한 줄 소개 | 핵심 기술 |
|---|---|---|---|
| 2026.06 | **Mobile Natural Scene Classifier** | MobileNetV2 전이 학습 모델을 TensorFlow Lite(float16 4.8MB)로 변환해 갤러리 사진을 6종 자연 풍경으로 오프라인 분류하는 Android 앱 (테스트 정확도 91.47%) | Kotlin, Android, TensorFlow Lite, Keras, MobileNetV2 |
| 2026.05 – 2026.07 | **노인을 위한 나라는 있다** | 서울 25개 자치구 공공데이터 29종으로 노인 친화 지표 28개를 구축하고 PCA·K-Means 군집과 TOPSIS·유사도 네트워크로 인프라 사각지대를 도출한 분석 보고서 | Python, pandas, scikit-learn, NetworkX, Plotly, GeoJSON |
| 2026.05 – 2026.06 | **지하철 혼잡도 분석** | 서울 지하철 혼잡도·승하차·생활인구를 MariaDB 데이터마트로 구축하고 순수 Python과 PySpark의 집계·예측 성능을 정량 비교하는 Docker 기반 대시보드 | Python, FastAPI, PySpark, Spark MLlib, MariaDB, Docker |
| 2026.05 – 2026.06 | **지하철 무임수송·혼잡도 분석** | 서울 지하철 40개 역 3개년 노인 승하차·혼잡도 데이터로 무임승차 가설을 통계 검증하고 가격 탄력성 기반 요금 개편 시나리오별 적자 보전율을 시뮬레이션한 분석 | Python, pandas, SciPy, Matplotlib, Chart.js |
| 2026.04 – 2026.05 | **중증악화예측 (MIMIC-III)** | MIMIC-III 정적·활력징후·투약·임상 노트를 1시간 격자로 묶어 1·2시간 뒤 SOFA 기반 ICU 악화를 예측하는 PyTorch 게이트 융합 모델과 적재·조회 백엔드 | Python, PyTorch, Dask, Flask, PostgreSQL, Docker |

---

## 주요 공개 프로젝트 상세

<details>
<summary><b>월릿 (financeApp)</b> — 비율 예산 · Android 금융알림 수집 · 청년정책 가계부</summary>

- **예산 & 거래**: 월급을 지출 대분류 10개·저축·투자 12개 항목 비율로 배분해 오늘 권장 소비액을 계산하며, 수기 거래·환불 정산·커스텀 카테고리·고정지출 납부 매칭을 지원합니다.
- **Android 금융알림 수집**: Kotlin `NotificationListenerService` + Room + WorkManager로 허용 목록 24개 금융앱 알림을 서버로 전송해 중복 없이 자동 파싱·등록합니다.
- **청년정책**: 매일 18시(KST) 온통청년 API를 동기화하고 Gemini 카드 요약을 붙여 나이·지역 맞춤 추천과 캘린더 D-day 마감을 제공합니다.
- **저장소**: [financeApp_client](https://github.com/hyunsung213/financeApp_client) · [financeApp_backend](https://github.com/hyunsung213/financeApp_backend)

</details>

<details>
<summary><b>소셜 식물 키우기 웹 (싹키워)</b> — 식물 분양 · 서명 티켓 영상 · Y-Farm 정량 급수</summary>

- **사용자 PWA**: 수경재배(RDK X5)·Y-Farm(Raspberry Pi 4 `Office Node`) 작물 분양 주문·쿠폰 적용, 서명 티켓 기반 MJPEG 영상(`crop`/`full`, 확대·캡처), 30초 센서 조회, 성장 기록, `Idempotency-Key` 정량 급수(1~100mL)를 지원합니다.
- **백엔드 & 관리자 콘솔**: Render 백엔드가 Tailscale HTTP 프록시로 장치 영상을 중계해 내부 주소를 은폐하며, `/admin` 단일 콘솔에서 주문 확정·144영역 캘리브레이션·4×18 배치 대조·Pi 서보 점검·Discord 알림을 운영합니다.
- **저장소**: [wave_root_client](https://github.com/hyunsung213/wave_root_client) · [wave_root_backend](https://github.com/hyunsung213/wave_root_backend) · [라이브 데모](https://wave-root-client.vercel.app)

</details>

<details>
<summary><b>이응 (Ieung)</b> — 국립국어원 사전·말뭉치 RAG 기반 한국어 문화 표현 튜터</summary>

- **학습 흐름**: 30개 한국 문화 어휘를 단계별로 학습·작문하면 문법·의미 판정(출처 명시)과 공적·사적·반격식 3가지 상황별 추천 문장을 받고 학습 사전에 자동 저장합니다.
- **RAG & 검증**: 한국어기초사전·우리말샘 ChromaDB 벡터 검색 + 모두의 말뭉치 515만 행 색인 + 규칙 기반 의미 검증 레이어(90문장 자동 검정 32/90 → 89/90) + Gemini 2.5 Flash로 피드백을 생성합니다.
- **저장소**: [culture_frontend](https://github.com/hyunsung213/culture_frontend) · [culture_backend](https://github.com/hyunsung213/culture_backend) · [RAG-LLM](https://github.com/hyunsung213/RAG-LLM) · [라이브 데모](https://culture-frontend-eosin.vercel.app/)

</details>

<details>
<summary><b>코니 (Cony)</b> — 배드민턴 소셜 매칭 플랫폼 (v1 회원제 → v2 운영 중심 피벗)</summary>

- **v1 (`sport_*`)**: 이메일·카카오·구글 OAuth, 역할별 권한, 5인 확정 시 복식 5경기 자동 편성, 경기 종료 후 Elo(K=20) 레이팅·등급 분포 차트를 구현했습니다.
- **v2 (`cony_*`)**: 비회원 이름·전화번호 신청과 계좌이체 입금 승인 콘솔, 승인 시 Solapi 확정 LMS 발송, 신청 시 Discord 웹훅 알림, 일일 게임 자동 생성 스케줄러로 운영 효율을 높였습니다.
- **저장소**: [cony_client](https://github.com/hyunsung213/cony_client) · [cony_backend](https://github.com/hyunsung213/cony_backend) · [sport_client](https://github.com/hyunsung213/sport_client) · [sport_backend](https://github.com/hyunsung213/sport_backend)

</details>

<details>
<summary><b>도담 (마음통화)</b> — AI 통화 추억 기록 UI MVP</summary>

- TXT 대화 파일 업로드·발화자 자동 파싱, 통화 일기, Recharts 대화 온도 변화 그래프, 관계 피드백, 선물 추천 화면을 모바일 프레임 Next.js 앱으로 구현했습니다(목업 데이터 기반).
- **저장소**: [call_rog_ai](https://github.com/hyunsung213/call_rog_ai) · [라이브 데모](https://call-rog-ai.vercel.app/)

</details>

<details>
<summary><b>EmergencyAlert</b> — 외국인 관광객을 위한 4개 언어 재난·대피소 안내 앱</summary>

- 서울시 공공데이터 7종 시설(MongoDB 2dsphere 반경 검색) Google 지도 마커, 행정안전부 재난문자 Papago 번역(Redis 24시간 캐시), 기상청 격자 단기예보, 오프라인 4개 언어 재난·생활안전 22종 행동요령, 상시 119 긴급전화를 제공합니다.
- **저장소**: [Emergency_Alert_Front](https://github.com/hyunsung213/Emergency_Alert_Front)

</details>

<details>
<summary><b>ESG 프로젝트 (GreenGauge · GS24 · ESGWorks)</b> — 3단계 팀 ESG 플랫폼</summary>

- **1차 GreenGauge**: 사업장 온실가스(Scope 1·2) 배출 입력·자동 계산·감축 목표 대시보드 (Next.js · Express · MongoDB)
- **2차 Green Stack24**: 뉴스 크롤링·KoELECTRA 감성 분류·PyTorch 1D-CNN ESG 등급 예측·주가/재무 투자 지표 (Next.js · Spring Boot · Django 4서비스 · Kafka · Celery)
- **3차 ESGWorks**: GRI·SASB·TCFD 공시 데이터 관리, Slate 리치 텍스트 에디터, 드래그 차트 삽입 및 PDF 변환 (Next.js · Spring Boot · MongoDB)
- **팀 저장소**: [esg-bitcamp-team3](https://github.com/esg-bitcamp-team3)

</details>
