# Python 개발 환경 구축 및 검증

## Python 개발 환경이 필요한 이유 { #why-python }

[2장](local-llm.md#chat)에서는 사람이 직접 질문하고 답변을 확인했다. 이제 파일 읽기부터 모델 호출, 답변 검증까지 자동화할 **에이전트 프로그램**을 만든다.

**개발 환경이 필요한 이유**

- **코드 실행과 검증** — 각 단계를 따로 실행하고 오류가 발생한 지점에서 변수 값을 확인한다.
- **실행 조건 관리** — 프로젝트별로 Python과 패키지 버전을 관리해 같은 조건에서 테스트를 반복한다.

**Python을 선택한 이유**

- **표준 라이브러리** — 추가 패키지 없이 파일을 읽고 oMLX API를 호출해 JSON 응답을 처리할 수 있다.
- **단계별 확장** — [4장의 모델 호출 코드](model-api.md)를 [5장의 에이전트](first-agent.md)와 [6장의 LangGraph 워크플로](langgraph.md)에서 재사용할 수 있다.

**활용 예시 · MicroServer 테스트 검토**

Python이 테스트 파일에서 검증문 후보를 추린다. Qwen4가 누락된 키의 조회 결과를 확인하는 검증문을 고르면 Python이 원문과 대조한다.

## 1. 전용 VS Code와 터미널 확인 { #python }

### 이 실습의 목적 { #purpose }

VS Code로 코드를 편집하고 Python으로 실행하는 환경을 확인한다. `uv`는 프로젝트에 사용할 Python과 가상환경, 패키지를 관리하는 명령줄 도구다. 세 도구(VS Code, Python, uv)가 `~/local-ai-agents`에 준비되어 있으므로, 먼저 설치 여부를 점검한다.

[더 자세히 보기 · uv의 역할과 프로젝트 관리 방식](python-runtime.md#uv)

### 1-1. 전용 작업 공간 열기

1. Finder에서 **⇧⌘G**를 누르고 `~/local-ai-agents`를 입력해 이동한다.
2. **AI Agents VS Code.app**을 연다. 왼쪽 탐색기에서 문서용 **agent-docs**와 코드용 **agent-orchestrator**를 확인한다.
3. **터미널 → 새 터미널**을 선택한다. 터미널 종류는 **zsh**를 사용한다. 이후 이 창을 **터미널 B**라고 부른다.

### 1-2. 코드 저장소로 이동

전용 작업 공간의 터미널은 기본적으로 문서 폴더에서 시작한다. 아래 명령으로 이 터미널에 전용 도구 경로를 적용하고 코드 저장소로 이동한다.

```bash
source ~/local-ai-agents/env/setup.sh
cd ~/local-ai-agents/workspace/agent-orchestrator
pwd
git rev-parse --show-toplevel
```

마지막 두 줄에는 **현재 폴더**와 **Git 저장소의 최상위 폴더**가 차례로 표시된다. 두 경로가 같고 모두 `/local-ai-agents/workspace/agent-orchestrator`로 끝나야 한다.

### 1-3. uv와 Python 버전 확인

같은 터미널에서 다음 명령을 실행한다.

```bash
command -v uv
uv --version
"$UV_PYTHON" --version
```

| 확인 항목 | 실습 Mac의 출력 예시 | 확인 기준 |
| --- | --- | --- |
| uv 실행 파일 | `…/local-ai-agents/tools/uv/uv` | 전용 폴더에 있는 uv를 사용한다. |
| uv 버전 | `uv 0.14.0` | 버전이 출력된다. |
| 가상환경에 사용할 Python | `Python 3.12.16` | 이 실습의 기준인 3.12 계열이다. |

**완료 기준** — 터미널 B에서 코드 저장소와 전용 도구를 확인했다. 경로가 다르거나 명령을 찾지 못하면 2단계로 넘어가기 전에 [작업 폴더와 실행 경로](python-runtime.md#why-location)를 확인한다.

## 2. 프로젝트 가상환경 구성 { #venv }

**가상환경**은 프로젝트에서 사용하는 Python 패키지를 다른 프로젝트와 분리하는 공간이다. 여기서는 uv로 `agent-orchestrator` 안에 `.venv`를 만든다. 이후 모델 호출 코드도 이 환경에서 실행한다.

### 2-1. 프로젝트 설정 초기화 { #project-init }

`pyproject.toml`은 프로젝트 이름, Python 버전 조건, 필요한 패키지를 기록하는 설정 파일이다. 터미널 B에서 아래 명령을 실행한다. `test -f`로 파일이 있는지 확인하고, **없을 때만** `uv init`으로 기본 설정 파일을 만든다.

```bash
test -f pyproject.toml || uv init --bare --python "$UV_PYTHON"
```

[더 자세히 보기 · 초기화 명령의 구성과 pyproject.toml 예시](python-runtime.md#uv-init)

### 2-2. 가상환경 생성과 패키지 동기화

`uv sync`로 프로젝트 설정에 맞춰 가상환경을 준비한다. 이 장의 예제는 Python 표준 라이브러리만 사용한다. 아래 두 번째 명령으로 설정 파일과 가상환경이 있는지 확인한다.

```bash
uv sync
ls -d pyproject.toml uv.lock .venv
```

**확인할 항목** — `pyproject.toml`, `uv.lock`, `.venv`가 모두 출력된다. 전용 VS Code는 탐색기에서 `.venv`를 숨기므로 터미널에서 확인한다.

[더 자세히 보기 · uv 명령과 생성 파일의 역할](python-runtime.md#uv-files)

### 2-3. 프로젝트 Python 실행 확인 { #check-python }

`uv run python -c`는 프로젝트 가상환경에서 따옴표 안의 Python 코드를 바로 실행한다. 별도의 파일을 만들 필요가 없다.

터미널 B에서 다음 명령을 실행한다. **실행 경로**로 이 프로젝트의 `.venv`를 사용하는지, **버전**으로 실습 기준인 Python 3.12 계열인지 확인한다.

```bash
uv run python -c 'import sys; print(sys.executable); print(sys.version.split()[0])'
```

**출력 예시** — 사용자 이름은 Mac마다 다르다.

```text
/Users/사용자명/local-ai-agents/workspace/agent-orchestrator/.venv/bin/python
3.12.16
```

**완료 기준** — 첫 줄이 `agent-orchestrator/.venv/bin/python`으로 끝나고 두 번째 줄에 `3.12.x`가 표시된다. 이 터미널을 그대로 두고 다음 단계에서 첫 Python 파일을 실행한다.

[더 자세히 보기 · uv run python -c 명령의 구성과 출력 해석](python-runtime.md#uv-run-python)

## 3. 코드 실행과 디버깅 확인 { #debug }

### 이 실습의 목적

프로젝트의 Python으로 파일을 실행하고, **디버깅**을 통해 코드가 실행되는 도중에 변수 값을 확인한다. 이번에는 마지막 출력문 직전에 멈춰 `message`에 저장된 값과 일반 실행 결과를 비교한다.

### 3-1. 실습 파일 작성

1. VS Code 탐색기에서 **agent-orchestrator** 폴더를 선택한다.
2. 폴더 바로 아래에 `check_env.py`를 만든다. 파일이 이미 있으면 열어서 아래 코드와 비교한다.
3. `import sys` 다음의 빈 줄을 유지하고 **⌘S**로 저장한다. 마지막 `print(message)`가 **5번째 줄**에 있어야 한다.

```python
import sys

message = "로컬 에이전트 개발 환경 준비 완료"
print(sys.executable)
print(message)
```

### 3-2. 일반 실행과 출력 확인

[2단계에서 사용한 터미널 B](#check-python)에서 다음 명령을 실행한다. `uv run`은 프로젝트 가상환경에서 Python을 실행하고, Python은 파일을 위에서부터 끝까지 실행한다.

```bash
uv run python check_env.py
```

**실제 실행 결과** — 이 절의 출력은 실습 Mac에서 확인했다. 사용자 홈 경로는 `~`로 줄여 표시했다.

```text
~/local-ai-agents/workspace/agent-orchestrator/.venv/bin/python
로컬 에이전트 개발 환경 준비 완료
```

첫 줄의 실행 경로가 2단계에서 확인한 경로와 같은지 확인한다. 두 번째 줄에는 `message`에 저장한 한글 문장이 출력된다.

### 3-3. 디버거 시작과 중단점 설정 { #breakpoint }

`pdb`는 Python에 포함된 명령줄 디버거다. `-m pdb`를 추가하면 코드를 한 줄씩 실행하거나 원하는 줄에서 멈출 수 있다.

```bash
uv run python -m pdb check_env.py
```

첫 줄을 실행하기 전에 다음과 같이 멈춘다. **`(Pdb)`는 디버거가 명령을 기다리는 표시**다. 직접 입력하지 않는다.

```text
> ~/local-ai-agents/workspace/agent-orchestrator/check_env.py(1)<module>()
-> import sys
(Pdb)
```

`(Pdb)` 옆에 `b 5`를 입력하고 Enter를 누른다. **중단점**은 실행을 잠시 멈출 위치다. 아래처럼 끝에 `:5`가 보이면 5번째 줄에 중단점이 설정된 것이다.

```text
(Pdb) b 5
Breakpoint 1 at ~/local-ai-agents/workspace/agent-orchestrator/check_env.py:5
```

### 3-4. 중단점까지 실행과 변수 확인

디버거에서 다음 명령을 한 줄씩 입력한다. 각 명령의 결과를 확인한 뒤 다음 명령으로 넘어간다.

| 입력 | 기능 | 확인할 결과 |
| --- | --- | --- |
| `c` | 다음 중단점까지 실행을 계속한다. | Python 경로가 출력되고 `print(message)` 직전에 멈춘다. |
| `p message` | 현재 `message` 값을 출력한다. | 3-2에서 본 한글 문장이 따옴표 안에 표시된다. |
| `q` | 디버깅을 종료한다. | 터미널 B의 셸로 돌아온다. |

**실제 디버깅 결과**

```text
(Pdb) c
~/local-ai-agents/workspace/agent-orchestrator/.venv/bin/python
> ~/local-ai-agents/workspace/agent-orchestrator/check_env.py(5)<module>()
-> print(message)
(Pdb) p message
'로컬 에이전트 개발 환경 준비 완료'
(Pdb) q
```

**완료 기준** — 5번째 줄을 실행하기 전에 멈췄고, `p message`로 확인한 값이 일반 실행의 두 번째 줄과 일치한다.

[더 자세히 보기 · pdb 명령어, 출력 해석과 중단점 문제 해결](python-runtime.md#pdb)

## 4. 모델과 개발 도구의 동시 실행 검증 { #compare }

[앞 장의 기준 설정](local-llm.md#measure)으로 모델을 다시 불러온다. VS Code를 연 채 내장 채팅에서 같은 질문을 한 번 예열하고 세 번 반복한다. MicroServer 빌드 환경이 준비됐다면 별도 **터미널 C**에서 평소의 Gradle 테스트를 실행하며 한 번 더 비교한다.

| 기록 항목 | 모델만 실행 | 개발 도구와 함께 실행 |
| --- | --- | --- |
| 앱 버전 · 모델 리비전 · MTP | 직접 기록 | 동일 조건 확인 |
| 첫 토큰 지연 · 생성 속도 | 벤치마크 | 벤치마크 |
| 한글 답변 · 전체 소요 시간 | 3회 중앙값 | 3회 중앙값 |
| 메모리 압력 · 스왑 변화 | 실행 전후 | 빌드 전후 |

**완료 기준** — 전용 Python에서 실행과 중단점 검증에 성공하고, 개발 도구를 열어도 모델이 안정적으로 응답한다. 모델만 실행했을 때와 차이가 크다면 빌드와 추론을 분리해 원인을 확인한다. 빌드를 실행하지 않았다면 해당 조건은 미측정으로 남긴다.

---

이전 · [02. 로컬 LLM 구축 및 성능 검증](local-llm.md)　|　다음 · [04. Python과 로컬 LLM API 연동](model-api.md)
