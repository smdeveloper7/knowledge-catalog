# Step 7 — (선택) 검색 에이전트 `samples/discovery`

enrichment로 채운 메타데이터를 **자연어로 검색**하는 에이전트입니다. 카탈로그에 항목이 있어야 검색 결과가 의미 있으므로, 트랙 A 또는 C로 발행을 먼저 해두면 좋습니다.

- 전제: [step2](step2-gcp-credits.md)의 Dataplex + Vertex AI API, [step3](step3-python-env.md) discovery 환경.

## 7-1. 필요 권한 (IAM 역할)

- `roles/dataplex.viewer` — 카탈로그 검색(`dataplex.projects.search`)
- `roles/aiplatform.user` — Gemini 호출
- `roles/serviceusage.serviceUsageConsumer` — 쿼터 프로젝트

## 7-2. 환경변수

```bash
export GOOGLE_CLOUD_PROJECT=$(gcloud config get-value project)
export GOOGLE_GENAI_USE_VERTEXAI=True
```

## 7-3. 실행

```bash
# samples 의 상위에서 adk run (discovery 가 루트 에이전트로 동작)
adk run samples
```

또는 다른 에이전트의 서브에이전트로 임포트해서 사용합니다(`agent.py`의 `discovery_agent`를 AgentTool로).

## 7-4. 동작 방식 (요약, `SKILL.md`)

1. 자연어 질문을 의미 단위로 분해
2. 최대 3개의 검색 변형 생성(동의어 / DB 용어 / 상위 범주)
3. Dataplex `search_entries(semantic_search=True)`를 병렬 호출
4. 결과 병합·중복 제거 → 관련도순 정렬

질문에 프로젝트가 명시되면 `projectid=` 프레디킷이 쿼리에 포함됩니다.

### 프레디킷 예시
```
"project bar의 이름에 foo가 든 BigQuery 테이블"
→ system=bigquery AND type=table AND name:foo AND projectid=bar

"모든 데이터셋 보여줘"
→ type=dataset
```

| 프레디킷 | 연산자 | 의미 |
|---|---|---|
| `type` | `=` | table, dataset |
| `system` | `=` | bigquery, cloud_sql, … |
| `name` / `displayname` | `:` `=` `!=` | 리소스 ID / 표시명 (`:`=포함) |
| `projectid` | `=` `:` | 프로젝트 |
| `parent` | `=` `:` | 상위(데이터셋 등) |

## ✅ 성공 기준
- 자연어 질문에 대해 카탈로그 항목(entry name 등)이 관련도순으로 반환됨.

## 다음 단계
→ 막히는 부분은 [troubleshooting](troubleshooting.md)
