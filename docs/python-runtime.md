# uv와 Python 실행 환경

## uv의 역할과 프로젝트 관리 방식 { #uv }

**uv**는 Python 프로젝트의 실행 환경을 관리하는 명령줄 도구다. 프로젝트가 요구하는 Python 버전에 맞는 실행기를 선택하고, 필요한 패키지와 그 패키지가 의존하는 다른 패키지의 버전을 결정해 가상환경에 설치한다.

예를 들어 두 프로젝트가 같은 라이브러리의 서로 다른 버전을 사용한다면 각각의 프로젝트 폴더에 `.venv`를 두고 필요한 버전을 따로 설치할 수 있다. 한 프로젝트의 라이브러리를 업데이트해도 다른 프로젝트의 가상환경은 그대로 유지된다.

이 실습에서는 `setup.sh`가 `UV_PYTHON`에 전용 Python 경로를 설정한다. uv는 이 Python을 바탕으로 프로젝트 가상환경을 구성한다. 1단계에서 확인한 기본 실행 파일과 2단계에서 확인한 `.venv/bin/python`의 **경로가 다른 것은 정상**이다.

[3장으로 돌아가기 · 전용 VS Code와 터미널 확인](python-env.md#python)

## 프로젝트 초기화 명령의 구성 { #uv-init }

```bash
test -f pyproject.toml || uv init --bare --python "$UV_PYTHON"
```

이 한 줄은 파일을 확인하는 셸 명령과 프로젝트를 초기화하는 uv 명령을 `||`로 연결한다.

- `test -f pyproject.toml` — 현재 폴더에 해당 이름의 일반 파일이 있는지 확인한다.
- `||` — 왼쪽 검사가 실패할 때만 오른쪽 명령을 실행한다. 파일이 이미 있으면 아무 출력 없이 끝난다.
- `uv init --bare` — 예제 코드 없이 최소한의 프로젝트 설정을 만든다.
- `--python "$UV_PYTHON"` — 1단계에서 지정한 Python을 기준으로 지원 버전 범위를 정한다.

### pyproject.toml 생성 예시

```toml
[project]
name = "agent-orchestrator"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = []
```

`requires-python`은 Python 3.12 이상을 지원한다는 뜻이다. `dependencies = []`는 아직 외부 패키지를 선언하지 않았다는 의미다. 다음 단계에서 `uv sync`가 이 설정을 읽어 가상환경을 준비한다.

[3장으로 돌아가기 · 프로젝트 설정 초기화](python-env.md#project-init)

## uv 명령과 생성 파일의 역할 { #uv-files }

| 명령 | 실행 결과 |
| --- | --- |
| `uv init --bare --python "$UV_PYTHON"` | 예제 코드 없이 최소한의 프로젝트 설정을 만든다. 이 실습에서는 `requires-python = ">=3.12"`가 기록됐다. |
| `uv sync` | 필요한 패키지 버전을 결정하고 가상환경을 프로젝트 설정에 맞춘다. 기존 환경에 프로젝트와 무관한 패키지가 있으면 제거할 수 있다. |
| `uv run python check_env.py` | 프로젝트 환경을 확인한 뒤 그 환경의 Python으로 3단계에서 작성한 파일을 실행한다. 가상환경을 직접 활성화할 필요가 없다. |

| 항목 | 담긴 내용 | 다른 Mac에서의 사용 |
| --- | --- | --- |
| `pyproject.toml` | 프로젝트 이름, 지원하는 Python 버전 범위, 직접 사용하는 패키지 목록 | Git으로 공유한다. |
| `uv.lock` | uv가 결정한 패키지 버전과 의존 관계 | Git으로 함께 공유해 같은 조건을 재현한다. |
| `.venv/` | 이 컴퓨터에서 실행하는 프로젝트용 Python과 설치된 패키지 | Git에서 제외하고 새 Mac에서 다시 만든다. |

**다른 Mac으로 이전** — 전용 도구와 작업 공간이 포함된 `~/local-ai-agents`를 준비하고 `시작하기.md`를 확인한다. 기존 `.venv`는 복사 대상에서 제외한다. 새 Mac에서 [1단계](python-env.md#python)를 마친 뒤 코드 저장소에 두 설정 파일이 있으면 `uv sync --locked`로 기존 잠금 파일을 유지한 채 환경을 구성한다.

[uv 공식 프로젝트 가이드](https://docs.astral.sh/uv/guides/projects/) · [잠금 파일과 동기화](https://docs.astral.sh/uv/concepts/projects/sync/) · [3장으로 돌아가기 · 가상환경 구성](python-env.md#venv)

## uv run python -c 명령의 구성과 출력 해석 { #uv-run-python }

같은 버전의 Python이 여러 곳에 설치될 수 있다. 버전만 보면 어느 프로젝트의 패키지를 사용하는지 구분하기 어렵다. 그래서 실제로 실행된 Python의 경로와 버전을 함께 확인한다.

```bash
uv run python -c 'import sys; print(sys.executable); print(sys.version.split()[0])'
```

| 구성 요소 | 기능 |
| --- | --- |
| `uv run` | 현재 프로젝트의 환경에서 뒤에 오는 명령을 실행한다. |
| `python -c` | 따옴표 안의 문자열을 Python 코드로 실행한다. |
| `import sys` | 실행 중인 Python의 정보를 제공하는 표준 모듈을 불러온다. |
| `print(sys.executable)` | Python 실행 파일의 경로를 첫 줄에 출력한다. |
| `print(sys.version.split()[0])` | 버전 정보를 공백 기준으로 나누고 첫 항목인 버전 번호만 두 번째 줄에 출력한다. |

따옴표 안의 세미콜론은 Python 문장을 구분한다. 같은 코드를 여러 줄로 쓰면 다음과 같다.

```python
import sys
print(sys.executable)
print(sys.version.split()[0])
```

**출력 해석 예시** — 두 번째 줄이 `3.12.16`이어도 첫 줄이 다른 프로젝트의 `.venv/bin/python`을 가리키면 작업 폴더를 확인한다. 경로가 맞고 버전이 다르면 [1단계](python-env.md#python)에서 확인한 기본 Python 버전과 비교한다.

[3장으로 돌아가기 · 프로젝트 Python 실행 확인](python-env.md#check-python)

## 작업 폴더와 인터프리터의 역할 { #why-location }

**작업 폴더**는 명령에 입력한 상대 경로의 기준이다. **인터프리터**는 코드를 실행하는 Python 프로그램이다. 어떤 인터프리터를 쓰는지에 따라 불러올 수 있는 패키지가 달라질 수 있다.

전용 VS Code에는 문서 저장소와 코드 저장소가 함께 열린다. 3장 실습에서는 다음 두 경로를 구분한다.

| 확인 대상 | 확인 명령 | 예상 경로의 끝부분 |
| --- | --- | --- |
| 터미널의 현재 폴더 | `pwd` | `workspace/agent-orchestrator` |
| 가상환경 구성 후 프로젝트의 Python | `uv run python -c 'import sys; print(sys.executable)'` | `agent-orchestrator/.venv/bin/python` |

## 실행 오류별 확인 방법

- **uv 경로가 다르거나 명령을 찾지 못하는 경우** — 터미널 B에서 `source ~/local-ai-agents/env/setup.sh`를 다시 실행하고 `command -v uv`를 확인한다. 설정 파일이 없다면 `~/local-ai-agents`의 위치와 `시작하기.md`를 먼저 확인한다.
- **현재 폴더가 문서 저장소인 경우** — `cd ~/local-ai-agents/workspace/agent-orchestrator`로 이동한 뒤 `pwd`와 `git rev-parse --show-toplevel`을 다시 확인한다.
- **파일을 찾지 못하는 경우** — `check_env.py`를 코드 저장소에 저장했어도 문서 저장소인 `agent-docs`에서 파일명만 입력하면 찾을 수 없다. [3장 1단계](python-env.md#python)의 명령으로 코드 저장소로 이동한 뒤 `ls check_env.py`로 파일을 확인한다.
- **터미널에서만 실행되는 경우** — 터미널과 VS Code에서 각각 `check_env.py`를 실행해 첫 줄의 경로를 비교한다. 서로 다르면 VS Code의 명령 팔레트에서 **Python: Select Interpreter**를 열고 코드 저장소의 `.venv/bin/python`을 선택한 뒤 다시 실행한다.

[3장으로 돌아가기 · 전용 VS Code와 터미널 확인](python-env.md#python)

## Python 디버거의 실행 원리와 명령어 { #pdb }

디버거는 프로그램을 실행하다가 지정한 위치에서 멈춘다. 이때 이미 실행한 코드의 결과와 다음에 실행할 코드를 함께 확인할 수 있다.

### 디버거 실행 명령의 구성

```bash
uv run python -m pdb check_env.py
```

| 구성 요소 | 역할 |
| --- | --- |
| `uv run` | 현재 프로젝트의 가상환경에서 뒤에 오는 명령을 실행한다. |
| `python -m pdb` | Python 표준 라이브러리의 디버거 모듈 `pdb`를 실행한다. |
| `check_env.py` | 디버거로 실행할 파일을 지정한다. |

### 중단점과 실행 순서

`->`는 **다음에 실행할 줄**을 가리킨다. 처음에는 1번째 줄의 `import sys` 앞에서 멈춘다. 이때는 3번째 줄의 대입문을 실행하지 않아 `message`가 아직 없다.

| 명령 | 전체 이름 | 실습에서의 동작 |
| --- | --- | --- |
| `b 5` | `break 5` | 현재 파일의 5번째 줄에 중단점을 설정한다. 실행 위치는 그대로다. |
| `c` | `continue` | 3번째 줄에서 값을 저장하고 4번째 줄에서 경로를 출력한 뒤 5번째 줄 앞에서 멈춘다. |
| `p message` | `p message` | 디버거가 변수 값을 보여 준다. 프로그램의 실행 위치는 바뀌지 않는다. |
| `q` | `quit` | 남은 코드를 실행하지 않고 디버깅을 끝낸다. |

**출력 비교** — 5번째 줄에서 `p message`를 입력하면 디버거가 문자열을 따옴표와 함께 보여 준다. 이어서 `q` 대신 `n`(`next`)을 입력하면 실제 `print(message)`가 실행돼 따옴표 없이 같은 문장이 출력된다.

### 중단점 문제 해결

- **`(Pdb)`가 보이지 않는 경우** — 일반 실행이 끝나 셸로 돌아왔는지 확인한다. 위의 `-m pdb` 명령으로 다시 시작한다.
- **5번째 줄이 출력문과 다른 경우** — `l`(소문자 L, `list`)로 주변 코드와 줄 번호를 확인한다. `b`로 중단점 목록을 확인하고 `clear 1`로 1번 중단점을 지운 뒤 실제 출력문이 있는 줄에 다시 설정한다.
- **`NameError`가 표시되는 경우** — 화살표가 `import sys`를 가리킨다면 아직 변수를 만들기 전이다. 출력문에 중단점을 설정하고 `c`로 이동한 뒤 `p message`를 다시 입력한다.
- **VS Code와 터미널의 실행 경로가 다른 경우** — [인터프리터 설정](#why-location)을 확인하고 두 환경에서 같은 파일을 다시 실행한다.

[3장으로 돌아가기 · 디버거 시작과 중단점 설정](python-env.md#breakpoint)
