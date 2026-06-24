# 문제 해결 모음

트랙 공통으로 자주 막히는 지점과 대응입니다.

## 인증 / GCP

**`DefaultCredentialsError` 또는 권한 거부**
- ADC 재로그인: `gcloud auth application-default login --scopes='openid,https://www.googleapis.com/auth/cloud-platform'`
- 쿼터 프로젝트: `gcloud auth application-default set-quota-project <project>`
- 프로젝트 미설정: `gcloud config set project <project>`

**`403 ... API has not been used / disabled`**
- 해당 API 활성화: `gcloud services enable bigquery.googleapis.com dataplex.googleapis.com aiplatform.googleapis.com`

**BigQuery 쿼리 리전 불일치**
- 공개 데이터셋(`bigquery-public-data.*`)은 대개 **US** 멀티리전. 잡 리전을 데이터셋에 맞추세요.

**결제 미연결로 BQ 실패**
- 무료 크레딧 계정도 결제 계정 연결이 필요합니다: <https://console.cloud.google.com/billing>. ([step2](step2-gcp-credits.md))

## Dataplex 디스커버리 지연

- `create_data.py`로 만든 BigQuery 테이블이 Dataplex 카탈로그(검색/항목)에 나타나기까지 시간이 걸릴 수 있습니다. `download`가 빈 결과면 잠시 후 재시도. (지연 시간은 환경마다 다름 — **확인 필요**.)

## 모델 버전

샘플/기본값에 박힌 모델명이 실제로 사용 불가일 수 있습니다.
- 트랙 B okf 기본: `gemini-flash-latest` (`--model`로 교체)
- 트랙 C enrich: `gemini-3.1-pro-preview` (`sample/config/agent.md`)
- discovery: `gemini-3-flash-preview` (`agent.py`)

> 이 이름들은 preview/alias라 계정·시점에 따라 다릅니다(**확인 필요**). 사용 가능한 모델로 교체하세요. 안정적인 대안 예: `gemini-2.5-pro`, `gemini-2.5-flash`. 확인:
> ```bash
> gcloud ai models list --region=us-central1   # 또는 AI Studio 문서 참조
> ```

## kcmd (트랙 A)

**`kcmd: command not found` 또는 에이전트가 못 찾음**
- 빌드 확인: `cd agents/mdcode && npm install && npm run build` → `dist/kcmd` 생성
- 경로 지정: `export KCMD_BIN="$(pwd)/agents/mdcode/dist/kcmd"`

**빌드 실패**
- 빌드는 **bun**으로 컴파일합니다(`npm run build` → `bun build --compile`). `npm install`이 bun(devDep)을 받아오는지 확인. Node 버전이 너무 낮으면 업데이트.

## vLLM 모델명

**`hosted_vllm/`을 왜 붙이나**
- litellm이 모델 문자열의 접두사로 백엔드를 라우팅합니다. `hosted_vllm/gemma-4` = "vLLM 서버의 gemma-4". 접두사를 빼면 프로바이더를 못 정해 에러.
- `.env`의 `HOSTED_VLLM_API_BASE`(=`/v1` 루트)에서 엔드포인트를 자동으로 읽습니다.

**연결 실패 / 빈 응답**
- 서버 확인: `curl http://221.139.49.60:8000/v1/models`
- 모델 id가 응답의 `id`와 일치하는지(`hosted_vllm/<id>`).

**reasoning 모델의 사고과정이 본문에 샘**
- `.env`에 `KC_LITELLM_EXTRA_BODY={"chat_template_kwargs": {"enable_thinking": false}}` (모델에 맞게 조정).

**에이전트가 JSON 스키마 단계에서 실패/반복**
- gemma-4가 구조화 출력·tool-calling을 충분히 못 할 수 있음. 강한 모델로 비교: `--model=gemini-2.5-pro` 또는 `--model=anthropic/claude-...`(+`ANTHROPIC_API_KEY`). ([step6 품질 리스크](step6-track-agents-enrichment.md#️-품질-리스크-꼭-읽어주세요))

## 트랙 C 변수명 혼동

- README는 `$CLOUD_PROJECT`, 명령은 `${KC_ENRICH_SAMPLE_PROJECT}`. 후자는 `env.sh`가 `gcloud config`에서 채웁니다. `source env.sh` 후 `echo $KC_ENRICH_SAMPLE_PROJECT`로 확인.
- `env.sh`는 반드시 `samples/enrichment/src/`에서 source(상대 경로 `../sample/docs` 사용).

## 비용 점검

- 메타데이터(스키마) 조회는 사실상 무료. `create_data.py`의 복제와 Gemini 호출만 소량 과금.
- 트랙 A 사용량 단계 끄기: `--include_usage=false`.
- BigQuery 사용량: <https://console.cloud.google.com/bigquery> → 쿼리 기록 / 청구 리포트.
