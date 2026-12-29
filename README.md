# Team-AI-Agents 구축 가이드

[로컬 LLM 환경](https://team-ai-agents.github.io/agent-docs/)과 [에이전트 협업 실습](https://team-ai-agents.github.io/agent-docs/first-agent/)을 관리한다.

## 미리보기와 배포

Python 3.12 환경에서 실행한다. Zensical은 기존 mkdocs.yml과 docs 구조를 사용한다.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
zensical build --clean --strict
zensical serve -a 127.0.0.1:8001
```

main에 푸시하면 GitHub Actions가 엄격 모드로 빌드하고 성공 시 Pages에 게시한다. 8000은 MicroServer 문서, 8001은 이 문서, 8081은 로컬 추론 서버에 사용한다.

## 레이아웃과 호환성

[MicroServer 설정](https://github.com/Team-Microserver/microserver-docs/blob/24e7d204bb0647ca95e5af2805c5303dfa91c11f/mkdocs.yml)을 기준으로 classic 테마, 다크 색상, 한국어 탐색, 탭, 코드 복사, Mermaid와 목차 토글을 구성했다. 루트 문서가 있으므로 redirects 플러그인은 쓰지 않는다. 검색은 Zensical의 내장 기능을 사용한다. CSS와 목차 스크립트는 같은 저장소의 자산을 조정했으며 라이선스는 docs/assets/LICENSE.txt에 있다.

[Zensical 이전 안내](https://zensical.org/docs/compatibility/mkdocs/migration/) · [Pages 업로드 액션](https://github.com/actions/upload-pages-artifact/releases)
