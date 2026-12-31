# 로컬 AI 에이전트 개발

**목표**는 MicroServer의 누락 키 조회 테스트를 검토해 달라고 한 번 요청했을 때, Codex가 로컬 도구를 실행하고 그 결과를 근거로 테스트 보완 여부를 설명하는 것이다. [협업 아키텍처](index.md)에서 정한 역할 분담을 실제 코드로 옮긴다.

## 1. 어떤 에이전트를 만들까?

**검증문 수집 에이전트**는 정해진 테스트 파일에서 질문에 맞는 코드를 찾고, 원문과 대조한 결과를 반환하는 읽기 전용 프로그램이다. 생성한다는 말은 이 역할을 구현하는 코드를 작성하고 시험한다는 뜻이다. 언어 모델 하나를 여러 역할이 공유한다.

| 결정할 항목 | 이번에 정한 범위 |
| --- | --- |
| 입력 | MyBatisMapperIntegrationTest.java 한 파일 |
| 허용 도구 | 파일 읽기, 검증문 후보 추출, 로컬 모델 호출 |
| 결과 | 파일명, 근거 코드, 상태, 시도 횟수 |
| 중단 | 파일을 특정할 수 없거나 근거가 부족하면 수정을 보류한다. |
| 최종 판단 | Codex가 서비스, 매퍼, 테스트 데이터를 대조한다. |

**제작과 실행은 시점이 다르다.** 처음에는 Codex가 Python 파일을 작성하고 시험한다. 이후에는 등록한 도구를 호출한다. 아래 흐름은 도구를 등록한 뒤 요청 한 건이 처리되는 과정이다.

```mermaid
sequenceDiagram
    participant C as Codex
    participant T as MCP 도구
    participant A as 로컬 에이전트
    participant M as 모델 서버
    C->>T: 누락 키 검증문 요청
    T->>A: 검증 절차 시작
    A->>A: 지정한 파일에서 후보 추출
    A->>M: 후보 중 관련 코드 선택 요청
    M-->>A: 코드 한 줄
    A->>A: 원문 대조 및 필요시 한 번 재시도
    A-->>T: 상태와 근거
    T-->>C: 검증 결과 반환
    C->>C: 전체 테스트와 대조하고 변경 판단
```

**터미널 B**는 에이전트 전용이다. 모델 API를 확인한 셸에서 Codex CLI를 실행한다. **터미널 C**는 MicroServer 빌드 전용이다. 두 환경의 경로와 설정이 섞이지 않도록 분리한다.

## 2. 로컬 모델 연결 확인하기

