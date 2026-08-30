# OmniSite

공공시설 입지를 정하고, **왜 그 자리인지 근거를 남기는** 의사결정 지원 플랫폼입니다.
조례를 감리해 후보를 걸러내고, MCLP로 위치를 고르고, 공청회를 미리 시뮬레이션합니다.

이 저장소는 백엔드(FastAPI)입니다. 화면은 [프런트엔드 저장소](https://github.com/popzap/KTAIVLE_BigProject_Front)에 있습니다.

![OmniSite 서비스 개요](docs/onepager.jpg)

---

## 무엇을 푸는가

흡연부스나 재활용정거장 같은 시설은 필요하다는 데는 동의하지만 내 집 앞은 안 된다는
시설입니다. 담당자가 막히는 지점은 좋은 자리를 못 찾는 게 아니라, **왜 그 자리인지
설명할 수 없다**는 것입니다.

| | 현행 | OmniSite |
|---|---|---|
| 후보 | 담당자 경험으로 3곳 내외 | 지적도 44,459 필지에서 출발 |
| 탈락 사유 | 기록 없음 | 배제 레이어별로 기록 |
| 판단 근거 | "의결함" 한 줄 | run 단위 전량 보존 |
| 주민 반발 | 열고 나서 안다 | 열기 전에 시뮬레이션 |

대체하지 않는 것도 분명히 해둡니다. 법정 절차(주민설명회·의회·고시), 최종 의사결정,
현장 실사, 이해관계자의 실제 의견은 그대로입니다. 채우는 것은 **후보를 어떻게 골랐는가**
하나입니다.

시연 도메인은 서울 용산구 흡연부스(MVP), 성동구 재활용정거장(2차)입니다.

---

## 파이프라인

```mermaid
flowchart LR
    S0["STEP0<br/>프로파일링"] --> S1["STEP1<br/>감리 AI"] --> GA{{"게이트 A<br/>배제반경 · 지역코드"}}
    GA --> S2["STEP2<br/>정제"] --> S31["STEP3-1<br/>후보 필지"] --> GB{{"게이트 B<br/>집계반경 · 가중치"}}
    GB --> S32["STEP3-2<br/>가중치 산정"] --> S4["STEP4<br/>MCLP 입지 선정"]

    classDef gate fill:#fff3cd,stroke:#d39e00,color:#5c4500;
    classDef step fill:#eef4ff,stroke:#4a6fa5,color:#1b3559;
    class GA,GB gate;
    class S0,S1,S2,S31,S32,S4 step;
```

노란 칸이 **사람이 확정하는 지점(HITL)** 입니다. 다시 돌려보라는 게 아니라 파이프라인이
그 자리에서 멈춰 사람을 기다립니다. AI가 낸 값은 초안이고, 문서에 남는 값은 사람이 누른
값입니다. 가중치도 사람 값과 비평 값을 `α = 0.3`으로 섞습니다 — 사람 쪽이 0.7입니다.

값마다 누가 정했는지 함께 남깁니다 (`radius_source` · `w_human_source` · `direction_source`).

> 좌표계는 계산 EPSG:5186(미터), 저장 EPSG:4326. 거리를 위경도로 재면 값이 틀립니다.

---

## 후보를 좁히는 방식

```
지적도 필지  44,459
   → 후보 필지  42,216      지목 판정
   → 후보점     66,915      spacing 20m 격자
   → 생존 후보  56,967      배제 union 1.1107 km² 차감
   → Top-N          20      MCLP
```

핵심은 20이 아니라 56,967입니다. 탈락한 후보마다 어느 배제 레이어에 걸렸는지가 남아서
"왜 저기는 아닌가"에 답할 수 있습니다.

**점수 상위 N개를 뽑지 않는 이유**는 점수 높은 곳끼리 서로 붙어 있기 때문입니다. 그냥
뽑으면 한 동네에 20개를 놓게 됩니다. MCLP는 수요점과 후보점을 분리해 덮는 범위를
최대화합니다.

| | 점수 상위 N개 | MCLP |
|---|---|---|
| 법정동 분산 | 6개 | **14개** |
| 최근접 중앙값 | 110m | **539m** |

> 그래서 `순위`는 점수 내림차순이 아닙니다. 흡연 실측에서 4위 0.7793 > 1위 0.7703.
> `ORDER BY score DESC`로 뽑으면 다른 점이 나옵니다.

---

## 공청회 시뮬레이션

반대를 줄이는 게 아니라 **반대의 내용을 미리 아는** 것입니다. 엔진이 둘이고 합치지
않았습니다.

| | A · 대립 토론 | B · 다인 토론 |
|---|---|---|
| 경로 | `POST /hearing` | `POST /dynamic-hearing` |
| 코드 | `app/core/sim_ai/` | `app/core/stakeholder_mode/` |
| 구성 | 찬성 · 반대 · 행정 + 평가자 + 보고 | 페르소나 8명 추천 → N명 선택 |
| 보는 것 | 갈등의 축 | 이해관계의 지도 |

두 엔진은 `app/services/candidate_context.py`로 **같은 근거**(후보점 좌표 · 감리 근거 ·
조례 조문 · 주변 POI)를 받습니다. 근거가 갈리면 비교가 불가능하기 때문입니다.

> 근거는 `result_json.basis`에 본문 그대로 박아둡니다. 참조(id)만 남기면 재적재 때
> 결론은 남고 근거만 바뀝니다.

---

## 실행 모드

| 모드 | 뜻 | LLM |
|---|---|---|
| `fixture` | 고정 기준선 재생 | 0회 |
| `hitl` | 프리셋 + 사람이 게이트에서 확정 | 호출 |
| `full` | 업로드 데이터로 STEP0부터 전부 | 호출 |

**처음이라면 `fixture`.** 흡연 기준 약 95초에 화면 5까지 가고, LLM을 부르지 않아
비용이 0이며 값이 매번 같습니다.

---

## 실행 — 2줄

Docker Desktop만 켜져 있으면 됩니다. 백엔드는 전부 도커 안이라 로컬 파이썬이 필요 없습니다.

### 1. 데이터셋

```bash
cd BigProject_Back
tar -xf "AI 4조 데이터셋.zip"      # 또는 탐색기에서 "여기에 압축 풀기"
```

ZIP 최상위가 `datasets/`라 폴더를 따로 만들 필요가 없습니다.

> 제출본의 행정경계는 **서울·경기만** 들어 있습니다. 통계청 원본이 전국이라 3종이
> 304.7MB여서 시도코드 `11`·`31`로 행만 잘랐습니다. 좌표계와 컬럼은 원본 그대로이고
> 용산구·성동구는 그대로 있습니다. 서울·경기 밖을 돌리면 터지지 않고 **지표만 전부 0**이
> 되니 아래 확인 절차를 꼭 거치세요.

### 2. 환경변수

```bash
cp .env.example .env        # Windows: copy .env.example .env
```

이 파일이 없으면 서버가 기동하지 않습니다. 채울 값 5개:

| 키 | 값 |
|---|---|
| `POSTGRES_PASSWORD` | 임의의 긴 문자열 (`postgres` 같은 약한 값 금지) |
| `REDIS_PASSWORD` | 임의의 긴 문자열 |
| `DATABASE_URL` | `postgresql://postgres:<POSTGRES_PASSWORD>@127.0.0.1:5432/omnisite` |
| `REDIS_URL` | `redis://:<REDIS_PASSWORD>@127.0.0.1:6379/0` |
| `SECRET_KEY` | `python -c "import secrets; print(secrets.token_hex(32))"` |

선택 — `OPENAI_API_KEY`(감리·토론, `fixture`엔 불필요) · `VWORLD_KEY`(지오코딩) ·
`KAKAO_REST_API_KEY`(로드뷰) · `LAW_GO_KR_OC`(상위법 검색).

> `localhost` 대신 `127.0.0.1`을 쓰세요. `localhost`는 IPv6로 먼저 풀리는데 도커가
> IPv4에만 바인딩해서 요청 하나가 130초 걸린 적이 있습니다.

### 3. 기동

```bash
docker compose up -d --build
docker compose run --rm api python scripts/bootstrap_db.py --yes
```

첫 줄은 DB·Redis·API를 띄웁니다(첫 실행은 몇 분). 빈 DB면 `omnisite_seed.sql.gz`가 자동
복원됩니다. 둘째 줄은 시드 이후 추가된 테이블을 만듭니다 — **시드를 복원했어도 반드시
한 번 칩니다.**

→ <http://127.0.0.1:8000/docs>

```bash
docker compose logs -f api     # 로그
docker compose restart api     # API만 재시작
docker compose down            # 정지 (데이터는 볼륨에 남습니다)
```

---

## 확인 (3분)

```bash
# 참조 데이터가 다 있는가 → [] 가 나와야 정상
docker compose exec api python -c "from app.config import missing_reference_files; print(missing_reference_files(required_only=True))"

# 회귀 기준선과 값이 같은가 → 57/57 이 나와야 정상
docker compose exec api python app/tools/check_fixture.py 흡연
```

첫 명령에서 경계 SHP가 나오면 데이터 ZIP을 안 푼 것입니다. 둘째는 LLM을 부르지 않는 순수
대조라, 57/57이면 파이프라인 전체가 정상입니다. 대조기는 `app/tools/`에 26개 있습니다.

> in-process 대조기는 "배포됐다"를 증명하지 못합니다 — 자기 프로세스에 방금 import한
> 코드를 재기 때문입니다. 그래서 `mypage_runs` ↔ `mypage_runs_live`처럼 살아 있는 서버로
> 한 번 더 치는 짝을 뒀습니다.

---

## 실측

무인 구간 Σsec입니다. 사람이 게이트 앞에서 멈춘 시간은 포함하지 않습니다.

```
STEP                              sec
0    프로파일링                  13.18   ███
1    감리 판정 · 상위법 검색     224.69   ████████████████████████████  71.0%
2    정제                        29.08   ██████
3-1  후보 필지 생성              19.06   ████
3-2  가중치 산정                 12.14   ███
4-1  후보점 생성                  1.82   ▌
4-2  점수화 · 배제 적용          10.29   ██
4-3  위치 선정                    6.27   █
                            ─────────
Σ                              316.53
```

시간의 71%가 LLM·외부 검색 대기이고, 우리 코드는 78.66초(24.8%)입니다.

**도메인 이식성** — 흡연/용산은 입력 562MB·11개 데이터셋에 316.53초, 재활용/성동은
3.8MB·7개에 114.33초입니다. 입력 크기 148.7배 차이에 실행 2.77배 차이, **코드 수정은
0줄**입니다.

**감리가 잡은 것** — 정제 2,181,125행 → 63,838행(flag 633), 폐업 어린이집 173 → 82행,
조인 커버리지 붕괴 100% → 6.7% 발견, 행정코드 오통과 차단(마포 `11440` ↔ 용산 `11170`).
지자체 데이터는 터지지 않고 조용히 틀리기 때문에 감리가 맨 앞에 있습니다.

**안정성** — 평가 단위를 17배(2,486 → 42,216) 바꿔도 순위가 유지되고 최대 변동은
0.003입니다. 감리 판정 3회 재현은 171.20 / 170.23 / 170.68초(`temperature=0`).

---

## 오류

| 증상 | 원인 | 처치 |
|---|---|---|
| `cannot connect to the Docker daemon` | Docker Desktop 미실행 | 도커 켜기 |
| `RuntimeError: … .env.example 을 복사…` | `.env` 없음/키 누락 | 실행 2단계 |
| `relation "…" does not exist` | 부트스트랩 안 함 | 실행 3단계 둘째 줄 |
| 요청 하나가 130초 | `.env`에 `localhost` | `127.0.0.1`로 |
| 지표가 전부 0 | 경계 SHP 없음 또는 서울·경기 밖 | 실행 1단계 · 확인 |
| `UnicodeEncodeError` | Windows cp949 콘솔 | `set PYTHONIOENCODING=utf-8` |

---

## 기술 스택

FastAPI · SQLAlchemy 2.0(asyncpg) · PostgreSQL + PostGIS · Redis · GeoPandas / Shapely ·
LangChain + LangGraph · pgvector · playwright(PDF) · Docker Compose

---

## 열린 항목

산출물은 거짓말하지 않는다는 원칙에 따라, 미해결을 지우지 않고 적어둡니다. "1.0이니 다
됐다"로 읽히면 안 됩니다.

| 항목 | 상태 |
|---|---|
| B 엔진 최종 보고서가 프롬프트 예시문 반환 (10건 중 9건) | 미해결 |
| `exclusion_type` 오판 — 점 5건 중 3건이 실제로는 polygon | 미해결 |
| 운영 벡터 DB가 조례 청크 미반환 (`used_doc_ids: []`) | 미해결 |
| 프런트 `0.1.0` ↔ 백엔드 `1.0.0` | 갈려 있음 (통일하지 않음) |

---

<sub>KT AIVLE 9기 4조 — OmniSite</sub>
