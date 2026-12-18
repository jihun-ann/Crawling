# 🐍 Crawling | 장소 후기 수집·추천 프로젝트

## 📌 Purpose
**광고가 아닌 진짜 후기로 장소를 고르고, 하루 코스까지 짜 주는 서비스**입니다.

네이버 블로그·다음(Tistory 등)·유튜브에서 장소(맛집, 카페, 가볼만한곳, 소품샵) 후기를 모아 PostgreSQL에 쌓고, 광고/AI글/무관한 글을 걸러 장소별 관심 점수를 계산합니다.
FastAPI 백엔드와 Next.js 웹은 **저장된 데이터만으로** 영업시간·이동시간을 반영한 시간대별 코스를 추천합니다.

### 만든 목적
- "어디 가지?"를 검색 광고가 아닌 **실제 방문 후기의 양과 질**로 판단하고 싶어서 시작한 프로젝트
- 협찬·광고·AI가 쓴 글과 장소와 무관한 글을 걸러내, 진짜 후기만 점수에 반영
- 장소 하나를 찾는 데서 끝나지 않고, 영업시간·이동시간까지 고려한 **하루 코스**를 바로 짜 주는 것
- 요청 때마다 크롤링하지 않고 **미리 DB에 쌓아 두는(DB 중심) 구조**로 응답을 빠르게 하고 외부 API 한도·차단을 피함

## ✨ 주요 기능
| 영역 | 기능 |
|---|---|
| 수집 | 네이버 블로그(검색 API + HTML), 다음(Tistory 등 블로그·웹문서), 유튜브 후기 수집. 이미 받은 글은 건너뜀 |
| 필터 | 광고·협찬, 복붙, AI글, 무관한 글(너무 짧거나 길거나 후기 단어 부족) 제외. 애매한 글은 Claude로 2차 판정(선택) |
| 장소 매칭 | 글 속 주소 또는 상호명으로 `place` 연결, 후기마다 부정 후기 여부·분위기 태그 저장 |
| 점수 | 장소에 연결된 후기 수(와 부정 후기)를 반영한 관심 점수, 새 글이 들어올 때마다 갱신 |
| 장소 API | `GET /places` 지역/업종/좌표+반경 검색(점수순), `GET /places/{id}` 상세 + 후기 링크, `GET /spot-types` 가볼만한곳 종류 |
| 코스 추천 | `GET /courses/recommend` — 지역 / 교통수단 / 분위기 / 랜덤 4가지 모드, 출발·종료 시간과 날짜 지정, 가볼만한곳 종류 지정 |
| 코스 세부 | 영업시간·휴무 반영, 단계별 이동시간과 대체 후보, 출발지가 있으면 가는 길(식사·카페 들르기)부터 포함 |
| 웹 | 모드 선택(`/`) → 입력(`/plan`) → 지도 + 시간순 타임라인(`/course`) → 장소 상세와 후기 링크(`/places/{id}`), PWA |
| 자동화 | 매일 배치가 사용자가 검색한 지역을 우선 수집, 나머지는 전국 시/군/구를 순환 |

## ⚙️ 동작 방식
1. **수집** — 지역 × (맛집, 카페, 가볼만한곳, 소품샵) 검색어로 Scrapy 수집기가 글을 모읍니다.
2. **판정** — `content_filter`가 광고/복붙/AI글/무관한 글을 걸러내고, 통과한 글만 `raw_post`에 저장합니다.
3. **매칭·점수** — `blog_content_loader`가 **새 글만** 장소에 매칭해 `place`/`place_review`에 저장하고 점수를 갱신합니다.
4. **추천** — 사용자가 웹에서 조건을 입력하면 API가 DB의 장소만으로 코스를 구성합니다. 모드별로 출발점을 정하고, 반경 안의 점수 높은 장소를 영업시간·이동시간에 맞춰 시간순으로 배치합니다.
5. **피드백** — 웹에서 검색된 지역이 `search_region`에 기록되어 다음 날 배치의 수집 우선순위가 됩니다. 많이 찾는 지역일수록 데이터가 먼저 쌓입니다.

## 🎄 Architecture
<img width="1360" height="1280" alt="service_architecture" src="https://github.com/user-attachments/assets/8c415959-948f-41b4-b063-bbf5fc2c4a94" />

## 🛠 Tech Stack
- ***Python***
- ***Scrapy*** (Naver / Daum / YouTube 수집기, requests·BeautifulSoup·lxml)
- ***FastAPI*** + uvicorn
- ***PostgreSQL*** + ***SQLAlchemy***
- ***Anthropic Claude API*** (광고/AI글 2차 판정, 선택)
- ***Next.js 16 / React 19 / TypeScript / Tailwind CSS 4*** (web, PWA)

