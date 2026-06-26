# Codex + Git 환경 세팅 초보자 가이드

이 문서는 Windows 10/11 사용자가 처음으로 개발 환경을 준비하고, Codex와 Git/GitHub를 사용할 수 있게 만드는 순서입니다.

기준 날짜: 2026-06-26

## 0. 먼저 알아둘 것

- **Node.js**: JavaScript 실행 도구입니다. `npm`이라는 설치 도구가 같이 설치됩니다.
- **Git**: 코드 변경 이력을 저장하는 도구입니다.
- **GitHub**: Git 저장소를 인터넷에 올려서 백업하고 공유하는 서비스입니다.
- **VS Code**: 코드 편집기입니다.
- **Codex**: OpenAI의 코딩 에이전트입니다. 터미널, 앱, VS Code 확장으로 사용할 수 있습니다.

Codex CLI는 Windows 공식 설치 스크립트로 설치할 수 있고, Node.js를 설치한 뒤 `npm`으로 설치할 수도 있습니다. 초보자는 **공식 Windows 설치 스크립트 방식**을 먼저 추천합니다. Node.js는 웹/프론트엔드 프로젝트를 다룰 일이 많으므로 같이 설치해 두는 편이 좋습니다.

## 1. 준비물 계정 만들기

### 1-1. GitHub 계정

사이트: https://github.com/signup

1. 위 사이트에 접속합니다.
2. 이메일, 비밀번호, 사용자 이름을 입력합니다.
3. 이메일 인증까지 완료합니다.

GitHub 공식 가입 안내: https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github

### 1-2. OpenAI / ChatGPT 계정

Codex를 쓰려면 ChatGPT 계정 또는 OpenAI API Key가 필요합니다.

- ChatGPT: https://chatgpt.com/
- OpenAI API Key 발급: https://platform.openai.com/api-keys
- OpenAI API 가격: https://openai.com/api/pricing/

초보자는 보통 **ChatGPT 로그인 방식**이 쉽습니다. 자동화나 CI/CD 작업에서는 API Key 방식이 더 적합할 수 있습니다.

## 2. 필수 프로그램 설치

아래 순서대로 설치하세요.

### 2-1. Node.js 설치

사이트: https://nodejs.org/en/download

1. 사이트에 접속합니다.
2. **LTS** 버전을 선택합니다.
3. Windows Installer를 내려받아 실행합니다.
4. 설치 중 옵션은 잘 모르겠으면 기본값 그대로 진행합니다.
5. 설치가 끝나면 PowerShell을 새로 열고 확인합니다.

```powershell
node -v
npm -v
```

둘 다 버전이 나오면 성공입니다.

### 2-2. Git 설치

사이트: https://git-scm.com/install/windows

1. 사이트에 접속합니다.
2. Windows용 Git 설치 파일을 내려받습니다.
3. 설치 중 옵션은 잘 모르겠으면 기본값 그대로 진행합니다.
4. 설치가 끝나면 PowerShell을 새로 열고 확인합니다.

```powershell
git --version
```

버전이 나오면 성공입니다.

### 2-3. VS Code 설치

사이트: https://code.visualstudio.com/download

Windows 설치 안내: https://code.visualstudio.com/docs/setup/windows

1. 사이트에 접속합니다.
2. Windows **User Installer**를 내려받습니다.
3. 설치 중 아래 옵션이 보이면 체크하는 것을 추천합니다.
   - Add to PATH
   - Open with Code
4. 설치 후 PowerShell을 새로 열고 확인합니다.

```powershell
code --version
```

버전이 나오면 성공입니다.

## 3. Codex 설치

OpenAI 공식 Codex 안내:

- Quickstart: https://developers.openai.com/codex/quickstart
- Codex CLI: https://developers.openai.com/codex/cli
- Windows 안내: https://developers.openai.com/codex/windows
- Codex 앱: https://developers.openai.com/codex/app

### 3-1. 추천: Windows PowerShell 설치

PowerShell을 열고 아래 명령어를 실행합니다.

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

설치 후 PowerShell을 새로 열고 확인합니다.

```powershell
codex --version
```

### 3-2. 대안: npm으로 설치

Node.js 설치가 되어 있다면 아래 방식도 가능합니다.

```powershell
npm install -g @openai/codex
codex --version
```

