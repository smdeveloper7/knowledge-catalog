# Step 6 — 트랙 A: agents/enrichment + vLLM 🎯

캡스톤입니다. 지금 설정하신 **vLLM(`hosted_vllm/gemma-4`)** 을 그대로 사용해, BigQuery 데이터셋을 보강하고 Dataplex에 발행합니다.

- 전제:
  - [step2](step2-gcp-credits.md): GCP + BigQuery + **Dataplex** API, ADC.
  - [step3](step3-python-env.md) 트랙 A: 파이썬 의존성 + **kcmd 빌드(`agents/mdcode/dist/kcmd`)**.
  - 실습 대상 데이터셋: [step5](step5-track-samples-enrichment.md)의 `create_data.py`로 만든 `kc_enrich_sample_data`(없으면 먼저 생성).
  - vLLM 서버가 떠 있어야 함(`.env`의 `HOSTED_VLLM_API_BASE`).

## 6-1. vLLM 설정 확인 (이미 .env에 적용됨)

`agents/enrichment/src/.env` 현재 값:
```bash
KC_MODEL_PROVIDER=litellm
KC_MODEL=hosted_vllm/gemma-4
HOSTED_VLLM_API_BASE=http://221.139.49.60:8000/v1
HOSTED_VLLM_API_KEY=EMPTY
```

`agent_runner.py`는 시작 시 `.env`를 로드하고, `--model`을 생략하면 `KC_MODEL`로 대체합니다. 따라서 명령에 모델을 안 줘도 vLLM이 쓰입니다.

vLLM 서버·모델명 점검:
```bash
curl -s http://221.139.49.60:8000/v1/models      # id가 "gemma-4"인지 확인
```
> litellm 규칙상 모델은 `hosted_vllm/<id>` 형태여야 합니다(접두사 의미는 [troubleshooting](troubleshooting.md#vllm-모델명) 참고).

## 6-2. kcmd 준비 확인

```bash
./agents/mdcode/dist/kcmd --version
# PATH에 없으면 환경변수로 지정 가능:
export KCMD_BIN="$(pwd)/agents/mdcode/dist/kcmd"
```

## 6-3. table 모드 실행 (로컬 문서로)

`kc_enrich_sample_data`의 테이블들을, 로컬 Markdown 문서를 근거로 보강합니다. Drive 없이 로컬 `.md` 디렉터리를 `--folders`로 넘기면 됩니다(샘플 문서 재사용).

```bash
source ~/.venv/kc-enrich/bin/activate    # step3에서 만든 환경

PROJECT=$(gcloud config get-value project)

python3 agents/enrichment/src/agent_runner.py \
  --mode=table \
  --dataset=${PROJECT}.kc_enrich_sample_data \
  --folders="$(pwd)/samples/enrichment/sample/docs" \
  --topic="GA4 ecommerce events" \
  --project=${PROJECT} \
  --location=global \
  --output_dir=/tmp/kc_enrich_out
# --model 은 생략 → .env의 KC_MODEL(hosted_vllm/gemma-4) 사용
```

내부 동작(요약):
1. `kcmd init --bigquery-dataset` → 매니페스트 생성
2. `kcmd pull` → 테이블 스키마/기존 overview를 읽어옴(read-only)
3. 각 테이블에 관련 문서를 라우팅 → vLLM이 overview 작성
4. `--output_dir`에 `catalog/…` mdcode + `trajectory.json` 기록

> 필수 플래그는 `--project`, `--output_dir`, 그리고 `--model`(또는 `.env`의 `KC_MODEL`). table 모드는 `--dataset` 추가.

## 6-4. 산출물 검토 & 발행

```bash
find /tmp/kc_enrich_out/catalog -name '*.md' | head
# 보강된 overview 확인 후, 직접 발행:
cd /tmp/kc_enrich_out
CLOUDSDK_CORE_PROJECT=${PROJECT} kcmd push
```

> 에이전트는 절대 `push`하지 않습니다. 발행은 **사용자가 검토 후** 수행하는 단계입니다.

## 6-5. 다른 모드 (요약)

- **doc 모드**: 문서 모음 → 지식베이스 항목 생성. `--entry_group=<proj>.<location>.<eg>` 필요(엔트리 그룹을 미리 생성: `gcloud dataplex entry-groups create ...`). `--dataset` 대신 `--docs`/`--folders`.
- **context_overlay 모드**: 라이브 BigQuery 항목을 읽기 전용으로 참조(`kcmd reference`)하고, 별도 엔트리 그룹에 오버레이 항목 생성. `--dataset` + `--entry_group` 둘 다 필요.

## ⚠️ 품질 리스크 (꼭 읽어주세요)

트랙 A는 에이전트가 **여러 단계의 tool-calling**과 **구조화된 JSON 출력(Pydantic 스키마: 열거/분류/링킹 단계)** 을 안정적으로 해내야 합니다. `gemma-4` 같은 모델이 이를 충분히 잘 수행하는지는 모델 성능에 좌우됩니다(**확인 필요**). 증상별 대응:

- JSON 파싱/스키마 오류, 빈 결과, 무한 반복 → 더 강한 모델로 비교 테스트:
  - 임시로 Vertex Gemini로: `--model=gemini-2.5-pro`(`.env`의 `KC_MODEL` 무시하고 플래그 우선)
  - 또는 Anthropic: `--model=anthropic/claude-...` + `ANTHROPIC_API_KEY`
- vLLM이 reasoning 모델이라 사고과정이 본문에 새면 → `.env`의 `KC_LITELLM_EXTRA_BODY`로 thinking 비활성화.
- 먼저 **작은 범위로** 검증: `--include_usage=false`로 BQ 사용량 단계 생략, 테이블 수가 적은 데이터셋으로 시작.

## ✅ 성공 기준
- `/tmp/kc_enrich_out/catalog/bigquery/<proj>/kc_enrich_sample_data/`에 `<table>.overview.md`가 생성됨.
- `kcmd push` 후 Dataplex에서 overview가 갱신됨.

## 다음 단계
→ [step7 — (선택) 검색 에이전트](step7-track-discovery.md) · 막히면 [troubleshooting](troubleshooting.md)
