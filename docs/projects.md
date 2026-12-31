# 실전 프로젝트 적용

[Codex 도구 호출](mcp.md#mcp)을 확인한 뒤 MicroServer 테스트를 검토한다. 다른 업무에 적용할 때는 메일 분류 예제와 [기술 문서 기반 교육 영상 생성 설계](technical-video-generation.md)를 참고한다.

## 1. MicroServer에서 테스트 한 건 보완하기

로컬 도구가 검증문 한 줄을 찾았다고 해서 다른 테스트가 없다고 단정할 수 없다. 먼저 **터미널 C**에서 작업 트리와 변경 전 결과를 확인한다. 기존 MicroServer의 JDK 설정, 이웃 microserver-framework 폴더, 로컬 테스트 전용 DB가 필요하다.

```bash
source ~/local-microserver/env/setup.sh
cd ~/local-microserver/workspace/microserver-runtime
git status --short
export SPRING_PROFILES_ACTIVE=local
export MICROSERVER_RESOURCEDIR="$HOME/local-microserver/workspace/microserver_resource"
./gradlew -PuseLocalFramework=true test --tests '*MyBatisMapperIntegrationTest' --rerun-tasks
```

변경 중인 파일이 있으면 먼저 작업을 분리한다. 기존 테스트가 통과하면 `git switch -c lab/missing-key-test`로 실습 브랜치를 만들고 **B의 Codex**에 요청한다.

> review_missing_key를 호출하고 전체 테스트와 대조해 줘. 검토 필요 응답이면 멈춰 줘. 공통 서비스에서 없는 키를 조회하면 null을 반환하는지 매퍼와 테스트 데이터를 확인해 줘. 근거가 없거나 이미 검증한다면 수정하지 말고 알려 줘. 누락이 확인되면 MyBatisMapperIntegrationTest에 공통 서비스 검증 한 건만 추가해 줘. 운영 코드와 설정은 변경하지 말고 변경 이유와 diff를 보여 줘.

C에서 직접 비교한다.

```bash
git diff --stat
git diff
./gradlew -PuseLocalFramework=true test --tests '*MyBatisMapperIntegrationTest' --rerun-tasks
git status --short
```

**통과 기준** — 의도한 서비스와 키를 검증하고 테스트가 성공한다. 실패하면 예상값을 바꾸기 전에 매퍼와 데이터를 재확인한다. 변경이 불필요했다면 근거를 남긴다. 검토한 변경만 커밋한다.

다음 과제는 트랜잭션 롤백 검증이다. 설정과 기존 테스트를 읽는 함수를 만들고 MCP에 새 도구로 등록한다. 로컬 도구에는 근거 수집을, Codex에는 실패 재현과 테스트 구현을 맡긴다. 매번 변경 전과 후의 테스트 결과를 비교한다.

## 2. 두 번째 에이전트로 광고 메일 분류하기

**메일 분류 에이전트**는 제목을 받아 광고 후보, 보존, 검토 중 하나로 분류하는 프로그램이다. 이번에는 Codex에 다음과 같이 요청할 수 있다. B에서 MicroServer용 Codex를 종료하고 agent-orchestrator 폴더에서 다시 `codex`를 실행한다.

> 기존 local_llm.py를 재사용해 mail_agent.py를 만들어 줘. 가상의 제목만 사용하고 계정에는 연결하지 마. 결제·영수증·인증·보안·주문은 먼저 보존하고, 광고 표시가 있고 모델도 광고로 판단한 경우만 후보로 분류해. 모호하면 검토로 남겨. 각 분류 결과와 이유를 보여 줘.

새 역할을 만들 때는 **입력, 허용 도구, 결과 형식, 중단 조건**을 정한다. 이번에는 모델과 호출 함수만 공유한다. 소스 읽기 권한이나 MCP 등록은 필요 없다. B에서 Codex를 종료한 뒤 생성된 **mail_agent.py**를 아래 참고 구현과 대조한다.

```python
from local_llm import ask

def classify(subject):
    # 거래와 보안 메일은 모델 호출 전에 보존한다.
    if any(word in subject for word in ("결제", "영수증", "인증", "보안", "주문")):
        return "보존"
    result = ask("제목을 보고 광고, 보존, 검토 중 한 단어만 출력하라. 애매하면 검토.", subject)
    if result == "광고" and subject.startswith("(광고)"):
        return "광고 후보"
    return "보존" if result == "보존" else "검토"

if __name__ == "__main__":
    samples = ["(광고) 주말 한정 30% 쿠폰", "결제 영수증",
               "계정 보안 알림", "이번 주 소식", "(광고) 주문 내역 확인"]
    for subject in samples:
        print(classify(subject), subject)
```

**통과 기준** — `uv run python mail_agent.py`를 실행한다. 쿠폰은 후보로, 결제·보안·주문은 보존으로 분류되는지 확인한다. 애매한 제목이 후보로 넘어가면 규칙을 보완한다. 이 코드에는 삭제 권한이 없다.

## 3. 실제 메일함에서 한 건만 검증하기

Gmail을 예로 든다. 메일 제목은 로컬에서만 처리하고 첫 연결은 읽기 전용으로 제한한다.

1. 본인에게 제목이 ‘(광고) 실습용 쿠폰’인 메일을 보낸다. 이 메일에만 agent-lab 라벨을 붙인다.
2. [Gmail Python 빠른 시작](https://developers.google.com/workspace/gmail/api/quickstart/python)에 따라 API를 활성화하고 데스크톱 OAuth 클라이언트를 만든다. 본인만 테스트 사용자로 등록한다.
3. 내려받은 파일을 저장소 밖의 `~/local-ai-agents/config/credentials.json`으로 저장한다. 터미널에서 `uv add google-api-python-client google-auth-oauthlib`을 실행한다.
4. 아래 **gmail_read.py**를 저장하고 `uv run python gmail_read.py`를 실행한다. 동의 화면에서 읽기 전용 범위를 확인한다.

<!-- gmail -->

```python
from pathlib import Path
from google_auth_oauthlib.flow import InstalledAppFlow
from googleapiclient.discovery import build
from mail_agent import classify

key = Path.home() / "local-ai-agents/config/credentials.json"
scopes = ["https://www.googleapis.com/auth/gmail.readonly"]
auth = InstalledAppFlow.from_client_secrets_file(str(key), scopes)
creds = auth.run_local_server(host="127.0.0.1", port=0)
messages = build("gmail", "v1", credentials=creds).users().messages()
page = messages.list(userId="me", q="label:agent-lab from:me", maxResults=5).execute()
for row in page.get("messages", []):
    item = messages.get(userId="me", id=row["id"], format="metadata",
                        metadataHeaders=["Subject"]).execute()
    headers = item["payload"].get("headers", [])
    subject = next((h["value"] for h in headers if h["name"].lower() == "subject"), "")
    print(row["id"], classify(subject) if subject else "검토", subject)
```

**통과 기준** — 실습 메일만 출력된다. 비어 있다면 라벨과 발신 계정을 확인한다. Gmail에서 실습 메일 한 건을 직접 휴지통으로 옮겼다가 복구한다.

자동화를 확장할 때는 분류 도구와 변경 도구를 분리한다. 사람이 확인한 메시지 ID만 승인 단계로 전달하고 실행 직전에 대상과 라벨을 다시 확인한다. 쓰기 권한이 필요한 [휴지통 이동 API](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages/trash)는 별도 동의를 받은 후 연결한다. 영구 삭제와 전체 메일함 일괄 처리는 제외한다.

## 4. 벡터 DB 도입 여부 판단하기 { #search }

**임베딩**은 문장의 의미를 숫자 벡터로 나타낸 표현이다. **벡터 DB**는 이런 벡터를 저장하고 질문과 가까운 자료를 찾는 데이터베이스다.

두 실습은 파일과 라벨이 정해져 있어 **벡터 DB 없이 완료할 수 있다.** 실행 이력은 우선 파일이나 SQLite에 저장한다. 질문과 문서의 표현이 달라 검색을 놓칠 때 의미 검색을 시험한다.

예를 들어 ‘업무 DB 변경을 취소하는 방법’을 검색했는데 정답 문서에는 ‘트랜잭션 롤백’만 적혀 있을 수 있다. 실제 질문 10개와 정답 문서를 먼저 정한다. 파일명과 본문 검색에서 자주 놓칠 때만 문서를 절 단위로 나누고 임베딩을 만들어 벡터 검색과 비교한다. 상위 3건에 정답이 포함된 횟수와 응답 시간을 기록한다.

| 실습 기록 | 확인할 질문 |
| --- | --- |
| 모델과 서버 | 양자화 파일, 문맥 길이, 첫 응답 시간, 스왑 변화는 어땠나? |
| 개발 협업 | 로컬 도구의 근거가 맞았나? Codex 단독 작업보다 검토 시간이 줄었나? |
| 메일 분류 | 보존할 메일을 광고로 잘못 분류했나? 사람이 개입할 지점은 어디였나? |
| 다음 문서 | 두 번 이상 반복한 절차와 설명이 부족해 막힌 부분은 어디였나? |

실습 기록 중 공개할 내용만 골라 agent-docs의 docs/first-agent.md에 반영한다. 아래 명령으로 미리 보고 Ctrl+C로 종료한다.

```bash
cd ~/local-ai-agents/workspace/agent-docs
uvx --from zensical==0.1.8 zensical serve -a 127.0.0.1:8001
```

검토 후 main에 푸시하면 GitHub Actions가 빌드하고 배포한다. 첫 실습이 끝날 때까지 이 페이지에 기록을 모은다.

## 참고 자료

[로컬 LLM 선택과 구축](local-llm.md) · [LangGraph](https://docs.langchain.com/oss/python/langgraph/quickstart) · [Codex MCP](https://developers.openai.com/codex/mcp/) · [MCP 서버](https://modelcontextprotocol.io/docs/develop/build-server)

---

이전 · [07. MCP를 통한 Codex 연동](mcp.md)
