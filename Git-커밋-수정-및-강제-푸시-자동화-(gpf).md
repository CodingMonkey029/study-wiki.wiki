
## 🚀 Git 커밋 수정 및 강제 푸시 자동화 (gpf)

Markdownlint 규칙 대응이나 오타 수정 후, 여러 줄의 명령어를 입력하는 번거로움을 줄이기 위한 Git Alias 설정입니다.

### 1. 주요 기능
* **Commit Amend**: 현재 스테이징된 변경 사항을 이전 커밋에 병합 (메시지 유지).
* **Auto Branch Detection**: 현재 위치한 브랜치 이름을 자동으로 파악.
* **Force with Lease**: 일반적인 `--force`보다 안전하게 원격 저장소에 강제 푸시.

### 2. 설정 방법

터미널(Git Bash)에서 아래 명령어를 한 번 실행하거나, `~/.bashrc` 또는 `~/.zshrc` 파일에 추가합니다.

#### 방법 A: Git Config에 등록 (추천)
```bash
git config --global alias.gpf '!git commit --amend --no-edit && git push -u origin $(git rev-parse --abbrev-ref HEAD) --force-with-lease'

```

#### 방법 B: Shell Alias로 등록

`~/.bashrc` 파일 하단에 추가:

```bash
alias gpf='git commit --amend --no-edit && git push -u origin $(git rev-parse --abbrev-ref HEAD) --force-with-lease'

```

### 3. 사용 흐름

파일 수정 후 아래 두 단계만 거치면 원격 저장소까지 업데이트됩니다.

1. 변경된 파일 스테이징:
```bash
git add .

```


2. 자동화 명령어 실행:
```bash
gpf

```



---

### 💡 명령어 상세 설명

* `git commit --amend --no-edit`: 커밋 메시지 수정 창을 띄우지 않고 기존 커밋에 덮어씁니다.
* `$(git rev-parse --abbrev-ref HEAD)`: 현재 작업 중인 브랜치명을 텍스트로 반환합니다.
* `--force-with-lease`: 원격 브랜치에 내가 모르는 새 업데이트가 있다면 푸시를 거절하여 코드를 보호합니다.
