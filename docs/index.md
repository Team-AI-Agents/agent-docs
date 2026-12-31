# Codex와 로컬 에이전트 협업 환경 구축 가이드

이 가이드의 목표는 **Codex가 업무에 필요한 로컬 에이전트를 만들고 실행한 뒤, 그 결과를 검증할 수 있는 환경**을 구축하는 것이다.

Codex는 요구사항을 분석하고 여러 근거를 종합해 다음 조치를 결정한다. 로컬 에이전트는 정해진 범위에서 자료 수집이나 분류처럼 반복되는 작업을 수행하고 결과와 근거를 돌려준다. 같은 업무를 다시 맡길 때는 검증된 에이전트를 재사용한다.

먼저 업무에 맞는 로컬 언어 모델을 선택하고 추론 서버를 구성한다. 이어서 [Codex로 Python 에이전트를 만들고](first-agent.md#create), LangGraph로 실행 절차를 정한 뒤 MCP를 통해 Codex에서 호출한다.

## Codex의 작업 위임과 로컬 에이전트 실행 절차

```mermaid
flowchart TD
    A["사용자 · 업무 목표와 허용 범위 지정"] --> B["Codex · 요청 분석과 위임할 작업 선정"]
    B --> C{"재사용할 에이전트가 있는가?"}
    C -->|없음| D["Codex · 에이전트 작성 및 테스트"]
    C -->|있음| E["Codex · 로컬 에이전트 호출"]
    D -->|테스트 통과| E
    D -->|실패| H["실행 보류 및 원인 확인"]
    E --> F["로컬 에이전트 · 작업 수행 및 근거 반환"]
    F --> G{"Codex · 결과를 뒷받침할 근거가 충분한가?"}
    G -->|아니요| J["판단 보류 및 추가 확인"]
    G -->|예| I["결과 보고 및 허용된 후속 작업 수행"]
```

### 업무별 역할 분담 예시

| 업무 | 로컬 에이전트에 맡기는 일 | Codex가 판단할 일 |
| --- | --- | --- |
| MicroServer 테스트 | 지정된 테스트에서 검증문과 파일명을 반환한다. | 해당 검증문이 어느 서비스에 적용되는지, 다른 테스트가 이미 다루는지 확인한다. |
| 광고 메일 정리 | 제목과 보존 규칙으로 광고 후보를 추린다. | 분류 기준과 예외를 설계하고 오분류 사례를 검토한다. 실제 이동은 사람이 승인한다. |

## 무엇을 준비해야 할까? { #components }

### Codex, 로컬 에이전트, 로컬 LLM의 역할

- **Codex**는 개발 요청을 해석하고 코드와 도구를 다루는 AI 코딩 에이전트다. 맡길 작업을 정하고 필요한 에이전트를 만들거나 재사용한 뒤 결과를 검증한다. [더 자세한 설명 보기 · Codex의 역할과 작업 위임 기준](concepts.md#codex)
- **로컬 에이전트**는 내 장비에서 정해진 권한으로 도구를 실행하고 결과를 검사하는 프로그램이다. 업무별로 입력 범위와 멈출 조건을 정한다. [더 자세한 설명 보기 · 로컬 에이전트의 구성과 동작 원리](concepts.md#local-agent)
- **로컬 LLM**은 내 장비에서 추론을 수행하는 대규모 언어 모델이다. 에이전트가 전달한 자료를 해석해 답변이나 분류 결과를 생성한다. [더 자세한 설명 보기 · 로컬 LLM과 에이전트의 차이](concepts.md#local-llm)

### 구현과 연결에 필요한 기술

- **Python**은 에이전트의 동작을 구현하는 프로그래밍 언어다. 파일을 읽고 모델을 호출한 뒤 응답을 검사하는 규칙을 작성한다. [더 자세한 설명 보기 · Python과 에이전트 구현](concepts.md#python)
- **추론 서버**는 모델을 불러와 다른 프로그램의 요청을 처리하는 서비스다. 이번 구성에서는 oMLX가 Qwen4를 실행한다. [더 자세한 설명 보기 · 추론 서버와 모델 API](concepts.md#inference)
- **LangGraph**는 작업 상태와 단계 전환 규칙을 그래프로 표현하는 라이브러리다. 결과에 따라 재시도와 종료를 구분할 때 사용한다. [더 자세한 설명 보기 · LangGraph의 상태와 실행 흐름](concepts.md#langgraph)
- **MCP**는 AI 애플리케이션과 외부 도구 사이의 통신 규약이다. Codex가 로컬 에이전트의 기능을 도구로 호출할 때 사용한다. [더 자세한 설명 보기 · MCP로 Codex와 로컬 도구 연결하기](concepts.md#mcp)
- **벡터 DB**는 의미가 비슷한 자료를 찾기 위해 벡터를 저장하고 검색하는 데이터베이스다. 대상 파일이 정해진 이번 실습에서는 생략한다. [더 자세한 설명 보기 · 벡터 DB가 필요한 경우](concepts.md#vector-db)

**구축 순서**는 로컬 모델 API 확인 → Python 에이전트 작성과 단독 시험 → LangGraph로 재시도 제어 → MCP로 Codex에 연결 → 실제 프로젝트 검증이다. 모델 API를 먼저 확인하면 나중에 결과가 이상할 때 모델 연결 문제와 에이전트 코드 문제를 구분하기 쉽다.

## 로컬 LLM은 어떤 기준으로 고를까? { #model }

정확한 파일명 검색에는 일반 코드로 충분하다. 모델을 쓰는 부분은 후보 검증문 중 질문의 의미에 맞는 줄을 고르거나, 메일 제목이 광고인지 해석하는 일이다. 이 작업을 기준으로 모델을 고른다.

| 판단 기준 | 확인 방법 |
| --- | --- |
| 작업 정확도 | 정답을 아는 Java 예제와 애매한 메일 제목을 준비한다. 없는 근거를 만들어 내거나 보존할 메일을 광고로 분류하는지 확인한다. |
| 장비 여유 | 모델을 실행한 채 VS Code와 Gradle을 사용한다. 빌드 중 메모리 압력과 스왑 증가를 관찰한다. |
| 응답 시간 | 동일한 입력으로 첫 응답과 전체 완료 시간을 구분해 측정한다. 재시도 시간도 포함한다. |
| 연결과 교체 | Python에서 모델 ID를 지정해 호출하고, 다른 모델로 바꿔도 같은 결과 검사 코드를 쓸 수 있는지 본다. |

### 현재 장비에 기준을 적용한 결과

사용 가능한 장비는 **Mac mini M2 Pro, 통합 메모리 32GB**다. 이 장비에서는 아래 조합으로 작업 정확도와 개발 도구 병행 가능성을 검증한다. 장비가 달라지면 같은 평가 기준으로 모델과 실행 환경을 다시 선택할 수 있다.

!!! tip "모델과 실행 설정을 읽는 법"
    - **Qwen4**는 이번에 평가할 언어 모델 제품군이다. 후보는 `Qwen4-35B-A3B-oQ4e-mtp`다. 이 배포본에는 메모리를 줄일 수 있는 설정과 같은 급의 장비에서 측정한 자료가 있다. [더 자세한 설명 보기 · 모델 이름과 크기](memory.md#weights)
    - **oMLX**는 Apple Silicon용 MLX 기반 로컬 추론 서버다. 선택한 모델의 메모리 설정을 관리하고 Python에서 공통 API로 호출할 수 있어 채택했다. [더 자세한 설명 보기 · oMLX와 추론 서버의 역할](llm-basics.md#omlx)
    - **SSD N-gram Offload**는 모델의 토큰 조합 조회표를 SSD에 두는 메모리 관리 방식이다. 필요한 행만 읽어 가중치의 메모리 사용량을 약 35.2GB에서 22.4GB로 줄인다. [더 자세한 설명 보기 · 스왑과의 차이](memory.md#offload)
    - **문맥 길이**는 한 요청에서 입력과 생성을 합쳐 다룰 수 있는 토큰 수의 상한이다. 짧은 테스트 코드 검토를 기준으로 4,096토큰을 배정한다. [더 자세한 설명 보기 · 토큰 배분](memory.md#budget)
    - **동시 요청 수**는 서버가 동시에 처리하는 요청의 개수다. 요청별 메모리와 지연을 따로 측정하기 위해 처음에는 1개로 제한한다. [더 자세한 설명 보기 · 동시성 조정](memory.md#budget)

공개 측정의 **34.5토큰/초**는 입력이 4,096토큰일 때의 생성 속도다. 최대 문맥은 32,768이었다. 이번 설정에서 같은 수치가 나오는지, 실제 검토가 정확한지는 따로 측정한다. [더 자세한 설명 보기 · 벤치마크 해석](memory.md#performance)

## 네 환경은 개발 방식이 어떻게 다른가?

비교 기준은 **누가 모델을 불러오고 실행을 관리하는가**다. MLX-LM은 Python에서 직접 호출하고, 나머지 세 방식은 별도의 서버에 요청하는 구성으로 비교한다.

[먼저 읽기 · 로컬 LLM 실행 환경의 이해](llm-basics.md)

| 환경 | 개발 방식 | 장점 | 제약 |
| --- | --- | --- | --- |
| **oMLX** | Mac 앱에서 모델을 관리하고 Python에서 HTTP로 호출 | 선택한 모델의 SSD 설정을 관리 화면에서 제어 | Mac 중심이며 모델별 지원 확인 필요 |
| **MLX + MLX-LM** | Python 코드에서 모델과 생성 함수를 직접 호출 | 토큰 생성과 샘플링 실험이 쉬움 | 모델 호환성과 메모리 관리에 개발자가 관여 |
| **Ollama** | 모델 태그를 지정해 공통 API 호출 | 여러 OS에서 모델 교체가 간단 | 태그만으로 동일한 가중치와 가속 설정을 보장하기 어려움 |
| **llama.cpp** | GGUF 파일과 실행 옵션으로 서버 구동 | CPU·GPU 배치와 메모리 조절이 세밀함 | 별도 GGUF 모델로 다시 검증해야 함 |

[더 자세한 설명 보기 · 네 환경의 특징과 장단점](runtimes.md)

## 로컬 모델 API 구축 순서 { #setup }

전체 협업 과정 중 **로컬 모델 API를 준비하는 단계**다. 아래 일곱 단계를 마치면 Python에서 모델에 질문할 수 있다. 이미 API가 준비돼 있다면 [6단계에서 연결을 확인](#api)하고 [Codex와 에이전트 만들기](first-agent.md)로 넘어간다.

```mermaid
flowchart TD
    A["1. Mac 사양과 포트 확인"] --> B["2. oMLX 설치와 서버 시작"]
    B --> C["3. Qwen4 모델 다운로드"]
    C --> D["4. 메모리와 요청 한도 설정"]
    D --> E["5. 모델 적재와 채팅 확인"]
    E --> F["6. Python API 검증"]
    F --> G{"7. 개발 도구와 함께 안정적인가?"}
    G -->|예| H["첫 에이전트 실습"]
    G -->|아니요| D
```

!!! tip "iPad에서 읽고 Mac에서 실행하기"
    설치와 명령 실행은 Mac mini에서 한다. `127.0.0.1`은 접속하는 기기 자신을 가리킨다. 아래 관리 화면 링크도 Mac에서 연다.

## 1. Mac 사양과 포트 확인

Mac의 터미널에서 아래 명령을 실행한다. Apple Silicon 네이티브 셸은 `arm64`로 표시된다. GPU 코어 수까지 확인하면 벤치마크와 하드웨어 조건을 대조할 수 있다.

```bash
uname -m
python3 --version
sw_vers -productVersion
system_profiler SPDisplaysDataType
df -h "$HOME"
lsof -nP -iTCP:8081 -sTCP:LISTEN
```

모델 파일과 임시 공간을 고려해 디스크 여유는 50GB 이상을 권장한다. 마지막 명령에 다른 프로세스가 보이면 빈 포트를 골라 아래 주소도 바꾼다. MicroServer 문서 서버와 포트가 겹치지 않도록 이번 실습에서는 **8081**을 사용한다.

**완료 기준** — `arm64`, Python 3 버전, 디스크 여유와 사용할 포트를 확인했다. Python 3가 없다면 [macOS용 Python](https://www.python.org/downloads/macos/)을 설치한 뒤 새 터미널에서 버전을 확인한다.

## 2. oMLX 설치와 서버 시작

1. [oMLX 공식 릴리스](https://github.com/jundot/omlx/releases)에서 현재 macOS와 호환되고 Qwen4를 지원하는 안정판 DMG를 받는다. 공개 측정에 쓰인 RC 버전은 비교용 기록이다.
2. 앱을 Applications에 옮겨 실행한다. 초기 안내에서 내부 SSD의 모델 폴더를 지정한다. 기본 경로는 `~/.omlx/models`다.
3. 서버 설정에서 주소를 `127.0.0.1`, 포트를 `8081`로 지정하고 시작한다. 기본 포트가 이미 사용 중이면 메뉴 막대 앱의 설정에서 포트를 바꾼 뒤 재시작한다.

**완료 기준** — Mac 브라우저에서 [oMLX 관리 화면](http://127.0.0.1:8081/admin)이 열린다.

## 3. Qwen4 모델 다운로드

Mac에서 [관리 화면](http://127.0.0.1:8081/admin)을 열고 모델 다운로드에서 아래 저장소 ID를 검색한다. 다른 4비트 텍스트 전용 모델과 혼동하지 않도록 끝의 `-mtp`까지 확인한다.

```text
mlx-community/Qwen4-35B-A3B-oQ4e-mtp
```

**완료 기준** — 다운로드가 끝나고 모델 목록에 정확한 ID가 표시된다. 자동 적재는 꺼 두고 먼저 설정을 확인한다.

## 4. 메모리와 요청 한도 설정 { #settings }

| 설정 위치 | 항목 | 첫 실습 값 |
| --- | --- | --- |
| 모델 | SSD N-gram Offload | 켬 |
| 모델 | 최대 문맥 | 4,096 |
| 서버 | 최대 동시 요청 | 1 |
| 모델 | Thinking | 끔 |
| API 요청 | 최대 출력 | 256토큰 |

!!! warning "모델 코드를 확인한 뒤 적재한다"
    [모델 카드와 파일 이력](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp/tree/main)에 있는 토크나이저와 채팅 템플릿 코드를 검토하고 리비전을 기록한다. [모델 카드](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp)에 따르면 oMLX 0.8.6부터는 별도의 Trust Remote Code 설정 없이도 해당 코드가 로드된다. 이전 버전에서 허용이 필요하면 검토한 모델에 한해 결정한다. 출처를 확인할 수 없다면 적재를 보류한다.

**완료 기준** — 저장 후 설정을 다시 열어 값을 확인한다. SSD N-gram 옵션이 보이지 않으면 적재를 멈추고 모델 ID와 앱 버전을 확인한다. SSD 프롬프트 캐시로 대체할 수 없다.

## 5. 모델 적재와 채팅 확인

1. 모델을 불러온다. 설정 전에 적재했다면 해제한 뒤 다시 불러온다.
2. 관리 화면과 로그에서 SSD N-gram 적용 상태를 확인한다. Mac의 **활성 상태 보기 → 메모리**에서 메모리 압력과 스왑 사용량을 기록한다.
3. [내장 채팅](http://127.0.0.1:8081/admin/chat)에 “Java에서 null 검사가 필요한 이유를 한 문장으로 설명해 줘.”라고 입력한다.

**완료 기준** — 오프로딩이 적용되고 한국어 답변이 나온다. Lightning MTP와 FP16 Activations는 현재 값을 기록해 두고 7단계에서 하나씩 변경한다.

## 6. Python API 검증 { #api }

Mac의 zsh에서 실행한다. API 키를 설정했다면 아래 입력 프롬프트에만 붙여 넣는다. 인증을 사용하지 않는 로컬 서버에서는 Enter로 넘긴다. 키를 코드나 Git에 기록하지 않는다.

```bash
export LOCAL_LLM_URL=http://127.0.0.1:8081/v1
read -rs 'LOCAL_LLM_KEY?로컬 API 키 (없으면 Enter) > '
echo
export LOCAL_LLM_KEY
auth=()
if [[ -n "$LOCAL_LLM_KEY" ]]; then
  auth=(-H "Authorization: Bearer $LOCAL_LLM_KEY")
fi
curl -fsS "${auth[@]}" "$LOCAL_LLM_URL/models" | python3 -m json.tool
```

응답의 `data` 목록에서 해당 모델의 `id`를 복사한다. 다운로드에 쓴 저장소 이름과 API에 노출되는 ID는 다를 수 있다. **같은 터미널**에서 다음을 실행하고 복사한 ID를 입력한다.

```bash
read -r 'LOCAL_LLM_MODEL?서버가 표시한 모델 ID > '
export LOCAL_LLM_MODEL
python3 - <<'PY'
import json, os, time
from urllib.request import Request, urlopen

headers = {"Content-Type": "application/json"}
if os.getenv("LOCAL_LLM_KEY"):
    headers["Authorization"] = "Bearer " + os.environ["LOCAL_LLM_KEY"]
body = {
    "model": os.environ["LOCAL_LLM_MODEL"],
    "messages": [{"role": "user", "content": "Java에서 null 검사 목적을 한 문장으로 설명해 줘."}],
    "temperature": 0, "max_tokens": 256, "stream": False
}
req = Request(os.environ["LOCAL_LLM_URL"] + "/chat/completions",
              data=json.dumps(body).encode(), headers=headers)
start = time.monotonic()
with urlopen(req, timeout=180) as response:
    result = json.load(response)
choice = result["choices"][0]
print("응답 모델", result.get("model", body["model"]))
print(choice["message"].get("content"), choice.get("finish_reason"))
print("전체 응답 시간(초)", round(time.monotonic() - start, 2))
print(result.get("usage", {}))
PY
```

**통과 기준** — 모델 ID, 실제 한글 답변, 전체 응답 시간을 모두 확인한다. 이 코드는 비스트리밍 요청이라 전체 시간만 측정한다. 첫 토큰 지연과 생성 속도는 관리 화면의 벤치마크에서 별도로 확인한다.

## 7. 개발 도구와 함께 안정성 확인

같은 질문으로 한 번 예열한 뒤 세 번 실행해 전체 응답 시간의 중앙값을 기록한다. 개발 도구가 아직 없다면 첫 번째 열만 채운다. 개발 환경을 준비한 뒤 VS Code에서 MicroServer 프로젝트를 열고 Gradle 테스트를 실행하면서 측정한다. MTP 효과를 확인할 때는 다른 설정을 고정하고 MTP만 바꾼다.

| 기록 항목 | 모델만 실행 | 개발 도구와 함께 실행 |
| --- | --- | --- |
| 앱 버전 · 모델 리비전 · MTP | 직접 기록 | 동일 조건 확인 |
| 첫 토큰 지연 · 생성 속도 | 벤치마크 | 벤치마크 |
| 한글 답변 · 전체 소요 시간 | 3회 중앙값 | 3회 중앙값 |
| 메모리 압력 · 스왑 변화 | 실행 전후 | 빌드 전후 |

| 증상 | 먼저 확인할 사항 |
| --- | --- |
| 연결 거부 또는 다른 페이지 응답 | 앱 실행 상태, 8081 포트와 8000번 문서 서버 충돌을 확인한다. |
| 401 또는 모델을 찾지 못함 | API 키와 모델 목록에서 복사한 ID를 확인한다. |
| 답변이 비거나 중간에 끊김 | Thinking과 출력 상한, 입력 길이, 종료 사유를 확인한다. |
| 메모리 압력이 높거나 스왑이 계속 증가 | 모델을 해제하고 SSD 설정, 다른 모델 적재 여부, 동시 요청 수를 확인한다. 개발 도구를 함께 띄울 수 없다면 작은 모델로 작업을 나눈다. |

**완료 기준** — 한국어 응답이 안정적이고 빌드 중에도 메모리 압력이 지속적으로 높아지지 않는다. 다음으로 [Codex에 검증문 수집 에이전트 작성을 요청한다](first-agent.md). 환경 변수를 설정한 터미널은 그대로 사용한다. 모델이나 설정을 바꾸면 같은 조건으로 다시 측정한다.

[공식 설치 안내](https://github.com/jundot/omlx) · [벤치마크 설정 원문](https://omlx.ai/benchmarks/performance/6z08cbkx) · [모델 카드](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp)
