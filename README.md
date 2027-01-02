# AI GitGen

코드를 수정한 뒤 커밋 메시지나 PR 설명을 작성하는 시간을 줄이기 위해 만든 CLI 도구입니다. `git status`와 `git diff`로 변경 내용을 가져오고, AI API를 이용해 커밋 제목과 PR 초안을 작성합니다.

## 실행 환경 (Linux)

- Ubuntu Linux 또는 WSL2 Ubuntu
- Python 3.10 이상
- Git
- OpenAI 호환 AI API Key

Python 기본 라이브러리만 사용했습니다. 추가 패키지를 설치할 필요는 없습니다.

## 설치 및 설정

```bash
git clone https://github.com/hyeonla906/ai-gitgen.git
cd ai-gitgen
python3 --version
git --version
python3 main.py --help
```

API Key와 Chat Completions 요청 주소는 사용 중인 서비스의 API 문서에서 확인합니다. 키는 아래 명령을 실행한 다음 표시되는 입력창에 붙여넣으면 화면에 나타나지 않습니다. 요청 주소의 호스트는 실제 API 주소로 바꿉니다.

**Ubuntu Bash**

```bash
read -rsp 'AI API Key: ' AI_API_KEY
echo
export AI_API_KEY
export AI_API_URL="https://YOUR_API_HOST/v1/chat/completions"
```

## 사용 방법

Git 저장소의 루트 폴더에서 파일을 수정한 뒤 실행합니다. 다른 프로젝트에서 사용할 때는 `main.py`의 절대 경로를 지정하면 됩니다.

```bash
# 커밋 메시지 생성
python3 main.py commit

# PR 제목과 본문 생성
python3 main.py pr

# 안전 모드로 실행
python3 main.py pr --safe-mode
```

모델이나 응답 길이도 직접 설정할 수 있습니다.

```bash
python3 main.py commit --model gemini-3.1-flash-lite --temperature 0.2 --max-tokens 300
```

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `--model` | `gemini-3.1-flash-lite` | 사용할 모델 ID |
| `--temperature` | `0.3` | 0~2 사이의 값으로 응답의 다양성을 조절 |
| `--max-tokens` | `700` | 응답의 최대 토큰 수 |
| `--safe-mode` | 꺼짐 | diff 전송량 제한 |

모델은 사용 중인 API에서 지원하는 것으로 선택합니다. temperature를 낮추면 비교적 일관된 문장을 얻을 수 있고, 토큰 수가 너무 작으면 PR 본문이 중간에 잘릴 수 있습니다.

## 출력 예시

아래 내용은 출력 형태를 보여 주기 위한 예시입니다. 실제 문장은 변경한 코드에 따라 달라집니다.

### 커밋 메시지

```text
[INFO] Git status 수집 완료: 1개 파일 변경 감지
[INFO] Git diff 수집 완료: 10줄
[INFO] AI API 요청 중... (호출 횟수: 1)
[DONE] 초안 생성 완료
--- Commit Message ---
feat: 나눗셈 함수 및 0으로 나누기 예외 처리 추가
----------------------
```

### PR 초안

```text
--- PR Title ---
feat: 계산기 나눗셈 기능 추가

--- PR Body ---
## Why
- 계산기에서 나눗셈을 사용할 수 있도록 기능을 추가합니다.

## What
- divide 함수를 추가하고 0으로 나누면 예외가 발생하도록 처리합니다.

## How to Test
- divide(10, 2)가 5를 반환하는지 확인합니다.
- divide(10, 0)에서 ValueError가 발생하는지 확인합니다.
----------------------
```

생성된 제목과 본문은 내용을 확인하고 복사해서 사용합니다.

## 구현 과정

1. `subprocess.run()`으로 `git status`, `git diff --cached`, `git diff`를 실행합니다. 신규 파일도 `git diff --no-index`로 수집합니다.
2. 변경된 파일 목록과 diff에서 민감정보를 마스킹한 뒤 명령에 맞는 프롬프트를 만듭니다.
3. 모델, temperature, max_tokens와 프롬프트를 JSON으로 구성하여 REST API에 POST 요청을 보냅니다. API Key는 Authorization 헤더에 사용합니다.
4. 응답 JSON을 파싱하고 커밋 제목은 최대 72자, PR 제목은 최대 80자로 제한합니다. 커밋 제목은 50자 이내를 권장하며 PR 본문에는 Why, What, How to Test와 각 섹션의 불릿을 넣습니다.

## 테스트 결과

VS Code의 WSL: Ubuntu 통합 터미널에서 Linux, Python 3.14.4, Git 2.53.0으로 확인했습니다.

| 확인한 내용 | 결과 |
| --- | --- |
| 신규·staged·unstaged 변경 사항 수집 | 통과 |
| 변경 사항 없음, 환경변수 누락 처리 | 통과 |
| API 요청 파라미터와 호출 횟수, 안전 모드 | 로컬 테스트 통과 |
| 커밋 제목 길이 및 PR 본문 형식 | 모의 응답으로 검증 |
| 실제 AI API 연결 | Linux에서 요청 전송 후 HTML 오류 응답 확인 |
| 실제 커밋 메시지 생성 | API 오류로 생성 실패 |
| 실제 PR 초안 생성 | 실제 API 응답 정상화 후 검증 필요 |

Linux에서 API Key 형식을 확인한 뒤 `python3 main.py commit --safe-mode`를 실행했습니다. Git 변경 내용 수집과 API 요청 전송까지 진행됐지만, 서버가 JSON 대신 HTML 오류 페이지를 반환해 초안 생성에 실패했습니다.

### 변경 사항이 없는 경우

![Linux 실행 환경 및 변경 없음](docs/evidence/linux-no-change.png)

### API Key가 없는 경우

![Linux API Key 미설정 오류](docs/evidence/linux-missing-key.png)

### 실제 API 요청 결과

![Linux API 요청 및 오류 응답](docs/evidence/linux-api-error.png)

## 주의사항

- API Key와 URL은 환경변수로 관리합니다. 인증 실패, 네트워크 오류, 설정 누락 등이 발생하면 오류 메시지가 출력됩니다.
- API Key, 이메일, 비밀번호나 토큰과 같은 일부 패턴은 마스킹합니다. 마스킹으로 모든 민감정보를 잡아낼 수는 없으니 전송 가능 여부를 확인하세요.
- 기본 diff 전송량은 최대 60,000자입니다. `--safe-mode`를 사용하면 변경 목록 10줄, diff 200줄 및 12,000자로 제한합니다.
- 실행마다 API를 최대 한 번만 호출합니다. 입력 및 출력 토큰 수에 따라 사용량이 차감됩니다.
- 현재 Git 작업 트리와 스테이징 영역의 변경을 사용하므로, 실제 커밋 전에 PR 초안도 생성해 두는 것이 좋습니다.

## 파일 구성

- `main.py` - Git 변경 수집, API 요청, 결과 출력 및 예외 처리
- `README.md` - 실행 방법 및 테스트 결과
- `docs/evidence/` - 터미널 실행 화면
- `.gitignore` - 환경변수 파일과 Python 캐시 제외
