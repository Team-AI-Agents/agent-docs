# oMLX 설치와 모델 설정 따라 하기

[2장 실습으로 돌아가기](local-llm.md#setup) · [API 키](#key) · [다운로드](#download) · [터미널 명령](#terminal) · [메모리 설정](#settings)

이 문서는 Mac용 [oMLX 0.8.9](https://github.com/jundot/omlx/releases/tag/v0.8.9)와 한국어 웹 대시보드를 기준으로 한다. 화면 예시는 해당 버전의 웹 템플릿을 실제 계정과 분리해 렌더링한 것이다. 모델 설정 화면은 실습에 쓰는 항목만 모았다. 표시된 값은 설정 예시다.

## 1. Mac 사양과 포트 확인 { #mac }

[1단계의 명령](local-llm.md#mac)을 위에서부터 실행한다. 터미널을 처음 사용한다면 Spotlight에서 ‘터미널’을 검색한 후 코드 블록 오른쪽의 복사 버튼으로 명령을 복사해 붙여 넣는다.

| 명령 | 읽는 방법 |
| --- | --- |
| `uname -m` | Apple Silicon에서는 `arm64`를 확인한다. M 시리즈인데 `x86_64`라면 터미널이 Rosetta로 실행 중인지 확인하고 네이티브로 다시 연다. |
| `sw_vers -productVersion` | 첫 숫자가 macOS 주 버전이다. 설치 파일 이름과 대조한다. |
| `sysctl` 세 줄 | 칩 이름, CPU 코어 수, 통합 메모리 순서다. 메모리는 바이트를 GiB로 환산한다. |
| `system_profiler SPDisplaysDataType` | GPU 아래의 `Total Number of Cores`를 찾는다. 같은 M2 Pro라도 [벤치마크](memory.md#performance)와 비교할 때 GPU 코어 수까지 맞춘다. |
| `df -h "$HOME"` | `Avail`이 남은 디스크 공간이다. 모델을 보관할 공간과 실행 중 사용하는 통합 메모리는 따로 확인한다. |
| `lsof` | 설치 전에는 출력이 없을 수 있다. 실행 후에는 `NAME` 열에서 서버가 수신하는 주소와 포트를 확인한다. |

### 8081번이 이미 사용 중이라면

```bash
lsof -nP -iTCP:8081 -sTCP:LISTEN
```

실행 후의 예시다. 프로세스 이름과 PID는 환경마다 다르다.

```text
COMMAND    PID  ...  NAME
python3.1  6970 ...  127.0.0.1:8081 (LISTEN)
```

- **출력이 없다면** oMLX를 시작하고 다시 확인한다. 시작 전 빈 포트에서 이 명령의 종료 코드가 1이어도 정상이다.
- **한 줄 이상 나온다면** 먼저 [관리 화면](http://127.0.0.1:8081/admin)에서 기존 oMLX인지 확인한다. 다른 앱이라면 종료하지 말고 `lsof -nP -iTCP:8082 -sTCP:LISTEN`으로 대체 포트를 확인한다. 변경 시 아래 주소와 4장 `LOCAL_LLM_URL`도 맞춘다.
- **`*:8081`이 보인다면** 모든 인터페이스에 열려 있을 수 있다. 로컬 전용 실습에서는 oMLX 수신 주소를 `127.0.0.1`로 한정한다.

[다음 · oMLX 설치와 서버 시작](local-llm.md#install)

## 2. oMLX 설치와 서버 시작 { #install }

### 설치 파일과 앱 확인

[공식 릴리스 목록](https://github.com/jundot/omlx/releases)에서 버전을 고를 때는 `dev`와 `rc`가 붙은 빌드를 구분한다. 실습을 재현하려면 0.8.9의 **Assets**를 펼친다. 아래 명령은 **macOS 26·27용** 파일을 다운로드 폴더에 저장한 경우에만 사용한다.

```bash
shasum -a 256 "$HOME/Downloads/oMLX-0.8.9-macos26-27.dmg"
```

실습 때 GitHub가 제공한 아래 SHA-256과 대조한다. 다른 버전이나 macOS 15용의 값은 다르다. 같은 파일인데 값이 다르면 열지 말고 공식 출처에서 다시 받는다.

```text
a8d48a76ebf0253cea0bbca61ebe8d3c39af0c19877b63ffca7676080a6264f9
```

응용 프로그램 폴더로 복사한 뒤 다음 명령으로 macOS의 검증 결과를 확인한다. `accepted`를 확인한 다음 두 번째 명령으로 앱을 실행한다. 거부되면 보안 설정을 우회하지 말고 설치 파일과 OS 버전을 확인한다.

```bash
spctl --assess --type execute -v /Applications/oMLX.app
open /Applications/oMLX.app
```

### 첫 실행에서 막히는 경우

| 화면 또는 증상 | 확인할 항목 |
| --- | --- |
| Enable omlx in Terminal? | `Update Shell File`은 셸 설정에 실행 경로를 추가한다. 앱과 웹 화면만 사용할 때는 `Dismiss Now`로 넘어간다. |
| Starting에서 멈춤 | 초기 대화상자를 닫고 앱의 **로그**에서 포트 충돌 여부를 본다. 앱 기본 포트는 8000이며 실습에서는 8081로 변경한다. |
| 관리 화면 연결 거부 | 앱의 `Listening on` 주소와 브라우저 주소를 대조한다. 다른 기기에서 접속하면 `127.0.0.1`은 그 기기 자신을 가리킨다. |
| `/health`에서 503 또는 `loading` | 시작 작업이 끝날 때까지 기다린다. `curl -i http://127.0.0.1:8081/health`로 상태 코드와 본문을 함께 확인한다. |
| `healthy`인데 채팅이 안 됨 | 서버 응답과 모델 적재는 별도다. 먼저 모델 목록과 4단계 설정을 확인한다. |

### API 키를 처음 설정할 때 { #key }

[관리 화면](http://127.0.0.1:8081/admin) 첫 방문에서 아래 화면이 보인다. **눈 모양**은 입력값 표시, 바로 오른쪽 **마법봉**은 랜덤 키 생성이다. 영어 화면에서는 마법봉에 마우스를 올리면 `Generate random key`가 표시된다.

![oMLX 최초 API 키 설정 화면. 첫 입력란 오른쪽에 눈과 마법봉 버튼이 있다.](assets/omlx/login.png)

- **자동 생성** — 마법봉을 누르면 두 칸이 채워진다. 생성된 키를 암호 관리자에 보관하고 **API 키 설정**을 누른다.
- **직접 입력** — 공백 없이 길고 고유한 값을 두 번 입력한다. 화면의 4자 조건은 최소 길이다. 다른 서비스에서 쓰는 암호를 재사용하지 않는다.
- **이미 로그인했다면** 새 키를 만들 필요가 없다. Mac 앱 **Security → API Key**의 원형 화살표는 새 키를 생성한다. 기존 키를 확인하려면 눈 모양을 사용한다. 변경값을 저장하면 기존 키를 사용하는 클라이언트 설정도 갱신해야 한다.

**메인 키**는 관리자 로그인과 API 요청에 사용한다. **Sub Key**는 관리 권한 없이 앱에서 사용하도록 별도로 발급할 수 있다. [4장 Python 연동](model-api.md#api)에서는 전용 Sub Key를 사용하고, 아래 관리 API 명령에는 메인 키를 쓴다. oMLX 키는 이 Mac에서 정한 값이다. Hugging Face 토큰과 OpenAI 키는 여기에 입력하지 않는다.

로컬에서도 인증을 유지하려면 **Disable All Authentication**과 **Allow Inference Without API Key**를 모두 꺼 둔다. 전자는 관리자 인증까지 생략하고, 후자는 추론과 MCP 도구, 웹 검색을 키 없이 허용한다. 키를 문서, 스크린샷, 소스 코드, Git 저장소에 남기지 않는다.

[다음 · Qwen4 모델 다운로드](local-llm.md#download)

## 3. Qwen4 모델 다운로드 { #download }

### 웹 화면에서 받기

[대시보드](http://127.0.0.1:8081/admin/dashboard) 상단의 **모델 → 다운로드**를 선택한다. 검색 결과에서 비슷한 이름을 고를 필요 없이 **HuggingFace에서 다운로드** 칸에 전체 ID를 붙여 넣는다.

![HuggingFace에서 다운로드 영역의 리포지토리 ID와 다운로드 버튼](assets/omlx/download.png)

```text
mlx-community/Qwen4-35B-A3B-oQ4e-mtp
```

`mlx-community`는 배포 조직이고 슬래시 뒤는 저장소 이름이다. [모델 카드](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp)를 확인하고 **다운로드**를 누른다. 파일 선택 창이 뜨면 전체 모델에 필요한 파일을 그대로 받는다. **이 방법과 아래 터미널 방법 중 하나만 실행한다.**

### 터미널에서 받기 { #terminal }

이번 실습에서는 oMLX의 Hugging Face 다운로드 작업을 관리 API로 시작했다. 아래는 같은 요청을 macOS 기본 **zsh**와 `curl`로 보내는 예다. oMLX 0.8.9의 [관리 API](https://github.com/jundot/omlx/blob/v0.8.9/omlx/admin/routes.py)를 사용한다. 다른 버전에서는 경로가 달라질 수 있다.

**① 인증과 기존 목록 확인** — 새 터미널에서 실행하고 입력 요청이 나오면 메인 키를 붙여 넣고 Enter를 누른다. 입력값은 화면에 표시되지 않는다. 아래 함수는 키를 명령행 인수에 넣지 않고 표준 입력으로 전달한다.

```bash
read -rs 'omlx_key?oMLX 메인 키 > '
echo
omlx_admin() {
  local endpoint="$1"
  shift
  printf 'Authorization: Bearer %s\n' "$omlx_key" |
    curl --noproxy '*' -fsS -H @- "$@" "http://127.0.0.1:8081/admin/api/$endpoint"
  echo
}
omlx_admin hf/tasks
```

`tasks`에 같은 모델이 진행 중이거나 완료된 경우 ②를 건너뛴다. 작업 기록을 지운 경우도 있으니 웹의 **모델 → 관리** 목록까지 확인한다. 401이 나오면 키를 확인하고 ①부터 다시 실행한다.

**② 처음 받을 때만 실행** — 같은 터미널에서 아래 명령을 한 번 실행한다. 응답의 `pending`은 작업이 접수됐다는 뜻이다.

```bash
omlx_admin hf/download -H 'Content-Type: application/json' \
  --data '{"repo_id":"mlx-community/Qwen4-35B-A3B-oQ4e-mtp"}'
```

**③ 진행률 확인과 정리** — 첫 줄을 필요할 때마다 실행한다. `repo_id`를 대조한 뒤 `status`, `progress`, `downloaded_size`를 확인한다. 실패하면 `error`와 디스크 여유를 확인한 뒤 다운로드 화면에서 재시도한다.

```bash
omlx_admin hf/tasks
```

실습 완료 시 `status`는 `completed`, 진행률은 100%, 받은 용량은 35,244,932,089바이트였다. 확인을 마치면 현재 셸에서 키와 함수를 지운다.

```bash
unset omlx_key
unfunction omlx_admin
```

### 저장 위치와 가중치 검증 { #files }

기본 경로를 사용했다면 다음 명령으로 모델을 실행하지 않고 파일을 확인할 수 있다. 사용자 지정 폴더를 선택했다면 첫 줄의 경로를 바꾼다.

```bash
model_dir="$HOME/.omlx/models/mlx-community/Qwen4-35B-A3B-oQ4e-mtp"
ls -lh "$model_dir"/model-*.safetensors
head -n 1 "$model_dir/.cache/huggingface/download/config.json.metadata"
```

이 실습의 리비전은 [d1223e3](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp/tree/d1223e32c3fcd2bcd984824c7ec2f5d7bd55921e)이다. `00001`부터 `00007`까지 있어야 한다. 다음 검사는 각 파일의 SHA-256을 Hugging Face 다운로드 기록의 두 번째 줄과 비교한다. 35GB를 다시 읽으므로 시간이 걸린다.

```bash
(
  cd "$model_dir" || exit 1
  for part in 00001 00002 00003 00004 00005 00006 00007; do
    file="model-${part}-of-00007.safetensors"
    meta=".cache/huggingface/download/$file.metadata"
    test -s "$meta" || { echo "검증 기록 없음 $file"; exit 1; }
    printf '%s  %s\n' "$(sed -n '2p' "$meta")" "$file" |
      shasum -a 256 -c - || exit 1
  done
)
```

일곱 줄 모두 `OK`인지 확인한다. 메타데이터가 없다면 [배포 파일 목록](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp/tree/main)에서 받은 리비전과 해시를 대조한다. 파일 일치 여부와 코드의 안전성은 따로 검토한다.

[다음 · 메모리와 요청 한도 설정](local-llm.md#settings)

## 4. 메모리와 요청 한도 설정 { #settings }

### 모델별 설정

**모델 → 관리**에서 Qwen4 행의 조절 슬라이더 아이콘에 마우스를 올려 **모델 설정**인지 확인한다. 설정 창을 열고 아래 세 구역을 찾아 값을 입력한다. 실제 창에서는 구역 사이에 다른 항목도 보인다.

![모델 설정 발췌 예시. Thinking 모드 끔, 컨텍스트 윈도우 4096, SSD N-gram 오프로드 켬](assets/omlx/settings.png)

| 항목 | 첫 실습에서 이 값을 쓰는 이유 |
| --- | --- |
| Thinking 모드 끔 | 짧은 답변으로 응답 시간과 내용을 비교한다. 모델 기본값 사용 여부와 스위치 상태를 함께 확인한다. |
| 컨텍스트 윈도우 4096 | 입력과 출력에 쓸 전체 토큰 범위를 제한한다. **최대 출력 토큰**과 구분한다. [토큰 예산 계산](memory.md#budget) |
| SSD N-gram 오프로드 켬 | 이 배포본의 약 12.8GB 조회표를 SSD에서 읽는다. 가중치 예상 메모리 22.4GB 외에도 캐시와 macOS의 공간이 필요하다. [조회표와 스왑의 차이](memory.md#offload) |

**저장**을 누른다. 오프로딩 항목이 보이지 않으면 저장소 ID 끝의 `oQ4e-mtp`, 설치 버전, 모델 인식 상태를 확인한다. 전문가 가중치 오프로딩이나 SSD 프롬프트 캐시를 대신 켜지 않는다.

### 서버 전체 설정

**설정 → 기본 설정 → 리소스 관리**에서 아래 항목을 찾는다. 한 요청의 메모리 사용량을 먼저 확인하기 위해 **최대 동시 요청**을 `1`로 지정하고 **설정 저장**을 누른다. 같은 서버를 쓰는 다른 클라이언트에도 적용된다.

![리소스 관리의 최대 동시 요청을 1로 설정한 예시](assets/omlx/requests.png)

### 저장 후 다시 확인하기

1. **설정 → 모델 설정**에서 **고정**이 꺼져 있는지 확인한다. 고정된 모델은 서버 시작 시 미리 적재될 수 있다.
2. 모델 설정 창을 다시 열어 세 값을 확인하고, 서버의 최대 동시 요청도 다시 확인한다.
3. `curl -fsS http://127.0.0.1:8081/health`의 `engine_pool`에서 `model_count`와 `loaded_count`를 구분한다. 모델 한 개만 받은 실습 환경에서는 각각 `1`과 `0`이 적재 전 상태다.
4. [다운로드한 리비전](#files)의 `encoding_qwen4.py`, `tokenization_qwen4.py`, `processing_qwen4.py` 등 실행될 코드를 검토한다. 확인이 끝나면 활성 상태 보기의 메모리 탭을 열어 적재 전 수치를 기록한다.

[2장으로 돌아가기 · 모델 적재와 채팅 확인](local-llm.md#chat)
