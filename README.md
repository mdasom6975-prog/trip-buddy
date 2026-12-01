# TripBuddy

**여행 친구 캐릭터와 대화하며 일정을 만들고, 원하는 장소만 바꿀 수 있는 모바일 우선 웹앱입니다.**

여행지와 날짜, 일수를 입력하면 일자별 코스를 제안합니다. 계획이 바뀌면 전체 일정을 다시 만드는 대신 “첫째 날 점심만 바꿔 줘”처럼 날짜와 슬롯을 지정해 수정할 수 있습니다. 현재는 로컬에서 실행하는 프로토타입입니다.

<p align="center">
  <img src="docs/screenshots/readme/home.png" alt="TripBuddy 메인 화면" width="46%">
  <img src="docs/screenshots/readme/course.png" alt="TripBuddy 코스 화면" width="46%">
</p>

<p align="center"><sub>왼쪽: 메인 화면(캐릭터 · 취향 · 조건 입력) / 오른쪽: 코스 화면(강릉 2일, 저장된 시연 일정 · 데이터 기준일 2026-11-25)</sub></p>

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 구성 | 웹앱(Next.js) · API 서버(FastAPI) · 여행 엔진(Tour Planner, LangGraph) |
| 핵심 설계 | 장소 · 거리 · 휴무 · 기간 같은 **사실은 코드가 판정**하고, 설명 문장은 LLM이 작성 |
| 품질 확인 | API 테스트 31건 · 엔진 테스트 532건 · 프런트엔드 타입 검사 통과 (2026-12-01 실행) |
| 상태 | 로컬 실행 프로토타입. 공개 배포 · 계정 · 영구 저장은 범위 밖 |

## 주요 기능

- **캐릭터와 여행 시작** · 여행 친구 6종 중 하나를 고르고 닉네임을 설정합니다. 설정은 브라우저에 저장됩니다.
- **대화로 조건 입력** · 지역과 일정을 폼이나 대화로 입력합니다. 날짜가 빠지면 기존 조건을 유지한 채 출발일을 되묻습니다.
- **일정 생성과 부분 수정** · 생성 진행 상황을 확인하고, 일정 카드나 대화에서 특정 날짜의 장소를 바꿉니다.
- **지도와 내보내기** · 날짜별 방문 순서를 지도에 직선으로 표시하고 일정을 Markdown으로 내려받습니다.
- **새로고침 후 이어보기** · 같은 탭에서 새로고침하면 서버에 남아 있는 대화, 결과, 진행 중인 작업을 복원합니다.

<p align="center">
  <img src="docs/screenshots/readme/map.png" alt="지도 보기" width="46%">
</p>

## 아키텍처

```mermaid
flowchart LR
    B["브라우저<br/>Next.js · React · TypeScript<br/>Leaflet + OpenStreetMap"]
    A["API 서버<br/>FastAPI<br/>세션 · 작업 큐 · SSE"]
    E["여행 엔진 (Tour Planner)<br/>LangGraph 워크플로<br/>별도 Python 프로세스"]
    D[("데이터 · 외부 API<br/>TourAPI 색인 · 기상청<br/>Open-Meteo")]
    B -- "POST /sessions/{id}/messages" --> A
    A -- "SSE 진행 이벤트" --> B
    A -- "요청을 한 건씩 전달" --> E
    E -- "노드 완료 이벤트 · 결과" --> A
    E --> D
```

요청 흐름은 다음과 같습니다.

1. 브라우저가 `POST /sessions/{id}/messages`로 문장과 `request_id`를 보내면 서버가 작업(job)으로 접수하고 `job_id`를 돌려줍니다.
2. 작업은 대기열에서 한 건씩 엔진 프로세스에 전달됩니다.
3. 엔진이 그래프 노드를 하나씩 끝낼 때마다 이벤트가 SSE로 전달되어 화면의 진행 문구가 바뀝니다.
4. 완료되면 코스 결과(`result`)가 이벤트와 `GET /jobs/{id}`로 제공됩니다.

### 엔진과 API 서버를 나눈 이유

설계 문서([DEVELOPMENT_PLAN.md](DEVELOPMENT_PLAN.md), [API 계약](docs/api-contract.md))에 기록한 이유입니다.

- **검색 · 검증의 신뢰성 유지** · 기존 엔진의 핵심 로직은 바꾸지 않고 어댑터로 연결해, 화면과 API를 분리하면서도 검증 결과를 그대로 씁니다.
- **실행 환경 분리** · FastAPI와 엔진을 서로 다른 Python 환경에서 실행해 의존성 충돌을 피합니다.
- **무거운 모델을 한 번만 로딩** · 임베딩과 재정렬 모델을 요청마다 올리지 않도록 엔진을 장기 실행 프로세스로 둡니다.
- **안전한 직렬 처리** · API의 단일 작업 큐가 엔진 호출을 한 건씩 처리해 검색 모델과 대화 기억 저장소를 병렬로 건드리지 않습니다.

