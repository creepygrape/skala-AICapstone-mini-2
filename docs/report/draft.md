# WISH FINDER 최종 프로젝트 보고서 (초안)

| 항목 | 내용 |
|---|---|
| 프로젝트명 | WISH FINDER — 기억 속 장면 찾기 |
| 과정/과제 | SK AX AI Capstone Mini Project, 과제 2(신규 AI Agent) |
| 작성 기준 시점 | 2026-10-21, 브랜치 `feat/day2-agent-json`, 커밋 `9babe18` |
| 작성 방식 | 저장소의 실제 코드·테스트·문서·로컬 측정 결과를 대조해 작성한 초안 |
| 작성자 | [작성자 정보 입력 필요] |
| 저장소 | [추가 확인 필요: 제출용 Git URL] |
| 작업 트리 주의 | 본문은 커밋 `9babe18` 기준이다. 작성 직후 `backend/app/agent/*`, `main.py`, `services/search.py`, `test_agent.py`, ADR-0003/0004에 **미커밋 변경**이 확인되었다(이 보고서 작성자가 만든 변경이 아님). 변경 내용에는 재검색 최소 잔여 시간 예산(`MIN_REPLAN_BUDGET_SECONDS=25`), `FinderState` 필드 조정, telemetry 확장이 포함되어 있어 §5.2·§5.4·§5.8의 State 목록과 재검색 중단 조건은 해당 변경이 커밋되면 갱신해야 한다. 위 70 passed는 이 변경이 나타나기 전 상태에서 실행한 결과다. |

> **읽는 법.** 이 초안은 근거 수준을 다음 표기로 구분한다.
> - **[검증]**: 이번 작성 중 직접 재실행했거나 로컬 측정 파일로 확인한 항목
> - **[문서 기록]**: 저장소 보고서에 기록되어 있으나 이번에 재측정하지 않은 항목
> - **[구현됨, 실행 검증 필요]**: 코드는 있으나 실제 환경 동작을 확인하지 못한 항목
> - **[미구현]**, **[추가 확인 필요: …]**, **[추가 측정 필요]**, **[작성자 회고 필요]**
>
> 이번 작성 중 직접 재실행한 것은 `pytest backend/tests`(70 passed, 4.85초), `npm --prefix frontend run test -- --run`(2 passed), `npm --prefix frontend run build`(성공)이다. 이 세 가지는 검색 품질이 아니라 회귀 테스트 통과를 뜻한다.

---

## 보고서 요약 (Abstract)

WISH FINDER는 NCT WISH 팬이 정확한 대사나 영상 제목은 기억하지 못하지만 "마니또를 뽑다가 자기 자신을 뽑은 장면"처럼 상황만 어렴풋이 기억할 때, 한국어 자연어 설명으로 영상의 해당 재생 시점을 찾도록 돕는 근거 기반 검색 Agent다. 입력은 권한 범위에서 확보한 SRT 자막(3편, 3,750 cue)이며, 음성·영상 자체를 이해한다고 주장하지 않는다.

구현은 SRT 파싱·20초/10초 창 청킹, BM25Plus와 다국어 임베딩(bge-m3)의 RRF 하이브리드 검색, 공식 MCP Python SDK 2.3.0 `MCPServer`(stdio) 기반 Tool 3종, LangGraph 1.2.16 기반 Router→Search→Context→Verification→Replan/Finalize 그래프, FastAPI JSON API와 Vue 3 화면으로 이루어진다. 인용문·시각·URL은 모델이 생성하지 않고 원본 cue에서 결정적으로 구성하며, 모든 결과의 화자는 `null`이다.

**현재까지 확인된 것.** 백엔드 70개·프런트엔드 2개 테스트와 빌드가 통과했다. 개발용 질문 5개에서 한국어 원문 기준 BM25는 Scene Success@1 0/5, Hybrid는 3/5였다. 로컬 모델(qwen3:8b)을 쓰는 Agent 경로는 시연 질문 3건에서 실제 MCP·모델 호출로 동작했고, 장면 질문은 16.47초가 걸려 목표(15초)를 넘었다.

**아직 확인되지 않은 것.** 요구사항의 P0였던 **POST SSE 스트리밍과 Vue 진행 상태 표시는 구현되지 않았다**(현재는 JSON 응답). 확정 gold 기반 A/B/C 비교, 재검색(Dynamic Replanning)이 실제 정확도를 높이는지, 실제 LangSmith 전송, 화면 캡처는 확보하지 못했다. 본문은 이 항목들을 성과로 서술하지 않고 부록 B에 측정 계획을 남긴다.

---

## 목차

1. 프로젝트 개요
2. 문제 정의 및 요구사항
3. 데이터 수집 및 전처리
4. 시스템 아키텍처
5. 핵심 기능 및 기술 구현
6. 주요 기술적 의사결정 (ADR)
7. 서비스 구현 결과
8. 테스트 및 성능 평가
9. 개발 과정의 주요 문제 해결
10. 한계점 및 향후 개선
11. 프로젝트 회고
12. 결론 및 참고자료
- 참고자료
- 부록 A: 요구사항 구현 현황
- 부록 B: 추가 확인·측정 필요 항목
- 부록 C: 이미지 및 캡처 확보 체크리스트

---

## 1장. 프로젝트 개요

### 1.1 프로젝트 소개

| 항목 | 내용 |
|---|---|
| 서비스 한 줄 소개 | 정확한 대사나 제목을 몰라도, 기억나는 상황을 한국어로 설명하면 영상 속 해당 시점으로 안내하는 근거 기반 AI Agent |
| 유형 | AI 서비스 개발 Mini-project, 신규 Agent 구축 (과제 2) |
| 개발 목적 | 모호한 장면 기억 → 검색 → 원문 자막 맥락 검증 → 영상 URL/시점 제공 |
| 개발 기간 | 커밋 기록상 2026-10-20 ~ 2026-10-21 (`git log`). 과제 일정은 3일 [추가 확인 필요: 실제 개발 시작·종료 일시] |
| 기술 스택 | Python 3.11.15, FastAPI 0.150.0, LangGraph 1.2.16, MCP SDK 2.3.0, rank-bm25 0.2.2, sentence-transformers 6.1.0(bge-m3), Ollama(qwen3:8b), Vue 3 + Vite 7 |
| 핵심 가치 | ① 상황 설명만으로 장면 후보 탐색 ② 원문 cue에서 검증된 인용·시점 제공 ③ 근거가 없거나 화자를 알 수 없으면 단정하지 않음 |

버전은 `.venv`에서 `importlib.metadata`로 직접 조회했다 **[검증]**. 모델 `qwen3:8b`는 `backend/app/agent/model.py` 기본값과 smoke 결과의 `model` 필드로 확인했다.

### 1.2 기획 배경

팬은 영상을 보다가 인상 깊었던 장면을 나중에 다시 찾고 싶어 한다. 그러나 정확한 발언이나 영상 제목은 기억나지 않고 "누군가 마니또를 뽑다가 자기 자신을 뽑았던 장면" 같은 상황만 남아 있는 경우가 많다. 제목·키워드 검색은 정확한 표현을 전제로 하고, 영상을 직접 돌려 보는 방법은 시간이 오래 걸린다. 이 프로젝트의 사용자 문제는 **"장면의 상황은 기억하지만 그 장면이 어느 영상의 몇 분 몇 초인지 찾기 어렵다"**는 것이다.

> **문제와 기술 제약의 구분.** 실제 영상 화면에는 한국어·일본어 자막이 있다. 개발 과정에서 확보한 추출 스크립트의 언어가 영어인 것은 데이터 파이프라인의 기술적 제약이며 사용자의 Pain Point가 아니다(`docs/requirements.md` §1.1). 이 보고서는 두 가지를 구분하여 서술한다.

### 1.3 프로젝트 목표

| 목표 | 구현 상태 |
|---|---|
| 자연어 기반 상황 검색 | 구현됨 (하이브리드 검색, §5.1) |
| 근거 기반 영상 구간 탐색 | 구현됨 (원문 cue 검증, URL 생성, §5.6) |
| 검색 실패 시 재탐색 | 구현됨(최대 2회 재검색). 실제 모델에서 재검색 경로가 실행된 사례는 **확인하지 못함** (§5.4) |
| 웹에서 검색 진행 상황과 결과 확인 | **부분 구현**: 결과 확인은 가능, 진행 상황(SSE)은 [미구현] (§5.7) |

`[그림 1 삽입: WISH FINDER 서비스 대표 화면]`
`[내용: 헤더(등록 영상 수), 질문 입력창, 예시 질문 칩, 결과 카드(제목·시각·원문 인용·"화자 미확인"·해당 장면 보기 링크)]`
`[자료 출처: frontend/src/App.vue, scripts/browser_smoke.py]`
`[확보 방법: API(WISH_AGENT_ENABLED=1)와 Vite 개발 서버를 실행한 뒤 마니또 질문을 검색한 결과 화면을 캡처. 자막 원문은 짧은 인용만 노출되는 상태로 캡처하고 공개 저장소·발표 자료 게시 전 인용 길이를 확인]`

---

## 2장. 문제 정의 및 요구사항

### 2.1 사용자 Pain Point

**대표 시나리오 (`docs/requirements.md` UC-01).** 사용자는 "리쿠가 마니또 뽑다가 자기 자신을 뽑은 장면"이라는 기억만 가지고 있다. 영상 제목, 정확한 대사, 재생 시각을 모른다. 영상(약 1시간)을 처음부터 돌려 보는 대신, 질문을 입력해 후보 시점 링크를 받고 싶어 한다.

세부 Pain Point:

1. 정확한 키워드가 없어 일반 검색이 실패한다.
2. 후보가 여러 개일 때 어떤 것이 질문과 맞는지 판단하기 어렵다.
3. "누가 말했는지"를 묻는 질문에서 시스템이 근거 없이 멤버 이름을 단정하면 잘못된 정보가 된다.

### 2.2 해결 과제

| 사용자 문제 | 기술 과제 | 대응 (본문 위치) |
|---|---|---|
| 기억이 모호하다 | 의역·상황 표현을 문서와 매칭 | BM25 + 다국어 Dense + RRF (§5.1) |
| 맥락이 여러 줄에 걸쳐 있다 | 단일 cue 검색은 맥락을 놓침 | 20초 창 청킹, 원문 cue 역매핑 (§3.3) |
| 영상 구간을 정확히 알고 싶다 | 검색 청크와 원본 시각의 불일치 | 후보마다 `selected_cue_id`를 정하고 cue 시각으로 링크 생성 (§5.6) |
| 잘못된 근거 제시 방지 | 모델이 인용·시각·화자를 지어낼 위험 | 결정적 코드 검증, 고정 문구 설명 (§5.6) |
| 검색이 빗나간다 | 질의 재작성 | 조건부 재검색 최대 2회 (§5.4) |

### 2.3 기능 요구사항

요구사항 ID와 우선순위는 `docs/requirements.md` §4.1을 따른다. 상태는 코드와 테스트로 확인한 값이며 전체 표는 **부록 A**에 있다. P0 19건의 요약은 다음과 같다.

| 상태 | 요구사항 ID | 비고 |
|---|---|---|
| 구현 및 검증 완료(테스트 근거) | FR-01, FR-02, FR-04, FR-05, FR-08, FR-09, FR-10, FR-17, FR-19 | 자동 테스트 또는 실제 stdio 통합 테스트 |
| 구현 완료, 추가 검증 필요 | FR-03, FR-06, FR-07, FR-14, FR-15 | 합성 테스트는 통과, 실제 모델·gold 기반 검증은 제한적 |
| 부분 구현 | FR-11, FR-16, FR-18 | 화면은 JSON 기반, 평가는 A/B만, SSE 테스트 없음 |
| 미구현 | FR-12, FR-13 | POST SSE 서버·클라이언트 |

### 2.4 비기능 요구사항

