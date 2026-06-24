# Step 1 — 전체 개요와 개념

이 레포가 "무엇을 하는 프로젝트인지"와 "트랙이 왜 여러 개인지"를 먼저 잡고 갑니다. 실행은 step4부터입니다.

## 한 줄 정의

> Knowledge Catalog는 **데이터 자산(주로 BigQuery 테이블)의 메타데이터(설명·문서)를 자동으로 풍부하게(enrich) 만들어** 검색·이해를 돕는 도구 모음입니다.

데이터 자체를 만드는 도구가 아니라, **이미 존재하는 데이터에 대한 "문서"를 LLM으로 생성**하는 도구입니다.

## 큰 그림: 공통 파이프라인

세 트랙 모두 본질적으로 아래 흐름을 따릅니다. 차이는 "출력을 어디에 두느냐"와 "LLM이 무엇이냐"입니다.

```
[BigQuery 메타데이터] ─┐
[문서/웹 페이지]      ─┼─→ [LLM이 읽고 요약·작성] ─→ [메타데이터 문서 산출]
[코드/피드백(선택)]   ─┘
```

- **트랙 B(okf)**: 산출물을 이식 가능한 Markdown 번들(`bundles/`)로 떨어뜨림. → 파일로 끝, 카탈로그 발행 없음.
- **트랙 A·C**: 산출물을 GCP **Dataplex 카탈로그**에 발행(`kcmd push` 또는 Dataplex API). → 실제 카탈로그가 갱신됨.

## 트랙별 상세

### 트랙 A — `agents/enrichment` (vLLM 작업한 곳)

- 진입점: `agents/enrichment/src/agent_runner.py`
- **3가지 모드**:
  - `table`: BigQuery 데이터셋의 각 테이블 overview를 문서로 보강 (`--dataset` 필요)
  - `doc`: 여러 문서를 모아 지식베이스 항목(KB)을 생성 (`--entry_group` 필요)
  - `context_overlay`: 읽기 전용 1P 카탈로그 항목 위에 별도 오버레이 항목을 생성
- 필수 플래그: `--project`, `--model`(또는 `.env`의 `KC_MODEL`), `--output_dir`
- LLM: `engine.py:resolve_provider()`가 모델명을 보고 Vertex(Gemini) 또는 litellm(vLLM/Anthropic/OpenAI)으로 라우팅. **vLLM은 여기서만 됩니다.**
- 카탈로그 접근은 `kcmd`(별도 빌드)로만. 에이전트는 읽기만(`init/pull/reference`), 발행은 사용자가 `kcmd push`.

### 트랙 B — `okf` (레포 메인, 가장 쉬움)

- 진입점: `python -m enrichment_agent enrich ...` (`okf/src/enrichment_agent/cli.py`)
- **2-pass**: ① BQ pass(스키마만으로 개념 문서 생성) → ② web pass(seed URL에서 출발해 관련 페이지를 크롤링하며 보강; `--no-web`로 생략 가능)
- 입력 데이터셋은 **공개 데이터셋(`bigquery-public-data.*`)을 그대로 사용 가능** → 데이터 준비가 거의 없음.
- 출력: `bundles/<name>/` (Markdown+YAML), `visualize`로 `viz.html` 생성.
- LLM: **Gemini 전용** (`google-adk`+`google-genai`). vLLM 불가.

### 트랙 C — `samples/enrichment` (튜토리얼)

- 가장 단순한 학습용. `download → enrich → publish` 3단계.
- 먼저 `create_data.py`로 공개셋을 본인 프로젝트로 복제해 실습 대상 테이블을 만듭니다.
- LLM: Vertex Gemini(`env.sh`가 `GOOGLE_GENAI_USE_VERTEXAI=True` 고정).
- 카탈로그 접근: Dataplex API 직접 호출(kcmd 안 씀).

### (선택) `samples/discovery`

- 카탈로그를 자연어로 검색하는 에이전트. enrichment로 채운 메타데이터를 "검색"하는 쪽.

## 왜 vLLM은 트랙 A에서만 되나

`okf`와 `samples`는 코드가 Gemini(`google-genai`/Vertex)에 직접 묶여 있어 모델 교체 추상화가 없습니다. 반면 `agents/enrichment`만 `resolve_provider()` + litellm 경로를 갖고 있어 `hosted_vllm/...` 같은 비-Gemini 모델을 받을 수 있습니다. 그래서 지금 설정하신 vLLM은 트랙 A 전용입니다.

## 학습 순서 권장 이유

1. **트랙 B 먼저**: GCP 결제만 되면 공개 데이터셋으로 5분 만에 결과(시각화 HTML)를 봅니다. 성취감·전체 감 잡기에 최적.
2. **트랙 C**: Dataplex 발행까지의 전체 왕복을 가장 단순한 코드로 학습.
3. **트랙 A(캡스톤)**: kcmd 빌드 + 모드 + vLLM까지 종합. 앞 트랙 개념이 있으면 훨씬 수월.

## ✅ 성공 기준
- 세 트랙의 목적/입출력/LLM 차이를 한 문장씩 설명할 수 있다.
- 내 vLLM 설정이 어느 트랙에서 쓰이는지 안다(→ 트랙 A).

## 다음 단계
→ [step2 — GCP 계정과 무료 크레딧](step2-gcp-credits.md)
