# LangGraph 기반 워크플로 구축

[검증문 수집 에이전트](first-agent.md#review)를 단독으로 시험한 뒤 진행한다. 한 번 실패했을 때 재시도하고, 두 번째에도 근거가 부족하면 사람이 검토하도록 남긴다.

## 1. LangGraph 설치

터미널 B에서 실행한다.

```bash
cd ~/local-ai-agents/workspace/agent-orchestrator
uv add 'langgraph>=1,<2'
uv run python -c 'from langgraph.graph import StateGraph; print("OK")'
```

## 2. 재시도와 중단 조건 정의 { #graph }

**LangGraph**는 여러 처리 단계와 그 사이의 조건을 그래프로 정의하는 라이브러리다. 여기서 상태는 시도 횟수와 검증 결과이며, 다음 단계는 재시도 또는 종료다.

한 번 호출하는 일은 Python 함수로 충분하다. 검증 결과에 따라 경로가 갈릴 때 그래프를 도입한다. **flow.py**를 만든다.

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from review import inspect_test

class State(TypedDict):
    tries: int
    result: dict

def analyze(state):
    return {"tries": state["tries"] + 1,
            "result": inspect_test(retry=state["tries"] > 0)}

def route(state):
    if state["result"]["status"] == "ok" or state["tries"] >= 2:
        return END
    return "analyze"

graph = StateGraph(State)
graph.add_node("analyze", analyze)
graph.add_edge(START, "analyze")
graph.add_conditional_edges("analyze", route)
app = graph.compile()

def run_review():
    return app.invoke({"tries": 0, "result": {}})

if __name__ == "__main__":
    print(run_review())
```

## 3. 실행 경로 검증

정상 실행과 실패 경로를 모두 시험한다. 두 번째 명령은 모델 대신 검토 필요 응답을 돌려준다.

```bash
uv run python flow.py
uv run python -c 'import flow; flow.inspect_test=lambda **kw: {"status":"review"}; print(flow.run_review())'
```

**통과 기준** — 두 번째 결과는 tries=2, status=review다. 검토가 필요하면 수정을 중단한다. 연결 오류는 분기 전에 예외로 중단되므로 [모델 연결](model-api.md#api)부터 확인한다.

---

이전 · [05. 로컬 AI 에이전트 개발](first-agent.md)　|　다음 · [07. MCP를 통한 Codex 연동](mcp.md)