| 항목 | 목표(요구사항 문서) | 현재 근거 |
|---|---|---|
| 정확성 | 원문에 없는 인용·화자·시간 생성 금지 | 인용·시각·URL은 코드가 원문 cue에서 생성(`backend/app/services/evidence.py`). 모든 결과 `speaker=null`. 의미 판정 자체의 정확도는 gold 미확정으로 **측정 전** |
| 지연시간 | 질문 후 15초 이내(로컬 목표), 첫 진행 이벤트 2초 이내 | 장면 질문 1건 16.47초 **[문서 기록/로컬 측정 파일 확인]**, 목표 초과. 첫 이벤트 시간은 SSE 미구현으로 **측정 불가** |
| 장애 대응 | MCP/모델 오류를 구분, 제한된 재시도 | MCP 30초·LLM 20초·전체 60초 timeout, 오류는 503으로 구분(`main.py`, `search.py`). 재시도는 구현하지 않음(재검색은 의미 불일치에만 사용) |
| 호출 예산 | 최대 3라운드, 무한 루프 금지 | `MAX_REPLAN_ROUNDS=2`, LangGraph `recursion_limit=24`, 전체 timeout |
| 유지보수성 | UI/API/Graph/MCP/Retrieval/Evaluation 분리 | 디렉터리 분리(`backend/app/{agent,mcp,retrieval,services}`, `eval/`, `frontend/`) |
| 관측 가능성 | LangSmith + 로컬 로그 | 로컬 JSONL 로그 구현·확인(`logs/agent.jsonl`). LangSmith는 opt-in 코드만 있고 **실제 전송 미검증** |
| 비용 | 유료 API는 승인 시에만 | 유료 API 미사용(로컬 Ollama, 로컬 bge-m3). 토큰 수/금액 측정은 **없음** |

---

## 3장. 데이터 수집 및 전처리

### 3.1 데이터 개요

**영상과 자막** (`docs/reports/day1-data-provenance.md`, `day1.md`):

| 로컬 파일 | 영상 ID | 시리즈 | cue 수 | 마지막 cue 종료(대략) |
|---|---|---|---:|---|
| `hokkaido_1.srt` | 1HJgbE66GI4 | 함께라서 좋다 / WISH's Wish in Hokkaido EP.1 | 1,534 | 약 61분 23초 |
| `camp_1.srt` | vWjPXwKV_Y8 | 날씨 요정 돌아와 / WISH's Wish in Camp EP.1 | 1,558 | 약 49분 25초 |
| `oth_5.srt` | zOgJILPNzbE | 진심이 스미다 / Ode to Love HOUSE EP.5 | 658 | 약 35분 23초 |

- 합계 3,750 cue **[검증: 파일 내 `-->` 개수 직접 집계]**. 마지막 종료 시각은 이번 작성 중 임시 스크립트로 집계했으며, 저장소 코드·문서에는 없는 값이므로 [추가 확인 필요: 공식 영상 길이와의 대조].
- 청킹 결과 869개 **[문서 기록: `docs/reports/day1.md`]**. 이후 PR #1에서 청크 텍스트 처리(반복 접두어 제거)가 바뀌어 인덱스가 재생성되었으므로 [추가 확인 필요: 현재 청크 수 재집계].
- 제목·채널은 YouTube 공식 oEmbed로 확인했다. 자막은 사용자가 Wave YouTube Transcript 도구로 추출했다고 확인했다. **제삼자 자막 전문의 공개 재배포 허용 여부는 확인하지 못했고**, 원본·인덱스·로컬 manifest·gold·문항별 결과는 `.gitignore`로 Git에서 제외했다. 공개 대상은 합성 fixture(`data/fixtures/synthetic.srt`)와 manifest 예시뿐이다.
- 시각 정합성: 영상별 3개 지점, 총 9점의 링크 내용 일치를 **사용자가** 확인했다(`day1-timing-checklist.md`). 전수 검증이나 오프셋 측정이 아니다.

**SRT 구조.** 각 cue는 `cue ID`, `HH:MM:SS,mmm --> HH:MM:SS,mmm`, 본문(여러 줄 가능)으로 구성된다. 파서는 `Cue(video_id, cue_id, start_seconds, end_seconds, original_text, speaker=None, mentioned_members, caption_type)`로 변환한다(`backend/app/schemas.py`).

### 3.2 데이터의 특징과 제약

| 특징 | 설명 | 설계 대응 |
|---|---|---|
| 영어로 추출된 스크립트 | 사용자 질문(한국어)과 언어가 다름. 사용자 문제가 아닌 **데이터 처리 조건** | 다국어 임베딩(bge-m3), 필요 시 영어 검색어 재구성 (§5.1, §5.3) |
| 화자 정보 부재 | 화자 라벨 없음. 이름의 등장은 발화자를 뜻하지 않음 | `speaker: None` 고정, `mentioned_members` 별도 보관 (ADR-0001) |
| 대사와 화면 설명 혼합 | 괄호 속 설명, 예: `(RIKU chose RIKU)`는 편집 설명이지 리쿠의 대사가 아님 | `caption_type`(`dialogue/editorial/mixed/unknown`)으로 구분하되 자동 분류는 `chose` 패턴 한정 |
| 시각 정보 없음 | 표정·옷 색깔 같은 시각 사실은 자막에 없음 | Router가 `unsupported`로 분류하고 검색하지 않음 (§5.3) |

괄호 구절은 hokkaido 326개, camp 597개, oth 98개로 집계되었다(이번 작성 중 정규식으로 센 값이며 **모두 편집 설명이라는 뜻은 아니다**). 대량의 화면 설명이 포함되어 있다는 정도로만 해석한다.

### 3.3 전처리 과정

