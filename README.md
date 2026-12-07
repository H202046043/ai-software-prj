# DuckDB와 MinIO 기반 개인 업무 생산성 분석 시스템

Git 커밋 로그를 수집해서 자체 구축한 MinIO(S3 호환 오브젝트 스토리지)에
Hive 파티션 구조(연/월)의 Parquet 파일로 적재하고, DuckDB로 분석한 결과를 FastAPI와 웹 대시보드로 보여준다.
작업 시간은 커밋 간격으로 추정한다(아래 "작업 시간 추정" 참고).

```
 ┌──────────────┐   ┌─────────────────────────────┐
 │ git log      │   │ ActivityWatch (선택, 기본 꺼짐) │
 └──────┬───────┘   └──────────────┬──────────────┘
        └──── Python 수집·정제 (Cron 매일 00:10) ────┐
                                                     ▼
        MinIO  s3://productivity/{commits|activity}/year=YYYY/month=MM/YYYY-MM-DD.parquet
                                                     │  httpfs 로 직접 조회
                                                     ▼
                     DuckDB (인메모리, 분석 쿼리 세트 + 커밋 기반 작업 시간 추정)
                                                     │
                                   FastAPI REST API  →  웹 대시보드 (Chart.js)
```

## 핵심 구성 요소의 역할

### MinIO: 데이터 저장소

MinIO는 Amazon S3와 같은 방식으로 쓰는 오브젝트 스토리지다. 이 시스템에서는 수집한 원본 데이터를 보관하는 저장소 역할을 한다.

