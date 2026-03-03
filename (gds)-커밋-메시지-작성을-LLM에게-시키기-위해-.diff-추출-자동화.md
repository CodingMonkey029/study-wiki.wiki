**"Gemini한테 Diff 파일을 던져주고 커밋 메시지를 대리 집필 시키기"**

이 함수(`gds`: Git Diff Save)는 파일이 여러 개 꼬이면 메시지 퀄리티가 떨어지니까 딱 **하나의 파일만 스테이징됐을 때** 안전하게 추출하도록 설계.

---

## 📄 Page 3: [Git/Tool] gds - 커밋 메시지 작성을 LLM에게 시키기 위해 .diff 추출 자동화

이 PowerShell 함수는 스테이징된 변경 사항을 `.diff` 파일로 빠르게 추출하여, LLM(Gemini 등)에게 분석을 맡기고 최적의 커밋 메시지를 생성하기 위해 사용합니다.

### 1. 도입 배경

* **목적**: 복잡한 변경 사항을 직접 설명하기보다, Diff 원문을 AI에게 전달하여 문맥에 맞는 전문적인 커밋 메시지(Conventional Commits 등)를 얻기 위함.
* **방식**: `git add` 후 `gds`를 입력하면 스테이징된 파일의 변경 내역이 즉시 파일로 저장됨.

### 2. 설정 방법 (PowerShell Profile)

1. **프로필 열기:**

```powershell
notepad $PROFILE

```


2. **아래 함수 복사/붙여넣기:**

```powershell
function gds {
    # 1. 스테이징된 파일 목록 가져오기
    $stagedFiles = git diff --name-only --cached

    # 2. 파일이 정확히 1개인지 확인 (분석 정확도를 위해)
    if ($stagedFiles.Count -eq 1) {
        $fileName = $stagedFiles
        # 파일명 내 경로 구분자(/)를 언더바(_)로 치환하여 파일명 생성
        $outputName = "$($fileName -replace '[\\/]', '_').diff"

        git diff --cached $fileName > $outputName
        Write-Host "✅ 스테이징된 파일 [$fileName]을(를) $outputName 로 저장했습니다!" -ForegroundColor Cyan
    } 
    elseif ($stagedFiles.Count -eq 0) {
        Write-Host "❌ 스테이징된 파일이 없습니다. 'git add'를 먼저 해주세요." -ForegroundColor Yellow
    }
    else {
        Write-Host "⚠️ 스테이징된 파일이 여러 개입니다. 하나씩 작업하거나 직접 경로를 지정하세요." -ForegroundColor Red
        $stagedFiles | ForEach-Object { Write-Host " - $_" }
    }
}

```


3. **설정 적용:** 터미널 재시작 또는 `. $PROFILE` 입력.

### 3. 작업 프로세스 (AI 연동)

1. **파일 수정 및 스테이징:**
```bash
git add my_logic.md

```


2. **Diff 추출:**
```powershell
gds

```


3. **AI 전달**: 생성된 `my_logic_md.diff` 파일을 **Gemini**에 업로드.
4. **프롬프트 입력**: *"이 변경 사항을 분석해서 refactor(pseudo) 규격에 맞는 커밋 메시지 써줘."*
5. **커밋 완료**: AI가 준 메시지를 복사하여 커밋 실행.

---

### 💡 팁
- API gemini/gpt 사용하면 토큰 순삭 당한다. 반드시 **web** gemini나 gpt를 사용하자.
- .diff 파일은 평균적으로 원본의 1.5배 토큰이므로 스레드도 꼭 매번 새로 파줘야 한다..!
