

### custom-filter.lua 파일 두는 위치

.lua 파일은 **Pandoc 설치 폴더에 넣으실 필요 없습니다.** 오히려 Pandoc 설치 폴더(Program Files 등)는 건드리지 않는 것이 좋습니다. 가장 권장하는 위치는 **"변환하려는 워드 파일이 있는 바로 그 폴더"**입니다.

---

**1. 추천 위치: 작업 중인 폴더 (Local)**

보통은 프로젝트 폴더 안에 워드 파일과 Lua 파일을 함께 둡니다.

  - **실행:** 해당 폴더에서 파워쉘을 열고 `pandoc --lua-filter=custom-filter.lua ...`를 입력하면 바로 인식합니다.

```plaintext
my-project/
├── .git/
├── custom-filter.lua  <-- 여기!
├── docs/
│   └── original.docx
└── README.md
```

---

**2. 어디서든 쓰고 싶을 때 (Global)**

만약 컴퓨터 어느 폴더에서든 이 필터를 호출하고 싶다면, Pandoc이 기본적으로 필터를 찾는 **데이터 디렉토리**에 넣으면 됩니다.

* **윈도우 경로:** `%APPDATA%\pandoc\filters\`
* (파워쉘에서 `cd $env:APPDATA\pandoc` 입력 후 `filters` 폴더를 만드시면 됩니다.)


* **실행:** 이렇게 하면 경로를 일일이 지정하지 않아도 Pandoc이 알아서 해당 폴더를 뒤져서 필터를 찾습니다.

---

**3. 가장 편한 실행 팁 (VS Code 사용자라면)**

지금 VS Code를 쓰고 계시다면 아래 방법을 추천드려요.

- 3-1) VS Code에서 변환하려는 **워드 파일이 있는 폴더**를 엽니다.
- 3-2) 그 자리에 `custom-filter.lua` 파일을 만듭니다.
- 3-3) VS Code 하단 터미널(Ctrl + `)을 열면 이미 해당 위치이므로, 바로 아래 명령어를 복사해서 쓰시면 됩니다.

```powershell
# 이 명령어를 터미널에 입력
pandoc "파일명.docx" -o "결과물.md" --lua-filter=custom-filter.lua --wrap=none

```

---

**⚠️ 주의사항**

만약 Lua 파일을 다른 폴더에 두고 실행하고 싶다면, `--lua-filter` 뒤에 **전체 경로**를 적어줘야 합니다.

* 예: `--lua-filter="C:\tools\pandoc\custom-filter.lua"`

일단은 **워드 파일이랑 같은 폴더**에 넣고 테스트해 보시는 게 가장 확실합니다. 잘 작동하나요? 아니면 경로 설정 중에 꼬이는 부분이 있으신가요?

---

### 자동화 실행어

자동화 실행어는 아까 우리가 만든 **파워쉘 스크립트 파일명**입니다.

만약 제가 제안해 드린 대로 파일을 만드셨다면, 파워쉘(터미널)에서 아래 명령어를 치시면 됩니다.

**1. 기본 실행어**

```powershell
.\convert.ps1

```

 **⚠️  주의:** `convert`만 치면 안 되고 앞에 **`.\`** (현재 폴더라는 뜻)을 붙여주어야 윈도우 보안 정책상 실행이 됩니다.  

***


**2. 만약 "권한 오류"가 난다면?**  

처음 실행할 때 `이 시스템에서 스크립트를 실행할 수 없으므로...` 라는 빨간 글씨가 뜬다면, 아래 명령어를 한 번만 입력해서 권한을 풀어주세요.  

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process

```

그다음 다시 `.\convert.ps1`을 실행하면 아주 잘 돌아갈 겁니다.

---

이제 **워드 파일, custom-filter.lua, convert.ps1** 세 개가 같은 폴더(Repo)에 있다면, 터미널에 `.\convert.ps1`만 치면 끝입니다!
