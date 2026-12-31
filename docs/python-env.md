# Python 개발 환경 구축 및 검증

**목표**는 모델을 호출하기 전에 Python 코드가 어느 환경에서 실행되는지 확인하는 것이다. 전용 VS Code와 Python, uv가 들어 있는 `~/local-ai-agents` 폴더를 사용한다.

## 1. 전용 VS Code와 터미널 확인 { #python }

`AI Agents VS Code.app`을 열고 탐색기에 문서용 **agent-docs**와 코드용 **agent-orchestrator**가 함께 표시되는지 확인한다. 다른 Mac으로 옮기는 경우 폴더 전체를 홈에 복사하고 `시작하기.md`를 확인한다. 가상환경은 새 Mac에서 다시 만든다.

VS Code에서 새 zsh 터미널을 연다. 이후 이 창을 **터미널 B**로 사용한다. 시작 위치가 문서 저장소일 수 있으므로 코드 저장소로 이동한다.

```bash
source ~/local-ai-agents/env/setup.sh
cd ~/local-ai-agents/workspace/agent-orchestrator
git rev-parse --show-toplevel
command -v uv
uv --version
"$UV_PYTHON" --version
```

저장소 경로가 `agent-orchestrator`로 끝나고 uv는 `local-ai-agents/tools/uv` 아래에 있어야 한다. 이 환경의 Python은 3.12 계열이다. 경로가 다르면 전용 실행 아이콘과 터미널 설정부터 확인한다.

## 2. 프로젝트 가상환경 만들기

**uv**는 프로젝트별 Python과 패키지를 관리한다. 아래 명령은 처음 실행할 때만 프로젝트 설정을 만들고, 이후에는 기존 설정을 사용한다.

```bash
test -f pyproject.toml || uv init --bare --python "$UV_PYTHON"
uv sync
uv run python -c 'import sys; print(sys.executable); print(sys.version)'
```

실행 경로가 `agent-orchestrator/.venv/bin/python`인지 확인한다. 이 장에서는 표준 라이브러리만 사용한다.

## 3. 코드 실행과 디버깅 확인

`agent-orchestrator`에 실습용 `check_env.py`를 만들고 다음 내용을 저장한다.

```python
import sys

message = "로컬 에이전트 개발 환경 준비 완료"
print(sys.executable)
print(message)
```

`uv run python check_env.py`로 실행한다. `uv run python -m pdb check_env.py`로 다시 실행해 `b 5`, `c`, `p message`, `q`를 차례로 한 줄씩 입력한다. 마지막 출력문에서 멈추고 변수 값을 읽을 수 있으면 통과다. VS Code에서 Python 확장을 사용하는 경우 인터프리터도 같은 가상환경으로 지정한다.

## 4. 모델과 개발 도구를 함께 실행하기 { #compare }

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
