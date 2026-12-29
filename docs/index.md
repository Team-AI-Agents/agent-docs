# Mac mini에서 Qwen4 실행 환경 선택하기

**Mac mini M2 Pro · 통합 메모리 32GB · 텍스트 중심 개발 실습**

2026년 12월 29일 기준

첫 실습에서는 **oMLX + SSD N-gram Offload + 4,096토큰 + 동시 요청 1개**로 시작한다. 선택한 모델의 가중치를 그대로 사용하면서 메모리를 줄일 수 있고, 같은 칩과 메모리를 사용한 공개 측정값이 있다. 이 페이지의 목표는 **Mac에서 Python이 호출할 수 있는 로컬 API 하나를 검증하는 것**이다.

!!! tip "iPad에서 읽고 Mac에서 실행하기"
    지금은 비교표와 메모리 조건을 읽고 실행 방식을 고르면 된다. 설치와 명령 실행은 Mac mini에서 한다. 아래의 `127.0.0.1`은 명령을 실행하는 기기 자신을 가리킨다. iPad에서 같은 주소를 열어도 Mac의 모델에 연결되지 않는다.

## 1. 선택할 때 가장 중요한 세 가지

1. **파일이 같은가?** 이 가이드의 기준은 [mlx-community/Qwen4-35B-A3B-oQ4e-mtp](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp)다. 같은 Qwen4라도 GGUF, MLX, Ollama 태그에 따라 가중치와 가속 기능이 달라진다.
2. **개발 도구까지 함께 실행되는가?** 서버 시작 후 실제 코드를 입력하고 VS Code와 Gradle을 실행한 상태에서 메모리 압력과 스왑 증가를 확인한다.
3. **한 작업을 끝내는 데 얼마나 걸리는가?** 코드 검토는 긴 입력에 짧은 답을 요구한다. 모델이 답을 생성하는 속도와 첫 글자가 나오기까지 걸리는 시간을 따로 본다.

| 선택지 | 강점 | 이 모델로 시작할 때의 제약 |
| --- | --- | --- |
| **oMLX** | Mac 앱, 모델별 설정, SSD 오프로딩, MTP, 벤치마크를 한곳에서 관리 | 모델 코드 검토와 메모리 설정이 필요하다. 버전별 옵션을 확인해야 한다. |
| **Ollama** | 설치, 모델 전환, 기존 도구 연동이 간단하다. 여러 OS에 같은 호출 방식을 쓰기 좋다. | 공식 Qwen4 태그는 이 체크포인트와 구성이 다르다. 같은 오프로딩과 MTP 적용 여부를 별도로 확인해야 한다. |
| **MLX + MLX-LM** | Python에서 생성 과정과 캐시를 직접 실험하기 좋다. | 모델 로더와 버전 호환성, 메모리 관리, 서버 운영을 직접 검증해야 한다. |
| **llama.cpp** | Metal 가속과 GGUF의 세밀한 로딩 옵션을 제공한다. 다른 운영체제로 옮기기 쉽다. | GGUF 배포본을 별도로 선택해야 한다. 기존 MLX 가중치를 그대로 지정할 수 없다. |

## 2. 왜 32GB에서 오프로딩이 필요한가

`35B-A3B`는 주 모델의 약 350억 파라미터 가운데 토큰마다 약 30억이 활성화된다는 뜻이다. 매번 계산에 쓰지 않는 가중치도 보관할 곳은 필요하다. 이 모델에는 앞선 토큰 조합을 조회하는 큰 N-gram 표와 여러 후속 토큰을 예측하는 MTP 모듈도 있다. `oQ4e`는 혼합 정밀도 양자화 방식으로, 모델 전체의 실효 평균은 약 4.96비트다.

| [모델 카드](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp) 기준 | 메모리에 두는 가중치 | 의미 |
| --- | --- | --- |
| N-gram 표까지 메모리에 적재 | 35.2GB · 32.8GiB | 가중치만으로도 32GB 장비에 부담이 크다. |
| SSD N-gram Offload 사용 | 22.4GB · 20.9GiB | 약 12.8GB의 표를 SSD에 두고 필요한 행을 읽는다. |

