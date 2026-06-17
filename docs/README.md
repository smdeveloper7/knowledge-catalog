# Knowledge Catalog 실습 코스

이 디렉터리는 `knowledge-catalog` 레포를 처음부터 따라 하며 실습하기 위한 단계별 학습 문서입니다. 명령을 그대로 복사해 실행할 수 있도록 구성했습니다.

> 모든 명령은 레포 루트(`knowledge-catalog/`)를 기준으로 합니다. 변동 가능한 값(모델 버전, 무료 크레딧 약관 등)은 본문에서 "확인 필요"로 표시했습니다.

## 이 레포에는 무엇이 있나 (디렉터리 지도)

| 디렉터리 | 역할 | 실행 가능? |
|---|---|---|
| `okf/` | **OKF(Open Knowledge Format)** 번들 생성 에이전트. BigQuery 메타데이터 + 웹 문서를 모아 이식 가능한 Markdown 번들로 출력. 레포의 메인 산출물. | ✅ (트랙 B) |
| `agents/enrichment/` | 프로덕션 enrichment 에이전트. Dataplex 카탈로그에 메타데이터를 직접 발행(mdcode). 여러 소스(BQ·Drive·GitHub) + 다양한 LLM(vLLM 포함). | ✅ (트랙 A) |
| `agents/mdcode/` | `kcmd` CLI(Metadata as Code). 트랙 A가 카탈로그를 읽고/쓰는 도구. Node+bun으로 빌드. | (도구) |
| `samples/enrichment/` | 가장 단순한 튜토리얼. download→enrich→publish 3단계. | ✅ (트랙 C) |
| `samples/discovery/` | Knowledge Catalog 시맨틱 검색 에이전트. | ✅ (선택) |
| `toolbox/` | `agents/`를 외부 배포용으로 패키징한 사본. | (참고) |

## 실행 가능한 트랙 비교

| | 트랙 A `agents/enrichment` | 트랙 B `okf` | 트랙 C `samples/enrichment` |
|---|---|---|---|
| 목적 | Dataplex에 메타데이터 발행 | 이식형 OKF 번들 생성 | enrichment 기본 흐름 학습 |
| **LLM** | **vLLM 가능** (Vertex/Anthropic/OpenAI/vLLM) | **Gemini 전용** | Gemini (Vertex) |
| 입력 | BQ 데이터셋 / 문서 / GitHub | BQ 데이터셋 + 웹 seed URL | BQ 테이블 + 로컬 문서 |
| 출력 | `catalog/` mdcode → `kcmd push` | `bundles/` + `viz.html` | Dataplex 항목 업데이트 |
| GCP 필요 | BQ + **Dataplex** + (Drive) | **BQ만** (공개셋 가능) | BQ + **Dataplex** |
| 추가 도구 | **kcmd 빌드 필요** | 없음 | 없음 |
| 난이도 | 높음 | 낮음 | 중간 |

**중요:**
- 지금 설정하신 vLLM(`hosted_vllm/gemma-4`)은 **트랙 A에서만** 동작합니다. 트랙 B(okf)는 Gemini 전용입니다.
- **세 트랙 모두 GCP + BigQuery가 필수**입니다. vLLM은 LLM 호출만 대체할 뿐, 데이터 접근(BQ/Drive/Dataplex)은 항상 Google Cloud를 씁니다.

## 추천 학습 순서

1. **[step1 — 전체 개요와 개념](step1-overview.md)** — 트랙별 차이, 무엇을 고를지
2. **[step2 — GCP 계정과 무료 크레딧](step2-gcp-credits.md)** — 결제/크레딧/API/인증 (모든 트랙 공통 전제)
3. **[step3 — 파이썬 환경 준비](step3-python-env.md)** — 트랙별 의존성 설치
4. **[step4 — 트랙 B: OKF 번들 만들기](step4-track-okf.md)** ⭐ 가장 쉬움, 첫 실습 추천
5. **[step5 — 트랙 C: 튜토리얼 (download→enrich→publish)](step5-track-samples-enrichment.md)**
6. **[step6 — 트랙 A: agents/enrichment + vLLM](step6-track-agents-enrichment.md)** 🎯 vLLM 캡스톤
7. **[step7 — (선택) 검색 에이전트](step7-track-discovery.md)**
8. **[문제 해결 모음](troubleshooting.md)**

## 용어집

- **Dataplex / Knowledge Catalog**: GCP의 메타데이터 카탈로그 서비스. 데이터 자산(BQ 테이블 등)의 설명·스키마·문서를 보관.
- **항목(Entry) / 어스펙트(Aspect)**: 카탈로그의 한 자산이 Entry, 거기 붙는 메타데이터 조각(overview, schema 등)이 Aspect.
- **kcmd / mdcode**: "Metadata as Code". 카탈로그 상태를 로컬 YAML/Markdown 파일로 다루는 CLI(`kcmd`)와 그 포맷.
- **OKF (Open Knowledge Format)**: 특정 벤더에 묶이지 않은, Markdown+YAML 기반 지식 표현 포맷.
- **ADC (Application Default Credentials)**: `gcloud auth application-default login`으로 만드는 로컬 자격증명. 코드가 GCP API를 호출할 때 사용.
- **BigQuery**: GCP의 데이터 웨어하우스. 이 레포의 모든 트랙이 메타데이터를 읽는 대상.
