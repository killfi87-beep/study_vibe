# Git 명령어 가이드

작성일: 2026-06-26

이 문서는 Git을 사용할 때 자주 쓰는 명령어를 상황별로 빠르게 확인하기 위한 가이드입니다.

## 1. 기본 확인

### Git 설치 확인

```powershell
git --version
```

Git 버전이 출력되면 설치가 완료된 상태입니다.

### 현재 폴더가 Git 저장소인지 확인

```powershell
git status
```

정상적인 Git 저장소라면 현재 변경 상태가 출력됩니다.

## 2. 처음 설정

### 사용자 이름 설정

```powershell
git config --global user.name "사용자이름"
```

### 사용자 이메일 설정

```powershell
git config --global user.email "이메일@example.com"
```

### 설정 확인

```powershell
git config --global --list
```

## 3. 저장소 시작하기

### 현재 폴더를 Git 저장소로 만들기

```powershell
git init
```

### 원격 저장소 복제하기

```powershell
git clone 저장소주소
```

예시:

```powershell
git clone https://github.com/user/project.git
```

## 4. 변경 내용 확인

### 현재 상태 확인

```powershell
git status
```

### 파일 변경 내용 확인

```powershell
git diff
```

### 스테이징된 변경 내용 확인

```powershell
git diff --staged
```

## 5. 커밋하기

Git은 보통 다음 순서로 사용합니다.

```powershell
git status
git add 파일명
git commit -m "커밋 메시지"
```

### 특정 파일만 추가

```powershell
git add 파일명
```

예시:

```powershell
git add README.md
```

### 모든 변경 파일 추가

```powershell
git add .
```

### 커밋 만들기

```powershell
git commit -m "변경 내용을 짧게 설명"
```

좋은 커밋 메시지 예시:

```powershell
git commit -m "Add Git command guide"
git commit -m "Fix login validation error"
git commit -m "Update project documentation"
```

## 6. 커밋 기록 보기

### 기본 로그

```powershell
git log
```

### 한 줄로 보기

```powershell
git log --oneline
```

### 그래프 형태로 보기

```powershell
git log --oneline --graph --decorate --all
```

## 7. 브랜치 사용

### 브랜치 목록 확인

```powershell
git branch
```

### 새 브랜치 만들기

```powershell
git branch 브랜치명
```

### 브랜치 이동

```powershell
git switch 브랜치명
```

### 새 브랜치를 만들고 바로 이동

```powershell
git switch -c 브랜치명
```

예시:

```powershell
git switch -c feature/git-guide
```

### 브랜치 병합

```powershell
git switch main
git merge 브랜치명
```

### 브랜치 삭제

```powershell
git branch -d 브랜치명
```

## 8. 원격 저장소 사용

### 원격 저장소 확인

```powershell
git remote -v
```

### 원격 저장소 추가

```powershell
git remote add origin 저장소주소
```

예시:

```powershell
git remote add origin https://github.com/user/project.git
```

### 원격 저장소로 올리기

```powershell
git push origin 브랜치명
```

예시:

```powershell
git push origin main
```

### 처음 push할 때 upstream 설정

```powershell
git push -u origin 브랜치명
```

다음부터는 `git push`만 실행해도 됩니다.

### 원격 저장소의 최신 내용 가져오기

```powershell
git pull
```

### 원격 저장소 정보만 가져오기

```powershell
git fetch
```

`git fetch`는 파일을 바로 합치지 않고 원격 저장소의 변경 정보만 가져옵니다.

## 9. 변경 취소와 되돌리기

주의: 되돌리기 명령은 작업 내용을 잃을 수 있으므로 실행 전 `git status`로 상태를 확인하세요.

### 아직 add하지 않은 파일 변경 취소

```powershell
git restore 파일명
```

### add한 파일을 스테이징에서 내리기

```powershell
git restore --staged 파일명
```

### 마지막 커밋 메시지만 수정

```powershell
git commit --amend
```

### 특정 커밋을 취소하는 새 커밋 만들기

```powershell
git revert 커밋해시
```

### 마지막 커밋을 취소하고 변경 내용은 유지

```powershell
git reset --soft HEAD~1
```

### 마지막 커밋과 변경 내용을 모두 취소

```powershell
git reset --hard HEAD~1
```

`reset --hard`는 변경 내용이 사라질 수 있으므로 꼭 필요한 경우에만 사용하세요.

## 10. 임시 저장

### 현재 작업 내용을 임시 저장

```powershell
git stash
```

### 임시 저장 목록 확인

```powershell
git stash list
```

### 가장 최근 stash 복원

```powershell
git stash pop
```

### stash를 적용만 하고 목록에는 남기기

```powershell
git stash apply
```

## 11. 자주 쓰는 작업 흐름

### 새 기능 작업 흐름

```powershell
git switch main
git pull
git switch -c feature/작업이름
git status
git add .
git commit -m "Add 작업 내용"
git push -u origin feature/작업이름
```

### 기존 브랜치에서 계속 작업

```powershell
git status
git pull
git add .
git commit -m "Update 작업 내용"
git push
```

### 현재 작업을 커밋하기 전 점검

```powershell
git status
git diff
git diff --staged
```

## 12. 문제 상황별 명령어

### 어떤 파일이 변경됐는지 모르겠을 때

```powershell
git status
```

### 커밋 해시를 찾고 싶을 때

```powershell
git log --oneline
```

### 원격 저장소 주소를 확인하고 싶을 때

```powershell
git remote -v
```

### 브랜치를 잘못 만들었을 때

```powershell
git branch -d 브랜치명
```

강제로 삭제해야 하는 경우:

```powershell
git branch -D 브랜치명
```

## 13. 권장 습관

- 명령어 실행 전 `git status`를 자주 확인합니다.
- 커밋은 한 번에 너무 크게 만들지 않습니다.
- 커밋 메시지는 변경 이유와 내용을 짧고 명확하게 씁니다.
- `git reset --hard` 실행 전에는 정말 삭제해도 되는 작업인지 확인합니다.
- 원격 저장소에 올리기 전 `git log --oneline`으로 커밋 기록을 확인합니다.

