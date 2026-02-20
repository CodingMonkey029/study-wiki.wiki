### 명령어 기호 뜻

인코딩
- `LC_ALL=ko_KR.UTF-8` :한글 파일명 깨짐 방지 (/233/344 어쩌구로 나오는게 깨진거임.)
***
scope/브랜치 출처
- `--all` : 로컬 및 원격의 모든 브랜치 히스토리를 가져옵니다.
- `%d` : 해당 커밋에 연결된 브랜치명이나 태그(Ref) 정보를 출력합니다. (예: (HEAD -> main, origin/main))
- `--source` 옵션 추가: 각 커밋을 가져온 근거(브랜치명)를 내부적으로 추적하도록 합니다.
  - (브랜치 갈라지기 전 공통 커밋은 main으로 나오는게 아니라, 터미널이 그 커밋을 제일 처음 발견한 분기명을 출력해버리는 문제 발생함. 분기 생성전 커밋에 분기이름 붙어있음)
- `%d` 대신 `%S` 사용 : `--source` 옵션으로 가져온 브랜치 이름을 출력하는 기호입니다. (대문자 S입니다.)
***
출력할 커밋 메시지 scope

- `%h` : 짧은 커밋 해시
- `%s` : 커밋 제목 (Subject)
- `%b` : 커밋 메시지의 본문(Body)을 누락 없이 출력합니다.
- `%an` : 작성자 이름
- `%ad` : 작성 날짜

- `%n` : 줄바꿈 (New line)
# 
***

### 모든 브랜치, 모든 커밋의 diff를 파일로 출력

```git bash

export LC_ALL=ko_KR.UTF-8
git log --all --full-history -p > total_diff.txt

```


```git bash

export LC_ALL=ko_KR.UTF-8
git log --all --full-history -p  --source --pretty=format:"%n================================================================%nHash:    %h%nBranch:  %S%nDATE:    %ad%nSUBJECT: %s%n================================================================" > total_diff.txt

```

확실한 구분선: ===== 선을 그어 어디서부터 새 커밋의 diff가 시작되는지 눈에 띄게 만듭니다.
COMMIT HASH: %h를 통해 7자리 해시를 출력하고, %d로 브랜치명을 표시합니다.
내용 유지: -p 옵션이 뒤에 붙어 있어, 위 헤더 정보 바로 다음에 상세 diff 내용이 이어집니다.
한글 유지: 앞에 export를 붙여 파일 이름 깨짐을 방지합니다

```
 ================================================================
 Hash:    cde7aa6
 Branch:  refs/heads/레거시-정리용-분기
 DATE:    Wed Feb 4 21:04:51 2026 +0900
 SUBJECT: class->category. event_type->event_label.
 ================================================================
```

***

### 삭제 명령어(마우슬말고 터미널 명령어로 한번에 삭제)

- 특정 단어가 포함된 모든 줄 삭제

```git bash

sed -i '/검색할단어/d' 파일이름.확장자

```

***

- 특정 범위 삭제 (예: 10~20행)

``` git bash

sed -i '10,20d' 파일이름.확장자

```

***

### 해시랑 커밋 메시지, 출력해서 파일로. (헤드 바뀔때만 브랜치 표시)

```git bash

git log --all --decorate --pretty=format:"----------------------------------------%nHash: %h%nBranch: %d%nDate: %ad%nSubject: %s%n%n%b%n" > all_commits_with_branches.txt

```

***

### (수정필요) 해시랑 커밋 메시지, 출력해서 파일로. (항상 브랜치 표시, 체리피크 시 원본만 표시)

```git bash

LC_ALL=ko_KR.UTF-8 git log --all --source --pretty=format:"----------------------------------------%nHash: %h%nBranch: %S%nDate: %ad%nSubject: %s%n%n%b" > all_commits_with_sources.txt

```

(브랜치 갈라지기 전 공통 커밋은 main으로 나오는게 아니라, 터미널이 그 커밋을 제일 처음 발견한 분기명을 출력해버리는 문제 발생함. 분기 생성전 커밋에 분기이름 붙어있음)