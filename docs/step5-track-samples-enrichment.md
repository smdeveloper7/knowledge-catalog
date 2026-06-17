# Step 5 — 트랙 C: 튜토리얼 (download → enrich → publish)

가장 단순한 코드로 **"메타데이터를 내려받아 → LLM으로 보강해 → Dataplex에 다시 발행"** 하는 전체 왕복을 학습합니다.

- 전제: [step2](step2-gcp-credits.md)(특히 Dataplex·Vertex AI API), [step3](step3-python-env.md) 트랙 C(`source env.sh --install` 완료).
- LLM: Vertex Gemini (`env.sh`가 강제).

## 5-1. 환경 활성화

```bash
cd samples/enrichment/src
source env.sh --install     # 이후 매 세션마다: source env.sh
echo $KC_ENRICH_SAMPLE_PROJECT     # 내 프로젝트 ID가 출력돼야 함
```

> ⚠️ **변수명 혼동 주의**: README 셋업 섹션은 `$CLOUD_PROJECT`를 쓰지만, 실제 명령들은 `${KC_ENRICH_SAMPLE_PROJECT}`를 씁니다. 후자는 `env.sh`가 `gcloud config`에서 자동으로 채웁니다. `env.sh`를 source 했다면 그대로 진행하면 됩니다.

## 5-2. 샘플 데이터 생성

공개 GA4 데이터셋을 본인 프로젝트로 복제해 실습 대상 테이블을 만듭니다.

```bash
python3 ../sample/data/create_data.py
```

- 생성물: `${KC_ENRICH_SAMPLE_PROJECT}.kc_enrich_sample_data.ga_events`
- 원본: `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*` (CREATE TABLE AS SELECT 복제, `event_date_dt`로 파티션)
- 필요 권한: `bigquery.datasets.create`, `bigquery.tables.create` + 공개셋 읽기

## 5-3. 메타데이터 스냅샷 다운로드

```bash
python3 -m enrichment.download \
  --dir ../sample/metadata.initial \
  --dataset ${KC_ENRICH_SAMPLE_PROJECT}.kc_enrich_sample_data
```

- Dataplex에서 해당 테이블의 항목/overview 어스펙트를 읽어 `../sample/metadata.initial/`에 테이블별 `.md`로 저장.
- 필요 권한: `dataplex.entries.get/list/search`.

> Dataplex가 BigQuery 데이터셋을 자동 디스커버리하기까지 약간의 시간이 걸릴 수 있습니다. 항목이 비어 보이면 잠시 후 재시도하세요(**확인 필요**: 디스커버리 지연 시간은 환경마다 다름).

## 5-4. 보강 (에이전트 단계)

```bash
python3 -m enrichment.enrich \
  --dir ../sample/metadata.initial \
  --output-dir ../sample/metadata.new \
  --config-dir ../sample/config
```

- `sample/config/`의 instructions·MCP(fileskb)·skills를 사용해, `sample/docs/`의 로컬 지식베이스를 참고하며 각 테이블 문서를 생성/개선.
- 모델: `sample/config/agent.md`에 지정(예: `gemini-3.1-pro-preview`). 사용 불가 시 교체 필요(→ [troubleshooting](troubleshooting.md#모델-버전)).
- 출력: `../sample/metadata.new/`의 보강된 `.md`.

## 5-5. 변경 검토

```bash
git diff --no-index ../sample/metadata.initial ../sample/metadata.new
```

before/after를 나란히 비교합니다. (실제 git 추적과 무관한 단순 diff)

## 5-6. 발행

```bash
python3 -m enrichment.publish --dir ../sample/metadata.new
```

- `metadata.new/`의 각 `.md`를 파싱해 Dataplex 항목의 **overview 어스펙트**를 업데이트(`update_mask=['aspects']`).
- 필요 권한: `dataplex.entries.update`.

## 전체 순서 요약
```bash
cd samples/enrichment/src && source env.sh --install
python3 ../sample/data/create_data.py
python3 -m enrichment.download --dir ../sample/metadata.initial --dataset ${KC_ENRICH_SAMPLE_PROJECT}.kc_enrich_sample_data
python3 -m enrichment.enrich   --dir ../sample/metadata.initial --output-dir ../sample/metadata.new --config-dir ../sample/config
git diff --no-index ../sample/metadata.initial ../sample/metadata.new
python3 -m enrichment.publish  --dir ../sample/metadata.new
```

## ✅ 성공 기준
- `metadata.initial`과 `metadata.new`의 diff에서 overview 본문이 풍부해진 것이 보임.
- publish가 에러 없이 끝나고, Dataplex 콘솔에서 `ga_events`의 overview가 갱신됨.

## 다음 단계
→ [step6 — 트랙 A: agents/enrichment + vLLM](step6-track-agents-enrichment.md) (캡스톤)