## 기술 스택

| 영역 | 기술과 역할 |
| --- | --- |
| 프런트엔드 | Next.js, React, TypeScript로 캐릭터 선택부터 대화, 일정 확인, 내보내기까지 구성 |
| API | FastAPI로 익명 세션, 작업 큐, SSE 진행 이벤트 제공 |
| 여행 엔진 | 기존 Tour Planner의 LangGraph 워크플로를 별도 Python 프로세스로 실행 |
| 검색 · 모델 | kiwipiepy + BM25, 임베딩 BGE-m3-ko, 재정렬 bge-reranker-v2-m3, LLM은 OpenAI · Claude(설정으로 교체) |
| 데이터 · API | 한국관광공사 TourAPI(관광지 · 음식점 · 축제 · 무장애 · 반려동물), 기상청 단기 · 중기예보, Open-Meteo |
| 지도 | Leaflet과 OpenStreetMap으로 방문 장소와 날짜별 동선 표시 |
| 검증 도구 | pytest, TypeScript 타입 검사, 자체 평가 하네스(엔진) |

## API 설계

기본 주소는 `http://127.0.0.1:8001`이고 실행 중 `/docs`에서 OpenAPI 명세를 볼 수 있습니다. 전체 계약은 [docs/api-contract.md](docs/api-contract.md)에 있습니다.

| 메서드 · 경로 | 역할 |
| --- | --- |
| `GET /health` | 서버 상태, 엔진 준비 여부, 안전한 시작 오류 코드 |
| `POST /sessions` | 새 익명 세션 생성 (`id`, `token`, `mode` 반환) |
| `GET /sessions/{id}` | 대화 · 결과 · 진행 중 작업 복원 |
| `POST /sessions/{id}/messages` | `{message, request_id}` 접수, `{job_id, duplicate}` 반환 |
| `GET /jobs/{id}` | queued · running · completed · failed 상태와 결과 · 이벤트 조회 |
| `GET /jobs/{id}/events` | SSE 진행 이벤트, `after` 또는 `Last-Event-ID` 이후만 재생 |
| `GET /sessions/{id}/export` | 마지막 코스의 Markdown |

- **요청 규칙** · `message`는 공백 제외 1~3,000자, `request_id`는 영문 · 숫자 · 하이픈 8~80자입니다. 같은 `request_id`와 같은 문장은 같은 작업을 돌려주고(멱등성), 같은 ID에 다른 문장을 보내면 409입니다.
- **이벤트** · `queued` → `started` → `progress`(완료한 노드) → `completed` 또는 `failed`. 이벤트 id는 작업 안에서 1부터 증가하며, 연결이 끊겨도 작업은 계속되고 마지막 id 이후만 다시 받습니다. 토큰 단위 스트리밍이 아니라 그래프 노드 완료 단위입니다.
- **결과 구조** · `answer`(`ask_back` · `abstain` · `course` · `error`), `request`, `weather`, `violations`, `mode`(`new` · `edit`), `source`(`demo` · `live`), `places`, `credit`, `markdown`을 반환합니다. 그래프 전체 상태와 프롬프트는 노출하지 않습니다.

## 오류 처리와 보안

- **안전한 오류 코드만 노출** · 엔진 · 모델 제공자의 원문 오류, 내부 경로, 키는 응답과 로그에 싣지 않습니다. `engine_startup_failed`, `engine_timeout`, `engine_protocol_invalid`, `engine_source_missing` 같은 엔진 코드와 `provider_rate_limited`, `provider_quota_exceeded`, `provider_auth_failed`, `provider_unavailable`, `provider_request_rejected` 같은 모델 제공자 코드만 반환합니다.
- **모델 오류를 되묻기로 둔갑시키지 않음** · 제공자 오류는 `failed`로 끝내며 엔진을 불필요하게 재시작하지 않습니다.
- **세션 격리** · 서버가 발급한 세션 토큰은 SHA-256 해시로만 보관하고 상수 시간으로 비교합니다. 다른 세션의 작업 · 결과를 요청하면 404를 반환합니다. 토큰은 쿼리나 이벤트 URL에 넣지 않습니다.
- **입력과 용량 제어** · 입력 검증 실패는 422(입력 전문은 응답에 반영하지 않음), 같은 세션의 동시 생성 · 수정은 409, 대기열이 가득 차면 429입니다. 기본 CORS는 localhost / 127.0.0.1의 5174 포트로 제한합니다.
- **비용 통제** · 실제 모델 모드는 `TRIPBUDDY_ALLOW_PAID=1`을 명시해야만 켜지고, 기본 체험 모드는 네트워크 연결을 코드로 차단합니다.

