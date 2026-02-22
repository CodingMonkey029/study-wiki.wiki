
### 1. CLI 도구 (Command Line Interface Tools)

가장 범용적이고 전문적인 표현입니다.<br>
마우스로 아이콘을 클릭하는 GUI(Graphic User Interface) 프로그램과 반대로,<br>
**터미널에서 텍스트 명령어로만 실행되는 프로그램**들을 통칭합니다.

* **특징:** 별도의 창이 뜨지 않고 터미널 안에서 결과가 출력됩니다.
* **예시:** `pandoc`, `grep`, `curl`

> Definition:<br>
> A Command-Line Interface (CLI) tool is a software program that processes commands to a computer program in the form of lines of text.<br>
> Unlike GUI (Graphical User Interface) applications, CLI tools run inside a terminal or console.

### 2. 유틸리티 (Utilities) / 유닛 (Units)

특정한 한 가지 기능(예: 문서 변환, 네트워크 체크, 파일 압축)을 아주 충실하게 수행하는 작은 프로그램들을 '커맨드 라인 유틸리티'라고 부릅니다.

 -> Command-Line Utilities: pandoc처럼 특정 기능을 수행하는 작은 프로그램들을 지칭할 때 가장 정확합니다.

### 3. 바이너리 (Binaries)

개발자들이나 숙련된 사용자들이 자주 쓰는 표현입니다. 소스 코드를 컴파일하여 실행 가능한 형태(이진 파일)로 만든 것을 의미하며, 보통 `/bin` 폴더나 특정 경로에 저장되어 터미널에서 바로 호출됩니다.

### 4. 패키지 (Packages)

`winget`이나 `choco` 입장에서는 설치하는 대상 하나하나를 **'패키지'**라고 부릅니다. "Pandoc 패키지를 설치했다"라고 하면 맥락상 완벽히 통합니다.

---
### 💡 왜 Pandoc이 '확장 프로그램'처럼 느껴지나요?

사용자 입장에서는 윈도우나 터미널의 기본 기능에 **새로운 기능(문서 변환 등)을 추가**하는 느낌이라 그렇게 느끼실 수 있습니다. 하지만 기술적으로는 브라우저 확장 프로그램과는 다르게 **독립적으로 실행되는 소프트웨어**입니다.

### 요약하자면

* **공식적인 명칭:** CLI 도구 / 커맨드 라인 프로그램
* **설치 관점에서의 명칭:** 패키지
* **개발자들 사이의 명칭:** 바이너리
---
| Term (용어)               |              Definition (의미)                                      |
| ------------------------- | ------------------------------------------------------------------ |
| Executables / Binaries    | 실행 가능한 파일 (터미널에서 바로 호출되는 프로그램 본체)               |
| Dependencies              | 의존성 (해당 툴을 실행하기 위해 미리 설치되어야 하는 다른 프로그램들)    |
| Arguments / Flags         | 인자/플래그 (예: pandoc -o output.pdf에서 -o처럼 동작을 제어하는 옵션) |
| Path Environment Variable | 환경 변수 (터미널 어디서든 해당 툴을 실행할 수 있게 등록하는 설정)       |
| Package Manager           | winget이나 choco처럼 CLI 툴을 관리해 주는 도구                        |