Apple Silicon에서는 CPU와 GPU가 같은 메모리를 공유한다. 위 수치에 대화 기록을 위한 KV 캐시와 실행 버퍼, macOS, IDE, JVM 사용량이 추가된다. **22.4GB는 전체 시스템 사용량이 아니다.** SSD로 읽는 비용도 생기므로 첫 실습은 내부 SSD에서 진행한다. 모델 파일의 디스크 용량은 오프로딩을 켜도 줄지 않는다.

!!! warning "비슷한 이름의 설정을 구분한다"
    SSD 프롬프트 캐시는 계산한 입력을 재사용한다. SSD N-gram Offload는 모델의 큰 조회 표를 메모리에서 덜어낸다. 이 실습에 필요한 옵션은 후자이며 설정 키는 `qwen4_ple_ssd_offload`다. 전문가 가중치 오프로딩과도 별개다.

## 3. 34.5토큰/초를 어떻게 해석할까

[2026년 12월 17일 공개 벤치마크](https://omlx.ai/benchmarks/performance/6z08cbkx)는 M2 Pro 16코어 GPU, 메모리 32GB, macOS 15.8.4, oMLX 0.8.6rc2 환경에서 Python 코드를 입력했다. 이 Mac에서 직접 측정한 결과는 아니다.

| 입력 길이 | 입력 처리 PP | 응답 생성 TG | 최대 메모리 |
| --- | ---: | ---: | ---: |
| 1,024토큰 | 392.4토큰/초 | 51.4토큰/초 | 22.2GB |
| 4,096토큰 | 451.3토큰/초 | **34.5토큰/초** | **22.6GB** |

4K 입력에서 첫 토큰 지연 시간(TTFT)은 **9.075초**였다. 같은 조건에서 100토큰을 받는다면 첫 토큰 이후 약 99 ÷ 34.5초가 더 필요하므로 대략 12초다. 실제로는 캐시, 추론 토큰, 도구 호출, 다른 앱 부하에 따라 달라진다. 검증문 한 줄을 찾는 작업에서는 파일 전체를 보내기보다 후보 몇 줄만 전달하는 편이 유리하다.

### 측정용 4K와 실습용 4K

| 항목 | 공개 결과의 조건 | 첫 실습 권장값 |
| --- | --- | --- |
| 최대 문맥 | 32,768 | 4,096 |
| 입력 | 4,096토큰 | 지시·템플릿·코드 포함 약 3,000 이하 |
| 출력 | 설정 상한 32,768 | 요청당 256부터 시작 |
| 가속 | SSD N-gram, Lightning MTP, FP16 활성화 | SSD N-gram 필수, MTP와 FP16은 지원 시 켜고 비교 |
| 추론 및 샘플링 | Thinking 켬, 온도 1, top_p 0.95, top_k 20 | 짧은 분류는 Thinking 끔, 온도 0부터 시험 |

**4,096토큰으로 상한을 정하면 입력 4,096개를 채운 뒤 답변을 추가할 수 없다.** 예를 들어 입력 3,000개와 출력 256개를 쓰면 840개가 남는다. 도구 설명과 추론 토큰도 예산에 포함한다. 공개 결과를 재현할 때만 해당 페이지의 레시피와 앱 버전을 대조한다. 일상용 설정과 같은 결과를 기대하지 않는다.

## 4. 네 환경은 개발 방식이 어떻게 다른가

### oMLX로 모델 서버를 운영할 때

맥 메뉴 막대 앱과 관리 화면에서 다운로드, 적재, 해제, 모델별 설정, 벤치마크를 관리한다. Python 에이전트가 종료돼도 모델을 유지할 수 있다. 특히 이 체크포인트는 모델 카드에 32GB에서 중요한 SSD 설정과 MTP 가중치가 명시돼 있다.

여러 에이전트가 동시에 긴 입력을 보내면 캐시와 버퍼가 늘어난다. 처음에는 하나의 서버에 소스 분석과 메일 분류를 순차 요청한다. macOS 전용 설정이 많아 Linux로 옮기려면 추론 서버를 다시 선정해야 한다.

### Ollama로 여러 모델을 번갈아 쓸 때

이미 설치돼 있으면 아래 세 명령으로 설치 버전, 디스크에 있는 모델, 현재 적재된 모델을 구분할 수 있다.

```bash
ollama --version
ollama list
ollama ps
```

기존 도구와 연동하기 쉽고 예제도 많다. Apple Silicon에서도 가속을 쓸 수 있으며 일부 태그는 MLX를 사용한다. [공식 태그 목록](https://ollama.com/library/qwen4/tags)의 기본 Qwen4는 약 37GB다. 이는 배포 파일 크기다. 해당 태그를 내려받는다고 선택한 oQ4e-mtp의 로딩 조건이 재현되지는 않는다. 이미 보유한 소형 모델로 API 연동만 시험하거나 여러 운영체제에서 같은 모델을 관리할 때 좋은 선택이다.

### MLX를 Python에서 직접 사용할 때

[MLX](https://github.com/ml-explore/mlx)는 Apple의 배열 연산 프레임워크다. [MLX-LM](https://github.com/ml-explore/mlx-lm)은 모델 로딩·생성 도구를 제공한다. oMLX도 MLX를 활용한다. 선택의 핵심은 모델의 실행 과정을 Python 코드에서 얼마나 직접 관리할지다.

토큰별 출력이나 샘플링을 실험할 때 직접 호출이 편하다. 반면 서버 재시작, 큐 관리, 모델 해제와 같은 책임이 늘어난다. MLX 형식이라도 이 체크포인트의 토크나이저, N-gram 오프로딩, MTP가 모두 활성화되는지는 별도 확인해야 한다. 메모리 절감 경로를 확인하기 전에는 전체 가중치 적재를 시도하지 않는다.

### llama.cpp로 GGUF를 실행할 때

[llama.cpp](https://github.com/ggml-org/llama.cpp)는 Apple Metal을 지원하며, GGUF 모델을 CPU와 GPU에 어떻게 배치할지 조정하기 좋다. [서버 옵션](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)의 지연 로딩은 일부 텐서를 필요할 때 읽도록 한다. 모델 파일이 바뀌므로 별도 비교 실험으로 기록한다.

??? example "대안 실험 · 이미 GGUF를 보유한 경우"
    oMLX에서 모델을 먼저 해제한다. [Qwen4 GGUF 배포본](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) 중 사용한 양자화 이름과 버전을 기록한다. 아래 경로는 보유한 실제 GGUF 파일로 바꾼다.

    ```bash
    brew install llama.cpp
    llama-server --help | grep -E 'lazy-mode|load-mode'
    llama-server -m "/path/to/model.gguf" --alias local-qwen \
      --host 127.0.0.1 --port 8081 --ctx-size 4096 \
      --parallel 1 --load-mode mmap --lazy-mode auto
    ```

    통합 CLI가 설치된 경우 `llama-server` 대신 `llama serve`를 사용한다. 같은 질문으로 메모리와 결과를 비교하되 실험에서 바뀐 모델 형식과 가속 옵션을 기록한다.

## 5. Mac mini에 oMLX 구성하기

### 설치 전 확인

Mac의 터미널에서 아래 명령을 실행한다. Apple Silicon 네이티브 셸은 `arm64`로 표시된다. GPU 코어 수까지 확인하면 벤치마크와 하드웨어 조건을 대조할 수 있다.

```bash
uname -m
sw_vers -productVersion
system_profiler SPDisplaysDataType
df -h "$HOME"
lsof -nP -iTCP:8081 -sTCP:LISTEN
```

모델 파일과 임시 공간을 고려해 디스크 여유는 50GB 이상을 권장한다. 마지막 명령에 다른 프로세스가 보이면 빈 포트를 골라 아래 주소도 바꾼다. 기존 MicroServer 문서 서버가 8000번을 사용하므로 oMLX 기본 포트인 8000 대신 **8081**을 사용한다.

### 앱 설치와 모델 다운로드

1. [oMLX 공식 릴리스](https://github.com/jundot/omlx/releases)에서 현재 macOS와 호환되고 Qwen4를 지원하는 안정판 DMG를 받는다. 공개 측정에 쓰인 RC 버전은 비교용 기록이다.
2. 앱을 Applications에 옮겨 실행한다. 초기 안내에서 내부 SSD의 모델 폴더를 지정한다. 기본 경로는 `~/.omlx/models`다.
3. 서버 설정에서 주소를 `127.0.0.1`, 포트를 `8081`로 지정하고 시작한다. 기본 포트가 이미 사용 중이면 메뉴 막대 앱의 설정에서 포트를 바꾼 뒤 재시작한다.
4. Mac에서 [관리 화면](http://127.0.0.1:8081/admin)을 열고 모델 다운로드에서 아래 저장소 ID를 검색한다. 다른 4비트 텍스트 전용 모델과 혼동하지 않도록 끝의 `-mtp`까지 확인한다.

```text
mlx-community/Qwen4-35B-A3B-oQ4e-mtp
```

### 모델 적재 전에 설정할 항목

!!! warning "Trust Remote Code는 모델 저장소의 Python 코드를 실행한다"
    이 모델의 토크나이저와 채팅 템플릿은 저장소 코드를 사용한다. [배포 파일과 변경 이력](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp/tree/main)에서 출처와 실행 코드를 검토하고 확인한 리비전을 기록한다. 신뢰할 수 있을 때 해당 모델에 한해 허용한다. 검토가 어렵다면 적재를 보류한다.

1. 모델별 설정에서 **SSD N-gram Offload**를 켠다. 옵션이 없으면 앱 버전과 모델 ID부터 확인한다.
2. 최대 문맥은 4,096으로, 서버 동시 요청은 1로 설정한다. 텍스트 실습은 Thinking을 끄고 시작한다.
3. Lightning MTP와 FP16 Activations가 제공되면 켠다. MTP는 여러 토큰 후보를 미리 예측하고 검증한다. 파일명만으로 실제 가속 여부를 판단하지 않는다.
4. 저장하고 모델을 불러온다. 이미 적재했다면 해제 후 다시 적재한다. 대시보드와 로그에서 오프로딩 적용 및 메모리 사용량을 확인한다.
5. [내장 채팅](http://127.0.0.1:8081/admin/chat)에서 짧은 한국어 질문을 보낸다. 정상 응답이 오면 HTTP 연결을 검증한다.

## 6. 로컬 API 검증하기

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
print(choice["message"].get("content"), choice.get("finish_reason"))
print("전체 응답 시간(초)", round(time.monotonic() - start, 2))
print(result.get("usage", {}))
PY
```

**통과 기준** — 모델 ID, 실제 한글 답변, 전체 응답 시간을 모두 확인한다. 이 코드는 비스트리밍 요청이라 전체 시간만 측정한다. 첫 토큰 지연과 생성 속도는 관리 화면의 벤치마크에서 별도로 확인한다.

## 7. 에이전트에 연결하기 전에 검증하기

같은 질문을 한 번 예열한 뒤 세 번 실행해 중앙값을 기록한다. 다음으로 VS Code와 Gradle 테스트를 실행한 상태에서 반복한다. MTP 효과를 확인할 때는 다른 설정을 고정하고 MTP만 바꾼다.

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

응답이 안정적이고 빌드 중에도 메모리 압력이 지속적으로 높아지지 않으면 **[첫 협업 실습으로 이동](first-agent.md)**한다. 환경 변수를 설정한 터미널은 그대로 사용한다. 모델 다운로드와 성능 측정은 한 번으로 충분하다.

[공식 설치 안내](https://github.com/jundot/omlx) · [벤치마크 설정 원문](https://omlx.ai/benchmarks/performance/6z08cbkx) · [모델 카드](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp)