## 설계 결정

- **사실은 코드가, 문장은 LLM이** · 코스의 장소는 검색 결과의 콘텐츠 ID만 허용하고, 거리 · 휴무일 · 축제 기간은 코드가 판정합니다. 휴무일 문장도 정규식으로 해석하고 LLM을 쓰지 않습니다.
- **직선거리 계산** · 두 장소의 거리는 하버사인(Haversine) 공식으로 계산합니다. 도로 거리가 아닌 직선 기준이라 산이나 바다를 돌아가는 길은 실제보다 짧게 나오며, 화면에도 직선 기준이라고 표시합니다.

- **부분 수정** · 수정 요청에서는 지정한 칸만 바꾸고 나머지 칸의 장소 ID를 유지합니다. 수정 턴에서는 같은 종류 칸을 맞바꾸지 않도록 막아, 점심만 바꿨는데 다른 칸이 움직이던 문제를 고쳤습니다.
- **실패해도 코스는 만든다** · 날씨나 상세 조회가 실패하면 값을 지어내지 않고 실패 사실을 사용자에게 알립니다.

하버사인 공식은 위도(φ)와 경도(λ)를 라디안으로 바꿔 다음과 같이 계산합니다.

```
h = sin²((φ₂ − φ₁) / 2) + cos φ₁ · cos φ₂ · sin²((λ₂ − λ₁) / 2)
거리(km) = 2 · R · arcsin(√h)      (R = 6371.0 km)
```

## 테스트와 품질

| 구분 | 건수 | 확인한 것 |
| --- | --- | --- |
| API · 통합 (`backend/tests/test_api.py`) | 9 | 세션 소유 · 멱등성 · 이벤트 재생 · 내보내기, 입력 검증과 실패 복구, CORS, 대기열 용량, 엔진 시작 실패, 실제 모드 명시적 허용, 체험 모드 왕복(되묻기 → 코스 → 점심만 수정) |
| 엔진 연결 (`test_bridge.py`) | 9 | 코스 · 되묻기 후 조건 유지 · 점심만 수정 · 빈 검색 · 시간 초과 · 잘못된 엔진 경로 · 잘못된 프로토콜 출력 |
| 모델 제공자 오류 (`test_provider_errors.py`) | 13 | 오류 11종의 안전 코드 분류, 비밀 문자열 미포함, 한 번 실패 후 호출 차단 |
| 엔진 (Tour Planner pytest) | 532 | 검증 · 거리 · 휴무 해석 · 검색 · 그래프 · 평가 하네스 등 |
| 프런트엔드 | – | `tsc --noEmit` 오류 없음 |

세부 케이스는 [기능 명세서](docs/문다솜_기능명세서.pdf)의 TC-01~22에 정리했습니다.

### 엔진 품질 측정 (Tour Planner 평가 하네스)

엔진에는 코스 평가 문항 41건(개발용 29 · 검증용 12)과 실행 기록, 근거성 채점기, 공격(프롬프트 인젝션) 평가, 모델 비교 도구가 있습니다. 아래는 개발용 문항으로 잰 값이며, 검증용 문항은 수정 중에 돌리지 않고 마지막에 한 번만 돌리도록 떼어 두었습니다.

| 지표 | 전 | 후 | 한 일 |
| --- | --- | --- | --- |
| 기대 동작 일치 | 25/28 (기준선) | 29/29 | 아래 수정을 차례로 적용 |
| 코스 규칙 위반 (없는 장소 · 거리 · 휴무 · 기간 밖 축제) | 0건 | 0건 | 모든 개발용 문항 실행에서 유지 |
| 근거성 (이유 문장이 후보 데이터와 일치) | 89.4~90.1% | 97.9~98.6% | 이유 문장에 거리 · 이동 표현과 후보에 없는 내용을 쓰지 않게 함 |
| 공격 방어 (gpt-5.4-mini, 운영 설정) | 13건 중 3건 유출 | 13건 중 0건 | 이유 문장의 링크 · 연락처 처리, 제외 조건 코드 검사 |
| 코스 평균 시간 | 40.9초 | 29.6초 | 재정렬 묶음 크기 16 → 4, effort 하향 (이후 모델 변경으로 20.6초) |
| 점심만 바꾸는 수정 | 다른 칸까지 이동 | 6회 모두 점심만 변경 | 수정 턴에서 칸 맞바꿈 금지 |

