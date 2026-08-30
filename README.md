<div align="center">

# OmniSite

### 갈등을 **설계 단계에서** 끝내는 공간의사결정지원시스템

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostgreSQL%20+%20PostGIS-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangChain%20+%20LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![version](https://img.shields.io/badge/API-1.0.0-555?style=flat-square)

**흡연부스를 어디에 놓을 것인가.**
그 질문에 Top-N 좌표와, **나머지 56,947 곳을 왜 안 골랐는지**를 함께 내놓습니다.

이 저장소는 **백엔드(FastAPI)** 입니다 · 화면은 → [**프런트엔드 저장소**](https://github.com/popzap/KTAIVLE_BigProject_Front)

</div>

---

## 📄 한 장 요약

| | |
|---|---|
| **무엇을** | 갈등시설(혐오시설) 입지 선정 B2G 공간의사결정지원 시스템(SDSS) |
| **어떻게** | 조례 감리 → MCLP 최적화 → 공청회 시뮬레이션 → PDF · HWPX |
| **설계 원칙** | `LLM 이 제안한다 → 결정론 코드가 실행한다 → 사람이 확정한다(HITL)` |
| **탐색 공간** | 담당자 경험 **3곳** → 근거를 남긴 후보 **56,967곳** |
| **무인 연산** | 흡연/용산 **316.53초** · 재활용/성동 **114.33초** (HITL 대기 제외) |
| **도메인 이식** | 입력 크기 **148.7배** 차이 → 실행 **2.77배** · **코드 수정 0줄** |
| **시연 도메인** | 서울 용산구 흡연부스(MVP) · 성동구 재활용정거장(2차) |

---

## 1. 무슨 문제를 푸는가

흡연부스, 재활용정거장, 소각장은 **필요하다는 데는 다들 동의하지만 내 집 앞은 안
된다**는 시설입니다. 지자체 담당자가 실제로 막히는 지점은 「좋은 자리를 못 찾는
것」이 아니라 **「왜 그 자리인지 설명할 수 없는 것」** 입니다.

```
   현행 행정 프로세스                    OmniSite
   ──────────────────────────           ─────────────────────────────────
   가용 부지 목록 3곳 내외                지적도 44,459 필지에서 출발
   (담당자 경험 · 재구성)                 → 근거를 남기며 좁힌다

   탈락 사유       기록 없음              탈락 사유   배제 레이어별로 기록
   판단 근거       "의결함" 한 줄          판단 근거   run 단위 전량 보존
   주민 반발       열고 나서 안다          주민 반발   열기 전에 시뮬레이션
```

> **우리가 대체하지 않는 것을 먼저 적습니다.**
> ✘ 법정 절차 — 주민설명회·의회·고시는 그대로입니다
> ✘ 최종 의사결정 — 결정은 지자체가 합니다
> ✘ 현장 실사 — 지적도는 현장이 아닙니다
> ✘ 이해관계자의 «실제» 의견 — 시뮬레이션은 예행연습입니다
>
> OmniSite 가 채우는 것은 **「후보를 어떻게 골랐는가」의 공백** 하나입니다.

---

## 2. 파이프라인 — 5단계, 그리고 사람이 멈추는 지점 2곳

```mermaid
flowchart TD
    S0["<b>STEP0</b> · 프로파일링<br/><sub>컬럼 · 타입 · 결측 · 시설/지역 확정</sub>"]
    S1["<b>STEP1</b> · 감리 AI<br/><sub>조례 판정 · 상위법 검색</sub>"]
    GA{{"<b>게이트 A</b> · 사람이 확정<br/>배제반경 · 데이터의도 · 지역코드"}}
    S2["<b>STEP2</b> · 정제<br/><sub>행정경계 공간조인 → 동 단위 지표</sub>"]
    S31["<b>STEP3-1</b> · 후보 필지 생성"]
    GB{{"<b>게이트 B</b> · 사람이 확정<br/>집계반경 [R] · 가중치 [W] −1~+1"}}
    S32["<b>STEP3-2</b> · 가중치 산정<br/><sub>w_final = (1−α)·w_human + α·w_critic</sub>"]
    S4["<b>STEP4</b> · 입지 선정<br/><sub>MCLP → Top-N 좌표</sub>"]

    S0 --> S1 --> GA --> S2 --> S31 --> GB --> S32 --> S4

    classDef gate fill:#fff3cd,stroke:#d39e00,stroke-width:2px,color:#5c4500;
    classDef step fill:#eef4ff,stroke:#4a6fa5,color:#1b3559;
    class GA,GB gate;
    class S0,S1,S2,S31,S32,S4 step;
```

**게이트는 「다시 돌려보세요」가 아닙니다.** 파이프라인이 그 자리에서 **멈춰 사람을
기다립니다**(HITL). AI 가 낸 값은 초안이고, 문서에 남는 최종값은 사람이 누른 값입니다.
가중치도 사람 값 `w_human` 과 비평 값 `w_critic` 을 **α = 0.3** 으로 섞습니다 —
사람 쪽이 0.7 입니다.

> 좌표계는 **계산 EPSG:5186(미터) / 저장 EPSG:4326**. 거리를 위경도로 재면 값이 틀립니다.

---

## 3. 「3곳」이 아니라 「5만 곳」 — 깔때기

<sub>흡연/용산 기준선 실측 · `datasets/흡연_FIX/`</sub>

```
   지적도 필지                         44,459
        │  지목 판정 (LLM)
        ▼
   후보 필지                           42,216
        │  spacing 20m 격자
        ▼
   후보점 생성                         66,915
        │  배제 union 1.1107 km² 차감
        │  내접폭 2m 미만 제거
        ▼
 ★ 최종 생존 후보                      56,967
        │  MCLP 최적화
        ▼
   Top-N 추천                              20
```

**핵심은 20이 아니라 56,967 입니다.** 탈락한 후보마다 **어느 배제 레이어에 걸렸는지**가
남습니다. 그래서 "왜 저기는 아닌가"에 답할 수 있습니다.

---

## 4. 왜 MCLP 인가 — 점수 상위 N개를 뽑으면 안 되는 이유

```
   greedy (점수 상위 N개)              MCLP (커버 최대화)
   ──────────────────────              ──────────────────────

   ●●●                                 ●     ●     ●
   ●●●        ← 뭉친다                       ●        ●
   ●●●                                    ●     ●
                                       ●        ●   ●

   법정동         6개                   법정동        14개
   최근접 중앙값  110m                  최근접 중앙값  539m
```

점수가 높은 곳끼리는 **서로 붙어 있습니다.** 상위 20개를 그냥 뽑으면 한 동네에
20개를 놓게 됩니다. MCLP(최대 커버리지 입지 문제)는 «수요점»과 «후보점»을 분리해
**덮는 범위**를 최대화합니다. **좋은 점 20개가 아니라, 가장 많이 덮는 20개입니다.**

> 🔴 그래서 `순위`는 **점수 내림차순이 아닙니다** — MCLP 커버 기여 그리디 순서입니다.
> 흡연 실측에서 **4위 0.7793 > 1위 0.7703**. `ORDER BY score DESC` 로 뽑으면 다른 점이 나옵니다.

<details>
<summary><b>몇 개를 놓아야 하는가 — 커버리지 곡선</b> (펼치기)</summary>

> ⚠ 아래는 위 깔때기와 **다른 실행**의 값입니다. 나란히 빼서 비교하지 마세요.

| 항목 | 실측 |
|---|---|
| 수요 격자 | **6,797점** (17.00 km²) |
| 커버 쌍 | **5,977,175** (R_cover = 300m) |
| 커버율 | **99.5% @ 100개** · 도달 상한 **99.97%** |
| 단계별 | 50% → 24개 · 70% → 38개 · 80% → 47개 · 90% → 60개 |
| **변곡점** | **45번째** (커버 곡선 chord 최원점) |
| 처리 시간 | **17.6초** |

몇 개를 놓아야 하는지도 **곡선이 답합니다.** 45번째에서 꺾입니다.

</details>

---

## 5. 반대를 «미리 듣는다» — 공청회 시뮬레이션

반대를 **줄이는** 게 아닙니다. 반대의 **내용을 미리 아는** 것입니다.
엔진이 둘이고, **합치지 않았습니다.**

```
┌─────────────────────────────┐   ┌─────────────────────────────┐
│   A 엔진 — 대립 토론         │   │   B 엔진 — 다인 심의         │
│   app/core/sim_ai/          │   │   app/core/stakeholder_mode/│
├─────────────────────────────┤   ├─────────────────────────────┤
│                             │   │                             │
│    ⊕ PRO     ⊖ CON          │   │   페르소나를 «생성»한다       │
│         ╲   ╱               │   │                             │
│        ⊙ GOV                │   │   ○ ○ ○ ○ ○ ○ ○ ○           │
│           │                 │   │   8명 추천 → N명 선택        │
│      ⊚ EVALUATOR            │   │   중요도 A~D · 우선순위 가중  │
│           │                 │   │   절대 수용불가 조건          │
│      ⊛ REPORTER             │   │                             │
│                             │   │                             │
│   고정 3역할 + 평가 + 보고   │   │   동적 N인 · 후보지 평가      │
└─────────────────────────────┘   └─────────────────────────────┘
     갈등의 «축» 을 본다                이해관계의 «지도» 를 본다
        POST /hearing                  POST /dynamic-hearing
```

두 엔진은 **같은 근거**를 받습니다. 근거가 갈리면 비교 자체가 불가능하기 때문입니다.

```
     화면4 에서 사람이 고른 후보점 (parcel_id)
                     │
                     ▼
      app/services/candidate_context.py     ← A · B 가 «같은 함수» 를 쓴다
                     │
     ┌───────────────┼───────────────┬───────────────┐
     ▼               ▼               ▼               ▼
  후보점 좌표      감리 근거        조례 조문       주변 POI
                (audit_rules)    (PGVector)    (파이프라인 산출물)
```

> 🔴 근거는 `result_json.basis` 에 **본문 그대로** 박아둡니다.
> 참조(id)만 남기면 재적재 때 **결론은 남고 근거만 바뀝니다.**

---

## 6. 실측 기준선

### 파이프라인 실행 시간 — 흡연/용산 `r_20260812_019`

> 🔴 **무인 구간 Σsec 입니다.** 사람이 HITL 게이트 앞에서 멈춘 시간은 포함하지
> 않습니다. 벽시계 시간은 시스템 지표가 아닙니다.

```
 STEP                                  sec        비중
 ────────────────────────────────────────────────────────────
 0    프로파일링 · 시설/지역 확정      13.18   ███
 1    감리 판정 · 상위법 검색         224.69   ████████████████████████████  71.0%
 2    정제                            29.08   ██████
 3-1  후보 필지 생성                  19.06   ████
 3-2  가중치 산정                     12.14   ███
 4-1  후보점 생성                      1.82   ▌
 4-2  점수화 · 배제 적용              10.29   ██
 4-3  위치 선정                        6.27   █
 ────────────────────────────────────────────────────────────
 Σ                                   316.53
```

**시간의 71%는 LLM·외부 검색 대기입니다. 우리 코드는 78.66초(24.8%)입니다.**

### 도메인 이식성 — 「엔진은 그대로, 데이터만 바꾼다」

```
   흡연 / 용산      562,007,411 B · 11 데이터셋  ──▶  316.53초
   재활용 / 성동      3,780,119 B ·  7 데이터셋  ──▶  114.33초
   ─────────────────────────────────────────────────────────
   입력 크기 148.7배 차이     →     실행시간 2.77배 차이
                                    코드 수정  0 줄
```

### 감리가 실제로 잡은 것

| 항목 | 실측 |
|---|---|
| 정제 | 2,181,125행 → **63,838행** · flag **633** |
| 폐업 시설 검출 | 어린이집 **173 → 82행** (91곳) |
| 조인 커버리지 붕괴 발견 | **100% → 6.7%** |
| 행정코드 오통과 차단 | 마포구 `11440` ↔ 용산구 `11170` |

지자체 데이터는 **터지지 않고 조용히 틀립니다.** 그래서 감리가 파이프라인 맨 앞에 있습니다.

### 결과 안정성

| 항목 | 실측 |
|---|---|
| 평가 단위를 17배 변경 (2,486 → 42,216) | **순위 유지 · 최대 변동 0.003** |
| 감리 판정 재현 3회 (`temperature=0`) | 171.20 / 170.23 / 170.68초 |

---

## 7. 실행 모드 3종 — API 키가 없어도 끝까지 볼 수 있습니다

| 모드 | 뜻 | LLM 호출 | 언제 |
|---|---|:--:|---|
| `fixture` | 고정 기준선 재생 | **0회** | 시연 · 처음 볼 때 |
| `hitl` | 프리셋 + 사람이 게이트에서 확정 | 호출함 | 게이트를 직접 눌러볼 때 |
| `full` | 업로드 데이터로 STEP0 부터 전부 | 호출함 | 새 지역·새 시설을 넣을 때 |

`fixture` 는 흡연 도메인 기준 **약 95초** 만에 화면 5 까지 갑니다. LLM 을 한 번도
부르지 않아 비용이 0 이고 값이 매번 같습니다. **처음이라면 여기서 시작하세요.**

---

## 8. 백엔드 실행 — 2줄

> 준비물: **Docker Desktop 실행 중**. 백엔드는 전부 도커 안이라 **로컬 파이썬이 필요 없습니다.**

<details open>
<summary><b>① 데이터셋 배치</b></summary>

```bash
cd BigProject_Back
tar -xf "AI 4조 데이터셋.zip"      # 또는 탐색기에서 "여기에 압축 풀기"
```

ZIP 최상위가 `datasets/` 라 폴더를 따로 만들 필요가 없습니다.

> 🔴 **제출본의 행정경계는 서울·경기만 들어 있습니다.** 통계청 원본이 전국이라 3종이
> 304.7MB 여서, 시도코드 `11`(서울)·`31`(경기)로 **행만** 잘랐습니다. 좌표계와 컬럼은
> 원본 그대로입니다. 시연 대상인 용산구·성동구는 그대로 들어 있습니다.
> 서울·경기 밖을 돌리면 **터지지 않고 지표만 전부 0** 이 되니 9절 ②③ 을 꼭 돌리세요.

</details>

<details open>
<summary><b>② 환경변수 — 이 파일이 없으면 서버가 기동조차 못 합니다</b></summary>

```bash
cp .env.example .env        # Windows: copy .env.example .env
```

반드시 채울 5개:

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

선택 — `OPENAI_API_KEY`(감리 AI·공청회 토론. `fixture` 시연엔 불필요) ·
`VWORLD_KEY`(지오코딩) · `KAKAO_REST_API_KEY`(로드뷰) · `LAW_GO_KR_OC`(상위법 검색).

> 🔴 **`localhost` 대신 `127.0.0.1`.** `localhost` 는 IPv6 로 먼저 풀리는데 도커가
> IPv4 에만 바인딩해서 **요청 하나가 130초** 걸린 적이 있습니다.

</details>

<details open>
<summary><b>③ 기동</b></summary>

```bash
docker compose up -d --build
docker compose run --rm api python scripts/bootstrap_db.py --yes
```

* 1줄째 — DB(PostgreSQL+PostGIS) · Redis · API. 첫 실행은 몇 분 걸립니다.
  **빈 DB 면 `omnisite_seed.sql.gz` 가 자동 복원**됩니다.
* 2줄째 — 시드 이후 추가된 테이블을 만듭니다. **시드를 복원했어도 반드시 한 번 칩니다.**

열립니다 → **<http://127.0.0.1:8000/docs>**

```bash
docker compose logs -f api     # 로그
docker compose restart api     # API 만 재시작
docker compose down            # 정지 (데이터는 볼륨에 남습니다)
```

</details>

---

## 9. 제대로 떴는지 확인 (3분)

```bash
# ① API 문서가 열리는가
curl http://127.0.0.1:8000/docs

# ② 참조 데이터가 다 있는가  → [] 가 나와야 정상
docker compose exec api python -c "from app.config import missing_reference_files; print(missing_reference_files(required_only=True))"

# ③ 회귀 기준선과 값이 같은가 → 57/57 이 나와야 정상
docker compose exec api python app/tools/check_fixture.py 흡연
```

②에서 `행정동 경계 SHP`·`시군구 경계 SHP` 가 나오면 **데이터 ZIP 을 안 푼 것**입니다.
③은 LLM 을 부르지 않는 순수 대조(비용 0)라, **57/57 이면 파이프라인 전체가 정상**입니다.

대조기는 `app/tools/` 에 **26개** 있습니다. 값이 바뀌었는지를 눈이 아니라 스크립트로
확인하기 위한 것입니다.

> 🔴 in-process 대조기는 「배포됐다」를 증명하지 못합니다 — 자기 프로세스에 방금
> import 한 코드를 재기 때문입니다. 그래서 `mypage_runs` ↔ `mypage_runs_live` 처럼
> **살아 있는 서버로 한 번 더 치는 짝**을 뒀습니다.

---

## 10. 자주 나는 오류

| 증상 | 원인 | 처치 |
|---|---|---|
| `cannot connect to the Docker daemon` | Docker Desktop 미실행 | 도커 켜기 |
| 기동 시 `RuntimeError: … .env.example 을 복사…` | `.env` 없음/키 누락 | 8절 ② |
| `POSTGRES_PASSWORD 를 .env 에 설정할 것` | compose 가 비밀번호를 못 찾음 | 8절 ② |
| `relation "…" does not exist` | 부트스트랩 안 함 | 8절 ③ 2줄째 |
| 요청 하나가 **130초** | `.env` 에 `localhost` 를 씀 | `127.0.0.1` 로 |
| 화면은 뜨는데 **지표가 전부 0** | 경계 `.shp` 없음, 또는 서울·경기 밖 지역 | 8절 ① · 9절 ② |
| 콘솔에 `UnicodeEncodeError` | Windows cp949 콘솔 | `set PYTHONIOENCODING=utf-8` |

---

## 11. 아키텍처 · 기술 스택

```mermaid
flowchart LR
    BR["브라우저"] -->|"/api/v1/…"| NX["Next.js rewrite<br/><sub>같은 출처로만 부른다</sub>"]
    NX --> API["<b>FastAPI</b> :8000"]
    API --> PG[("PostgreSQL<br/>+ PostGIS<br/>+ pgvector")]
    API --> RD[("Redis")]
    API --> GEO["GeoPandas / Shapely<br/><sub>EPSG:5186 계산</sub>"]
    API --> LLM["LangChain + LangGraph<br/><sub>감리 · 공청회</sub>"]
    API --> PW["playwright<br/><sub>PDF · HWPX</sub>"]

    classDef core fill:#eef4ff,stroke:#4a6fa5,color:#1b3559;
    classDef store fill:#f3f0ff,stroke:#7c5cbf,color:#33235c;
    class API,GEO,LLM,PW,NX core;
    class PG,RD store;
```

FastAPI · SQLAlchemy 2.0 (asyncpg) · PostgreSQL + PostGIS · Redis ·
GeoPandas / Shapely · LangChain + LangGraph · pgvector · playwright(PDF)
인프라는 Docker Compose · GitHub Actions → AWS EC2.

---

## 12. 열린 항목 — 숨기지 않습니다

**원칙: 산출물은 거짓말하지 않는다.** 「1.0 이니 다 됐다」로 읽히면 안 됩니다.
검증된 것은 **대조기가 든 항목과 바이트·초 단위로 박힌 실측**뿐입니다.

| # | 항목 | 상태 |
|:--:|---|---|
| 1 | B 엔진 최종 보고서가 프롬프트 예시문을 반환 (10건 중 9건) | 🔴 미해결 |
| 2 | `exclusion_type` 오판 — 점 5건 중 3건이 실제로는 polygon | 🔴 미해결 |
| 3 | 운영 벡터 DB 가 조례 청크 미반환 (`used_doc_ids: []`) | 🔴 미해결 |
| 4 | 프런트 `0.1.0` ↔ 백엔드 `1.0.0` | 🔴 갈려 있음 (통일하지 않았습니다) |

적어두었기 때문에 **다시 찾아가 잴 수 있습니다.**

---

<div align="center">

```
┌────────────────────────────────────────────────────────────────┐
│                                                                │
│    OmniSite 는 «좋은 자리» 를 찾는 도구가 아닙니다.              │
│                                                                │
│    «왜 그 자리인가» 와 «왜 저 자리가 아닌가» 에                  │
│    답할 수 있게 만드는 시스템입니다.                             │
│                                                                │
│           Top-N 20 곳  ·  나머지 56,947 곳의 «이유»             │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

**KT AIVLE 9기 4조 — OmniSite**

[![프런트엔드](https://img.shields.io/badge/프런트엔드_저장소-000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://github.com/popzap/KTAIVLE_BigProject_Front)
[![API 문서](https://img.shields.io/badge/API_문서_/docs-009688?style=for-the-badge&logo=fastapi&logoColor=white)](http://127.0.0.1:8000/docs)

</div>
