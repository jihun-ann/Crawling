# 🐍Crawling | Python Toy Project
## 📌Purpose
This project collects reviews of places (restaurants, cafes, attractions, shops) from Naver blogs, Daum (Tistory etc.) and YouTube, filters out ads / AI-written / irrelevant posts, matches them to places, calculates an interest score, and stores everything in PostgreSQL. A FastAPI backend and a Next.js web app recommend places and time-based courses (including real-route trip legs) from the stored data only.

## 🎄To-be Architecture
```mermaid
flowchart LR
    subgraph Collect["수집 (Scrapy, 매일 04:00 run_daily)"]
        N[Naver 블로그]
        D[Daum / Tistory]
        Y[YouTube]
    end
    F["필터<br/>광고·복붙·AI글·무관한 글<br/>(+ Claude 2차 판정, 선택)"]
    subgraph DB[(PostgreSQL)]
        R[raw_post]
        P[place / place_review<br/>+ 점수]
        S[search_region]
    end
    L[blog_content_loader<br/>새 글만 장소 매칭]
    A[FastAPI<br/>장소·코스 추천]
    W["Next.js 웹 (PWA)<br/>네이버 지도"]

    N & D & Y --> F --> R --> L --> P
    P --> A --> W
    A -. 검색 지역 기록 .-> S
    S -. 다음 크롤링 우선순위 .-> Collect
```

## 🛠 Tech Stack
- ***Python***
- ***Scrapy*** (Naver / Daum / YouTube 수집기, requests·BeautifulSoup·lxml)
- ***FastAPI*** + uvicorn
- ***PostgreSQL*** + ***SQLAlchemy***
- ***Anthropic Claude API*** (광고/AI글 2차 판정, 선택)
- ***Next.js 16 / React 19 / TypeScript / Tailwind CSS 4*** (web, PWA)

### Setup
>pip install -r requirements.txt

`.env.example`을 `.env`로 복사하고 DB 접속 정보와 API 키를 채웁니다.

### Crawling (API와 별도 실행)
>scrapy crawl naver_crawling -a prov=서울특별시
>scrapy crawl naver_crawling -a query="용인 에버랜드 후기"   # 검색어 하나만 크롤링 (네이버 검색 API, NAVER_CLIENT_ID/KEY)

흐름: 수집 → 중복/광고/AI글 판정 → DB `raw_post` 저장 → `blog_content_loader`가 **새 글만** 장소 매칭(주소 또는 상호명) → `place`/`place_review` 저장 → 점수 갱신 → API는 저장된 장소만 추천
>python -m source.src.sqlalchemy.services.blog_content_loader   # 장소 매칭만 따로 실행

추가 수집기 (.env에 키 필요, 모두 무료 할당량)
>scrapy crawl daum_crawling -a query="강릉 카페"        # Tistory 등 블로그 + 일반 웹문서, KAKAO_REST_API_KEY
>scrapy crawl youtube_crawling -a query="강릉 카페 브이로그"  # YOUTUBE_API_KEY (하루 검색 약 90회 한도)

Google(공식 검색 API 2027-01 종료, 대체는 유료)과 Instagram(Graph API: 비즈니스 계정+앱 심사 필요)은 미포함

제외 규칙 (`source/src/content_filter.py`): 광고·협찬, 복붙, AI글, **무관한 글**(본문 100자 미만 / 20000자 초과 / 후기 단어 3개 미만 → `irrelevant:*`). 멀쩡한 후기가 제외되면 `REVIEW_MIN_WORDS`·`REVIEW_WORDS` 조정
>python -m source.src.content_filter   # 필터 자체 점검 (assert)

광고/AI글 Claude 2차 판정: `.env`에 `AI_CHECK_WITH_LLM=1`, `ANTHROPIC_API_KEY` 설정 (룰로 애매한 글만 호출, API 비용 발생)

### API
>python -m uvicorn source.src.api.main:app --port 8000

### Web
>cd web && npm install && npm run dev

`web/.env.local` (선택)
- `API_URL` : 백엔드 주소 (기본 `http://localhost:8000`)
- `NEXT_PUBLIC_NAVER_MAP_CLIENT_ID` : 네이버 지도 키. 없으면 지도 없이 목록만 표시

코스 추천 (`/recommend`): 교통수단 모드에서 출발지만 주면 목적지를 **랜덤 선정**(거리 범위 안의 가볼만한 곳 중 점수 상위 10곳 중 1곳) → 가는 길 + 도착 후 코스
- 거리 범위: 자동차 30~80km, 대중교통 8~30km, KTX/기차 60~300km, 도보 0.3~2km (`DEST_KM`)
- KTX/기차는 주요 기차역 15km 안의 장소만 (`source/src/properties/train_stations.json`)

### DB 스키마 변경 (최초 1회)
>python -m source.src.sqlalchemy.db_script.migrate

### 매일 배치 (크롤링 → 장소 적재 → 점수)
>python -m source.src.run_daily              # 지역 자동 선택
>python -m source.src.run_daily 강릉 속초    # 지정한 지역만

지역 × (맛집, 카페, 가볼만한곳, 소품샵) 수집. 자동 선택 순서(중복 제거):
1. 웹에서 최근 30일 안에 검색된 지역 (`search_region` 테이블, API가 자동 기록)
2. 직접 관리하는 목록 `source/src/properties/regions.json`
3. 전국 시/군/구 252곳(`sigungu_kr.json`)을 하루 10곳씩 순환 (약 25일에 한 바퀴)

이미 받은 글은 다시 받지 않아 매일 돌려도 새 글만 쌓입니다. 처음 수집하는 지역은 1곳당 30~40분.

Windows 작업 스케줄러 등록 (매일 04:00):
>schtasks /Create /SC DAILY /ST 04:00 /TN CrawlingDaily /TR "cmd /c cd /d C:\WorkSpace\Crawling && (if not exist logs mkdir logs) && .venv\Scripts\python -m source.src.run_daily >> logs\daily.log 2>&1"

### 배포 / 앱
- 웹은 PWA로 설정됨: HTTPS로 배포하면 휴대폰에서 "홈 화면에 추가"로 앱처럼 실행
- 배포 구성 예: 웹(Next.js) → Vercel 등, API(FastAPI)·PostgreSQL·배치 → 서버 1대 (웹의 `API_URL`을 API 주소로)
- 모바일 앱(Android/iOS)은 추후 Flutter로 개발 예정 → FastAPI를 직접 호출 (API를 HTTPS로 외부 공개 필요)
