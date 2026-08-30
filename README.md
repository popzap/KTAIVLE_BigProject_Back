# OmniSite

> **갈등시설을 어디에 놓을 것인가.** 그 질문에 지도 위의 좌표와, 그 좌표를 고른 이유를
> 함께 내놓는 B2G 공간의사결정지원 시스템(SDSS)입니다.
>
> 이 저장소는 **백엔드(FastAPI)** 입니다. 화면은 [프런트엔드 저장소](https://github.com/popzap/KTAIVLE_BigProject_Front)에 있습니다.

---

## 1. 무슨 문제를 푸는가

흡연부스, 재활용정거장, 쓰레기 소각장 같은 시설은 **필요하다는 데는 다들 동의하지만
내 집 앞은 안 된다**는 시설입니다. 지자체 담당자는 두 가지를 동시에 해내야 합니다.

| 담당자가 실제로 겪는 일 | OmniSite 가 하는 일 |
|---|---|
| 조례·상위법이 정한 배제 조건을 일일이 대조해야 한다 | 조례 원문을 읽어 **배제 반경·조건을 초안으로 제시**하고, 사람이 확정한다 |
| 후보지가 수백 곳인데 근거를 대며 줄여야 한다 | 격자 후보를 만들고 **MCLP(최대 커버리지 입지 문제)** 로 Top-N 을 뽑는다 |
| 주민 반발을 미리 가늠할 방법이 없다 | 이해관계자 페르소나로 **공청회를 미리 돌려본다** |
| 결과를 결재 문서로 만들어야 한다 | **PDF · HWPX** 로 내려받는다 |

시연 도메인은 두 개입니다. **서울 용산구 흡연부스**(MVP)와 **성동구 재활용정거장**(2차).

---

## 2. 어떻게 푸는가 — 5단계 파이프라인 + 사람이 멈추는 지점 2곳

```
STEP0  프로파일링    업로드된 원본 데이터의 컬럼·타입·결측을 훑는다
STEP1  감리(AI)      조례를 읽고 배제 조건·데이터 의도를 제안한다
   ─── 게이트 A ───  사람이 배제반경 · 데이터의도 · 지역코드를 확정한다
STEP2  정제          행정경계에 공간조인해 동 단위 지표를 만든다
STEP3  후보 생성      격자 후보 + 지표 가중치
   ─── 게이트 B ───  사람이 집계반경[R] 과 가중치[W] 를 −1 ~ +1 로 조정한다
STEP4  입지 선정      MCLP 로 Top-N 좌표를 낸다
```

**게이트는 "다시 돌려보세요"가 아닙니다.** 파이프라인이 그 자리에서 **멈춰서 사람을
기다립니다**(HITL). AI 가 낸 값은 어디까지나 초안이고, 문서에 남는 최종값은 사람이
누른 값입니다. 이게 이 시스템이 행정에 쓰일 수 있는 이유입니다.

좌표계는 **계산은 EPSG:5186(미터 단위), 저장은 EPSG:4326**. 거리 계산을 위경도로 하면
값이 틀리기 때문입니다.

---

## 3. 화면 흐름 — 처음 켜면 이렇게 씁니다

| # | 화면 | 하는 일 | 필요한 것 |
|---|---|---|---|
| 1 | 데이터 입력 | 원본 데이터·조례를 올리거나, 프리셋(흡연/재활용)을 고른다 | — |
| 2~3 | 감리 · 중요도 | AI 제안을 보고 **사람이 확정**(게이트 A·B) | `OPENAI_API_KEY` |
| 4 | 위치 선정 | MCLP Top-N 을 지도에서 보고 고른다 | 경계 SHP |
| 5 | 갈등 예측 | 다중 에이전트 공청회를 돌린다 | `OPENAI_API_KEY` |
| 6 | 보고서 | PDF · HWPX 를 내려받는다 | — |

### 화면 5 는 토론 엔진이 두 갈래입니다

| | A · 대립 토론 (`/hearing`) | B · 다인 토론 (`/dynamic-hearing`) |
|---|---|---|
| 구성 | 찬성 · 반대 + 평가자(evaluator) | 이해관계자 페르소나 N 명 |
| 코드 | `app/core/sim_ai/` | `app/core/stakeholder_mode/` |
| 쓰임 | 쟁점을 날카롭게 좁힐 때 | 누가 무엇 때문에 반대하는지 펼쳐볼 때 |

---

## 4. 실행 모드 3종 — API 키가 없어도 끝까지 볼 수 있습니다

| 모드 | 뜻 | LLM 호출 |
|---|---|---|
| `fixture` | 고정 기준선을 재생한다 (시연용, 대기 없음) | **0회** |
| `hitl` | 프리셋 데이터 + 사람이 게이트에서 확정 | 호출함 |
| `full` | 업로드한 데이터로 STEP0 부터 전부 | 호출함 |

`fixture` 는 흡연 도메인 기준 **약 95초** 만에 화면 5 까지 갑니다. LLM 을 한 번도
부르지 않으므로 비용이 0 이고, 값이 매번 같습니다.

LLM 을 실제로 부르는 무인 구간 합계(Σsec)는 흡연/용산 **316.53초**,
재활용/성동 **114.33초** 로 측정돼 있습니다.

---

## 5. 백엔드 실행 — 2줄

> 준비물: **Docker Desktop 실행 중**. 백엔드는 전부 도커 안에 있어 **로컬 파이썬이
> 필요 없습니다.**

### ① 데이터셋 배치

```bash
cd BigProject_Back
tar -xf "AI 4조 데이터셋.zip"      # 또는 탐색기에서 "여기에 압축 풀기"
```

ZIP 최상위가 `datasets/` 라 폴더를 따로 만들 필요가 없습니다.

> 🔴 **제출본의 행정경계는 서울·경기만 들어 있습니다.** 통계청 원본이 전국이라 3종이
> 304.7MB 라, 시도코드 `11`(서울)·`31`(경기)로 **행만** 잘랐습니다. 좌표계와 컬럼은
> 원본 그대로입니다. 시연 대상인 용산구·성동구는 그대로 들어 있습니다.
> 서울·경기 밖을 돌리면 **터지지 않고 지표만 전부 0** 이 되니, 6절 ②③ 을 꼭 돌리세요.

### ② 환경변수

```bash
cp .env.example .env        # Windows: copy .env.example .env
```

**이 파일이 없으면 서버가 기동조차 못 합니다.** 반드시 채울 5개:

| 키 | 값 |
|---|---|
| `POSTGRES_PASSWORD` | 임의의 긴 문자열 (`postgres` 같은 약한 값 금지) |
| `REDIS_PASSWORD` | 임의의 긴 문자열 |
| `DATABASE_URL` | `postgresql://postgres:<POSTGRES_PASSWORD>@127.0.0.1:5432/omnisite` |
| `REDIS_URL` | `redis://:<REDIS_PASSWORD>@127.0.0.1:6379/0` |
| `SECRET_KEY` | 임의의 64자 hex |

```bash
python -c "import secrets; print(secrets.token_hex(32))"   # 값 생성
```

선택 — `OPENAI_API_KEY`(감리 AI·공청회 토론. `fixture` 시연에는 불필요) ·
`VWORLD_KEY`(지오코딩) · `KAKAO_REST_API_KEY`(로드뷰) · `LAW_GO_KR_OC`(상위법 검색).

> 🔴 **`localhost` 대신 `127.0.0.1` 을 쓰세요.** `localhost` 는 IPv6 로 먼저 풀리는데
> 도커가 IPv4 에만 바인딩해서 **요청 하나가 130초** 걸린 적이 있습니다.

### ③ 기동

```bash
docker compose up -d --build
docker compose run --rm api python scripts/bootstrap_db.py --yes
```

* 1줄째: DB(PostgreSQL+PostGIS) · Redis · API. 첫 실행은 몇 분 걸립니다.
  **빈 DB 면 `omnisite_seed.sql.gz` 가 자동 복원**됩니다.
* 2줄째: 시드 이후 추가된 테이블을 만듭니다. **시드를 복원했어도 반드시 한 번 칩니다.**

열립니다 → **<http://127.0.0.1:8000/docs>**

```bash
docker compose logs -f api     # 로그
docker compose restart api     # API 만 재시작
docker compose down            # 정지 (데이터는 볼륨에 남습니다)
```

---

## 6. 제대로 떴는지 확인 (3분)

```bash
# ① API 문서가 열리는가
curl http://127.0.0.1:8000/docs

# ② 참조 데이터가 다 있는가  → [] 가 나와야 정상
docker compose exec api python -c "from app.config import missing_reference_files; print(missing_reference_files(required_only=True))"

# ③ 회귀 기준선과 값이 같은가 → 57/57 이 나와야 정상
docker compose exec api python app/tools/check_fixture.py 흡연
```

②에서 `행정동 경계 SHP`·`시군구 경계 SHP` 가 나오면 **데이터 ZIP 을 안 푼 것**입니다.
③은 LLM 을 부르지 않는 순수 대조(비용 0)라, 57/57 이면 파이프라인 전체가 정상입니다.

대조기는 `app/tools/` 에 **26개** 있습니다. 값이 바뀌었는지를 눈이 아니라 스크립트로
확인하기 위한 것입니다.

---

## 7. 자주 나는 오류

| 증상 | 원인 | 처치 |
|---|---|---|
| `cannot connect to the Docker daemon` | Docker Desktop 미실행 | 도커 켜기 |
| 기동 시 `RuntimeError: … .env.example 을 복사…` | `.env` 없음/키 누락 | 5절 ② |
| `POSTGRES_PASSWORD 를 .env 에 설정할 것` | compose 가 비밀번호를 못 찾음 | 5절 ② |
| `relation "…" does not exist` | 부트스트랩 안 함 | 5절 ③ 2줄째 |
| 요청 하나가 **130초** | `.env` 에 `localhost` 를 씀 | `127.0.0.1` 로 |
| 화면은 뜨는데 **지표가 전부 0** | 경계 `.shp` 3개 없음, 또는 서울·경기 밖 지역 | 5절 ① · 6절 ② |
| 콘솔에 `UnicodeEncodeError` | Windows cp949 콘솔 | `set PYTHONIOENCODING=utf-8` |

---

## 8. 기술 스택

FastAPI · SQLAlchemy 2.0 (asyncpg) · PostgreSQL + PostGIS · Redis ·
GeoPandas / Shapely · LangChain + LangGraph · pgvector · playwright(PDF)

인프라는 Docker Compose · GitHub Actions → AWS EC2.

API 버전은 `1.0.0` 입니다(프런트엔드는 별도 버전을 씁니다 — 두 값은 의도적으로
맞추지 않습니다).

---

## 9. 같이 보기

| | |
|---|---|
| 프런트엔드 (Next.js) | <https://github.com/popzap/KTAIVLE_BigProject_Front> |
| API 문서 (기동 후) | <http://127.0.0.1:8000/docs> |

> 백엔드 없이 프런트만 먼저 띄워도 됩니다. 흰 화면이 되지 않고, 값을 받아야 하는
> 자리마다 **화면 안에 사유와 HTTP 코드**를 적습니다. 가짜 값으로 채우지 않습니다.
