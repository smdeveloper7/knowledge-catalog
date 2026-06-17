# Step 4 — 트랙 B: OKF 번들 만들기 ⭐

가장 쉽고 결과가 바로 보이는 첫 실습입니다. **공개 BigQuery 데이터셋**을 입력으로, 데이터 준비 없이 OKF 번들을 생성하고 HTML로 시각화합니다.

- 전제: [step2](step2-gcp-credits.md)(GCP·BQ·크레딧), [step3](step3-python-env.md) 트랙 B 환경(`okf/.venv`).
- LLM: **Gemini 전용** (vLLM 불가).

## 4-1. Gemini 인증 (둘 중 하나)

**방법 A — AI Studio API 키 (간단):**
```bash
export GEMINI_API_KEY=<your-api-key>     # https://aistudio.google.com/apikey
```

**방법 B — Vertex AI (GCP 크레딧 사용):**
```bash
export GOOGLE_GENAI_USE_VERTEXAI=true
export GOOGLE_CLOUD_PROJECT=my-kc-practice
export GOOGLE_CLOUD_LOCATION=global
```

## 4-2. 샘플 한 개 실행 (crypto_bitcoin)

레포에 준비된 3개 샘플 중 하나를 그대로 돌립니다. 각 샘플은 `seeds.txt`(웹 패스 시작 URL)와 공개 데이터셋을 짝지어 둡니다.

```bash
cd okf

.venv/bin/python -m enrichment_agent enrich \
  --source bq \
  --dataset bigquery-public-data.crypto_bitcoin \
  --web-seed-file samples/crypto_bitcoin/seeds.txt \
  --out ./bundles/crypto_bitcoin
```

다른 샘플도 동일한 형식입니다:
- `bigquery-public-data.ga4_obfuscated_sample_ecommerce` + `samples/ga4_merch_store/seeds.txt`
- `bigquery-public-data.stackoverflow` + `samples/stackoverflow/seeds.txt`

### 주요 플래그 (`okf/src/enrichment_agent/cli.py`)

| 플래그 | 의미 | 기본 |
|---|---|---|
| `--source` | 소스 타입 (현재 `bq`만) | 필수 |
| `--dataset` | `project.dataset` | 필수 |
| `--out` | 번들 출력 경로 | 필수 |
| `--web-seed-file` | 웹 패스 시작 URL 파일(한 줄 1 URL, `#` 주석) | 선택 |
| `--web-seed` | 인라인 시작 URL(반복 가능) | 선택 |
| `--no-web` | 웹 패스 생략(BQ 패스만) | off |
| `--concept` | 특정 개념만 보강(예: `tables/transactions`) | 전체 |
| `--model` | Gemini 모델 id | `gemini-flash-latest`* |
| `--web-max-pages` / `--web-max-depth` | 크롤 상한 | 100 / 2 |
| `-v, --verbose` | DEBUG 로그 | off |

> *모델 기본값(`gemini-flash-latest`)이 사용 불가하면 `--model`로 교체하세요. **확인 필요** — 사용 가능한 Gemini 모델명은 [troubleshooting](troubleshooting.md#모델-버전) 참고.

## 4-3. 빠른 비교: 웹 패스 끄고 BQ만

웹 크롤이 느리거나 비용이 걱정되면 먼저 BQ 패스만 돌려 구조를 봅니다.

```bash
.venv/bin/python -m enrichment_agent enrich \
  --source bq \
  --dataset bigquery-public-data.crypto_bitcoin \
  --no-web \
  --out ./bundles/crypto_bitcoin_bqonly
```

## 4-4. 산출물 구조 확인

```bash
find ./bundles/crypto_bitcoin -name '*.md' | head
```

대략 이런 트리가 생깁니다:
```
bundles/crypto_bitcoin/
├── index.md            # 자동 생성 목차
├── datasets/…md
├── tables/…md          # 테이블별 개념 문서(스키마+설명)
└── references/…md       # 웹 페이지에서 생성된 참조 문서
```
각 `.md`는 YAML frontmatter + Markdown 본문이며, 개념끼리 상대 링크로 연결됩니다.

## 4-5. 시각화 (HTML 그래프)

```bash
.venv/bin/python -m enrichment_agent visualize --bundle ./bundles/crypto_bitcoin
# → bundles/crypto_bitcoin/viz.html 생성. 브라우저로 열기:
open ./bundles/crypto_bitcoin/viz.html      # macOS
```

백엔드 없이 단독 동작하는 force-directed 그래프 뷰어(검색·필터·상세 패널)입니다.

## ✅ 성공 기준
- `bundles/<name>/index.md`와 `tables/*.md`가 생성됨.
- `viz.html`이 브라우저에서 그래프로 열림.

## 다음 단계
→ [step5 — 트랙 C: 튜토리얼](step5-track-samples-enrichment.md) (Dataplex 발행까지의 전체 왕복)
