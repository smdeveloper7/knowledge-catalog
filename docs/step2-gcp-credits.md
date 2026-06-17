# Step 2 — GCP 계정과 무료 크레딧 (모든 트랙 공통 전제)

세 트랙 모두 **GCP 프로젝트 + BigQuery**가 필요합니다. 여기서 한 번만 제대로 셋업하면 이후 트랙들은 재사용합니다.

## "결제 안 했는데 무료 크레딧으로 되나요?" → 네, 됩니다

- **신규 가입 무료 크레딧**: GCP 신규 계정은 약 **$300 크레딧(90일)** 을 제공합니다. 받으려면 **결제 계정(카드) 연결은 필요**하지만, 크레딧 소진/만료 전에는 실제 청구되지 않습니다(자동 과금 전환도 명시적 동의 필요).
- **BigQuery 상시 무료 티어**: 크레딧과 별개로 매월 **쿼리 1 TiB + 저장 10 GiB**가 무료입니다. 이 레포 샘플의 공개 데이터셋 쿼리는 대부분 이 안에 들어옵니다.
- **vLLM 쓰면(트랙 A)**: LLM 비용은 0(자체 호스팅). BQ/Drive/Dataplex만 GCP를 씁니다.
- **Gemini 쓰면(트랙 B·C)**: Gemini 호출이 크레딧에서 차감되지만 샘플 규모면 미미합니다.

> ⚠️ **확인 필요**: 무료 크레딧 금액·기간·약관은 구글 정책에 따라 바뀝니다. 가입 화면의 실제 안내를 확인하세요. 공식: <https://cloud.google.com/free>

## 2-1. 프로젝트 준비

```bash
# gcloud CLI 설치 확인
gcloud --version

# 로그인 (브라우저 인증). 세션에서 직접 실행하려면 프롬프트에 ! 붙여 실행:
#   ! gcloud auth login
gcloud auth login

# 프로젝트 생성(또는 기존 것 사용). ID는 전역 고유해야 함
gcloud projects create my-kc-practice --name="KC Practice"

# 기본 프로젝트 지정
gcloud config set project my-kc-practice
```

> 결제 계정 연결은 콘솔에서: <https://console.cloud.google.com/billing> → 프로젝트에 결제 계정 연결. (무료 크레딧 계정도 동일하게 연결되어 있어야 BQ 쿼리가 동작합니다.)

## 2-2. 필요한 API 활성화

트랙별로 필요한 API가 다릅니다. 한 번에 다 켜도 무방합니다.

```bash
gcloud services enable \
  bigquery.googleapis.com \
  dataplex.googleapis.com \
  aiplatform.googleapis.com \
  serviceusage.googleapis.com
```

| API | 필요 트랙 |
|---|---|
| `bigquery.googleapis.com` | A, B, C (전부) |
| `dataplex.googleapis.com` | A, C, discovery |
| `aiplatform.googleapis.com` (Vertex AI / Gemini) | B(Vertex 선택 시), C, discovery |
| `serviceusage.googleapis.com` | discovery(쿼터 프로젝트) |

## 2-3. ADC(Application Default Credentials) 로그인

코드가 GCP API를 호출하려면 ADC가 필요합니다. 트랙에 따라 스코프가 다릅니다.

**트랙 B·C (BQ + Vertex만):**
```bash
gcloud auth application-default login \
  --scopes='openid,https://www.googleapis.com/auth/cloud-platform'

gcloud auth application-default set-quota-project my-kc-practice
```

**트랙 A (Drive 문서까지 읽을 경우 drive.readonly 추가):**
```bash
gcloud auth application-default login \
  --scopes='openid,https://www.googleapis.com/auth/cloud-platform,https://www.googleapis.com/auth/drive.readonly'
```

> 트랙 A에서 Drive 대신 **로컬 .md 파일만** 쓸 거라면 `drive.readonly`는 없어도 됩니다(step6에서 로컬 문서로 진행합니다).

## 2-4. 리전 선택

- BigQuery 공개 데이터셋(`bigquery-public-data.*`)은 대부분 **US** 멀티리전입니다. 쿼리 잡 리전이 데이터셋과 맞아야 합니다.
- Vertex AI 위치는 `global` 또는 `us-central1` 등. 트랙별 문서에서 지정합니다.

## 비용 메모

- 공개 데이터셋 **메타데이터(스키마) 조회**는 바이트 스캔이 거의 없어 사실상 무료입니다.
- 트랙 A의 `table` 모드는 사용량 신호 수집 시 `INFORMATION_SCHEMA.JOBS_*`를 쿼리합니다(소량). 끄려면 `--include_usage=false`.
- 트랙 C `create_data.py`는 공개셋을 **복사(CREATE TABLE AS SELECT)** 하므로 한 번 스캔 비용 + 저장(무료 티어 10GiB 내)이 듭니다. GA4 샘플은 작아 무료 범위가 일반적이나 **확인 필요**.

## ✅ 성공 기준
```bash
gcloud config get-value project        # 내 프로젝트가 출력
bq query --use_legacy_sql=false 'SELECT 1 AS ok'   # 1 반환되면 BQ 동작
gcloud auth application-default print-access-token >/dev/null && echo "ADC OK"
```

## 다음 단계
→ [step3 — 파이썬 환경 준비](step3-python-env.md)
