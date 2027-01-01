# AI GitGen

Git 변경 내용을 분석해 커밋 메시지와 Pull Request(PR) 제목·본문 초안을 자동으로 작성하는 Python CLI입니다. Git 변경 정보를 OpenAI 호환 AI API에 전달하고, 결과를 정해진 형식으로 터미널에 출력합니다.

## 주요 기능

- `git status`, `git diff`로 변경 파일 및 staged/unstaged 변경 내용 수집
- 신규 파일의 변경 내용 수집
- `commit` 명령으로 한 줄 커밋 제목 생성
- `pr` 명령으로 제목과 Why / What / How to Test 본문 생성
- 모델, temperature, 최대 출력 토큰을 CLI 옵션으로 설정
- 제목 길이 제한 및 PR 본문 형식 후처리
- 민감정보 마스킹 및 안전 모드 지원
- API 인증, 네트워크, Git 오류 및 변경 사항 없음 처리

## 설치

**필수 환경**

- Python 3.10 이상
- Git
- OpenAI 호환 API Key 및 API 사용 가능한 계정

Python 표준 라이브러리만 사용하므로 별도 패키지 설치는 필요하지 않습니다.

소스 코드를 내려받은 뒤 프로젝트 폴더로 이동합니다.

```bash
git clone https://github.com/hyeonla906/ai-gitgen.git
cd ai-gitgen
python --version
git --version
python main.py --help
```

## API 환경변수 설정

사용할 AI 서비스의 API 콘솔에서 OpenAI 호환 키를 발급받아 현재 터미널의 환경변수에 설정합니다. `YOUR_KEY`를 발급받은 키로, `YOUR_API_HOST`를 공식 API 문서에 안내된 호스트로 바꿉니다.

`AI_API_URL`에는 Chat Completions의 전체 HTTPS 요청 주소를 지정합니다. 기본 모델은 `gemini-3.1-flash-lite`이며, API에서 제공하는 모델 ID에 맞춰 `--model` 옵션으로 변경할 수 있습니다.

**Windows PowerShell**

```powershell
$env:AI_API_KEY = "YOUR_KEY"
$env:AI_API_URL = "https://YOUR_API_HOST/v1/chat/completions"
```

**macOS / Linux (bash, zsh)**

```bash
export AI_API_KEY="YOUR_KEY"
export AI_API_URL="https://YOUR_API_HOST/v1/chat/completions"
```

## 실행 방법

Git으로 관리되는 프로젝트의 루트 디렉토리에서 실행합니다. 변경 파일이 한 개 이상 있어야 합니다. 이 프로젝트 자체를 대상으로 테스트할 때는 README.md를 일부 수정한 뒤 다음 명령을 실행하세요.

```bash
python main.py commit
python main.py pr
python main.py pr --safe-mode
python main.py commit --model gemini-3.1-flash-lite --temperature 0.2 --max-tokens 300
```

다른 Git 프로젝트를 대상으로 사용할 때는 해당 프로젝트의 루트에서 `python` 뒤에 AI GitGen의 `main.py` 절대 경로를 지정하면 됩니다.

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `--model` | `gemini-3.1-flash-lite` | API 서비스에서 지원하는 챗 모델 ID |
| `--temperature` | `0.3` | 출력의 다양성 조절 (0~2, 낮을수록 일관된 결과에 유리) |
| `--max-tokens` | `700` | 최대 생성 토큰 수 (`max_tokens`로 전달) |
| `--safe-mode` | 미사용 | 변경 목록 및 diff의 전송량을 추가 제한 |

모델을 변경할 경우 OpenAI 호환 채팅과 temperature를 지원하는 모델을 골라야 합니다. 토큰 제한이 너무 작으면 응답이 중간에 잘릴 수 있습니다.

## 출력 예시

아래는 형식 설명을 위한 예시이며 실제 API 결과는 코드 변경 내용에 따라 달라집니다.

### 커밋 메시지

```text
[INFO] Git status 수집 완료: 2개 파일 변경 감지
[INFO] Git diff 수집 완료: 36줄
[INFO] AI API 요청 중... (호출 횟수: 1)
[DONE] 초안 생성 완료
--- Commit Message ---
feat: Git 변경 사항 기반 커밋 메시지 생성
----------------------
```

### Pull Request

```text
[INFO] Git status 수집 완료: 2개 파일 변경 감지
[INFO] Git diff 수집 완료: 36줄
[INFO] AI API 요청 중... (호출 횟수: 1)
[DONE] 초안 생성 완료
--- PR Title ---
feat: AI 기반 커밋 및 PR 초안 생성 기능 추가

--- PR Body ---
## Why
- 코드 변경 설명을 작성하는 반복 작업을 줄이기 위해 도구를 추가했습니다.

## What
- Git 변경 파일과 diff를 AI 입력으로 전달합니다.
- 커밋 제목과 PR 본문의 형식 검증을 적용했습니다.

## How to Test
- API Key 설정 후 python main.py commit을 실행합니다.
- python main.py pr 실행 결과에서 제목과 필수 섹션을 확인합니다.
----------------------
```

### 예외 상황

```text
[INFO] 변경 사항이 없습니다.
```

```text
[ERROR] AI_API_KEY 환경변수가 설정되지 않았습니다.
```

```text
[ERROR] AI API 호출 실패 (HTTP 401): API Key 인증 실패
```

```text
[ERROR] AI_API_URL 환경변수가 설정되지 않았습니다.
```

```text
[ERROR] AI API가 HTML 오류 페이지를 반환했습니다. API 접속 상태와 요청 정책을 확인하세요.
```

## 실행 및 검증 결과