### 3-3. Codex 로그인

처음 실행합니다.

```powershell
codex
```

브라우저가 열리면 ChatGPT 계정으로 로그인합니다.

API Key 방식으로 로그인해야 한다면 OpenAI API Key를 먼저 발급합니다.

사이트: https://platform.openai.com/api-keys

API Key는 비밀번호와 같습니다. 카카오톡, 메신저, GitHub, 문서, 코드에 그대로 올리지 마세요.

## 4. Git 기본 설정

PowerShell에서 아래 명령어를 실행합니다. 이름과 이메일은 본인 정보로 바꾸세요.

```powershell
git config --global user.name "홍길동"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

설정 확인:

```powershell
git config --global --list
```

## 5. GitHub 로그인 방식 선택

GitHub에 코드를 올리는 방식은 HTTPS와 SSH가 있습니다.

초보자는 처음에는 **HTTPS**가 쉽습니다. 자주 쓰게 되면 **SSH**를 추천합니다.

### 5-1. 쉬운 방식: HTTPS

GitHub 저장소 주소가 이런 형태입니다.

```text
https://github.com/사용자명/저장소명.git
```

처음 `git push`를 하면 브라우저 로그인 또는 토큰 입력을 요구할 수 있습니다.

### 5-2. 추천 방식: SSH

SSH는 한 번 설정해 두면 매번 로그인하지 않아도 됩니다.

GitHub SSH 공식 안내: https://docs.github.com/en/authentication/connecting-to-github-with-ssh

1. SSH 키를 만듭니다.

```powershell
ssh-keygen -t ed25519 -C "you@example.com"
```

질문이 나오면 처음에는 Enter를 눌러 기본값으로 진행해도 됩니다.

2. 공개 키를 확인합니다.

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

3. 출력된 내용을 복사합니다.
4. GitHub에 접속합니다.

사이트: https://github.com/settings/keys

5. **New SSH key**를 누르고 복사한 키를 붙여넣습니다.
6. 연결을 확인합니다.

```powershell
ssh -T git@github.com
```

성공하면 GitHub 사용자 이름이 포함된 안내 문구가 나옵니다.

## 6. 새 프로젝트를 GitHub에 올리는 흐름

현재 폴더가 Git 저장소가 아니라면 아래 순서로 진행합니다.

### 6-1. 현재 폴더에서 Git 시작

프로젝트 폴더에서 PowerShell을 열고 실행합니다.

```powershell
git init
git status
```

### 6-2. `.gitignore` 만들기

Node.js 프로젝트라면 보통 아래 항목은 Git에 올리지 않습니다.

```gitignore
node_modules/
.env
dist/
build/
.DS_Store
```

중요: `.env`에는 API Key 같은 비밀값이 들어갈 수 있으므로 GitHub에 올리면 안 됩니다.

### 6-3. 첫 커밋 만들기

```powershell
git add .
git commit -m "Initial commit"
```

### 6-4. GitHub에서 빈 저장소 만들기

사이트: https://github.com/new

1. Repository name을 입력합니다.
2. Public 또는 Private을 선택합니다.
3. README, `.gitignore`, license는 처음에는 체크하지 않는 편이 단순합니다.
4. Create repository를 누릅니다.

### 6-5. GitHub 원격 저장소 연결

GitHub 화면에 나오는 주소를 사용합니다.

HTTPS 예시:

```powershell
git remote add origin https://github.com/사용자명/저장소명.git
git branch -M main
git push -u origin main
```

SSH 예시:

```powershell
git remote add origin git@github.com:사용자명/저장소명.git
git branch -M main
git push -u origin main
```

## 7. 이미 있는 GitHub 프로젝트 내려받기

GitHub 저장소 주소를 복사한 뒤 원하는 작업 폴더에서 실행합니다.

```powershell
git clone https://github.com/사용자명/저장소명.git
cd 저장소명
code .
```

Node.js 프로젝트라면 보통 처음 한 번 실행합니다.

```powershell
npm install
```

실행 명령어는 프로젝트마다 다릅니다. 보통 `package.json` 안의 `scripts`를 확인합니다.

```powershell
npm run dev
```

또는:

```powershell
npm start
```

## 8. Codex를 프로젝트에서 쓰는 기본 흐름

프로젝트 폴더에서 PowerShell을 엽니다.

```powershell
cd D:\dev\workspace_sws\study_vibe
codex
```

예시 요청:

```text
이 프로젝트 구조를 파악하고, 실행 방법을 알려줘.
```

```text
버그를 고치기 전에 관련 파일을 먼저 읽고 수정 계획을 설명해줘.
```

```text
수정 후 가능한 테스트 명령어까지 실행해줘.
```

Codex가 파일을 수정한 뒤에는 항상 Git 상태를 확인하세요.

```powershell
git status
git diff
```

괜찮으면 커밋합니다.

```powershell
git add .
git commit -m "설명 메시지"
git push
```

## 9. 자주 쓰는 명령어 요약

### 설치 확인

```powershell
node -v
npm -v
git --version
code --version
codex --version
```

### Git 상태 확인

```powershell
git status
git diff
git log --oneline -5
```

### 변경 저장

```powershell
git add .
git commit -m "작업 내용"
git push
```

### GitHub 최신 내용 가져오기

```powershell
git pull
```

### VS Code 열기

```powershell
code .
```

### Codex 실행

```powershell
codex
```

## 10. 문제 해결

### `node`, `npm`, `git`, `code`, `codex` 명령어를 찾을 수 없다고 나올 때

1. PowerShell을 닫고 새로 엽니다.
2. 그래도 안 되면 PC를 재부팅합니다.
3. 설치할 때 PATH 옵션이 빠졌을 수 있으므로 해당 프로그램을 다시 설치합니다.

### `git push`가 안 될 때

확인할 것:

```powershell
git remote -v
git status
```

- 원격 저장소 주소가 맞는지 확인합니다.
- GitHub 로그인이 되어 있는지 확인합니다.
- HTTPS 인증이 계속 실패하면 SSH 설정을 추천합니다.

### Codex 로그인이 안 될 때

1. 브라우저에서 ChatGPT 로그인이 되는지 확인합니다.
2. 회사/학교 PC라면 보안 정책 때문에 막힐 수 있습니다.
3. API Key 방식이 필요한 경우 https://platform.openai.com/api-keys 에서 키를 발급합니다.

### Codex가 프로젝트 밖 파일을 건드릴까 걱정될 때

Codex는 작업 폴더 기준으로 실행하는 것이 중요합니다. 항상 프로젝트 폴더로 이동한 뒤 실행하세요.

```powershell
cd 프로젝트폴더
codex
```

## 11. 초보자 추천 설치 체크리스트

- [ ] GitHub 계정 만들기: https://github.com/signup
- [ ] OpenAI/ChatGPT 계정 준비: https://chatgpt.com/
- [ ] Node.js LTS 설치: https://nodejs.org/en/download
- [ ] Git for Windows 설치: https://git-scm.com/install/windows
- [ ] VS Code 설치: https://code.visualstudio.com/download
- [ ] Codex CLI 설치: https://developers.openai.com/codex/quickstart
- [ ] `node -v`, `npm -v`, `git --version`, `code --version`, `codex --version` 확인
- [ ] Git 사용자 이름/이메일 설정
- [ ] GitHub 저장소 만들기 또는 clone 하기
- [ ] 프로젝트 폴더에서 `codex` 실행하기

## 12. 공식 참고 링크

- Node.js 다운로드: https://nodejs.org/en/download
- Git for Windows: https://git-scm.com/install/windows
- VS Code 다운로드: https://code.visualstudio.com/download
- VS Code Windows 설치 안내: https://code.visualstudio.com/docs/setup/windows
- GitHub 가입: https://github.com/signup
- GitHub 계정 생성 문서: https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github
- GitHub SSH 연결 문서: https://docs.github.com/en/authentication/connecting-to-github-with-ssh
- GitHub 새 저장소 만들기: https://github.com/new
- OpenAI Codex Quickstart: https://developers.openai.com/codex/quickstart
- OpenAI Codex CLI: https://developers.openai.com/codex/cli
- OpenAI Codex Windows 안내: https://developers.openai.com/codex/windows
- OpenAI Codex 앱: https://developers.openai.com/codex/app
- OpenAI API Key: https://platform.openai.com/api-keys
- OpenAI API 가격: https://openai.com/api/pricing/
