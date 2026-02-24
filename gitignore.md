## GITIGNORE
- .gitignore는 해당 파일이 있는 디렉터리와 하위에만 적용(상위에는 영향 없음).

.gitignore는 그 파일이 들어있는 폴더 + 그 안쪽 폴더들에만 효과가 있어요.

```bash
**위쪽 폴더(부모 폴더)**에는 절대 영향 없음이에요.
  C:/masterplan/        ← 저장소 루트
  ├─ .gitignore       ← 여기 있으면, 저장소 전체에 적용됨 ✅
  └─ tools/
      └─ git_tool/
          └─ .gitignore  ← 여기 있으면, git_tool 폴더 안에서만 적용 ❌
```

* 이미 git에 등록되어서 git이 추적 중(tracked)인 파일은 .gitignore로 숨겨지지 않음<br>
 → 필요 시 rm --cached로 추적 해제.

***
## 🙈 .gitignore 가이드 (개인 프로젝트 필수 목록)

프로젝트 저장소에 포함시키지 않을 파일들을 정의합니다. 
(이 파일들을 깃허브에 올리지 않아야 저장소가 깔끔하고 보안이 유지됩니다.)

---

### 1. 운영체제 및 에디터 설정 (개별 환경 차이)
*  .DS_Store          # macOS 전용 숨김 파일
*  Thumbs.db          # Windows 전용 섬네일 캐시
*  .vscode/           # VS Code 프로젝트 설정 (팀 공유가 필요하다면 제외 가능)
*  .idea/             # IntelliJ, WebStorm 등 JetBrains 에디터 설정

### 2. 패키지 및 빌드 결과물 (용량 괴물들)
* node_modules/      # Node.js 의존성 폴더 (npm install로 언제든 복구 가능)
* dist/              # 빌드 결과물 (배포용 파일)
* out/               # 빌드 결과물
* build/             # 빌드 결과물
* .next/             # Next.js 빌드 결과물

### 3. 보안 및 환경 변수 (절대 공개 금지!)
* .env               # API 키, DB 비밀번호 등 민감 정보 (공개 시 해킹 위험)
* *.local            # 로컬 전용 설정 파일
* *.log              # 실행 중 생성된 로그 파일들

### 4. 기타 도구 및 임시 파일
* .cspell/           # (선택) 만약 개인적인 사전 설정이라면 무시
* tmp/               # 임시 폴더
* .cache/            # 캐시 폴더