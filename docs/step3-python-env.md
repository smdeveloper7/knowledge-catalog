# Step 3 — 파이썬 환경 준비

트랙마다 의존성과 설치 방식이 다릅니다. **실습할 트랙의 환경만** 준비하면 됩니다. 각 환경은 별도 venv로 격리하길 권장합니다.

> 전역 규칙상 `uv`를 선호하시면 `python3 -m venv` 대신 `uv venv` / `uv pip install`로 바꿔도 됩니다. 아래는 표준 venv 기준이며, uv 대안을 함께 표기합니다.

## 공통 사전 점검
```bash
python3 --version   # 3.11 이상 권장 (okf는 requires-python >=3.11)
gcloud --version
```

## 트랙 B — `okf` (editable 설치)

`okf/pyproject.toml` 기준. 의존성: `google-adk>=2.0`, `google-cloud-bigquery>=3.20`, `pyyaml`, `pydantic`, `markdownify`.

```bash
cd okf
python3 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install -e '.[dev]'      # dev extra = pytest
```

uv 대안:
```bash
cd okf
uv venv
uv pip install -e '.[dev]'
```

설치 확인:
```bash
.venv/bin/python -m enrichment_agent --help    # enrich / visualize 서브커맨드가 보이면 OK
```

## 트랙 C — `samples/enrichment` (env.sh가 자동 설치)

`samples/enrichment/src/env.sh`가 venv 생성·활성화·설치를 한 번에 처리합니다. **반드시 `src/`에서 source** 해야 합니다(상대 경로 `../sample/docs` 사용).

```bash
cd samples/enrichment/src
source env.sh --install     # .venv 생성 + requirements.txt 설치 + 환경변수 export
```

`env.sh`가 하는 일:
- `.venv` 생성·활성화, `--install` 시 `pip install -r requirements.txt`
- `GOOGLE_GENAI_USE_VERTEXAI=True` (Vertex 강제)
- `KC_ENRICH_SAMPLE_PROJECT=$(gcloud config get-value project)` ← 프로젝트 미설정이면 에러 종료
- `KC_ENRICH_SRC_DIR`, `KC_ENRICH_SAMPLE_DOCS_DIR` 설정

> 의존성: `google-adk`, `google-auth`, `google-cloud-bigquery`, `google-cloud-dataplex`, `mcp[cli]`, `pyyaml` (`samples/enrichment/src/requirements.txt`).

## 트랙 A — `agents/enrichment` (pip + kcmd 빌드)

두 가지를 준비합니다: ① 파이썬 의존성, ② `kcmd` 바이너리 빌드.

### ① 파이썬 의존성
```bash
python3 -m venv ~/.venv/kc-enrich
source ~/.venv/kc-enrich/bin/activate
pip install -r agents/enrichment/src/requirements.txt
```

주요 의존성(`agents/enrichment/src/requirements.txt`): `google-adk`, `google-genai`, `google-api-python-client`, `google-auth`, `google-cloud-bigquery`, `litellm`(비-Vertex 모델용), `python-dotenv`(.env 로딩), `pypdf`, `pyyaml`, `requests`, `absl-py`. (`mcp`는 GitHub 로컬 MCP 쓸 때만.)

### ② kcmd 빌드 (Node + bun)

`agents/mdcode/package.json`의 build 스크립트는 **bun**으로 단일 실행파일을 컴파일합니다(bun은 devDependency라 `npm install`이 같이 받음).

```bash
cd agents/mdcode
npm install          # bun, typescript 등 devDeps 설치
npm run build        # build:libts(tsc) + build:tool(bun --compile) → dist/kcmd
cd ../..
```

빌드 결과는 `agents/mdcode/dist/kcmd`. 에이전트는 이 경로를 자동 탐색하거나 `KCMD_BIN` 환경변수로 지정할 수 있습니다.

확인:
```bash
./agents/mdcode/dist/kcmd --version
```

## 트랙 discovery(선택) — `samples/discovery`
```bash
python3 -m venv /tmp/kcsearch
source /tmp/kcsearch/bin/activate
cd samples/discovery
pip install -r requirements.txt    # google-adk, google-cloud-dataplex, google-api-core
```

## ✅ 성공 기준
- 선택한 트랙의 `--help` 또는 import가 에러 없이 동작.
- (트랙 A) `dist/kcmd --version`이 버전을 출력.

## 다음 단계
→ [step4 — 트랙 B: OKF 번들 만들기](step4-track-okf.md) (가장 쉬운 첫 실습)