- **자체 구축:** Docker로 직접 띄운다. 공식 Docker 이미지 배포가 중단돼서 `docker/minio/Dockerfile`이 공식 소스 코드로 빌드한다. 외부 클라우드 없이 로컬에서 S3 호환 저장소를 운영한다.
- **저장 형식:** 수집 데이터를 열 기반 압축 형식인 Parquet(zstd 압축)으로 저장한다. 텍스트 로그보다 용량이 작고, 분석할 때 필요한 열만 읽을 수 있다.
- **Hive 파티션 구조:** `s3://productivity/{commits|activity}/year=YYYY/month=MM/YYYY-MM-DD.parquet` 경로로 연·월별 폴더에 나눠 담는다. 조회 기간에 해당하는 폴더만 읽으면 된다.
- **하루 단위 파일:** 하루치 데이터를 파일 하나에 담는다. 같은 날짜를 다시 수집하면 그 파일만 덮어쓰므로 데이터가 중복되지 않는다.
- **저장과 분석 분리:** 데이터는 MinIO에만 있고 분석 프로그램은 필요할 때 읽어 간다. 분석 쪽을 바꾸거나 다시 시작해도 데이터는 그대로 남는다.
- **관리 화면:** 웹 콘솔(http://localhost:9001)에서 버킷과 파일을 직접 확인할 수 있다.

**장점**

- **S3 호환:** Amazon S3와 같은 API를 쓰므로 pyarrow, DuckDB 같은 S3 지원 도구를 그대로 연결할 수 있다. 나중에 AWS S3 등 클라우드 저장소로 옮겨도 접속 주소와 인증 정보만 바꾸면 된다.
- **비용 없음:** 오픈 소스이고 내 컴퓨터에서 돌리므로 클라우드 사용료가 들지 않는다.
- **개인 데이터 보호:** 커밋 기록 같은 개인 업무 데이터가 외부 서비스로 나가지 않는다.
- **가볍고 간단함:** 실행 파일 하나와 Docker 컨테이너 하나로 동작해서 개인 PC에서도 부담 없이 운영할 수 있다.
- **확장성:** 데이터가 늘어나도 파일만 추가되는 구조라 저장 방식을 바꿀 필요가 없다. 필요하면 여러 디스크와 서버로 확장할 수 있다.
- **데이터 레이크 구조:** 원본 데이터를 표준 형식(Parquet) 파일로 두기 때문에 DuckDB 말고도 pandas, Spark 같은 다른 분석 도구로 같은 데이터를 읽을 수 있다.

### DuckDB: 분석 엔진

DuckDB는 프로그램 안에 내장해서 쓰는 분석용 데이터베이스다. 이 시스템에서는 MinIO에 쌓인 Parquet 파일을 SQL로 집계하는 분석 엔진 역할을 한다.

- **별도 서버 없음:** API 요청마다 메모리 안에 DuckDB를 열고 다 쓰면 닫는다. 데이터베이스 서버를 따로 설치하거나 운영하지 않는다.
- **MinIO 직접 조회:** `httpfs` 확장과 S3 접속 정보로 MinIO의 Parquet 파일을 바로 읽는다. 데이터를 다른 데이터베이스로 옮기는 적재 과정이 없다.
- **파티션 활용:** 경로의 `year`, `month`를 열로 인식하고, 조회 기간에 해당하는 연·월 폴더만 골라 읽는다.
- **분석 쿼리:** 기간 요약, 일별, 시간대별, 요일별, 요일 × 시간대, 프로젝트별, 지난주 대비 증감을 SQL로 계산한다(`src/productivity/analytics/queries.py`).
- **작업 시간 추정:** 윈도 함수(`lag`)로 직전 커밋과의 간격을 구하고, 작업 구간을 1시간 단위로 나눠 시간대·요일·날짜별로 합산한다. 계산 규칙은 아래 "작업 시간 추정"에 있다.
- **시간대 처리:** 접속할 때 `TIMEZONE`(기본 `Asia/Seoul`)을 설정해서 모든 집계를 한국 시간 기준으로 한다.

**장점**

- **설치와 운영이 쉬움:** Python 패키지 하나(`duckdb`)로 설치가 끝난다. MySQL, PostgreSQL처럼 서버를 띄우고 계정과 테이블을 관리할 필요가 없다.
- **분석에 빠름:** 열 기반 저장과 벡터화 실행 방식을 써서 집계, 그룹화, 윈도 함수 같은 분석 쿼리를 빠르게 처리한다.
- **필요한 만큼만 읽음:** Parquet 파일에서 쿼리에 쓰는 열만 읽고, 파티션 조건으로 필요 없는 연·월 폴더는 건너뛴다. 데이터가 쌓여도 조회 기간만큼만 읽는다.
- **표준 SQL:** 익숙한 SQL로 분석 로직을 작성하므로 Python 반복문으로 직접 계산하는 것보다 코드가 짧고 검증하기 쉽다.
- **Parquet·S3 직접 지원:** 파일을 데이터베이스에 다시 적재하지 않고 MinIO에 있는 파일을 바로 조회한다. 데이터 복사본이 생기지 않아 저장소와 분석 결과가 어긋날 일이 없다.
- **Python 연동:** 쿼리 결과를 Python 객체로 바로 받아서 FastAPI 응답으로 넘길 수 있다.

## 현재 실제 서비스에서의 응용

AWS S3(Data Lake) + MongoDB Cluster(Data Mart / HUB) + Redis Cluster + 1st Party Data(feat. WSS) + 3rd Party Data(MNP TOOL) 구성에 사용 중이다.

- **수집:** 방문자의 실시간 여정 데이터(1st party)는 웹소켓으로, 커머스의 상품·주문 등 운영에 필요한 데이터와 MNP TOOL의 데이터는 cron job으로 각각 MongoDB에 저장한다.
- **캐싱:** 상품 데이터는 Redis에 캐싱한다(TTL 3일).
- **분석용 저장:** 여정 데이터와 기타 분석이 필요한 데이터는 Parquet으로 변환해서 S3에 Hive 파티션 형태로 저장한다.
- **운영 데이터 제공:** 운영에 필요한 데이터는 life-cycle 주기를 TTL로 설정해서 실시간으로 제공한다.
- **분석:** 분석용 데이터는 인메모리 쿼리 엔진인 DuckDB를 활용해 SQL 문으로 쿼리하여 분석한다.

## 디렉터리 구조

| 경로 | 역할 |
|---|---|
| `docker-compose.yml`, `docker/minio/Dockerfile` | MinIO 서버 (공식 소스로 직접 빌드) |
| `src/productivity/collectors/git_collector.py` | Git 커밋 수집·정제 |
| `src/productivity/collectors/aw_collector.py` | (선택) ActivityWatch 활동 시간 수집 |
| `src/productivity/schema.py` | Parquet 스키마 / 파티션 규칙 |
| `src/productivity/storage.py` | MinIO(또는 로컬)에 일 단위 Parquet 적재 |
| `src/productivity/pipeline.py` | 수집 → 적재 파이프라인 |
| `src/productivity/analytics/` | DuckDB 연결, 분석 쿼리, 작업 시간 추정 |
| `src/productivity/api/` | FastAPI 엔드포인트 + 대시보드 정적 파일 |
| `scripts/install_cron.sh` | Cron 자동 수집 등록 |
| `docs/schema.md` | 스키마 설계서 |

## 실행 방법

사전 준비: [uv](https://docs.astral.sh/uv/), Docker

```bash
cp .env.example .env          # 저장소 경로, 작성자 이메일 등 수정
uv sync
docker compose up -d --build  # MinIO: API :9000, 콘솔 http://localhost:9001 (minioadmin/minioadmin)
uv run productivity init      # 버킷 생성 (collect 첫 실행 때도 자동 생성)

uv run productivity collect --start 2026-01-01 --end today   # 과거 데이터 백필
uv run productivity collect                                  # 어제 하루 수집 (Cron 기본 동작)
uv run productivity query summary --days 30                  # 터미널에서 분석 결과 확인
uv run productivity serve                                    # http://localhost:8000 대시보드, /docs API 문서
./scripts/install_cron.sh                                    # 매일 00:10 자동 수집 등록
```

### 수집 대상 작성자

본인 커밋만 분석하도록 작성자 이메일로 거른다.

1. `.env`의 `GIT_AUTHOR_EMAILS`에 이메일이 있으면 그 이메일만 수집한다(콤마로 여러 개).
2. 비어 있으면 `git config --global user.email` 하나를 쓴다.
   저장소별 이메일은 읽지 않는다. 회사 저장소에 설정된 업무용 이메일이 섞여 들어오지 않게 하기 위해서다.
3. 전역 설정도 없으면 모든 작성자의 커밋을 수집하고 경고를 남긴다.

어떤 이메일로 수집했는지는 실행 로그와 `collect` 결과의 `authors` 항목에 나온다.

같은 날짜를 다시 수집하면 해당 날짜 파일만 덮어써지므로 몇 번을 다시 실행해도 데이터가 중복되지 않는다.

## 작업 시간 추정

별도의 감시 프로그램 없이 커밋 기록만으로 작업 시간을 추정한다(git-hours 방식).

1. 같은 작성자의 커밋을 저장소 구분 없이 시간순으로 정렬한다.
   그래서 여러 저장소를 오가며 작업해도 같은 시간이 두 번 집계되지 않는다.
2. 직전 커밋과의 간격이 `WORK_MAX_GAP_MIN`(기본 120분) 이하이면 그 간격 전체를 작업 시간으로 본다.
3. 간격이 더 길면 새 세션의 시작으로 보고, 커밋 전 `WORK_FIRST_COMMIT_MIN`(기본 30분)을 작업 시간으로 본다.
4. 각 작업 구간은 그 커밋의 저장소에 귀속되고, 로컬 시각 기준 1시간 단위로 잘라서 시간대·요일·날짜별로 나눠 담는다.

한계: 커밋하지 않은 작업(코드 읽기, 디버깅, 결국 버린 코드)은 잡히지 않는다.
하루에 한 번 몰아서 커밋하는 습관이면 작업 시간이 적게 추정된다.

실제 활동 시간도 함께 수집하려면 [ActivityWatch](https://activitywatch.net/)를 설치하고
`.env`에서 `ENABLE_ACTIVITYWATCH=true`로 바꾼다. 수집 데이터는 `activity` 데이터셋에 적재된다.

## API

| 엔드포인트 | 내용 |
|---|---|
| `GET /api/summary` | 기간 요약: 커밋 수, 변경 라인, 추정 작업 시간, 시간당 커밋, 최다 작업 프로젝트 |
| `GET /api/daily` | 일별 커밋 수 / 추정 작업 시간 |
| `GET /api/hourly` | 시간대별(0~23시) |
| `GET /api/weekday` | 요일별 합계 |
| `GET /api/heatmap` | 요일 × 시간대 |
| `GET /api/projects` | 프로젝트별 작업 시간·커밋 비중 |
| `GET /api/commits` | 최근 커밋 |
| `GET /api/week-over-week?ref=YYYY-MM-DD` | 이번 주 vs 지난 주 증감률 |
| `GET /api/config` | 작업 시간 추정 파라미터 |

공통 쿼리 파라미터: `start`, `end` (YYYY-MM-DD, 기본값은 최근 30일)

## 테스트

```bash
uv run pytest
```

로컬 디렉터리 저장소를 써서 수집, 적재, 작업 시간 추정(경계 처리 포함), API까지 전체 흐름을 검증한다.
FastAPI `TestClient`는 개발 의존성 `httpx2`로 동작한다(`uv sync`로 함께 설치됨).

## 변경 이력

### 0.1.1

- 대시보드: 커밋 수 보조축 눈금을 정수로 표시하고, 커밋 수 선 그래프의 곡선 보간을 없애 실제 값대로 잇도록 수정
- 대시보드: "이번 주 vs 지난 주" 요청도 다른 API와 같은 공통 헬퍼로 호출해, 실패하면 응답 상태와 오류 내용을 표시
- 테스트 의존성: `httpx`를 `httpx2`로 교체해 Starlette 1.10 `TestClient`의 지원 중단 경고 제거
- 문서: README에 MinIO와 DuckDB의 역할과 장점, 실제 서비스에서의 응용 사례 추가

### 0.1.0

- 초기 구현: Git 커밋 수집, MinIO Hive 파티션 Parquet 적재, DuckDB 분석, FastAPI, 웹 대시보드, Cron 스크립트
- 작업 시간을 커밋 간격으로 추정(ActivityWatch는 선택 사항, 기본 꺼짐)
- 수집 대상 작성자: `.env`의 `GIT_AUTHOR_EMAILS` 우선, 비어 있으면 git 전역 이메일 사용
- 코드 주석 제거
