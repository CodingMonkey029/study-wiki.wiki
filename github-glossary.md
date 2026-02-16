## GITIGNORE
- DICT_GITIGNORE_001: .gitignore는 해당 파일이 있는 디렉터리와 하위에만 적용(상위에는 영향 없음).

.gitignore는 그 파일이 들어있는 폴더 + 그 안쪽 폴더들에만 효과가 있어요.

```bash
**위쪽 폴더(부모 폴더)**에는 절대 영향 없음이에요.
  C:/masterplan/        ← 저장소 루트
  ├─ .gitignore       ← 여기 있으면, 저장소 전체에 적용됨 ✅
  └─ tools/
      └─ git_tool/
          └─ .gitignore  ← 여기 있으면, git_tool 폴더 안에서만 적용 ❌
```

DICT_GITIGNORE_002: 이미 git에 등록되어서 git이 추적 중(tracked)인 파일은 .gitignore로 숨겨지지 않음 → 필요 시 rm --cached로 추적 해제.