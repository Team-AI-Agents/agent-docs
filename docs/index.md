# Mac mini에서 Qwen4 실행 환경 비교와 구축

**Mac mini M2 Pro · 통합 메모리 32GB · Apple Silicon · 텍스트 실습**

첫 실습은 **oMLX + SSD N-gram Offload + 4,096토큰 + 동시 요청 1개**로 시작한다.

!!! tip "네 가지 설정은 각각 어떤 문제를 해결할까?"
    - **oMLX**는 Mac에서 모델을 불러와 API로 제공한다. Python 에이전트를 수정하고 다시 실행해도 서버는 그대로 쓸 수 있다. [더 자세한 설명 보기 · MLX와 oMLX](runtimes.md#mlx)
    - **SSD N-gram Offload**는 모델의 큰 조회표를 SSD에 두고 필요한 행만 읽는다. macOS가 메모리 부족에 대응하는 스왑과 작동 시점과 대상이 다르다. [더 자세한 설명 보기 · 오프로딩과 스왑](memory.md#offload)
    - **4,096토큰**은 지시문, 코드, 대화 이력과 답변을 합친 상한이다. 짧은 메서드 검토부터 시작해 긴 문맥에 따른 메모리 증가를 제한한다. [더 자세한 설명 보기 · 문맥 예산](memory.md#budget)
    - **동시 요청 1개**는 서버가 한 번에 한 작업만 처리한다는 뜻이다. 여러 에이전트를 만들어도 처음에는 순서대로 호출해 각 요청의 메모리와 지연을 측정한다. [더 자세한 설명 보기 · 동시성 조정](memory.md#budget)

## 왜 이 조합으로 시작할까?

1. **모델을 먼저 고정한다.** 선택한 Qwen4의 MLX 배포본을 그대로 쓰면서 N-gram 표를 SSD로 분리할 수 있는 oMLX를 선택한다.
2. **32GB에서 개발 도구가 쓸 공간을 확보한다.** [모델 카드](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp) 기준 가중치 메모리가 35.2GB에서 22.4GB로 줄어든다. 여기에 macOS, 캐시, VS Code와 Gradle의 메모리가 더해지므로 문맥과 동시 요청도 작게 시작한다.
3. **실제 작업으로 판단한다.** 같은 M2 Pro 32GB의 공개 결과는 입력 4,096토큰에서 초당 34.5토큰이었다. 당시 최대 문맥은 32,768이었다. 이번 실습에서는 짧은 코드에 답이 오는 시간과 빌드 중 메모리 압력을 우선 확인한다.

[더 자세한 설명 보기 · 모델 크기와 벤치마크 해석](memory.md)

## 네 환경은 개발 방식이 어떻게 다른가?

같은 Java 메서드를 검토하더라도 모델을 어디에서 불러오고 누가 관리하는지가 달라진다.

| 환경 | 개발 방식 | 장점 | 제약 |
| --- | --- | --- | --- |
| **oMLX** | Mac 앱에서 모델을 관리하고 Python에서 HTTP로 호출 | 선택한 모델의 SSD 설정을 관리 화면에서 제어 | Mac 중심이며 모델별 지원 확인 필요 |
| **MLX + MLX-LM** | Python 코드에서 모델과 생성 함수를 직접 호출 | 토큰 생성과 샘플링 실험이 쉬움 | 모델 호환성과 메모리 관리에 개발자가 관여 |
| **Ollama** | 모델 태그를 지정해 공통 API 호출 | 여러 OS에서 모델 교체가 간단 | 태그만으로 동일한 가중치와 가속 설정을 보장하기 어려움 |
| **llama.cpp** | GGUF 파일과 실행 옵션으로 서버 구동 | CPU·GPU 배치와 메모리 조절이 세밀함 | 별도 GGUF 모델로 다시 검증해야 함 |

[더 자세한 설명 보기 · 네 환경의 특징과 장단점](runtimes.md)

## 구축 순서 { #setup }

새 Mac에서 **모델 서버로 oMLX만 설치**해 Python이 한국어 답변을 받는 데까지 진행한다. 비교한 다른 실행 도구는 설치할 필요가 없다.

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

## 6. Python API 검증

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

응답이 안정적이고 빌드 중에도 메모리 압력이 지속적으로 높아지지 않으면 **[첫 협업 실습으로 이동](first-agent.md)**한다. 환경 변수를 설정한 터미널은 그대로 사용한다. 모델이나 설정을 바꾸면 같은 조건으로 다시 측정한다.

[공식 설치 안내](https://github.com/jundot/omlx) · [벤치마크 설정 원문](https://omlx.ai/benchmarks/performance/6z08cbkx) · [모델 카드](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp)