[로컬 모델 API 검증](model-api.md#api)을 마친다. 해당 터미널을 B로 사용한다. 이미 연결을 확인했다면 재설치할 필요가 없다.

```bash
echo "$LOCAL_LLM_URL"
echo "$LOCAL_LLM_MODEL"
```

주소와 모델 ID가 모두 표시돼야 한다. 빈 값이 있거나 새 터미널로 옮겼다면 [API 연동 절차](model-api.md#api)를 다시 실행한다. 키는 화면에 출력하지 않는다.

## 3. Codex에 첫 에이전트 제작 맡기기 { #create }

터미널 B에서 `command -v codex`로 Codex CLI가 설치됐는지 확인한다. 없으면 [Homebrew](https://brew.sh/)를 사용하는 Mac에서 `brew install --cask codex`로 설치하거나 현재 Codex 앱에서 아래 요청을 전달한다. 앱을 쓰면 아래 명령 중 마지막 줄을 생략하고 실제 모델 호출은 환경 변수가 설정된 터미널 B에서 시험한다.

먼저 MicroServer 테스트 파일이 있는지 확인한다. 파일이 없으면 실제 테스트가 준비될 때까지 예제 데이터로만 시험한다. B에서 다음 명령을 실행한다. Codex CLI는 이 터미널에서 별도 세션으로 열리며, 처음 사용하면 로그인이 필요할 수 있다.

```bash
cd ~/local-ai-agents/workspace/agent-orchestrator
git status --short
find ~/local-microserver/workspace/microserver-runtime/src/test/java -name MyBatisMapperIntegrationTest.java
codex
```

아래 요청을 전달한다. 예제는 외부 전송이 허용된 코드로 구성한다. Codex가 작성한 프로그램을 실행하기 전에 파일 접근 범위와 모델 서버 주소를 확인한다.

> MicroServer의 누락 키 조회 검증문을 찾는 에이전트를 만들어 줘. 기존 구현을 먼저 확인해서 쓸 수 있으면 재사용해. 변경은 현재 agent-orchestrator 저장소 안에서만 해 줘.
>
> 앞에서 검증한 local_llm.py의 ask 함수를 재사용해. review.py에서는 ~/local-microserver/workspace/microserver-runtime/src/test/java 아래 MyBatisMapperIntegrationTest.java 한 파일만 읽어. 한 줄짜리 assertThat 중 findDisplayName 호출만 후보로 보내고, 응답이 원문과 같고 "missing"과 .isNull()을 모두 포함하는지 검사해. 확실하지 않으면 review를 반환해.
>
> 이번에는 review.py를 단독 실행할 수 있게 만들어. 원본 파일과 인증 설정은 수정하지 마. 정상 응답, 원문에 없는 응답, 후보 없음의 세 가지를 가짜 데이터로 시험하고 변경 파일과 실행 결과를 보여 줘. 실제 소스 접근이 막히면 중단하고 알려 줘.

**확인할 결과** — 정상 사례만 원문과 일치하는 근거를 반환하고, 나머지 두 사례는 변경 없이 검토 대상으로 남아야 한다. 예제 데이터 시험과 실제 모델 호출 결과를 구분해 기록한다. 기존 구현을 재사용했다면 그 이유도 확인한다.

아래 코드는 결과를 비교할 **참고 구현**이다. Codex가 이미 작성한 파일은 그대로 두고 아래 동작과 일치하는지 확인한다. 터미널에서 직접 시험할 때는 Codex CLI를 종료하고 같은 셸로 돌아온다.

## 4. 모델에 역할과 읽기 도구 붙이기 { #review }

**근거 검증**은 모델이 돌려준 답이 실제 입력에 존재하며 요청 조건을 만족하는지 코드로 확인하는 절차다. 파일 검색은 Python으로 하고, 그중 어떤 줄이 질문에 해당하는지는 모델에 묻는다. 이 예제처럼 조건이 명확한 경우에는 문자열 검색만으로도 풀 수 있다. 모델을 추가했을 때 얻는 이점은 표현이 달라진 예제에서도 평가한다.

다음은 **review.py**의 예다. 읽을 파일을 통합 테스트 하나로 한정하고 후보 검증문만 모델에 전달한다.

```python
from pathlib import Path
from local_llm import ask

ROOT = Path.home() / "local-microserver/workspace/microserver-runtime"
TARGET = "MyBatisMapperIntegrationTest.java"

def inspect_test(retry=False):
    files = list((ROOT / "src/test/java").rglob(TARGET))
    if len(files) != 1:
        raise RuntimeError(f"{TARGET} 검색 결과 {len(files)}건. ROOT 경로 확인")
    lines = [s.strip() for s in files[0].read_text(encoding="utf-8").splitlines()
             if s.strip().startswith("assertThat(") and "findDisplayName(" in s]
    if not lines:
        return {"status": "review", "reason": "조회 검증문 없음"}
    role = "누락된 키의 조회 결과를 검증하는 Java 코드 한 줄만 원문 그대로 출력하라."
    if retry:
        role += " missing이 있는 줄을 고르고 코드 블록은 쓰지 마라."
    answer = ask(role, "\n".join(lines))
    # 원문과 일치하고 누락 키의 null 검증인지 확인한다.
    ok = answer in lines and '"missing"' in answer and ".isNull()" in answer
    return {"status": "ok" if ok else "review", "file": TARGET,
            "evidence": answer if ok else ""}

if __name__ == "__main__":
    print(inspect_test())
```

**통과 기준** — `uv run python review.py` 결과에서 파일명과 실제 검증문을 확인한다. review가 나오면 검토 대상으로 남긴다. 이 함수는 한 줄짜리 AssertJ 검증문만 읽는다. 다른 테스트나 여러 줄 표현식까지 검사했다고 해석하면 안 된다.

---

이전 · [04. Python과 로컬 LLM API 연동](model-api.md)　|　다음 · [06. LangGraph 기반 워크플로 구축](langgraph.md)