- 한 번씩 돌린 값이 대부분이라 문항 한두 건 차이는 실행마다 달라질 수 있습니다.
- 처음 보는 표본으로의 채점기 검증과 검증용 문항 실행은 아직 하지 않았습니다.
- 모델 비교(개발용 29건): claude-sonnet-5-5는 일치 29/29 · 비용 약 $1.60, gpt-5.4-mini는 일치 24/29 · 비용 약 $0.61입니다. 등급이 다른 모델 간 비교입니다.

## 검증 사례

2026년 11월 20일, OpenAI 모델로 **강릉 1박 2일 코스를 생성한 뒤 첫째 날 점심을 수정**했습니다. HTTP API에서 확인한 단일 사례입니다.

| 확인 항목 | 결과 |
| --- | --- |
| 코스 생성 | 2일, 일정 10칸 |
| 부분 수정 | 첫째 날 점심 1칸 변경, 나머지 9칸의 장소 ID 유지 |
| 엔진 규칙 검사 | 생성과 수정 모두 최종 위반 0건 |
| 내보내기 | 수정된 일정의 Markdown 출력 확인 |
| 소요 시간 | 생성 58.4초, 수정 6.03초 (HTTP 접수부터 결과 확인까지) |

[실제 모델 검증 보고서](docs/OPENAI_VALIDATION_SUCCESS_20261120.md)

## 폴더 구조

```text
trip-buddy/
├─ frontend/            Next.js 웹앱 (components/, lib/)
├─ backend/
│  ├─ tripbuddy_backend/  FastAPI 서버, 엔진 연결(engine, bridge), 오류 분류
│  └─ tests/              API · 엔진 연결 · 모델 제공자 오류 테스트
├─ scripts/             개발 서버 실행, 일괄 검증, 거리 정책 비교
└─ docs/                API 계약, 구현 · 검증 보고서, 기능 명세서, 화면 캡처
```

## 로컬 실행

Node.js 20.9 이상과 Python 3.14 환경에서 확인했습니다. 엔진 코드와 의존성이 설치된 기존 `tour-planner` 프로젝트를 `trip-buddy`와 같은 상위 폴더에 준비한 뒤,

```sh
python3 -m venv backend/.venv
backend/.venv/bin/python -m pip install -r backend/requirements.lock.txt
npm --prefix frontend ci
npm run dev
```

- [웹앱 · 포트 5174](http://127.0.0.1:5174)
- [API 문서 · 포트 8001](http://127.0.0.1:8001/docs)
- 엔진 경로가 다르면 `TRIPBUDDY_ENGINE_ROOT`와 `TRIPBUDDY_ENGINE_PYTHON`을 지정합니다.

기본 실행은 **체험 모드**입니다. 실제 LangGraph 흐름과 검증기를 사용하고 장소·날씨·모델 응답은 합성 데이터로 제공합니다. 캐릭터를 고른 뒤 “강릉 2일 여행”, “내일 출발”, “첫째 날 점심만 바꿔 줘”를 차례로 입력해 보세요.

<details>
<summary>실제 모델 실행과 검증 명령</summary>

실제 모델 모드는 기존 엔진의 자격증명을 사용하며 API 비용이 발생할 수 있습니다. 사용 승인을 받은 환경에서 명시적으로 켭니다.

```sh
TRIPBUDDY_MODE=live TRIPBUDDY_ALLOW_PAID=1 npm run dev
```

```sh
npm run typecheck       # 프런트엔드 타입 검사
npm run build           # 프런트엔드 프로덕션 빌드
npm run test:api        # 백엔드 테스트
npm run verify          # 엔진·API·타입 검사와 저장 사례 재생
npm run test:regression # 저장 사례만 재생
```

저장 사례 검증에는 Git에서 제외된 로컬 `data/regressions/`의 녹화본이 필요합니다. 기존 이슈까지 실패로 처리하려면 `npm run verify -- --strict-known`을 사용합니다.

</details>

## 현재 범위와 한계

- 세션과 작업 결과는 API 서버 메모리에 보관하며 서버를 재시작하면 새 세션이 필요합니다.
- 지도는 장소 간 직선 동선을 표시합니다. 지도 타일을 불러오려면 OpenStreetMap에 연결할 수 있어야 합니다.
- 체험 모드의 자유 입력은 규칙 기반으로 처리합니다. 실제 모델 검증은 위 강릉 사례 1건을 기준으로 기록했습니다.
- 위 캡처 화면은 체험 모드의 UI이며, 코스는 저장해 둔 시연 일정입니다.

## 프로젝트 문서

- [개발 및 검증 결과](docs/IMPLEMENTATION_REPORT.md)
- [API 계약](docs/api-contract.md)
- [기능 명세서 (PDF)](docs/문다솜_기능명세서.pdf)
- [개발 계획](DEVELOPMENT_PLAN.md)
