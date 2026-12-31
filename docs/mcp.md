# MCP를 통한 Codex 연동

**MCP(Model Context Protocol)**는 AI 애플리케이션이 외부 도구를 발견하고 호출하는 방법을 정한 통신 규약이다. 여기서는 Codex가 클라이언트이고 Python 프로그램이 도구를 제공하는 서버다.

## 1. MCP 도구 준비 { #mcp }

[워크플로 검증](langgraph.md#graph)을 마친 터미널 B에서 실행한다. Codex CLI 설치와 로그인을 확인한다.

```bash
cd ~/local-ai-agents/workspace/agent-orchestrator
codex --version
uv add 'mcp[cli]>=1,<2'
uv run python -c 'from mcp.server.fastmcp import FastMCP; print("OK")'
```

단독 시험을 마친 함수를 Codex가 호출할 수 있게 **tools_server.py**로 감싼다.

```python
from mcp.server.fastmcp import FastMCP
from flow import run_review

mcp = FastMCP("microserver-local")

@mcp.tool()
def review_missing_key() -> dict:
    """MicroServer 통합 테스트에서 누락 키 조회에 대한 검증문 한 줄을 찾는다."""
    return run_review()

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

## 2. Codex에 도구 등록

B의 agent-orchestrator 디렉터리에서 등록한다. 목록에 같은 이름이 있다면 기존 설정을 먼저 확인한다.

```bash
codex mcp list
codex mcp add microserver-local -- "$(command -v uv)" run --directory "$PWD" python tools_server.py
codex mcp list
```

등록 후 `~/.codex/config.toml`의 기존 `[mcp_servers.microserver-local]` 섹션에 아래 두 항목을 반영한다. 같은 키가 있으면 수정한다. 실제 키 값은 저장하지 않는다.

```toml
env_vars = ["LOCAL_LLM_URL", "LOCAL_LLM_MODEL", "LOCAL_LLM_KEY"]
tool_timeout_sec = 390
```

## 3. Codex에서 호출 확인

최대 두 번의 모델 응답을 기다리도록 시간을 확보했다. 환경 변수가 설정된 터미널 B에서 실행한다.

```bash
cd ~/local-microserver/workspace/microserver-runtime
codex
```

oMLX 서버는 켜 둔다. MCP 프로세스는 Codex가 시작한다. 아래 문장을 Codex에 입력한다.

> microserver-local의 review_missing_key 도구를 한 번 호출해 줘. 반환된 tries, status, evidence를 보여 주고 근거가 어느 서비스에 해당하는지 설명해 줘. 파일은 수정하지 마. 도구가 없거나 실패하면 그 사실을 알려 줘.

**통과 기준** — 도구 호출 기록과 [워크플로 단독 실행 결과](langgraph.md#graph)의 검증문을 확인한다. 로컬 추론이어도 도구 반환값은 Codex에 전달된다. 외부 전송이 허용된 코드로만 진행한다. 연결을 해제할 때는 `codex mcp remove microserver-local`을 실행한다.

---

이전 · [06. LangGraph 기반 워크플로 구축](langgraph.md)　|　다음 · [08. 실전 프로젝트 적용](projects.md)