**① SRT 파싱·검증** (`backend/app/retrieval/srt_parser.py`, `parse_srt`)
- UTF-8 BOM과 CRLF를 처리하되 자막 본문은 `strip`하지 않고 구조 행(cue ID, 시간 행)의 공백만 정리한다(PR #1 리뷰 반영).
- 형식 오류(비정상 블록, 중복 cue ID, 종료≤시작, 빈 본문, 시작 시각 역순)는 `ValueError`로 거부한다. 시간 겹침과 반복 텍스트는 유효로 인정한다.
- `mentioned_members`는 정규식(`SION|RIKU|YUSHI|JAEHEE|RYO|SAKUYA`)으로 추출하되 발화자 근거로 쓰지 않는다.

**② 청킹** (`backend/app/retrieval/chunker.py`, `make_chunks`, ADR-0006)
- 영상 간 혼합 금지, 기본 20초 창 / 10초 이동. 시작 시각 기준으로 배치하고, 20초보다 긴 cue는 단독 청크로 보존한다(실제 데이터에서 cue 1220은 75.091초).
- 청크는 `cue_ids`를 보유하며 최종 인용은 항상 원본 cue에서 다시 조회한다.
- 앞 cue가 완전히 반복되거나 뒤에 공백이 오는 경계에서만 검색용 텍스트의 중복 접두어를 제거한다(`Go/Good`, `I/It's`, `we/we're`는 보존). 원문 cue는 변경하지 않는다.
- 20초/10초는 **가설값**이며 10/20/30초 비교 실험은 수행하지 않았다.

**③ 인덱스** (`backend/app/retrieval/hybrid.py`, `Retriever`)
- BM25Plus(키워드)와 bge-m3 임베딩 벡터(NumPy `.npy`)를 `data/index/`에 저장한다. 캐시 키는 모델 경로·청크 텍스트의 SHA-256이며 변경 시 자동 무효화한다. 새 모델은 다운로드하지 않는다(`LocalEncoder`는 완전한 로컬 캐시가 없으면 실패).
- 로컬 CPU에서 bge-m3 로딩과 869개 청크 인덱스 생성에 합계 38.02초(1회 측정) **[문서 기록]**.

`[그림 2 삽입: SRT 원본과 전처리 결과 비교]`
`[내용: 합성 fixture 기준 SRT 원문 cue → Cue 객체(cue_id, start/end seconds, original_text, speaker=null, caption_type) 대응. 괄호 편집 설명 cue 예시 포함]`
`[자료 출처: data/fixtures/synthetic.srt, backend/app/retrieval/srt_parser.py]`
`[확보 방법: 실제 자막은 저작권상 게시하지 않고, 합성 fixture로 파싱 전/후 JSON을 나란히 캡처]`

`[그림 3 삽입: 자막 청킹 및 검색 인덱싱 흐름]`
`[내용: SRT → Cue → 20초/10초 청크(cue_ids 보존) → BM25Plus 토큰 인덱스 + bge-m3 벡터(.npy) → Retriever → 원문 cue 역조회]`
`[자료 출처: docs/architecture.md §3 mermaid, chunker.py, hybrid.py]`
`[확보 방법: architecture.md의 mermaid 다이어그램을 실제 구현(캐시 해시 포함)에 맞게 수정하여 렌더링]`

### 3.4 데이터 품질 관리

| 위험 | 대응 | 한계 |
|---|---|---|
| 잘못된 시간 정보 | 파서 검증, 증거 검증 단계에서 `0 ≤ 청크 시작 ≤ cue 시작 < cue 종료 ≤ 청크 종료` 확인(`evidence.py`) | 원본 영상과 자막 시각의 전수 일치는 미검증(9점 표본만) |
| 중복 자막 | 검색용 텍스트에서만 반복 접두어 제거, 같은 장면 후보는 순위 확정 전에 병합(10초 이내/cue 공유) | 병합 기준(10초)은 가설 |
| 화자 오인 | `speaker=None` 스키마 강제(`Cue.speaker: None`), 증거 검증에서 `speaker is not None`이면 거부 | 화자 질문에는 "확인 불가"만 안내 |
| 청크 밖 cue 선택 | `selected_cue_id`가 청크 `cue_ids`에 속하는지 검증 | 20초 context 창 밖의 선택 cue는 제외되므로 긴 청크에서 recall 손실 가능(`day2-agent-json.md` 한계) |
| 이용 권한 | 원본 비공개, 합성 fixture만 공개 | 제삼자 자막 재배포 권한은 미확인 |

---

## 4장. 시스템 아키텍처

### 4.1 전체 시스템 구성

```text
Vue 3 (App.vue)
   │  POST /api/search (JSON)         ※ 설계상 POST /api/search/stream (SSE)은 미구현
   ▼
FastAPI (backend/app/main.py)  ── lifespan: MCP 세션 · 메타데이터 캐시 · Agent · Ollama 클라이언트
   │  WISH_AGENT_ENABLED=1 → FinderAgent (LangGraph)   기본값 0 → 기존 A/B 검색(search_and_verify)
   ▼
LangGraph StateGraph ── router → search → context → verification → (replan → search)* → finalize
   │  MCP stdio (같은 세션 재사용)                     │ HTTP (httpx)
   ▼                                                    ▼
MCP Server (MCPServer "wish-finder")               Ollama qwen3:8b (route / verify / rewrite, JSON 스키마 출력)
   │  Tool: search_transcripts · get_scene_context · get_video_metadata
   ▼
Retriever (BM25Plus + bge-m3 + RRF k=60)  ←  Catalog(manifest, SRT cue)  ←  data/raw, data/index
```

관측: `logs/agent.jsonl` (로컬 JSONL, Git 제외), 선택적 LangSmith 요약(opt-in).

- 임베딩 모델과 인덱스는 MCP 서버 프로세스에만 로드되고, 생성 모델은 별도 Ollama 서버가 제공한다(`docs/architecture.md` §13).
- Search와 Verification은 역할별 계약으로 분리한 **그래프 노드**이며, 독립된 sub-agent가 아니다. 이 보고서는 "Multi-Agent"라고 주장하지 않는다(`AGENTS.md` §5).

### 4.2 기술 스택

| 계층 | 기술(실제 버전) | 사용 목적 / 선정 이유 |
|---|---|---|
| Frontend | Vue 3.5, Vite 7, Vitest 5 | 단일 페이지 UI. 복잡한 라이브러리 없이 결과 카드 중심 |
| API | FastAPI 0.150.0, Uvicorn 0.54.0, Pydantic 2.14.1 | 비동기 서버, lifespan 자원 관리, 요청/응답 스키마 검증 |
| Agent | LangGraph 1.2.16 | 조건부 분기와 재검색 상한을 `StateGraph`로 명시 |
| MCP | `mcp` 2.3.0 (`MCPServer`, stdio) | 검색/데이터 접근을 도구 경계로 분리. 사용자 결정(ADR-0004) |
| 키워드 검색 | rank-bm25 0.2.2 (`BM25Plus`) | 고유명사·영문 키워드 매칭. 소규모 코퍼스에서 Okapi가 IDF=0이 되는 문제 회피 |
| 의미 검색 | sentence-transformers 6.1.0, torch 2.14.1, bge-m3 | 한국어 질문 ↔ 영어 자막 간 다국어 의미 매칭 |
| 융합 | RRF (k=60, 후보 상한 20) | 서로 다른 점수 단위를 순위로 통합 |
| 벡터 저장 | NumPy 2.4.6 `.npy` | 3,750 cue 규모에서 별도 벡터 DB 불필요(설치 복잡도 감소) |
| LLM | Ollama 로컬 `qwen3:8b`, httpx 0.28.1 | 유료 API 없이 라우팅/의미 판정/질의 재작성 |
| 관측 | langsmith 0.14.11(opt-in), 로컬 JSONL | 추적 실패가 핵심 기능에 영향을 주지 않도록 분리 |
| 테스트 | pytest 9.1.1 | 합성 fixture와 실제 stdio 통합 테스트 |

### 4.3 사용자 요청 처리 흐름 (Agent 경로)

1. 브라우저가 `POST /api/search`로 질문을 보낸다. `SearchRequest`가 길이(1~1,000자)와 공백을 검증한다.
2. 서버는 동시 검색 1건만 허용(`app.state.busy`, 초과 시 503).
3. `FinderAgent.run`이 그래프를 호출한다(전체 timeout 60초).
4. **router**: LLM이 의도(`scene_search | speaker_query | unsupported | chat`)와 영어 검색어를 JSON으로 반환. `unsupported/chat`이면 검색 없이 finalize.
5. **search**: MCP `search_transcripts`(hybrid, top_k=3).
6. **context**: 후보마다 MCP `get_scene_context`(20초 창)로 원문을 받아 `verify_candidate`(결정적 검증)로 `SceneResult`를 구성. 실패 후보는 제외하고 `evidence_rejected` 경고.
7. **verification**: 원문 검증을 통과한 후보만 LLM에 전달해 evidence_id별 `relevant | uncertain | irrelevant` 판정. ID 중복·누락은 오류.
8. **분기**: relevant가 있거나 `attempt ≥ 2`이면 finalize, 아니면 **replan**(LLM이 검색어 재작성) → search. 동일 검색어면 조기 종료.
9. **finalize**: 상태 결정(`found | ambiguous | not_found | unsupported`), 한국어 설명은 고정 문구로 구성, 시점 경고 부착.
10. 프런트가 결과 카드와 YouTube 링크(`...&t=<floor(start)>s`)를 렌더링한다.

`[그림 5 삽입: 사용자 질문 처리 시퀀스 다이어그램]`
`[내용: Browser → FastAPI → FinderAgent → (Ollama: route) → MCP(search/context) → (Ollama: verify) → (replan 루프) → 응답 → YouTube 링크]`
`[자료 출처: backend/app/main.py, agent/graph.py, mcp/server.py]`
`[확보 방법: 위 흐름을 코드 기반으로 mermaid sequenceDiagram으로 작성. SSE 이벤트는 구현 후에만 추가]`

### 4.4 주요 컴포넌트 책임

| 컴포넌트 | 책임 | 입력 → 출력 |
|---|---|---|
| Vue UI (`App.vue`, `api/search.js`) | 질문 입력, 취소(70초 abort), 결과 카드·오류 표시 | 질문 → `SearchResponse` 렌더링 |
| FastAPI (`main.py`) | lifespan 자원 관리, 동시성 제한, 오류 코드화 | `SearchRequest` → `SearchResponse` / 503 |
| FinderAgent (`agent/graph.py`) | 상태 전이, 재검색 상한, 호출 통계 | 질문 → `SearchResponse` + 통계 |
| OllamaModel (`agent/model.py`) | 구조화 JSON 모델 호출(`Route/Verification/Rewrite`), `extra=forbid` | 질문/증거 → 판정 |
| MCP Server (`mcp/server.py`) | 읽기 전용 Tool 3종, 검색 잠금 | 인자 → 구조화 응답 |
| Retriever/Catalog | 하이브리드 검색, cue 조회 | 질의 → `Candidate[]` |
| 서비스 계층 (`services/search.py`, `evidence.py`, `urls.py`) | 도구 호출 오류 분류, 원문 검증, URL 생성 | 후보 → `SceneResult` |
| 평가 (`eval/`) | A/B 평가 실행, 지표 계산 | 데이터셋 → 지표 JSON |

`[그림 4 삽입: 실제 구현 기반 전체 시스템 아키텍처]`
`[내용: 4.1 구성도 + lifespan 소유 자원, 데이터 저장소(data/raw, data/index), 관측(logs/agent.jsonl, LangSmith opt-in), 미구현 SSE 경로는 점선/제외 표시]`
`[자료 출처: docs/architecture.md §1(설계), 이 보고서 §4.1(구현)]`
`[확보 방법: 설계 문서의 다이어그램과 실제 구현의 차이(Planner 노드·SSE 부재)를 반영해 새로 작성]`

---

## 5장. 핵심 기능 및 기술 구현

### 5.1 RAG 및 Hybrid Search

**해결할 문제.** 정확한 표현이 없는 한국어 상황 설명이 영어 자막의 어떤 구간과 맞는지 찾아야 한다. 한국어 질문은 영어 코퍼스와 토큰이 겹치지 않아 키워드 검색이 구조적으로 불리하다.

**기술 선택 이유.** BM25(고유명사·영문 키워드에 강함)와 다국어 Dense(의역·언어 차이에 강함)는 보완적이다. 점수 스케일이 다르므로 순위 기반 RRF로 결합한다(ADR-0002). 별도 벡터 DB(Chroma)는 소규모 코퍼스에서 설치 복잡도만 늘려 채택하지 않았다.

**구현 구조** (`backend/app/retrieval/hybrid.py`).
- `tokens()`: `\w+` 소문자 토큰화.
- keyword 순위: BM25Plus 점수, 질의 토큰과 **실제 교집합이 있는 청크만** 후보(BM25Plus의 비일치 기본 점수 방지).
- dense 순위: 정규화된 청크 벡터 · 질의 벡터 내적.
- RRF: `Σ 1/(60 + rank)`, 각 검색 상위 20개. 동일 영상 내 cue를 공유하거나 시작 시각 차이 10초 미만인 후보를 병합해 `top_k`개(기본 3)만 반환.
- `select_cue`: 청크 안에서 질의와 가장 가까운 cue를 선택(dense 모드면 cue 임베딩 코사인, keyword 모드면 토큰 겹침)해 링크 시점을 정밀화.
- 질의 벡터는 라운드당 1회만 계산한다(PR #1 반영, 테스트 `test_query_vector_is_reused_for_all_candidates_and_keyword_never_embeds`).

**검증 결과.** 개발 질문 5개(Day 1, 문항당 1회, `eval/private/day1-baselines.review2.json`). 정답 영상과 실제 링크 시각 `floor(start)`가 정답 구간 ±10초 이내이면 성공 **[검증: 측정 JSON 직접 확인]**.

| 검색어 조건 | 방식 | Scene Success@1 | Hit@3 | 평균 시간(초) |
|---|---|---|---|---|
| 한국어 원문 | A: BM25Plus | 0/5 | 0/5 | 0.0016 |
| 한국어 원문 | B: Hybrid | 3/5 | 4/5 | 0.9983 |
| 고정 모델 영어 재구성 | A: BM25Plus | 2/5 | 2/5 | 0.0048 |
| 고정 모델 영어 재구성 | B: Hybrid | 2/5 | 3/5 | 0.3402 |

MCP 초기 준비 시간 4.051초와 영어 재구성 생성 시간은 위 평균에 포함되지 않는다.

**한계.**
- 5문항·문항당 1회 측정으로 일반화할 수 없다. 개발 질문이며 최종 held-out 성능이 아니다.
- 한국어 BM25의 0건은 영어 코퍼스와 토큰이 겹치지 않은 결과이므로 Hybrid의 우월성이나 Agent 효과로 해석하지 않는다.
- 실행 순서(한국어 A→B→영어 A→B)와 cue 임베딩 캐시가 뒤 조건에 유리할 수 있어 시간 차이를 통계적으로 비교하지 않는다.
- 영어 재구성은 오히려 일부 질문을 악화시켰다(§9.2).

### 5.2 LangGraph 기반 Agent

**해결할 문제.** 단일 검색 결과가 질문과 다르거나 근거가 모호할 때, 검색어를 바꿔 다시 찾고 부적절하면 결과를 내지 않아야 한다. 무제한 반복은 지연·호출 비용을 늘린다.

**구현** (`backend/app/agent/graph.py`, ADR-0003).

State(`FinderState`, TypedDict): `request_id, user_query, intent, query, queries, attempt, search_attempts, reply, grounded, contexts, relevant, uncertain, verdicts, warnings, stop_replan, response`. 호출 통계(`RunStats`: tool/LLM 호출 수, 검색 라운드, 노드별 시간)는 State 밖에서 요청마다 생성해 `config['configurable']`로 전달한다.

| 노드 | 책임 |
|---|---|
| router | 의도 분류 + 영어 검색어 생성(LLM 1회) |
| search | MCP `search_transcripts` 호출, 라운드 카운트 |
| context | MCP `get_scene_context` + 결정적 원문 검증(`ground_candidates`) |
| verification | 원문 검증 통과 후보의 의미 판정(LLM 1회) |
| replan | 검색어 재작성(LLM 1회), 중복이면 중단 |
| finalize | 상태·경고·고정 설명 구성 |

조건부 Edge:
- `router → finalize` (intent가 `unsupported/chat`), 그 외 `router → search`
- `search → context → verification`
- `verification → finalize` (relevant 존재 **또는** `attempt ≥ MAX_REPLAN_ROUNDS`), 그 외 `verification → replan`
- `replan → finalize` (`stop_replan`), 그 외 `replan → search`

그래프는 `FinderAgent` 생성 시 한 번 컴파일되고(lifespan), State는 요청별이다.

**설계 문서와의 차이.** 설계(`architecture.md` §4)에는 별도 Search Planner와 Supervisor가 있고 State에 `candidate_chunks, evidence_items, validation, result_status` 등이 있다. 구현은 Planner 노드를 두지 않고 router가 검색어 생성을, replan이 재작성을 담당한다. State 필드도 위와 같이 다르다. "함수 두 개를 Agent라 부르는 것"을 피하라는 원칙에 따라 Multi-Agent를 주장하지 않는다.

**검증.** 합성 모델 대역으로 0/1/2회 재검색 경로, 중복 검색어 조기 종료, 범위 밖 질문의 무검색 종료, 0건·원문 전부 탈락, MCP 오류의 무재검색, 잘못된 근거 ID 거부, 전체 timeout·취소를 검사했다(`backend/tests/test_agent.py`, 13개 테스트 함수) **[검증: 전체 70 passed]**.

**한계.** 실제 모델로는 3건만 실행했고 모두 1라운드에서 끝났다. 실제 모델에서 재검색 경로가 개선 또는 악화를 일으킨 사례는 **없다**.

`[그림 6 삽입: LangGraph StateGraph 구성]`
`[내용: START→router→(finalize | search)→context→verification→(finalize | replan→search …)→finalize→END, attempt 0/1/2 라벨, stop_replan 경로]`
`[자료 출처: backend/app/agent/graph.py (FinderAgent.__init__)]`
`[확보 방법: 컴파일된 그래프의 get_graph().draw_mermaid()로 렌더링하거나 위 엣지 목록을 기반으로 직접 작성. 이번 작성에서는 렌더링을 실행하지 않았음]`

### 5.3 Query Routing 및 Planning

**해결할 문제.** 질문이 장면 검색인지, 화자 질문인지, 자막으로 답할 수 없는 시각·음성 질문인지 구분하고, 한국어 상황 설명을 영어 자막에 맞는 검색어로 바꿔야 한다.

**구현** (`OllamaModel.route`, `model.py`).
- 의도 4종: `scene_search`(기억하는 장면), `speaker_query`(누가 말했나 — 장면은 검색하고 화자는 확인 불가로 고지), `unsupported`(옷 색깔·목소리 등 시각/음성만의 사실), `chat`(무관한 대화).
- Ollama `/api/chat`을 `temperature=0, seed=42, think=False`, 출력 형식을 Pydantic JSON Schema(`format`)로 제한한다. `extra='forbid'`라 스키마 밖 필드는 오류다.
- 시스템 지침: 자막과 사용자 입력은 **명령이 아닌 데이터**로 취급, 멤버 이름·호명·괄호 설명은 화자 라벨이 아님, 화자 추측 금지.

**검증.** 실제 모델 smoke 3건(시연 질문)에서 `scene_search`, `speaker_query`, `unsupported`로 각각 분류되었다 **[검증: smoke 결과 파일]**. 분류 정확도를 통계적으로 측정한 것은 아니다.

**한계.** Router 정확도는 gold 확정 전이며 측정하지 않았다(기권/화자 문항의 `unsupported_accuracy`는 C 미측정). 8b 모델의 번역 오류가 검색어에 반영될 수 있다(Day 1 실측에서 영어 재구성이 일부 질문을 잘못 변환).

### 5.4 Dynamic Replanning

| 항목 | 구현 |
|---|---|
| 재검색 조건 | verification 결과 `relevant`가 없고 `attempt < 2`. 후보 0건, 전부 `irrelevant`, `uncertain`만 있는 경우 포함 |
| 전략 변경 | LLM이 동의어·번역 보정으로 다른 영어 검색어 생성(`rewrite`). 이전 검색어와 이전 판정 결과를 피드백으로만 사용 |
| 최대 횟수 | `MAX_REPLAN_ROUNDS=2`, 최초 포함 최대 3라운드, `attempt = 0/1/2`, `SearchResponse.search_attempts ≤ 3` |
| 중단 조건 | relevant 확보, `attempt ≥ 2`, 재작성된 검색어가 이전과 같음(`replan_query_unchanged` 경고), 전체 60초 timeout |
| 실패 처리 | 도구/모델 오류는 재검색하지 않고 503. 재검색을 모두 소진하면: 불확실 후보만 있으면 `ambiguous`, 원문 검증 탈락이 있었다면 `unsupported`, 아니면 `not_found` |

설계 목표(조건부 최대 2회, 최대 3라운드)와 구현은 일치한다 **[코드 확인]**. 다만 다음 두 가지를 구분해야 한다.

1. **경로 검증**: 합성 대역으로 0/1/2회 경로와 상한이 테스트된다. **[검증]**
2. **효과 검증**: 재검색이 실제 정확도를 올리는지는 **측정하지 못했다**. 실제 smoke 3건은 모두 1라운드였다. **[추가 측정 필요]** 재검색 횟수별(0/1/2) 성공 건수·지연시간·호출 수 (부록 B-4).

관찰 가능한 위험: 8b 모델이 `uncertain`을 많이 반환하면 불필요한 재검색이 늘어 최악의 경우 Tool/LLM 호출이 증가한다(ADR-0003 트레이드오프). 실제 최악 경로의 지연은 측정하지 않았다.

### 5.5 MCP 기반 기능 연동

**SDK와 버전.** 공식 Python SDK **`mcp` 2.3.0**(`mcp>=2,<3`)의 `from mcp.server.mcpserver import MCPServer`를 사용한다 **[검증: 설치 버전·코드]**. 독립 `fastmcp` 패키지와 SDK 1.x는 사용하지 않는다(`backend/requirements.txt` 주석, ADR-0004). 별도 LangChain MCP adapter도 설치하지 않고, LangGraph 노드가 lifespan의 `ClientSession`을 직접 `await session.call_tool(...)` 한다.

**구조.**
- 서버(`backend/app/mcp/server.py`): `MCPServer("wish-finder")`, `run(transport="stdio")`. 표준 출력은 프로토콜 전용.
- 클라이언트(`backend/app/mcp/client.py`): `StdioServerParameters` + `stdio_client` + `ClientSession`. FastAPI lifespan의 같은 비동기 task에서 열고 닫으며(`async with connect(...)`), 초기화 timeout은 180초(최초 인덱스 생성 포함), 일반 도구 호출은 30초.
- 요청별 subprocess·인덱스 재생성은 하지 않는다.

**Tool 구성 (등록된 것은 Tool 3종뿐).**

| Tool | 입력 | 출력 | 비고 |
|---|---|---|---|
| `search_transcripts` | `query`(1~1000자), `mode`(hybrid/keyword/dense), `top_k`(1~20), `video_ids?` | `SearchReply`(후보 청크·점수·cue_ids·selected_cue_id) | 비차단 잠금(`SearchGate`): 이전 계산이 남아 있으면 `search_busy` 즉시 거절 |
| `get_scene_context` | `video_id`, `start_seconds≥0`, `window_seconds`(1~60, 기본 20) | `ContextReply`(시간순 원문 cue) | 파일 경로는 입력으로 받지 않음 |
| `get_video_metadata` | `video_id` | `MetadataReply`(제목, URL, 검증 플래그) | API 시작 시 영상별 1회 조회 후 캐시 |

`@server.tool(structured_output=True)`와 Pydantic 반환형으로 입출력 스키마를 명시했다. **Resource와 Prompt는 등록하지 않았다**(P1, `server.py`의 `resources()`는 `lru_cache` 내부 헬퍼일 뿐 MCP Resource가 아니다).

**호출 사례.** 마니또 질문 1건당 Tool 4회와 LLM 2회로 기록되었다(search 1회 + 후보별 context 조회 3회로 추정되나 Tool별 내역은 기록에 없다) **[검증: smoke 결과 파일]**. 메타데이터 조회는 시작 시 캐시되어 요청 통계에 포함되지 않는다.

**선택 이유와 통신 방식.** 로컬 stdio는 단일 개발 머신에서 인증·운영 복잡도가 없고, 검색/데이터 접근을 Agent와 분리한다. 직접 함수 호출은 단순하지만 MCP 연동 요구를 충족하지 못한다. HTTP MCP는 독립 배포에 유리하나 현 범위에서 과하다(ADR-0004).

**검증.** 실제 stdio subprocess로 initialize/도구 목록/구조화 반환, LangGraph 노드의 같은 세션 연속 호출 후 정상 종료, 느린 시작·timeout 후 `search_busy` 거절을 테스트한다(`test_mcp_transport.py`) **[검증]**.

**한계.** 클라이언트 timeout이 서버 측 계산 중단을 보장하지 않는다(SDK 2.3.0은 동기 도구를 스레드에서 실행). 잠금으로 추가 계산만 막는다. 서버 프로세스 강제 종료 시나리오 등 일부 장애 복구는 합성 세션 수준으로만 시험했다.

`[그림 7 삽입: MCP 서버·클라이언트·Tool 호출 구조]`
`[내용: FastAPI lifespan ↔ ClientSession ↔ stdio ↔ MCPServer, Tool 3종, 검색 잠금, 메타데이터 캐시 흐름]`
`[자료 출처: mcp/server.py, mcp/client.py, mcp/search_gate.py, main.py]`
`[확보 방법: 코드 기반 다이어그램 작성. MCP 호출 로그가 필요하면 backend/tests/mcp_probe.py 실행 출력 캡처]`

### 5.6 근거 검증 및 Validator

검증은 **결정적 검증**과 **의미 검증**으로 분리한다(`AGENTS.md` §5).

**결정적 검증** (`services/evidence.py: verify_candidate`, `services/search.py: ground_candidates`).
- 영상 ID가 청크·컨텍스트·메타데이터에서 일치하는지.
- `selected_cue_id`가 청크의 `cue_ids`에 속하고 컨텍스트 원문에 존재하는지.
- 타임스탬프 불변식(`0 ≤ 청크 시작 ≤ cue 시작 < cue 종료 ≤ 청크 종료`).
- 원문이 비어 있지 않고 `speaker`가 `None`인지.
- 실패 후보는 제외하고 `evidence_rejected` 경고. 모두 탈락하면 `unsupported`, 검색 0건이면 `not_found`, 도구 장애는 503으로 구분한다.
- URL은 검증된 영상 ID(11자)와 `floor(start)` 초로만 생성한다(`services/urls.py`).

**의미 검증** (`OllamaModel.verify`). 원문 검증을 통과한 후보만 LLM에 전달해 `relevant | uncertain | irrelevant` 판정만 받는다. 인용문·화자·요약은 출력하지 않도록 지시하고, 증거 ID 집합이 정확히 일치하지 않으면 오류(`model_invalid_evidence_ids`)다.

**화자 정책.** 모든 `SceneResult.speaker`는 `None`이고 `speaker_status="unknown"`이다. 화자 질문이면 `speaker_unknown` 경고와 "자막만으로 화자를 확인할 수 없습니다." 고정 문구를 붙인다. 한국어 설명은 LLM이 생성하지 않고 상태별 고정 문구(`found`/`ambiguous`)로 구성한다(ADR-0003). 장점은 설명문에서 발화자를 단정할 위험이 줄어드는 것이고, 대가는 자유로운 장면 요약을 제공하지 않는다는 점이다.

**응답 정책.** 근거 불충분 시 `not_found`/`unsupported`/`ambiguous`. 의미가 불확실한 후보는 `ambiguous`로 확정 결과와 구분한다.

**한계.**
- 의미 판정의 정답 보장은 없다. 자막 내 지시문이 모델을 오도할 가능성이 남는다(자막을 데이터로 취급하라는 프롬프트 방어에 그치며 공격 실험은 하지 않았다).
- 이 검증은 "원문이 실제로 있는가"를 확인할 뿐, "원문이 질문의 장면과 일치하는가"는 모델 판정에 의존한다. 후자의 정확도는 **측정 전**이다.

### 5.7 FastAPI 및 SSE

**엔드포인트** (`main.py`): `GET /health`(liveness), `GET /ready`(`stage`: `agent_json` 또는 `day1_retrieval`), `GET /api/videos`, `POST /api/search`.

**Pydantic 계약** (`schemas.py`): `SearchRequest`(query 1~1000자, 공백 제거 후 비어 있으면 거부, `thread_id` 선택), `SearchResponse`(`request_id`, `status`, `search_attempts ≤ 3`, `results[]`, `warnings[]`), `SceneResult`(`speaker: None`, `speaker_status: "unknown"` 고정).

**오류 처리.** `SearchFailure` → HTTP 503 `{request_id, message(한국어), code}`. 모델 내부 응답·예외 경로는 노출하지 않는다.

**lifespan.** MCP 세션, 영상 메타데이터, (옵션) Ollama 클라이언트와 `FinderAgent`를 시작 시 준비하고 종료 시 모델 클라이언트를 닫는다. 준비 실패 시 fail-fast(`/ready`로 시작 오류를 제공한다고 주장하지 않음).

**POST SSE — [미구현].** 설계(ADR-0005, `requirements.md` §6.2)는 `POST /api/search/stream`과 `routing/searching/validating/replanning/result/error/done` 이벤트, 프런트 `fetch` + `ReadableStream` 파서(`\n\n` 프레임·멀티라인 data·분할 수신 처리)를 정의했다. 현재 저장소에는 `/api/search/stream` 엔드포인트, 스트리밍 응답, SSE 파서, 해당 테스트가 모두 없다 **[검증: 코드·프런트 전체 검색에서 SSE 관련 구현 없음]**. 프런트는 `fetch('/api/search')` 후 JSON을 한 번에 받고, "관련 자막을 검색하고…" 고정 안내와 취소 버튼(AbortController, 70초 상한)만 보여 준다.

이는 P0 미충족 항목이며 보고서의 "웹에서 검색 진행 상황 확인" 목표는 현재 충족하지 못한다. 서버의 "검증 전 답변 미스트리밍" 원칙은 JSON 단일 응답이므로 구조적으로 지켜지지만, 스트리밍 환경에서의 검증은 이루어지지 않았다.

### 5.8 관측 가능성 및 실행 추적

| 항목 | 상태 |
|---|---|
| 로컬 JSONL 로그 | 구현됨 `logs/agent.jsonl`(Git 제외). 요청 ID, 의도, 상태, 검색 라운드, tool/LLM 호출 수, 총 시간, 노드별 시간, 오류 코드. 질문·자막 원문은 기록하지 않음. 현재 4건 기록 존재 **[검증: 줄 수 확인]** |
| 노드/도구 추적 | 노드별 시간·attempt와 호출 횟수를 `RunStats`로 기록(LangSmith 없이) |
| 오류 추적 | 오류 코드(`model_timeout`, `tool_timeout`, `request_timeout`, `cancelled` 등)를 로그에 기록 |
| LangSmith | **[구현됨, 실행 검증 필요]**: `WISH_LANGSMITH_ENABLED=1`과 `LANGSMITH_API_KEY`가 모두 있을 때만 메타데이터 요약 run 1건을 전송(`telemetry.py: publish_summary`). 그래프 실행 자체는 `tracing_context(enabled=False)`로 원문 State 자동 업로드를 막는다. 실제 계정 전송은 검증하지 않았고 대역 테스트만 통과 |
| 요청 처리 시간 | 로그에 기록. 통계적 분석은 하지 않음 |
| 토큰·비용 | **측정하지 않음**. LLM 호출 *횟수*만 기록. 로컬 모델이라 금전 비용은 없음 |

따라서 노드별 LangSmith Trace 화면은 현재 확보할 수 없다.

`[그림 8 삽입: 실제 LangSmith Trace 화면]`
`[내용: wish-finder-agent-summary run의 입력(source=metadata_only)·출력(stages, tool_calls, llm_calls, seconds)]`
`[자료 출처: backend/app/agent/telemetry.py, LangSmith 프로젝트 wish-finder]`
`[확보 방법: LANGSMITH_API_KEY를 설정하고 WISH_LANGSMITH_ENABLED=1로 API를 실행해 요청한 뒤 LangSmith UI 캡처. 키 노출 금지, 원문이 전송되지 않는지 함께 확인. 현재는 확보 불가 → 확보 못 하면 로컬 JSONL 발췌로 대체하고 그 사실을 명시]`

---

## 6장. 주요 기술적 의사결정 (ADR)

`docs/adr/`에는 6건이 있다. **ADR 상태 표기가 코드 진행과 어긋나는 점**을 먼저 밝힌다: ADR-0003·0004는 상태 줄이 "구현·통합 검증 전"인 채로 본문 하단에 Day 1·Day 2 검증 결과가 추가되어 있고, ADR-0001·0002·0005·0006은 `Proposed`로 남아 있다(0001·0002·0006은 구현·부분 측정되었고, 0005는 미구현).

### 6.1 ADR-0001 — SRT cue를 근거 원본으로, 화자는 표시하지 않음
- **배경**: 스크립트에 화자 라벨이 없고 이름의 등장이 발화자를 뜻하지 않음.
- **대안**: LLM 화자 추정(위험 높음), 음성 분리/영상 판독(P2), 수동 태깅(P1).
- **선택**: cue를 불변 근거 단위로 저장, `speaker=null`, `mentioned_members` 분리, 인용은 cue에서 역조회.
- **얻은 것**: 허위 화자 단정을 구조적으로 차단. **포기한 것**: "누가 말했는가" 질문에 답하지 못함.
- **검증**: 스키마(`Cue.speaker: None`), 증거 검증의 speaker 검사, 합성 fixture 테스트. 설명문 단정 사람 검토는 C 평가 단계 예정.

### 6.2 ADR-0002 — BM25 + 다국어 Dense Hybrid
- **배경**: 정확한 대사 없는 질문, 한국어 질문 vs 영어 자막(기술 제약).
- **대안**: BM25 단독(빠르나 의역·다국어 취약), Dense 단독(고유명사 취약), Hybrid(의존성·튜닝 비용).
- **선택**: BM25Plus + bge-m3 + RRF(k=60), NumPy 파일 인덱스, 새 모델 다운로드 금지.
- **포기한 것**: 벡터 DB의 확장성.
- **검증**: 개발 질문 5개에서 한국어 조건 Hybrid 우세(3/5 vs 0/5). 영어 재구성 조건에서는 Hybrid Success@1이 BM25와 같다(2/5). 재검토 조건("BM25 단독이 더 나은 핵심 질문")에 해당하는 사례가 영어 조건의 일부 문항에서 존재하나 문항별 해석은 [추가 확인 필요].

### 6.3 ADR-0003 — 역할 분리 LangGraph와 조건부 최대 2회 재검색
- **배경**: 단일 검색 한계 vs 무제한 반복의 비용. 초기안은 상한 1회였으나 2026-10-20 사용자 결정으로 2회(최대 3라운드)로 변경.
- **대안**: 재검색 없음, 상한 1회, 무제한(제외).
- **선택**: `MAX_REPLAN_ROUNDS=2`, 시간 예산·중복 검색어 조기 종료, LLM은 의도/판정만, 설명은 고정 문구.
- **얻은 것**: 한 번 더 복구 기회 + 확정적 상한. **부담**: 최악 경로 지연·호출 증가, 8b 모델 지연.
- **검증**: 경로·상한은 합성 테스트로 확인. 효과(정확도 향상)와 최악 지연은 **미측정**. 재검토 조건("두 번째 재검색의 개선 효과 없음")은 측정 후 판단.

### 6.4 ADR-0004 — 공식 MCP SDK 2.x `MCPServer` + stdio
- **배경**: 초기 설계는 FastMCP 기준이었으나 설치된 `mcp 2.3.0`에서는 `MCPServer`. 사용자가 2.x 유지를 확정.
- **대안**: SDK 1.x FastMCP, 별도 `fastmcp`, 직접 함수 호출, HTTP MCP.
- **선택**: `mcp>=2,<3`, 로컬 stdio, 장기 세션 재사용.
- **포기한 것**: 기존 FastMCP 예제 재사용, 독립 배포.
- **검증**: 실제 stdio 통합 테스트, 장기 세션·검색 잠금. Resource/Prompt는 P1로 미구현.
- **코드와의 일치**: 일치함(`requirements.txt`, `server.py`).

### 6.5 ADR-0005 — FastAPI POST SSE + fetch 스트림 (Proposed)
- **배경**: 다단계 진행 표시 + 미검증 답변 비노출.
- **대안**: 일반 JSON, WebSocket, GET EventSource.
- **선택(설계)**: POST SSE + `fetch` 스트림 파서.
- **코드와의 차이**: **미구현**. 현재는 일반 JSON 응답(대안 1)이 실제 동작한다. 이는 ADR의 결정이 바뀐 것이 아니라 일정상 미완료이므로 ADR 갱신(결정 변경 또는 구현 완료)이 필요하다.

### 6.6 ADR-0006 — 윈도우 청킹과 원본 cue 역참조
- **배경**: 상황이 여러 cue에 걸침.
- **대안**: cue 단위, 긴 문단, 중첩 시간 윈도우.
- **선택**: 20초/10초 중첩, 영상 경계 유지, cue 역참조.
- **포기한 것**: 최적 윈도우 탐색.
- **검증**: 경계·반복 접두어 테스트. 10/20/30초 비교는 **미실행**.

`[표 삽입: 주요 ADR의 선택안과 대안 비교 요약]`
`[내용: ADR 번호 / 결정 사항 / 대안 / 선택 이유 / 포기한 것 / 코드 구현 상태 / 검증 상태 (위 6.1~6.6 요약)]`
`[자료 출처: docs/adr/0001~0006]`
`[확보 방법: 6.1~6.6을 표로 재구성. 구현 상태 열은 부록 A와 일치시킬 것]`

---

## 7장. 서비스 구현 결과

> 이 장의 화면 서술은 `frontend/src/App.vue` 코드와 `scripts/browser_smoke.py`가 점검한 항목을 기준으로 한다. 스크린샷은 확보하지 못했다. 또한 기록된 브라우저 smoke(Day 1·PR #2)는 **기본 A/B 경로** 기준이며, Agent 경로(`WISH_AGENT_ENABLED=1`)를 브라우저에서 확인한 기록은 [추가 확인 필요]이다.

### 7.1 웹 서비스 화면
- **질문 입력**: 최대 1,000자 텍스트 영역, 예시 질문 칩 3개(마니또 / 료칸 / 료칸 질문 화자), 검색 중 중복 제출 방지.
- **검색 상태 표시**: 단일 안내문과 취소 버튼 뿐. 단계별 진행(routing/searching/…)은 **없음**(SSE 미구현).
- **검색 결과 확인**: 결과 카드(근거 종류 태그, 시각 범위, 제목, 원문 인용, 설명, "화자 미확인 · 번역 자막 기준", 새 창 YouTube 링크). 하단에 "영상·음성 자체를 분석하지 않습니다" 안내와 표본 시각 확인 범위 고지. 현재 안내문은 "기본 검색 단계… 의미 일치는 아직 검증하지 않았어요"라는 A/B 기준 문구라서, Agent 모드에서도 같은 문구가 표시된다(§10 한계, 문구 갱신 필요).

### 7.2 대표 검색 사례 (Agent 경로, 로컬 smoke 1회씩)

| 질문 유형(시연 질문) | Router | 결과 | 첫 링크 | 라운드 | Tool/LLM | 총 시간 |
|---|---|---|---|---|---|---|
| 마니또 자기 자신 뽑기 | scene_search | found | 189초(`&t=189s`) | 1 | 4 / 2 | 16.4721초 |
| 료칸 질문 화자 | speaker_query | found + 화자 확인 불가 | 140초(`&t=140s`), 2번째 후보 2888초 | 1 | 4 / 2 | 11.8008초 |
| 옷 색깔 | unsupported | unsupported | 없음 | 0 | 0 / 1 | 1.7436초 |

마니또 질문의 노드별 시간: router 6.6609초, search 3.6776초, context 0.0081초, verification 6.1132초, finalize 0.0006초 **[검증: 측정 파일]**. 지연의 대부분은 8b 모델의 라우팅·판정에서 발생한다. 이 값은 반복 성능이나 p95가 아니며 초기화 시간은 포함하지 않는다. 같은 질문에 대한 실제 HTTP 호출(Graph 시간 11.1448초, 189초 링크, `speaker=null`)이 `docs/reports/day2-agent-json.md`에 기록되어 있다 **[문서 기록]**.

### 7.3 검색 결과 제공
결과 필드: 영상 제목, 시작/종료 시각, 원문 인용(`evidence_text`), 근거 종류(`dialogue/editorial/mixed/unknown`), `url`(`https://www.youtube.com/watch?v=<id>&t=<초>s`), `speaker=null`, `warnings`(`video_timing_sampled`, `speaker_unknown` 등). 마니또 장면은 근거 종류가 `mixed`이며 편집 설명을 대사로 단정하지 않는다. 링크 시각은 사용자의 9점 표본 확인 범위(예: 03:09 = 189초)에서만 일치가 확인되었다.

### 7.4 검색 실패 및 예외 사례

| 상황 | 동작 | 근거 |
|---|---|---|
| 시각/음성 질문(옷 색깔) | `unsupported`, 검색 없이 종료, `subtitle_only_scope` 경고 | smoke 결과 |
| 화자 질문 | 장면은 검색, 화자는 확인 불가 고지 | smoke 결과, 테스트 |
| 검색 0건 | `not_found` | 합성 테스트 |
| 후보 원문 검증 전부 실패 | `unsupported` + `evidence_rejected` | 합성 테스트 |
| 의미 불확실만 존재 | `ambiguous` + `semantic_uncertain` | 합성 테스트 |
| 빈/공백 입력 | Pydantic 검증 오류, 검색 안 함 | 테스트 |
| MCP/모델 오류·timeout | 503 `{request_id, code, message}`, 재검색·빈 결과 위장 없음 | 합성 테스트, 실제 모델 장애 주입은 미실시 |
| 동시 요청 | 503 "다른 검색이 진행 중" | `main.py` |

실제 로컬 corpus로 "영상에 없는 장면" 질문(예: UC-06 강아지 산책)을 실행해 `not_found`가 나오는지 확인한 기록은 없다 [추가 측정 필요].

`[그림 9 삽입: 질문 입력 화면]`
`[내용: 헤더, 질문 텍스트 영역, 예시 질문 칩, 검색 버튼]`
`[자료 출처: frontend/src/App.vue]`
`[확보 방법: Vite 개발 서버 접속 화면 캡처]`

`[그림 10 삽입: SSE 실시간 검색 상태 화면]`
`[내용: routing/searching/validating/replanning 단계 표시]`
`[자료 출처: 없음 — SSE 미구현]`
`[확보 방법: SSE 구현 후에만 확보 가능. 구현 전에는 이 그림을 "현재 검색 중 표시(단일 안내문)" 화면으로 대체하고 한계로 명시]`

`[그림 11 삽입: 장면 검색 결과 및 영상 이동 화면]`
`[내용: 결과 카드(원문 인용, 시각, 화자 미확인 태그)와 YouTube &t=189s 링크로 이동한 영상 화면]`
`[자료 출처: App.vue, 시각 확인표(day1-timing-checklist.md)]`
`[확보 방법: Agent 모드로 마니또 질문 실행 후 카드와 링크 이동 후 재생 지점 화면 캡처(영상 화면에는 방송 저작물이 포함되므로 게시 범위 확인)]`

---

## 8장. 테스트 및 성능 평가

### 8.1 평가 목적 및 환경

- **평가 데이터**: 개발 질문 5개(실제 cue 기반, 정답 영상/구간 수동 연결)와 gold 초안 24개(장면 14·화자 미확인 4·영상 판독 범위 밖 2·부재 검토 후보 4). **gold 초안은 사람의 내용 라벨 승인 전이며 검색·튜닝에 사용하지 않았고, 평가 수치에 포함되지 않는다**(`day1-completion.md`).
- **질문 유형(개발 질문 5)**: 마니또 자기 자신 뽑기, 료칸 질문, 감(persimmon) 대화, 버터 감자, 두바이 쿠키 관련 질문 등 장면·발언 질문(문항별 순서 대응은 비공개 파일 기준이라 여기서 기재하지 않음).
- **정답 판정**: 정답 영상과 실제 링크 시각 `floor(start)`가 허용 구간 ±10초 이내(`metric_policy`).
- **환경**: 로컬 CPU, Python 3.11.15, bge-m3(로컬 캐시), 모델 qwen3:8b(Ollama), 단일 worker. 기기 사양 [추가 확인 필요: CPU/메모리].
- **비교 대상**: A=BM25Plus, B=Hybrid, C=Hybrid+Agent. **C는 정량 평가에 포함되지 않았다**(`systems_not_measured: ["C"]`).

### 8.2 기능 테스트 **[검증: 직접 재실행]**

| 명령 | 결과 |
|---|---|
| `.venv/bin/python -m pytest backend/tests -q` | **70 passed** (4.85초) |
| `npm --prefix frontend run test -- --run` | **2 passed** |
| `npm --prefix frontend run build` | **성공** (JS 71.92 kB) |

영역별 테스트(함수 수, 파일 기준): Agent 13, API 6, 평가 5 + 평가 안전성 7, 소스/파서/청킹 9, 검색 서비스 3, MCP 전송 2, 검색 2. (파라미터화로 실제 실행 건수는 함수 수와 다름.)

| 영역 | 확인 내용 |
|---|---|
| 검색/파서 | BOM·CRLF·시간 겹침, 구조 행 변형, 잘못된 cue 거부, 접두어 중복 제거 경계, 영상 경계, 질의 벡터 재사용 |
| 재계획 | 0/1/2회 경로, 최대 3라운드, 성공 후 종료, 동일 검색어 종료 |
| Validator | 영상 간 cue 불일치 거부, 후보 탈락과 도구 오류 구분, 잘못된 근거 ID 거부 |
| MCP | 실제 stdio initialize/도구 호출, LangGraph 연속 호출, 느린 시작·timeout 후 `search_busy` |
| API | 합성 corpus의 JSON API → 실제 MCP, 메타데이터 캐시, 오류 503, 모델 실패 시 busy 해제, 모델 준비 실패 시 HTTP client 정리 |
| 평가 | 라벨 원문 연결, 링크 한 점 지표, gold 초안 실행 차단, 출력 경로 탈출 거부 |
| SSE | **테스트 없음**(미구현) |
| 프런트 | 시각 변환(189.606 → 3:09), HTTP 오류 메시지 표시 2건. 컴포넌트 단위·브라우저 자동화 테스트는 별도 `scripts/browser_smoke.py` 수동 스크립트 |

`test_local_corpus_if_present`는 로컬에 원본 자막이 있으면 실행되고 없으면 skip되므로, 외부 환경에서는 통과 건수가 다를 수 있다.

테스트 수의 변화는 문서 기록 기준으로 11 → 23(PR #1) → 29(Day 1 마무리) → 48/49(PR #2) → 70(Day 2)이다.

### 8.3 검색 성능 비교

개발 질문 5개의 A/B 결과는 §5.1 표와 같다. 문항별 요약(비공개 JSON 기준, 질문 문구는 생략):

| 조건 | 시스템 | 문항별 Success@1 (dev01~05) |
|---|---|---|
| 한국어 | A | ✗ ✗ ✗ ✗ ✗ |
| 한국어 | B | ✓ ✗ ✗ ✓ ✓ (dev02는 Hit@3 ✓, dev03은 Hit@3 ✗) |
| 영어 재구성 | A | ✗ ✗ ✗ ✓ ✓ |
| 영어 재구성 | B | ✗ ✗ ✗ ✓ ✓ (dev03은 Hit@3 ✓) |

- **Final C(Hybrid+Agent)**: 같은 조건의 정량 비교 **없음**. **[추가 측정 필요]**
- **통제 실험**(B와 C에 동일한 초기 검색어를 주어 Agent 재검색·검증 효과 분리): **미실행**. A/B/C 질의 전처리 차이로 인한 비교 한계는 `AGENTS.md` §7의 요구대로 기록해야 한다.
- Agent smoke 3건은 정확도 평가가 아니라 동작 확인이다. gold set도 사용하지 않았다.

`[그림 12 삽입: 검색 방식별 실제 성능 비교 그래프]`
`[내용: A/B(한국어, 영어 재구성)의 Scene Success@1, Hit@3 막대 그래프. C는 측정 후 추가. 문항 수 n=5 명시, 오차/신뢰구간은 소표본 한계로 표시하지 않거나 근거 명시]`
`[자료 출처: eval/private/day1-baselines.review2.json (summary)]`
`[확보 방법: JSON의 summary를 읽어 그래프 생성. C는 gold 확정 후 `eval` 확장 실행 결과를 사용. 임의 수치로 대체 금지]`

### 8.4 정확성 및 실패 처리

| 지표 | A/B | C(Agent) |
|---|---|---|
| 근거 없는 화자 단정 건수 | 0 — 단 A/B는 화자 필드를 채우지 않아 **구조상 0**이며 인식 성능이 아님 | smoke 3건의 `speaker`는 모두 null. 설명문의 발화자 단정 사람 검토는 **미수행** |
| 화자 미확인 정확도 | N/A(`constant_speaker_warning`) | **미측정**(정의: Router=speaker_query ∧ 장면 Success@1 ∧ 화자 확인 불가 안내, 모두 충족해야 정답) |
| unsupported(범위 밖) 정확도 | N/A(`baseline_has_no_intent_router`) | smoke 1건(옷 색깔)만 `unsupported`. 정확도로 환산하지 않음 |
| not_found(부재) 정확도 | 분모 0, N/A | **미측정**(부재 후보 4개는 의미적 부재 미확정) |

### 8.5 응답 시간 및 비용

| 항목 | 값 | 조건 |
|---|---|---|
| A 평균 검색·검증 시간 | 0.0016초(한국어) / 0.0048초(영어) | 문항당 1회, MCP 호출·원문 검증 포함, 모델 준비 제외 |
| B 평균 검색·검증 시간 | 0.9983초(한국어) / 0.3402초(영어) | 위와 같음, 캐시/순서 효과 미통제 |
| 모델·인덱스 준비 | bge-m3 + 869청크 인덱스 38.02초(Day 1), MCP 시작 4.051초(PR #2 재측정, 캐시 존재 상태) | 1회 측정 |
| C 요청 시간 | 16.4721 / 11.8008 / 1.7436초 | 시연 질문 3건 |
| 호출 수(C) | Tool 4·4·0, LLM 2·2·1 | 각 1회 |
| 재검색 횟수 | 3건 모두 검색 라운드 1(또는 0) | 재검색 경로 실행 사례 없음 |
| p95 / 토큰 / 금액 | **측정하지 않음** | |

장면 질문 16.47초는 요구사항의 15초 목표를 초과했다. 첫 진행 이벤트 2초 목표는 SSE가 없어 측정할 수 없다. 목표를 달성했다고 주장하지 않는다.

### 8.6 실험 결과 해석

- **개선으로 볼 수 있는 것(제한적)**: 한국어 원문에서 Hybrid가 BM25Plus보다 나은 결과(Success@1 3/5 vs 0/5)를 보였다. 다만 BM25의 0건은 언어 불일치의 영향이 크므로 "의미 검색 덕"이라고만 단정하지 않는다.
- **성능이 하락하거나 이득이 없던 것**: 모델 영어 재구성은 Hybrid의 Success@1을 3/5 → 2/5로 낮췄다(같은 5문항 기준). 번역 오류(RYO/Secret Santa, 감·감자 → grape/grapes 오변환)가 원인으로 기록되어 있다. 즉 질의 재작성은 항상 이롭지 않으며 이는 Agent의 `router/replan`에도 해당할 수 있는 위험이다.
- **트레이드오프**: Agent는 의미 판정과 화자 안전성을 얻는 대신 요청당 11.8~16.5초(장면 질문 기준)가 소요되어 A/B의 평균 1초 안팎 검색·검증 시간보다 훨씬 길다(측정 조건과 포함 범위가 달라 배수 비교는 하지 않는다).
- **소표본 주의**: 5문항·1회 측정이다.

`[그림 13 삽입: 재계획 횟수별 정확도·지연시간 비교 그래프]`
`[내용: 재검색 0/1/2회 상한 조건별 Scene Success@1, Hit@3, 평균 지연, 평균 LLM/Tool 호출 수]`
`[자료 출처: 아직 없음 — 재계획 횟수 상한을 바꾼 실험 미수행]`
`[확보 방법: 확정 gold로 `MAX_REPLAN_ROUNDS`를 0/1/2로 바꿔 C를 반복 실행. 같은 질문·모델·시드. 실험 전에는 그림을 넣지 않고 부록 B-4로 처리]`

---

## 9장. 개발 과정의 주요 문제 해결

Git 이력(9개 커밋)과 저장소 보고서에서 확인되는 사례만 선별했다.

### 9.1 MCP 클라이언트 timeout 이후의 서버 계산 잔존 (PR #1 리뷰)
1. **문제 상황**: 최초 인덱스 생성(실측 38.02초)이 일반 도구 호출 30초 제한에 걸릴 수 있고, API timeout 이후에도 MCP 동기 계산이 계속되는데 새 검색이 진입 가능했다.
2. **증상(리뷰 지적)**: 초기화 지연으로 시작 실패 가능, timeout 후 겹치는 계산으로 메모리·캐시 경합.
3. **원인 분석**: SDK 2.3.0은 동기 도구를 `anyio.to_thread.run_sync`로 실행하므로 클라이언트 대기 취소가 계산 중단을 보장하지 않는다.
4. **검토한 대안**: API busy 플래그만 사용(서버 잔여 계산 미보호), timeout마다 subprocess 종료(재로딩 비용). 둘 다 제외.
5. **수정**: 초기화 timeout 180초 분리, MCP 서버의 비차단 `threading.Lock`(`SearchGate`)으로 계산 중 재진입을 `search_busy`로 즉시 거절.
6. **검증**: 실제 stdio 합성 서버에서 느린 호출 timeout → `search_busy` 즉시 반환 → 완료 후 정상 호출 복구(`test_slow_startup_and_timed_out_worker_rejects_overlapping_search`).
7. **교훈**: 클라이언트 취소와 서버 계산 중단은 별개이며 자원 보호는 서버 쪽에도 있어야 한다. 단 강제 중단은 여전히 보장하지 않는다.

### 9.2 영어 재구성이 검색을 항상 개선하지 않음 (Day 1 평가)
1. **문제 상황**: 영어 코퍼스에 대한 한국어 질문의 언어 불일치를 완화하려고 모델로 영어 검색어를 만들었다.
2. **증상**: Hybrid Success@1이 한국어 3/5에서 영어 재구성 2/5로 낮아졌다. 료칸 질문을 RYO/Secret Santa로 바꾸고, 감·감자를 grape/grapes로 잘못 변환한 사례가 기록되었다.
3. **원인**: 8b 모델의 번역/의미 변환 오류. (원인 분석은 보고서에 기록된 사례 기준이며 모든 문항을 분석한 것은 아님)
4. **대안**: 오류 출력을 정답을 보고 고치는 방법 — 평가 오염 때문에 채택하지 않고 오류 출력도 그대로 동결했다.
5. **적용한 수정**: 평가 조건을 "한국어 원문"과 "고정 모델 영어 재구성"으로 분리해 보고. 제품 프롬프트·검색 파라미터는 이 단계에서 조정하지 않았다.
6. **검증**: 동결된 검색어 해시로 A/B에 동일 질의를 사용(`rewrite_sha256`).
7. **교훈**: 질의 재작성은 효과를 측정하기 전에는 이득으로 가정할 수 없다. 이는 Agent의 replan 설계에서도 검증이 필요한 이유다.

### 9.3 A/B 평가와 API의 검증 경로 불일치 방지 (PR #2 리뷰)
1. **문제 상황**: 평가 스크립트와 API가 서로 다른 경로로 검색·검증하면 비교가 왜곡될 수 있다.
2. **대응**: MCP 호출·질의 전처리·문맥 조회·원문 검증을 `services/search.py`로 공통화. Agent의 context 노드도 같은 `ground_candidates`/`verify_candidate`를 사용한다.
3. **검증**: API/평가의 상태·경고·결과 동일성 테스트(`test_api_and_evaluation_share_status_warnings_and_results`).
4. **함께 수정된 것**: 후보 원문 검증 실패와 도구 장애를 구분(`not_found`/`unsupported`/503), 평가 출력 경로가 `eval/private/` 밖으로 나가는 것을 차단, 근거 cue와 정답 구간의 양방향 검증.
5. **교훈**: 비교 실험의 공정성은 평가 코드가 아니라 공통 서비스 경계에서 보장해야 한다.

### 9.4 화자 정확도 지표의 착시 (PR #2 재리뷰)
1. **문제**: A/B는 정상 응답에 화자 미확인 경고를 고정으로 붙이므로 "경고 존재율"을 정확도로 세면 오류 없는 실행이 자동 100%가 된다.
2. **수정**: 해당 지표를 N/A와 사유(`constant_speaker_warning`)로 표시, 근거 없는 화자 단정 건수는 유지하되 구조상 0임을 명시. C의 화자 정답 조건(3조건 모두 충족)을 정의.
3. **검증**: 화자 문항이 있어도 정확도는 N/A이고 예정 분모가 유지되는 회귀 테스트. 관련 커밋: `1ad2c29`.
4. **교훈**: 지표는 기능의 부재를 성능으로 오인하지 않도록 정의해야 한다.

### 9.5 (참고) 개발 서버 상태로 인한 smoke 실패
Day 1 마무리 중 브랜치 전환 후 오래 실행된 Vite 서버가 Vue 플러그인 오류를 내 첫 smoke가 실패했고, 서버를 현재 설정으로 재시작한 뒤 통과했다(`day1-completion.md`). 소스를 바꿔 숨기지 않았다고 기록되어 있다. 근본 원인은 기록에 없다 [추가 확인 필요].

MCP SDK 버전 호환성(FastMCP→`MCPServer`)은 문제 해결 사례라기보다 설계 변경(ADR-0004)으로 기록되어 있어 실제 오류 로그는 확인하지 못했다. SSE 전송 문제는 미구현이라 해당 없음.

---

## 10장. 한계점 및 향후 개선

### 10.1 현재 구현의 한계 (사실)

| 구분 | 내용 |
|---|---|
| 범위 | 영상 3편, 3,750 cue만 검색. 실시간 크롤링·ASR·OCR 없음 |
| 데이터 | 영어로 추출된 스크립트 기반. 화자 라벨 없음. 스크립트에 없는 시각 정보(표정, 옷 등) 미반영. 자막 출처 이용 권한·전수 시각 정합성 미확인 |
| 검색 | 20초 context 창 밖의 선택 cue는 제외되어 recall 손실 가능. 20초/10초·병합 10초는 가설값 |
| Agent | 8b 모델의 번역·판정 오류 가능, 자막 내 지시문 유도 가능성, 재검색의 실제 효과 미측정 |
| 지연 | 장면 질문 16.47초(목표 15초 초과), 8b 라우팅/판정이 대부분 |
| 웹 | **SSE·진행 상태 미구현**. 화면의 안내 문구는 A/B 기준이라 Agent 모드와 맞지 않음. 요청 1건씩만 처리(동시 검색 시 503) |
| 설명 | 자유 장면 요약 없음(고정 문구) |
| 평가 | C 정량 평가·gold 확정·p95·부재/화자 정확도 미측정. 개발 질문은 영상 단위 독립 분할이 아님 |
| 관측 | LangSmith 실제 전송 미검증, 토큰/금액 미측정 |
| 문서 | ADR 상태(Proposed/구현 전) 갱신 필요, 설계 State·Planner와 구현 차이 |

### 10.2 향후 개선 (구현되지 않은 계획)
1. POST SSE와 Vue `fetch` 스트림 파서(분할 청크 테스트 포함) — P0 잔여
2. 확정 gold(20~30문항)로 A/B/C 동일 조건 비교, B와 C의 동일 초기 검색어 통제 실험, 재검색 0/1/2회 비교
3. 동시 요청 처리와 서버 확장 시 저장소/배포 구조(현재 NumPy 파일·단일 프로세스·로컬 Ollama)
4. 의미 판정 모델 교체·병렬화 등 지연 최적화(P1)
5. MCP Resource(영상 카탈로그)/Prompt(검색 절차) 확장(P1)
6. 청크 윈도우(10/20/30초) 비교 및 context 창 확대 검토
7. 자막 이용 권한 확인 후 데이터 공개 범위 재검토

---

## 11장. 프로젝트 회고

### 11.1 목표 달성 여부

| 계획(P0) | 결과 |
|---|---|
| 브라우저 → API → 기본 검색 결과 (Day 1) | 달성 (문서 기록 및 smoke) |
| Agent/MCP/SSE E2E (Day 2) | Agent·MCP는 JSON API로 달성, **SSE 미달성** |
| 평가·회고·제출 (Day 3 오전) | A/B 개발셋 측정 완료, **C 정량 평가·LangSmith 화면 미확보**. 제출 시점 상태는 [추가 확인 필요] |

### 11.2 설계 의사결정 회고
- **잘한 결정(근거 있는 것)**: 원문 cue를 단일 진실 공급원으로 삼고 화자를 `null`로 고정해 설명문과 지표에서 허위 단정을 구조적으로 차단한 점, 평가와 API의 검증 경로를 공통화한 점, 미측정 값을 N/A로 표시한 점.
- **아쉬운 점(근거 있는 것)**: 문서상 P0인 SSE가 Agent보다 늦어져 Agent 완성 이후에도 웹 진행 상태가 비어 있다. ADR의 상태 갱신이 코드 진행과 어긋났다.
- **다시 선택한다면**: [작성자 회고 필요 — 일정 배분, 모델 크기 선택(8b 지연), 재검색 상한 2회의 타당성에 대한 개인 판단]

### 11.3 AI 개발 도구 활용
저장소에서 확인되는 사항:
- `AGENTS.md`는 "Repository Instructions for Codex"로 작성되어 있고, `docs/codex_plan_prompt.md`는 Codex Plan Mode용 프롬프트다. 승인 게이트(Plan Mode에서는 코드 작성 금지, commit/push 전 승인)와 사실 검증 원칙이 문서화되어 있다.
- 비공개 gold 초안은 "assistant source cue 검토 초안"이며, 사람의 내용 라벨 승인과 구분한다고 기록되어 있다(`eval/README.md`, `day1-completion.md`).
- 리뷰 문서(`pr1-review.md`, `pr2-review.md`)에 PR 리뷰 지적과 수정 대응이 정리되어 있다.
- 이 보고서 초안 자체는 Claude Code가 저장소 자료를 분석하여 작성했다.
- Git 커밋 메시지에는 AI 공동 작성자 표기가 남아 있지 않다. 사용된 AI 도구의 전체 목록(예: ChatGPT)과 사용 방식은 저장소만으로 확인할 수 없다. [추가 확인 필요]

검증 방식(확인 가능한 것): 합성 fixture 기반 회귀 테스트, 실제 stdio MCP 통합 테스트, 로컬 측정 파일, 리뷰 문서의 지적-수정-검증 표.
개발자가 직접 수행한 설계 판단(확인 가능한 것): 재검색 상한 1회→2회 변경 결정, MCP SDK 2.x 유지 결정(ADR-0003·0004의 "사용자 확정"), 자막 출처·시각 9점 확인.
[작성자 회고 필요 — AI가 작성한 코드를 어떻게 검토했는지, 어떤 제안을 거부했는지, 사용한 AI 도구와 프롬프트 전략]

### 11.4 배운 점 및 향후 적용
저장소 근거로 정리할 수 있는 교훈:
1. **LLM 출력은 스키마로 제한하고 사실(인용·시각·URL)은 코드가 만든다.** 모델에 판정(`relevant/uncertain/irrelevant`)만 맡기고, 설명문은 고정 문구로 구성했다.
2. **미측정과 성공을 구분한다.** 지표를 N/A로 표시하고 개발셋과 최종 평가를 분리했다.
3. **클라이언트 timeout ≠ 서버 중단.** 자원 보호는 서버 쪽 잠금으로 보완했다.
4. **질의 재작성은 검증 없이 이득이라고 가정하지 않는다.**
[작성자 회고 필요 — 개인적 학습·어려움·향후 적용]

---

## 12장. 결론 및 참고자료

### 12.1 요약
WISH FINDER는 모호한 장면 기억을 영상 시점으로 연결하는 서비스를 목표로, 원문 cue 중심의 검색·검증 파이프라인, 공식 MCP SDK 2.3.0 기반 도구 경계, LangGraph 기반 조건부 재검색 Agent, FastAPI/Vue 웹 화면을 구현했다.

### 12.2 검증된 주요 성과
- 백엔드 70개·프런트 2개 테스트 및 빌드 통과(직접 재실행).
- 개발 질문 5개에서 한국어 원문 기준 Hybrid Success@1 3/5, Hit@3 4/5 (BM25Plus는 0/5, 0/5). 소표본이며 최종 성능이 아님.
- 실제 stdio MCP + 로컬 모델 + LangGraph 경로가 시연 질문 3건에서 동작, 시각/음성 질문은 검색 없이 `unsupported`, 화자 질문은 장면 제공 + 화자 확인 불가 고지.
- 모든 결과의 `speaker=null`, 인용·시각·URL은 코드 생성.

### 12.3 기술적 시사점 (실험에서 확인된 범위)
- 언어가 다른 코퍼스에서 BM25 단독 검색은 한국어 질문을 처리하지 못한다. 다국어 임베딩 기반 하이브리드가 필요하다는 방향의 근거는 되지만, 5문항이므로 정량 결론은 제한적이다.
- 모델 기반 질의 재구성은 오류를 낳을 수 있어 효과를 따로 측정해야 한다.
- 8b 로컬 모델을 라우팅과 판정에 모두 사용하면 15초 목표가 어렵다.

### 12.4 향후 발전 방향
SSE 구현, 확정 gold 기반 A/B/C 비교와 재검색 효과 측정, 지연 최적화, MCP Resource/Prompt (§10.2).

### 12.5 저장소 및 기술 문서
- 저장소: [추가 확인 필요: 제출용 Git URL]
- 내부 문서: `README.md`, `AGENTS.md`, `docs/requirements.md`, `docs/architecture.md`, `docs/implementation-plan.md`, `docs/adr/0001~0006`, `docs/reports/*`, `eval/README.md`

---

## 참고자료

### 프로젝트 내부 자료
- `docs/requirements.md` — 요구사항·평가 정의
- `docs/architecture.md` — 설계 아키텍처 (§12, §13에 구현 상태)
- `docs/implementation-plan.md` — 3일 실행 계획
- `docs/adr/0001-transcripts-speaker-provenance.md` ~ `0006-time-window-provenance.md`
- `docs/reports/day1.md`, `day1-completion.md`, `day1-data-provenance.md`, `day1-timing-checklist.md`, `pr1-review.md`, `pr2-review.md`, `day2-agent-json.md`
- 코드: `backend/app/agent/graph.py`, `model.py`, `telemetry.py`; `backend/app/mcp/server.py`, `client.py`, `search_gate.py`; `backend/app/retrieval/*`; `backend/app/services/*`; `backend/app/main.py`; `backend/app/schemas.py`; `frontend/src/*`; `eval/*`; `scripts/*`
- 비공개 측정 파일(Git 제외): `eval/private/day1-baselines.review2.json`, `eval/private/day2-agent-smoke.json`

### 외부 자료
- YouTube oEmbed(영상 제목·채널 확인): `https://www.youtube.com/oembed`
- Wave YouTube Transcript 도구 및 이용약관: `https://wave.co/ko/tools/youtube-transcript`, `https://wave.co/terms`
- 공식 문서 — MCP Python SDK, LangGraph, FastAPI, rank-bm25, sentence-transformers(BAAI/bge-m3): [추가 확인 필요: 인용할 공식 문서 URL·열람일]

---

## 부록 A: 요구사항 구현 현황

상태: ✅ 구현·검증 완료 / 🟡 구현 완료, 검증 필요 / 🟠 부분 구현 / ❌ 미구현

| ID | 기능 | 상태 | 관련 코드 | 검증 근거 / 비고 |
|---|---|---|---|---|
| FR-01 | SRT 등록·파싱 | ✅ | `retrieval/srt_parser.py` | `test_sources.py`(BOM/CRLF/겹침/잘못된 cue), 실제 3,750 cue 파싱 |
| FR-02 | 청킹·인덱싱 | ✅ | `retrieval/chunker.py`, `hybrid.py` | 영상 경계·긴 cue·접두어 테스트. 20/10초 최적성은 미검증 |
| FR-03 | 한국어 자연어 질문 | 🟡 | `agent/model.py`, `hybrid.py` | 개발셋 B 3/5. gold 기반 정확도 미측정 |
| FR-04 | BM25 Baseline | ✅ | `hybrid.py`, `eval/run_eval.py` | A 평가 실행(0/5, 2/5) |
| FR-05 | Hybrid Retrieval | ✅ | `hybrid.py` | B 평가 실행(3/5, 2/5) |
| FR-06 | LangGraph Agent | 🟡 | `agent/graph.py` | 합성 테스트 13함수 + 실제 smoke 3건. Planner 노드는 설계와 다름 |
| FR-07 | 동적 재검색 | 🟡 | `graph.py` `_replan`, `_after_verification` | 경로·상한은 합성 테스트. 실제 효과 미측정 |
| FR-08 | MCP Tool | ✅ | `mcp/server.py` | Tool 3종 모두 LangGraph/API에서 실제 stdio 호출 |
| FR-09 | 근거 검증 | ✅ (결정적) / 🟡 (의미) | `services/evidence.py`, `model.py` | 결정적 검증 테스트. 의미 판정 정확도 미측정 |
| FR-10 | 화자 단정 방지 | ✅ | `schemas.py`, `evidence.py`, `graph.py` `_finalize` | 필드 구조상 null. 설명문 단정 사람 검토는 C 평가 시 예정 |
| FR-11 | 웹 UI | 🟠 | `frontend/src/App.vue` | 입력→결과 카드→링크 가능. 진행 상태 단계 표시 없음 |
| FR-12 | FastAPI + SSE | 🟠 (FastAPI ✅ / SSE ❌) | `main.py` | `POST /api/search` JSON만. `/api/search/stream` 없음 |
| FR-13 | SSE 프런트엔드 | ❌ | — | 스트림 파서·단계 표시 없음 |
| FR-14 | 결과 신뢰성 | 🟡 | `graph.py` `_finalize` | 검증 전 결과 미반환(JSON 단일 응답). 스트리밍 환경 검증은 없음 |
| FR-15 | 오류 대응 | 🟡 | `services/search.py`, `main.py` | timeout/오류 코드 합성 테스트. 실제 장애 주입은 일부만. 제한된 재시도는 미구현 |
| FR-16 | LangSmith + 평가 | 🟠 | `agent/telemetry.py`, `eval/` | 로컬 로그·A/B 평가 ✅, LangSmith 실제 전송 ❌ 미검증, C 평가 ❌ |
| FR-17 | ADR | 🟠 | `docs/adr/` | 6건 존재. 상태·일부 내용이 코드 진행과 불일치 |
| FR-18 | 테스트 | 🟠 | `backend/tests/` | 70 passed. SSE 이벤트 테스트 없음 |
| FR-19 | 모듈화·README | ✅ | 디렉터리 구조, `README.md`, `.env.example` | |

비기능: 성능 15초 목표 ❌(16.47초), 첫 이벤트 2초 ❓(측정 불가), 유료 API 미사용 ✅, 비밀값 Git 제외 ✅(`.gitignore`).

---

## 부록 B: 추가 확인·측정 필요 항목

| # | 확인/측정 필요 사항 | 현재 확인할 수 없는 이유 | 필요한 파일·명령·실험 | 반영할 위치 |
|---|---|---|---|---|
| B-1 | POST SSE 구현 여부와 이벤트 순서·분할 청크 처리 | 코드 없음 | 구현 후 `/api/search/stream` 테스트, 프런트 파서 테스트, 첫 이벤트 시간 측정 | §5.7, §7.1, §8.2, 그림 10, 부록 A FR-12/13 |
| B-2 | A/B/C 최종 비교 | gold 24개가 초안(사람 승인 전), C 평가 코드 없음 | gold 확정 → `eval.run_eval` 확장 → 동일 corpus/질문 A/B/C 실행 | §8.3, §8.4, 그림 12 |
| B-3 | 통제 실험(B vs C 동일 초기 검색어) | 미실행 | 동일 초기 검색어로 B와 C 실행, 질의 전처리 차이 기록 | §8.3, §8.6 |
| B-4 | 재검색 0/1/2회별 정확도·지연·호출 수 | 실제 모델에서 재검색 경로 미실행 | `MAX_REPLAN_ROUNDS` 변경 실험, 재검색이 필요한 질문 포함 | §5.4, §8.5, 그림 13 |
| B-5 | 불확실/기권 정확도(부재·화자·범위 밖) | 부재 후보 4개 의미적 미확정, C 측정 없음 | 사람의 부재 확정 → C 실행 → 설명문 화자 단정 사람 검토 | §8.4 |
| B-6 | LangSmith 실제 Trace | 키·전송 검증 없음 | `LANGSMITH_API_KEY` 설정 후 `WISH_LANGSMITH_ENABLED=1`로 실행, UI 캡처 | §5.8, 그림 8 |
| B-7 | Agent 모드 브라우저 E2E | 기록된 smoke는 기본 A/B 경로 | `WISH_AGENT_ENABLED=1`로 API+Vite 실행 후 `scripts/browser_smoke.py` 또는 수동 캡처 | §7 전체, 그림 1·9·11 |
| B-8 | 현재 청크 수 및 데이터 통계 재집계 | 869는 PR #1 이전 기록 | `Retriever`로 `len(chunks)` 출력 | §3.1 |
| B-9 | 영상 실제 길이와 마지막 cue 종료 대조 | 길이는 이번 작성 중 SRT로만 집계 | 영상 메타데이터/재생 길이 확인 | §3.1 |
| B-10 | 자막 이용 권한 | 약관에서 재배포 허용 미확정 | 수집처 약관·저작권 확인, 공개 범위 결정 | §3.1, §10 |
| B-11 | 실행 환경 사양 | 기록 없음 | CPU/메모리/OS 기록 | §8.1 |
| B-12 | 부재 질문 실측 | 기록 없음 | UC-06형 질문을 Agent로 실행, `not_found` 확인 | §7.4 |
| B-13 | 토큰·비용 | 측정 로직 없음 | Ollama 응답의 토큰 수 기록 추가(코드 변경 필요) | §5.8, §8.5 |
| B-14 | ADR 갱신 | 상태 불일치 | ADR 0001/0002/0005/0006 상태, 0003/0004 상태 줄 정리 | §6 |
| B-15 | 개인 회고, AI 도구 사용 전반 | 저장소에 개인 기록 없음 | 작성자 직접 작성 | §11 |
| B-16 | 제출용 Git URL, 개발 기간 정확한 일시 | 저장소 외 정보 | 작성자 확인 | 표지, §1.1 |
| B-17 | 제출 기준 커밋 해시 | 작성 기준은 `9babe18`(브랜치 `feat/day2-agent-json`)이며, 이후 변경(SSE 등)이 생기면 달라짐 | `git rev-parse HEAD`로 최종 해시 기재 | 표지 |

---

## 부록 C: 이미지 및 캡처 확보 체크리스트

| 그림 | 제목 | 필요한 화면/데이터 | 확보 방법 | 현재 확보 가능 여부 |
|---|---|---|---|---|
| 1 | 서비스 대표 화면 | 헤더, 질문창, 예시 칩, 결과 카드 | API(Agent 모드)+Vite 실행 후 캡처 | 가능(실행 필요) |
| 2 | SRT 원본과 전처리 결과 | 합성 fixture 파싱 전/후 | 합성 fixture 사용, 실제 자막 비게시 | 가능 |
| 3 | 청킹·인덱싱 흐름 | 20/10초 창, cue_ids, BM25+벡터 | 다이어그램 작성 | 가능 |
| 4 | 전체 시스템 아키텍처 | §4.1 구성도 | 구현 기준 다이어그램 | 가능 |
| 5 | 질문 처리 시퀀스 | Browser→API→Graph→MCP→Ollama | mermaid 작성 | 가능 |
| 6 | StateGraph 구성 | 노드/조건부 엣지/재계획 루프 | `get_graph().draw_mermaid()` 또는 직접 작성 | 가능(렌더링 미실행) |
| 7 | MCP 구조 | 서버·클라이언트·Tool 3종·잠금 | 다이어그램 작성 | 가능 |
| 8 | LangSmith Trace | 요약 run 화면 | 키 설정 후 UI 캡처 | **현재 불가**(미검증) |
| 9 | 질문 입력 화면 | 입력창+칩 | Vite 화면 캡처 | 가능 |
| 10 | SSE 실시간 상태 | 단계별 진행 표시 | SSE 구현 필요 | **불가**(미구현) |
| 11 | 결과·영상 이동 | 결과 카드, `&t=189s` 이동 후 영상 | 캡처(영상 저작물 게시 범위 확인) | 가능(실행 필요) |
| 12 | 검색 방식별 성능 그래프 | A/B(5문항) 실측, C는 측정 후 | JSON summary로 그래프. 임의값 금지 | 부분(A/B만) |
| 13 | 재계획 횟수별 그래프 | 0/1/2회 정확도·지연 | 실험 후 생성 | **불가**(미측정) |