Python 3.12, VS Code 통합 터미널, Git으로 기능을 검증했습니다. 실제 API 연결 점검에는 교육용 API 콘솔에서 발급한 OpenAI 호환 키와 기본 모델 `gemini-3.1-flash-lite`를 사용했습니다.

| 검증 항목 | 결과 |
| --- | --- |
| Git 변경 없음 종료 및 신규/staged/unstaged 파일 수집 | 통과 |
| API Key 누락 오류 | 실제 CLI 실행 통과 |
| 모델·temperature·max_tokens 파라미터 전달 및 실행당 1회 호출 | 모의 API 요청 검증 통과 |
| 안전 모드 마스킹 및 전송량 제한 | 로컬 검증 통과 |
| 커밋 제목 길이 제한, PR 제목 및 필수 섹션/불릿 구성 | 모의 API 응답 검증 통과 |
| AI API 인증 및 단순 텍스트 요청 | 실제 HTTP 200, JSON 응답 확인 |
| Git diff 기반 실제 커밋 메시지 생성 | API 웹 방화벽 차단으로 성공 검증 대기 |
| Git diff 기반 실제 PR 초안 생성 | 커밋 요청 차단 원인 확인 후 검증 예정 |

AI API의 기본 텍스트 요청은 HTTP 200과 JSON 응답(`{"title":"test"}`)을 반환했습니다. Git 변경 정보를 포함한 커밋 생성 요청에서는 웹 방화벽의 HTML 오류 페이지가 반환되었으며, CLI는 해당 오류를 감지해 사용자에게 안내합니다. 실제 커밋 및 PR 생성 검증은 API 운영진에게 허용되는 요청 형식을 확인한 후 진행할 예정입니다.

### 실제 VS Code 실행 화면

**변경 사항 없음 처리** (`python main.py commit`)

![변경 사항 없음](docs/evidence/vscode-no-change.png)

**API Key 미설정 처리** (`python main.py commit --safe-mode`)

![API Key 미설정 오류](docs/evidence/vscode-missing-key.png)

**API 보안 정책에 의한 HTML 오류 처리** (`python main.py commit --safe-mode`)

실제 실행 결과 중 로그 및 오류 메시지 첫 문장을 캡처했습니다.

![AI API HTML 오류](docs/evidence/vscode-api-html-error.png)

## 동작 구조

```text
CLI 옵션 입력
    ↓
Git status / diff 수집
    ↓
민감정보 마스킹 및 컨텍스트 구성
    ↓
OpenAI 호환 REST API 요청 (JSON)
    ↓
응답 JSON 파싱 및 출력 형식 후처리
    ↓
커밋 메시지 또는 PR 초안 출력
```

1. `subprocess.run()`으로 `git status --porcelain`, `git diff --cached`, `git diff`를 실행합니다. 추적되지 않은 파일은 `git diff --no-index`로 신규 파일의 내용을 수집합니다.
2. 환경변수에서 API Key를 읽고 HTTP Authorization 헤더에 전달합니다. 모델, temperature, 토큰 제한, 시스템 프롬프트, Git 변경 정보를 JSON 요청 본문에 구성합니다.
3. 프롬프트는 목적별 JSON 구조, 제목 길이, PR 본문 구성, 근거 기반 작성 원칙을 지정합니다. Git diff는 분석 자료로 전달합니다.
4. 응답의 JSON을 읽고 제목을 한 줄로 정리합니다. 커밋 제목은 최대 72자(50자 이내 권장), PR 제목은 최대 80자로 제한합니다. PR 본문은 필수 섹션마다 불릿을 구성하며 누락된 내용은 사용자 확인 문구로 표시합니다.
5. API 연결 실패와 HTTP 오류의 원인을 안내합니다. 변경 사항이 없으면 요청 없이 종료합니다.

## 안전 및 운영 주의사항

- API Key는 환경변수에서만 읽습니다. 키가 포함된 파일을 Git에 올리지 마세요.
- 기본적으로 알려진 API Key 패턴, 현재 사용 중인 API Key 값, 이메일, 비밀번호·토큰 할당 구문, 일부 개인 키 패턴을 마스킹하고 diff는 최대 60,000자까지 전달합니다.
- `--safe-mode`는 마스킹에 더해 변경 목록의 처음 10줄, diff의 처음 200줄 및 최대 12,000자만 전달합니다. 큰 변경의 경우 일부 정보가 생략되어 결과가 불완전할 수 있습니다.
- 정규식 마스킹에는 한계가 있습니다. 기밀 소스, 고객 정보, 인증 정보가 포함된 변경에는 실행 전에 전송 가능 여부를 확인하세요.
- 실행당 API 호출은 최대 1회이며 자동 재시도는 없습니다. 모델 및 입력·출력 토큰 수에 따라 사용량이 차감됩니다. 사용 중인 API 콘솔의 사용량 메뉴에서 확인할 수 있습니다.
- 현재 작업 트리와 스테이징 영역의 변경 사항을 대상으로 합니다. 커밋을 생성하기 전에 `pr` 명령도 실행하면 같은 변경을 기반으로 PR 초안을 확보할 수 있습니다.
- 검토한 커밋 메시지는 `git commit -m "제목"`에 적용하고 PR 제목과 본문은 GitHub에서 직접 작성할 수 있습니다.

## 파일 구조

```text
ai-gitgen/
├── main.py       # Git 수집, 프롬프트, API 호출, CLI 및 검증
├── README.md     # 설치, 실행, 출력 예시와 운영 가이드
├── docs/evidence/  # VS Code 실행 화면 증빙
└── .gitignore    # 환경변수 파일 및 Python 캐시 제외
```
