# 진행상황 (Progress)

이 실습의 현재 상태를 추적하는 문서입니다. 마지막 업데이트: **2026-06-18**.

> 선택한 트랙: **트랙 A — `agents/enrichment` + vLLM** (`hosted_vllm/gemma-4`).
> 첫 실습 대상: 공개 데이터셋 `bigquery-public-data.thelook_ecommerce` (table mode).

## 한눈에 보기

| 단계 | 상태 | 비고 |
|---|---|---|
| 로컬 툴체인 (Python/Node/npm) | ✅ 완료 | Python 3.12, Node 24, npm 11 |
| `gcloud` CLI 설치 | ✅ 완료 | 573.0.0 (`bq` 포함), `/opt/homebrew/bin/gcloud` |
| `kcmd` 빌드 | ✅ 완료 | `agents/mdcode/dist/kcmd` (v1.0.0) |
| Python venv + 의존성 | ✅ 완료 | `~/.venv/kc-enrich` (google-adk 2.2.0, litellm 1.89.1 등) |
| vLLM 서버 연결 | ✅ 완료 | `gemma-4` 로드 확인, `/v1/models` 응답 OK |
| `.env` 구성 (litellm/vLLM) | ✅ 완료 | `agents/enrichment/src/.env` (KC_MODEL_PROVIDER=litellm) |
| GCP 프로젝트 | ✅ 확정 | `decoded-vision-472905-g5` (My First Project) |
| ADC 인증 | ✅ 완료 | `~/.config/gcloud/application_default_credentials.json`, quota project 등록 |
| BigQuery 접근 + billing | ✅ 확인 | thelook 8개 테이블 조회 + dry-run 성공 (billing 연결됨) |
| **첫 enrich 실행** | ⬜ 대기 | 사용자가 직접 실행 예정 (아래 명령) |
| 결과물 확인 | ⬜ 대기 | `./out-thelook` 생성 후 |

## 환경 요약 (확인된 값)

| 항목 | 값 |
|---|---|
| 작업 디렉터리 | `/Users/sangmoonjeon/project/knowledge-catalog` |
| GCP 프로젝트 ID | `decoded-vision-472905-g5` (번호 459776712032) |
| Python venv | `~/.venv/kc-enrich` |
| kcmd 바이너리 | `agents/mdcode/dist/kcmd` |
| LLM 백엔드 | vLLM (litellm `hosted_vllm/` provider) |
| 모델 | `hosted_vllm/gemma-4` |
| vLLM 엔드포인트 | `agents/enrichment/src/.env`의 `HOSTED_VLLM_API_BASE` 참조 (키는 `.env`, 커밋 금지) |

> ⚠️ `.env`는 gitignore 대상입니다. API 키·엔드포인트는 이 문서나 커밋에 넣지 마세요.

## 다음 할 일 — 첫 enrich 실행

레포 루트(`knowledge-catalog/`)에서 실행:

```bash
export PYTHONPATH=agents/enrichment/src
export PATH="/opt/homebrew/bin:/opt/homebrew/share/google-cloud-sdk/bin:$PATH"

~/.venv/kc-enrich/bin/python agents/enrichment/src/agent_runner.py \
  --mode=table \
  --dataset=bigquery-public-data.thelook_ecommerce \
  --topic="TheLook 이커머스 데이터셋 카탈로그 보강" \
  --project=decoded-vision-472905-g5 \
  --model=hosted_vllm/gemma-4 \
  --output_dir=./out-thelook \
  --include_usage=false
```

플래그 설명은 [step6](step6-track-agents-enrichment.md) 참고.

### 실행 후 점검
- [ ] `kcmd init/pull` 단계가 에러 없이 통과하는가
- [ ] vLLM `gemma-4` 호출이 정상 응답하는가
- [ ] `./out-thelook`에 테이블별 `*.overview.md`가 생성됐는가

## 이후 (선택) 단계

- **결과 확인**: `./out-thelook` 디렉터리 트리 + overview 문서 내용 검토
- **카탈로그 발행**: `kcmd push` (Dataplex Entry Group 필요)
- **평가**: `eval/` 하니스로 산출물 품질 채점 (`thelook_ecommerce` golden 존재)
- **사용량 신호 추가**: `--include_usage=true`로 재실행 (BQ JOBS 권한 필요)

## 메모

- ga4(`ga4_obfuscated_sample_ecommerce`)는 일별 샤드 92개라 첫 실습엔 과함 → thelook(8개)로 시작.
- okf(트랙 B)는 Gemini 전용이라 현재 vLLM 설정으로는 못 돌림. vLLM 실습은 트랙 A 전용.
- 세 트랙 모두 BigQuery 접근은 항상 GCP 인증(ADC)을 사용. vLLM은 LLM 호출만 대체.
</content>
</invoke>
