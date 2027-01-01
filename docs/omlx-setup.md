# oMLX 설치와 모델 설정 따라 하기

[2장 실습으로 돌아가기](local-llm.md#setup) · [API 키](#key) · [다운로드](#download) · [터미널 명령](#terminal) · [메모리 설정](#settings) · [모드 선택](#guard-log) · [적재 기록](#load-log) · [채팅 실측](#chat-log)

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

[2장 4단계 화면을 보며 설정하기](local-llm.md#settings) · [모델 저장](local-llm.md#save-model) · [서버 저장](local-llm.md#save-server)

### 왜 이 네 값을 먼저 정할까?

| 적용 범위 | 항목 | 첫 실습에서 확인할 점 |
| --- | --- | --- |
| Qwen4 | Thinking 모드 끔 | 짧은 질문에 대한 답변과 응답 시간을 비교한다. 모델 기본값으로 되돌리면 다음 실행 때 동작이 달라질 수 있다. |
| Qwen4 | 컨텍스트 윈도우 4096 | 입력과 출력을 합친 범위다. 출력만 4096으로 지정하면 입력을 포함한 전체 문맥은 제한되지 않는다. [토큰 예산 계산](memory.md#budget) |
| Qwen4 | SSD N-gram 오프로드 켬 | 약 12.8GB인 조회표를 SSD에 두고 필요한 행을 읽는다. 디스크의 모델 파일 크기는 그대로다. [조회표와 스왑의 차이](memory.md#offload) |
| 서버 전체 | 최대 동시 요청 1 | 한 요청의 메모리 사용량부터 측정한다. 동시에 여러 요청을 처리할 때는 각 요청의 상태와 캐시가 추가될 수 있다. |

### 설정 화면이 예시와 다르다면

| 증상 | 확인 방법 |
| --- | --- |
| 모델 행에서 슬라이더가 보이지 않는다 | **모델 → 관리**에서 목록을 새로고침한다. 창이 좁다면 목록을 오른쪽으로 스크롤한다. 모델 이름이 `-mtp`까지 일치하는지 확인한다. |
| SSD N-gram 스위치가 켜진 채 잠겨 있다 | 메모리 한도 때문에 oMLX가 오프로딩을 강제했다는 안내가 표시되는지 확인한다. 켜진 상태를 유지한다. |
| SSD N-gram 항목 자체가 없다 | 지원되는 모델인지, 다운로드가 완료됐는지, 앱 버전이 맞는지 확인한다. 전문가 가중치 오프로딩과 SSD 프롬프트 캐시는 다른 기능이다. |
| 숫자를 저장했는데 그대로다 | 모델 창의 **저장**과 서버 페이지의 **설정 저장**을 구분한다. 기본 설정의 전역 컨텍스트 대신 해당 모델의 생성 기본값을 확인한다. |

### 터미널에서 저장된 네 값만 확인하기 { #verify-values }

기본 폴더를 사용하는 macOS용 oMLX 0.8.9에서 다음 명령으로 저장값을 읽을 수 있다. 전체 설정 파일에는 인증 정보가 들어 있으므로 필요한 항목만 조회한다.

```bash
model='models.Qwen4-35B-A3B-oQ4e-mtp'
for field in enable_thinking max_context_window qwen4_ple_ssd_offload; do
  printf '%s = ' "$field"
  plutil -extract "$model.$field" raw -o - "$HOME/.omlx/model_settings.json"
done
printf 'max_concurrent_requests = '
plutil -extract scheduler.max_concurrent_requests raw -o - "$HOME/.omlx/settings.json"
```

이번 실습에서 확인한 결과다.

```text
enable_thinking = false
max_context_window = 4096
qwen4_ple_ssd_offload = true
max_concurrent_requests = 1
```

항목이 없다면 기본값을 사용하는 경우도 있다. 설정 파일을 직접 수정하지 말고 웹에서 해당 값을 확인한다. 특히 Thinking이 기본값으로 꺼져 있어도 명시적으로 저장된 `false`와는 구분된다.

### 메모리 한도와 적재 예상치 비교하기 { #capacity }

`/health`의 `engine_pool.final_ceiling`은 oMLX가 보고하는 메모리 상한이다. 값은 바이트 단위이고, 시스템의 메모리 사용 상황에 따라 달라질 수 있다. [oMLX의 한도 계산 방식](https://github.com/jundot/omlx/blob/v0.8.9/omlx/process_memory_enforcer.py)

```bash
curl -fsS http://127.0.0.1:8081/health |
  plutil -extract engine_pool.final_ceiling raw -o - - |
  awk '$1 > 0 {printf "현재 적재 한도 %.2f GiB\n", $1/1073741824}'
```

숫자가 출력되지 않으면 먼저 [서버 상태](local-llm.md#check-settings)를 확인한다. 값이 0이거나 필드가 없는 경우 이 명령만으로 적재 가능 여부를 판단할 수 없다.

| 32GB Mac mini에서 확인한 값 | 해석 |
| --- | --- |
| 약 22.4GB ≈ 20.9GiB | SSD 조회표를 뺀 가중치 규모다. |
| 약 23.54GB ≈ 21.92GiB | oMLX 0.8.9가 이 리비전의 가중치에 5%를 더해 추정한 적재량이다. [추정식](https://github.com/jundot/omlx/blob/v0.8.9/omlx/patches/mlx_vlm_qwen4_exp_compat/residency.py) |
| 17.33GiB → 16.86GiB | 설정 직후 두 번 조회한 상한이다. 두 번 모두 적재 예상치보다 낮았다. |

**예상치보다 한도가 낮다면** 활성 상태 보기에서 메모리 사용량이 큰 앱을 확인한다. 필요한 작업을 저장한 뒤 사용하지 않는 앱을 종료하고 위 명령을 다시 실행한다. 여전히 부족하면 더 작은 모델도 검토한다. 한도를 맞추기 위해 메모리 보호 기능을 끄지 않는다.

**한도가 예상치보다 높아도** 추론 중에는 KV 캐시와 작업 버퍼가 더 필요하다. 실제 적재와 응답 성공 여부는 5단계에서 확인한다. [다운로드한 리비전](#files)의 `encoding_qwen4.py`, `tokenization_qwen4.py`, `processing_qwen4.py` 등 실행될 코드도 첫 적재 전에 검토한다.

[2장으로 돌아가기 · 적재 전 확인](local-llm.md#check-settings)

## 5. 메모리 모드 선택과 적재 기록 { #guard-log }

Mac mini M2 Pro 32GB, oMLX 0.8.9, [Qwen4 리비전 d1223e3](#files)에서 확인했다. SSD N-gram 오프로드를 켜고 문맥 4,096토큰, 동시 요청 1개, Thinking 끔으로 진행했다.

### 메모리 가드를 어떻게 고를까?

| 모드 | 선택할 때 고려할 점 | 이번 실습 |
| --- | --- | --- |
| Safe | 다른 앱의 여유가 중요할 때 먼저 확인한다. 모델에 허용되는 한도가 작을 수 있다. | 미측정 |
| Balanced | 개발 도구와 함께 쓸 때 먼저 확인한다. | 앱 정리 후에도 한도 부족 |
| Aggressive | 다른 앱에 남기는 여유가 작아 압축과 스왑이 늘 수 있다. 적재와 생성 중 압력을 함께 확인한다. | 선택 후 적재 성공 |
| Custom | 상한을 직접 지정한다. 숫자를 높여도 물리 메모리가 늘지는 않는다. | 24 GiB를 검토했지만 적용하지 않음 |

[한도 조회 명령](#capacity)은 현재 적용된 한도를 보여 준다. 아래 두 모드의 비교값은 같은 시점에 oMLX 관리 API의 `memory_guard_preview`에서 각 모드의 `ceiling_bytes`를 읽어 GiB로 환산한 **예상 한도**다. 모드를 매번 바꾸거나 모델을 반복 적재하지 않았다.

| 확인 시점 | Balanced | Aggressive |
| --- | ---: | ---: |
| 첫 정리 전 | 16.71 GiB | 20.70 GiB |
| Chrome·Safari·시스템 설정 종료 후 | 17.97 GiB | 21.62 GiB |
| 다음 정리 직전 재측정 | 18.39 GiB | 21.94 GiB |
| Logi Options+ 에이전트·플러그인과 Codex의 oMLX 대시보드 탭 정리 후 | 18.69 GiB | 22.16 GiB |

먼저 중복으로 열어 둔 브라우저를 종료했다. 다음에는 로컬 가이드 탭을 남기고 관리 탭만 닫았다. oMLX와 문서 서버는 유지했다. Logi Options+는 이번 로그인 세션에서 에이전트와 플러그인만 종료했고 업데이트 서비스는 유지했다. 사용자 지정 버튼이 필요하면 이 단계는 건너뛴다. 앱 삭제나 Mac 초기화는 하지 않았다.

**왜 22.16 GiB에서 시도했을까?** 오프로딩 적용 후 모델 예상치 21.92 GiB와 기존 oMLX 점유량 0.21 GiB를 더해 약 22.13 GiB를 기준으로 삼았다. 마지막 7회 예상 한도는 22.06~22.18 GiB였다. 중앙값이 기준을 넘었어도 순간적으로 부족할 수 있다. 실제 Aggressive 적용 직후에는 22.14 GiB였다. 이 값은 이 Mac에서 적재를 시도한 시점의 기록이며, 생성까지 보장하는 권장 한도는 아니다.

[본문으로 돌아가기 · Qwen4 로드](local-llm.md#load)

### 적재 중과 대기 중의 차이 { #load-log }

로그에서 `Qwen4-Exp PLE mode`가 `mmap`으로 표시됐다. 모델 자체는 약 21.27 GiB, 서버를 포함한 oMLX 점유량은 21.41 GiB였다. 적재 후 다시 조회한 Aggressive 예상 한도는 25.49 GiB였다. 한도와 점유량의 차이를 Mac의 남은 물리 메모리로 해석하지 않는다.

| 시점 | Mac 전체 사용량 | oMLX 점유량 | 스왑 사용량 | 압력 |
| --- | ---: | ---: | ---: | --- |
| 로드 직전 | 28 G | 0.21 GiB | 0 | 정상 |
| 적재 중 스왑 최대 관측 시점 | 29 G | 미측정 | 3.72 GiB | 주의 |
| 약 15초 뒤 적재 완료 | 31 G | 21.41 GiB | 1.95 GiB | 주의 |
| 적재 약 54초 뒤 | 30 G | 21.41 GiB | 1.92 GiB | 주의 |
| 첫 질문 직전 | 31 G | 21.41 GiB | 3.76 GiB | 주의 |
| 첫 답변 직후 | 31 G | 21.63 GiB | 1.21 GiB | 정상 |

Mac 전체는 터미널 `top`의 `PhysMem` 표시값으로 파일 캐시 등이 포함될 수 있다. 활성 상태 보기의 숫자와 직접 비교하지 않는다. oMLX는 관리 API의 `omlx_phys_footprint_bytes`를 환산했다. 전체 사용량에 이미 포함되므로 두 열을 더하지 않는다.

**첫 질문 직전에 다시 측정하는 이유** — 적재 약 54초 뒤 1.92 GiB였던 스왑이 질문 직전에는 3.76 GiB였다. 그 사이 증가량을 질문 처리 비용에 포함하지 않도록 단계마다 기준을 새로 잡는다.

[본문으로 돌아가기 · 한국어 질문 보내기](local-llm.md#first-chat)

## 6. 응답 시간과 메모리 측정 기록 { #chat-log }

### 첫 글자와 전체 응답 시간을 구분하기

실습에서는 내장 채팅과 같은 모델에 로컬 `POST /v1/chat/completions`로 요청했다. 매번 사용자 메시지 하나만 보냈고 `stream`과 `stream_options.include_usage`를 켰다. 아래는 마지막 스트리밍 응답의 `usage` 기준이다. 브라우저 렌더링 시간은 포함하지 않는다.

| 요청 | 입력 중 캐시 재사용 | 출력 / 상한 | 생성 시간 | 종료 사유 |
| --- | ---: | ---: | ---: | --- |
| 첫 질문 | 39개 중 0개 | 57 / 128 | 4.92초 | `stop` |
| 첫 질문 반복 | 39개 중 34개 | 47 / 128 | 1.13초 | `stop` |
| 새 코드 질문 | 49개 중 0개 | 128 / 128 | 2.70초 | `length` |
| 코드 질문 반복 | 49개 중 44개 | 449 / 512 | 10.00초 | `stop` |

- **첫 토큰 지연**은 `time_to_first_token`이다. 첫 요청은 첫 토큰까지 29.55초, 전체 34.48초였다. 대기가 길었던 원인을 이 기록만으로 특정할 수는 없다.
- **생성 속도**는 `generation_tokens_per_second`다. 첫 답변은 57토큰을 약 4.92초 동안 생성했다. 전체 시간으로 나누면 첫 토큰 대기까지 포함돼 다른 지표가 된다.
- **캐시**는 `prompt_tokens_details.cached_tokens`에서 확인한다. 반복 질문은 입력 대부분을 재사용했다. 새 코드 질문은 캐시 없이도 첫 토큰까지 0.50초였다.
- **완결성**은 `choices[].finish_reason`과 답변 마지막 문장을 함께 본다. `length`가 나오면 남은 문맥과 출력 상한을 확인한다. 이번에는 재시도 한 건의 `max_tokens`만 512로 높였다. 두 응답은 길이와 캐시 조건이 달라 완료 시간만으로 속도를 비교하기 어렵다.

첫 질문을 반복했을 때 “접근しようすると”처럼 한국어와 일본어가 섞였다. 내용 정확도와 언어 일관성을 따로 평가한다. 다음에는 “한국어로만 답해 줘”를 추가한 실험을 **별도 조건**으로 기록한다.

### 스왑 사용량이 줄어도 쓰기가 생겼을까?

터미널에서 요청 전후에 각각 실행한다. 순간적인 최대치를 보려면 생성 중에도 활성 상태 보기를 관찰한다.

```bash
top -l 1 -n 0 | grep PhysMem
sysctl vm.swapusage
vm_stat | grep -E 'page size|Swapouts'
```

`vm.swapusage`의 `used`는 그 시점의 스왑 점유량이다. `Swapouts`는 부팅 후 스왑으로 내보낸 누적 페이지 수다. 같은 부팅 세션에서 두 시점의 차이를 비교한다.

| 시점 | oMLX 점유량 | 스왑 사용량 | 누적 Swapouts | 압력 |
| --- | ---: | ---: | ---: | --- |
| 첫 질문 전 | 21.41 GiB | 3.76 GiB | 390,968 | 주의 |
| 첫 답변 직후 | 21.63 GiB | 1.21 GiB | 574,976 | 정상 |
| 같은 질문 반복 후 | 21.63 GiB | 1.17 GiB | 574,976 | 정상 |
| 코드 질문 직후 | 22.07 GiB | 1.13 GiB | 574,976 | 정상 |
| 코드 질문 재시도 후 | 21.82 GiB | 1.13 GiB | 574,976 | 정상 |
| 마지막 답변 15초 뒤 | 21.62 GiB | 1.11 GiB | 574,976 | 정상 |

첫 요청 동안 스왑 점유량은 줄었지만 누적 수는 184,008페이지 늘었다. 이 Mac의 페이지 크기 16,384바이트를 곱하면 약 2.81 GiB다. 시스템 전체 수치라 특정 앱의 쓰기량으로 단정할 수 없다. 이후 세 요청에서는 추가 스왑 아웃이 관측되지 않았다.

### 다음 측정에 쓸 기록표

Lightning MTP와 FP16 Activations의 현재 값을 먼저 적고 비교할 때 한 항목씩만 변경한다. 내장 벤치마크 결과는 [공개 측정 조건](memory.md#performance)과 입력 길이, 출력 길이, 동시 요청 수를 맞춘 뒤 별도로 기록한다.

| 측정 시점 | 사용된 메모리 | 메모리 압력 | 스왑 사용량 | 누적 Swapouts |
| --- | --- | --- | --- | --- |
| 모델 적재 전 | — | — | — | — |
| 모델 적재 직후 | — | — | — | — |
| 질문 직전 | — | — | — | — |
| 답변 생성 중 | — | — | — | — |
| 응답 종료 1분 후 | — | — | — | — |
| 모델 해제 후 | — | — | — | — |

[본문으로 돌아가기 · 성능 측정](local-llm.md#measure) · [다음 · 기준 설정과 측정 결과 기록](local-llm.md#record)