## 🚀 Quick Start
```
pip install -r requirements.txt
python -m source.src.sqlalchemy.db_script.migrate     # DB 스키마 (최초 1회, 변경 시 재실행)
python -m uvicorn source.src.api.main:app --port 8000   # API
cd web && npm install && npm run dev                    # Web
```
`.env.example`을 `.env`로 복사하고 DB 접속 정보와 API 키를 채웁니다.

`web/.env.local` (선택)
- `API_URL` : 백엔드 주소 (기본 `http://localhost:8000`)
- `NEXT_PUBLIC_NAVER_MAP_CLIENT_ID` : 네이버 지도 키. 없으면 지도 없이 목록만 표시

## 🕷 수집 (API와 별도 실행)
```
scrapy crawl naver_crawling -a prov=서울특별시
scrapy crawl naver_crawling -a query="용인 에버랜드 후기"      # 검색어 하나만 (NAVER_CLIENT_ID/KEY)
scrapy crawl daum_crawling -a query="강릉 카페"               # Tistory 등 블로그 + 웹문서 (KAKAO_REST_API_KEY)
scrapy crawl youtube_crawling -a query="강릉 카페 브이로그"    # YOUTUBE_API_KEY (하루 검색 약 90회 한도)
python -m source.src.sqlalchemy.services.blog_content_loader  # 장소 매칭만 따로 실행
```
- 흐름: 수집 → 제외 판정 → DB `raw_post` 저장 → `blog_content_loader`가 **새 글만** 장소 매칭(주소 또는 상호명) → `place`/`place_review` 저장 → 점수 갱신
- 모두 무료 할당량 사용. Google(공식 검색 API 2027-01 종료, 대체는 유료)과 Instagram(Graph API: 비즈니스 계정+앱 심사 필요)은 미포함

### 제외 규칙 (`source/src/content_filter.py`)
- 광고·협찬, 복붙, AI글
- **무관한 글**: 본문 100자 미만 / 20000자 초과 / 후기 단어 3개 미만 → `irrelevant:*`
  (멀쩡한 후기가 제외되면 `REVIEW_MIN_WORDS`·`REVIEW_WORDS` 조정)
- Claude 2차 판정(선택): `.env`에 `AI_CHECK_WITH_LLM=1`, `ANTHROPIC_API_KEY` (룰로 애매한 글만 호출, API 비용 발생)
```
python -m source.src.content_filter   # 필터 자체 점검 (assert)
```

## ⏰ 매일 배치 (크롤링 → 장소 적재 → 점수)
```
python -m source.src.run_daily              # 지역 자동 선택
python -m source.src.run_daily 강릉 속초    # 지정한 지역만
```
지역 × (맛집, 카페, 가볼만한곳, 소품샵) 수집. 자동 선택 순서(중복 제거):
1. 웹에서 최근 30일 안에 검색된 지역 (`search_region` 테이블, API가 자동 기록)
2. 직접 관리하는 목록 `source/src/properties/regions.json`
3. 전국 시/군/구 252곳(`sigungu_kr.json`)을 하루 10곳씩 순환 (약 25일에 한 바퀴)

이미 받은 글은 다시 받지 않아 새 글만 쌓입니다. 처음 수집하는 지역은 1곳당 30~40분.
네이버 HTML 검색 차단·유튜브 쿼터 때문에 **하루 1회(04:00)** 실행을 권장합니다.

Windows 작업 스케줄러 등록:
```
schtasks /Create /SC DAILY /ST 04:00 /TN CrawlingDaily /TR "cmd /c cd /d C:\WorkSpace\Crawling && (if not exist logs mkdir logs) && .venv\Scripts\python -m source.src.run_daily >> logs\daily.log 2>&1"
```

## 🧭 코스 추천 (`/courses/recommend`)
교통수단 모드에서 출발지만 주면 목적지를 **랜덤 선정**(거리 범위 안의 가볼만한 곳 중 점수 상위 10곳 중 1곳)하고, 가는 길 + 도착 후 코스를 만듭니다.

| 교통수단 | 거리 범위 |
|---|---|
| 자동차 | 30~80km |
| 대중교통 | 8~30km |
| KTX/기차 | 60~300km (주요 기차역 15km 안의 장소만, `train_stations.json`) |
| 도보 | 0.3~2km |

## 📱 배포 / 앱
- 웹은 PWA로 설정됨: HTTPS로 배포하면 휴대폰에서 "홈 화면에 추가"로 앱처럼 실행
- 배포 구성 예: 웹(Next.js) → Vercel 등, API(FastAPI)·PostgreSQL·배치 → 서버 1대 (웹의 `API_URL`을 API 주소로)
- 모바일 앱(Android/iOS)은 추후 Flutter로 개발 예정 → FastAPI를 직접 호출 (API를 HTTPS로 외부 공개 필요)
