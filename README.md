# 반려동물 추억 콘텐츠 프롬프트 관리 프로그램

반려동물과 함께한 소중한 순간을 글, 이미지, 영상 콘텐츠로 만들기 위한 프롬프트를 관리하는 Python 콘솔 프로그램입니다.

Python의 리스트와 딕셔너리, 조건문, 반복문, 함수, 파일 입출력을 활용하여 제작했습니다.

---

## 개발 환경

- Python 3.10 이상
- Visual Studio Code
- Git
- GitHub
- 외부 라이브러리 사용 없음

<details>
<summary>개발 환경 설정 화면 보기</summary>

<br>

Python 버전, Git 버전, Git 사용자 정보와 기본 브랜치 설정을 확인한 화면입니다.

![개발 환경 설정](docs/screenshots/01_개발환경_VSCode_Python_Git.png)

</details>

---

## 주요 기능

1. 프롬프트 추가
2. 전체 프롬프트 목록 보기
3. 카테고리별 프롬프트 조회
4. 제목 또는 내용으로 프롬프트 검색
5. 프롬프트 상세 보기
6. 즐겨찾기 추가 및 해제
7. 즐겨찾기 목록 보기
8. 카테고리별 Markdown 파일 내보내기
9. 프롬프트 수정
10. 프롬프트 삭제
11. 조회수 기준 Top 프롬프트 보기
12. JSON 파일 저장 및 불러오기

### 주요 기능 실행 예시

#### 1. 프롬프트 추가

제목, 내용, 카테고리를 입력하여 새로운 프롬프트를 등록할 수 있습니다.

<details>
<summary>프롬프트 추가 화면 보기</summary>

<br>

![프롬프트 추가](docs/screenshots/04_프롬프트_추가.png)

</details>

#### 2. 프롬프트 목록

저장된 모든 프롬프트를 번호, 카테고리, 제목과 함께 확인할 수 있습니다.

<details>
<summary>프롬프트 목록 화면 보기</summary>

<br>

![프롬프트 목록](docs/screenshots/05_프롬프트_목록.png)

</details>

#### 3. 프롬프트 검색

제목 또는 내용에 포함된 검색어를 입력하여 관련 프롬프트를 찾을 수 있습니다.

검색 시 제목과 내용을 모두 확인하며, 영문은 대소문자 차이 없이 검색할 수 있도록 처리했습니다.

<details>
<summary>프롬프트 검색 화면 보기</summary>

<br>

![프롬프트 검색](docs/screenshots/06_프롬프트_검색.png)

</details>

---

## 프롬프트 데이터 구조

전체 프롬프트 목록은 리스트(`list`)로 관리하며, 각 프롬프트는 딕셔너리(`dict`)로 저장합니다.

각 프롬프트는 다음 정보를 포함합니다.

- `id`: 프롬프트 고유 번호
- `title`: 프롬프트 제목
- `content`: 프롬프트 내용
- `category`: 프롬프트 카테고리
- `favorite`: 즐겨찾기 여부
- `views`: 상세 조회수

프롬프트 데이터 예시는 다음과 같습니다.

```python
{
    "id": 1,
    "title": "반려동물 성장일기 작성",
    "content": (
        "반려동물의 이름, 나이, 성격과 오늘 있었던 일을 "
        "바탕으로 성장일기를 작성해 주세요."
    ),
    "category": "텍스트 생성",
    "favorite": False,
    "views": 0,
}
```

### 리스트와 딕셔너리를 선택한 이유

여러 개의 프롬프트를 순서대로 관리하기 위해 전체 프롬프트 목록은 리스트(`list`)로 저장했습니다.

리스트는 다음 작업에 적합합니다.

- `append()`를 사용하여 새로운 프롬프트 추가
- 반복문을 사용하여 전체 프롬프트 출력
- 제목이나 내용으로 프롬프트 검색
- 카테고리와 즐겨찾기 기준으로 필터링
- JSON 배열 구조로 저장하고 다시 불러오기

리스트의 장점은 여러 데이터를 순서대로 저장하고 반복 처리하기 쉽다는 점입니다.

반면 프롬프트 수가 매우 많아지면 특정 프롬프트를 찾기 위해 목록을 순차적으로 확인해야 하므로 검색 효율이 낮아질 수 있습니다.

각 프롬프트에는 `id`, `title`, `content`, `category`, `favorite`, `views`처럼 의미가 다른 여러 속성이 있으므로 딕셔너리(`dict`)를 사용했습니다.

딕셔너리는 다음과 같이 키를 이용하여 각 값을 명확하게 조회하거나 수정할 수 있습니다.

```python
prompt["title"]
prompt["content"]
prompt["category"]
prompt["favorite"]
prompt["views"]
```

딕셔너리의 장점은 key-value 구조로 데이터의 의미가 명확하고 JSON 객체 구조와 자연스럽게 연결된다는 점입니다.

반면 키 이름을 잘못 입력하면 원하는 값을 정상적으로 조회하거나 수정하지 못할 수 있습니다.

이번 프로젝트는 Python 콘솔에서 프롬프트를 관리하는 소규모 프로그램이며 JSON 파일로 데이터를 저장합니다.

따라서 구현이 단순하고 데이터 구조를 이해하기 쉬운 **리스트와 딕셔너리 조합**을 선택했습니다.

---

## 기본 카테고리

프로그램에서는 다음 6개 카테고리를 사용합니다.

1. 텍스트 생성
2. 이미지 생성
3. 영상 생성
4. 페르소나
5. 자동화
6. 기타

---

## 기본 프롬프트

프로그램을 처음 실행하면 다음 5개의 프롬프트를 사용할 수 있습니다.

1. 반려동물 성장일기 작성
2. 반려동물 추억 일러스트 기획
3. 반려동물 추억 영상 스토리보드
4. 반려동물 추억 작가
5. 반려동물 사진 정리 계획

---

## 실행 방법

### 1. 저장소 내려받기

```bash
git clone https://github.com/bamiro00/python_prompt.git
```

### 실제 Git clone 실행 확인

GitHub 원격 저장소가 새로운 로컬 폴더에 정상적으로 복제되는지 확인하기 위해 다음 명령을 실제로 실행했습니다.

```powershell
cd ..
git clone https://github.com/bamiro00/python_prompt.git python_prompt_clone_evidence
cd python_prompt_clone_evidence
git status
```

실제 실행 결과는 다음과 같습니다.

```text
Cloning into 'python_prompt_clone_evidence'...
remote: Enumerating objects: 77, done.
remote: Counting objects: 100% (77/77), done.
remote: Compressing objects: 100% (58/58), done.
remote: Total 77 (delta 33), reused 60 (delta 16), pack-reused 0 (from 0)
Receiving objects: 100% (77/77), 544.78 KiB | 10.09 MiB/s, done.
Resolving deltas: 100% (33/33), done.

On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

이를 통해 원격 저장소의 파일이 정상적으로 복제되었고, 복제된 저장소의 `main` 브랜치가 `origin/main`과 일치하는 깨끗한 상태임을 확인했습니다.

<details>
<summary>Git clone 확인 화면 보기</summary>

<br>

실제 `git clone` 명령, 저장소 복제 결과, 브랜치와 작업 상태를 확인한 화면입니다.

![Git clone 확인](docs/screenshots/08_git_clone_확인.png)

</details>

### 2. 프로젝트 폴더로 이동

일반적인 저장소 이름으로 복제했다면 다음 명령을 사용합니다.

```bash
cd python_prompt
```

### 3. 프로그램 실행

```bash
python prompt_manager.py
```

<details>
<summary>프로그램 메인 메뉴 화면 보기</summary>

<br>

프로그램을 실행하면 프롬프트 관리 기능을 번호로 선택할 수 있는 메인 메뉴가 표시됩니다.

![프로그램 메인 메뉴](docs/screenshots/03_프로그램_메뉴.png)

</details>

---

## 메뉴 화면

프로그램을 실행하면 다음 메뉴가 표시됩니다.

```text
=== 반려동물 추억 콘텐츠 프롬프트 관리 ===
1. 프롬프트 추가
2. 프롬프트 목록
3. 카테고리별 조회
4. 프롬프트 검색
5. 프롬프트 상세 보기
6. 즐겨찾기 관리
7. 즐겨찾기 목록
8. 카테고리별 Markdown 내보내기
9. 프롬프트 수정
10. 프롬프트 삭제
11. 조회수 Top 프롬프트
0. 종료
선택:
```

각 기능의 출력 내용을 확인한 뒤 Enter를 누르면 메인 메뉴로 돌아갑니다.

---

## 입력 오류 처리

사용자가 잘못된 값을 입력하더라도 프로그램이 바로 종료되지 않도록 입력 검증 기능을 구현했습니다.

주요 처리 내용은 다음과 같습니다.

- 제목이나 내용을 비워 두면 다시 입력 요청
- 카테고리 번호에 문자를 입력하면 다시 입력 요청
- 카테고리 범위를 벗어난 번호를 입력하면 오류 메시지 출력
- 존재하지 않는 프롬프트 번호를 입력하면 오류 메시지 출력
- 잘못된 메뉴 번호를 입력하면 다시 메뉴 선택 요청

이를 통해 잘못된 입력 때문에 프로그램이 비정상적으로 종료되는 상황을 줄였습니다.

---

## 데이터 저장

프롬프트 데이터는 프로젝트 폴더의 다음 JSON 파일에 저장됩니다.

```text
prompts.json
```

새 프롬프트 추가, 수정, 삭제, 즐겨찾기 변경 및 상세 조회수는 JSON 파일에 자동으로 저장됩니다.

따라서 프로그램을 종료하고 다시 실행해도 변경된 데이터가 유지됩니다.

---

## Markdown 내보내기

메뉴에서 `8. 카테고리별 Markdown 내보내기`를 실행하면 다음 폴더에 카테고리별 Markdown 파일이 생성됩니다.

```text
exports/
```

생성되는 파일의 예시는 다음과 같습니다.

```text
exports/
├─ 텍스트_생성.md
├─ 이미지_생성.md
├─ 영상_생성.md
├─ 페르소나.md
└─ 자동화.md
```

프롬프트가 없는 카테고리의 Markdown 파일은 생성되지 않습니다.

---

## 프로젝트 파일 구조

```text
python_prompt/
├─ docs/
│  └─ screenshots/
│     ├─ 01_개발환경_VSCode_Python_Git.png
│     ├─ 02_git_log_graph.png
│     ├─ 03_프로그램_메뉴.png
│     ├─ 04_프롬프트_추가.png
│     ├─ 05_프롬프트_목록.png
│     ├─ 06_프롬프트_검색.png
│     ├─ 07_보너스_조회수_Top.png
│     ├─ 08_git_clone_확인.png
│     ├─ 09_GitHub_저장소.png
│     └─ 10_git_pull_확인.png
├─ exports/
│  ├─ 텍스트_생성.md
│  ├─ 이미지_생성.md
│  ├─ 영상_생성.md
│  ├─ 페르소나.md
│  └─ 자동화.md
├─ .gitignore
├─ prompt_manager.py
├─ prompts.json
└─ README.md
```

---

## Git 브랜치 작업

프롬프트 목록 기능은 별도의 브랜치에서 개발한 후 `main` 브랜치에 병합했습니다.

사용한 브랜치는 다음과 같습니다.

```text
feature/prompt-list
```

브랜치를 생성하고 이동할 때 `git checkout`을 사용했으며, 기능 구현 후 `git merge`를 사용하여 `main` 브랜치에 병합했습니다.

브랜치를 분리한 이유는 새 기능을 개발하는 동안 안정적인 `main` 브랜치와 작업 중인 코드를 분리하기 위해서입니다.

기능 구현과 동작 확인을 마친 뒤 `main` 브랜치에 병합했습니다.

### Git 커밋 및 브랜치 그래프

기능별 커밋 기록과 `feature/prompt-list` 브랜치를 생성한 뒤 `main` 브랜치에 병합한 이력을 확인할 수 있습니다.

![Git 커밋 및 브랜치 그래프](docs/screenshots/02_git_log_graph.png)

### 브랜치 병합 충돌 해결 방법

두 브랜치에서 같은 파일의 같은 부분을 서로 다르게 수정하면 병합 과정에서 충돌이 발생할 수 있습니다.

충돌이 발생하면 먼저 다음 명령으로 상태와 충돌 파일을 확인합니다.

```bash
git status
```

VSCode에서 충돌 파일을 열면 현재 브랜치의 내용과 병합 대상 브랜치의 내용 사이에 충돌 표시가 나타납니다.

충돌 표시는 다음 세 종류로 구성됩니다.

- 현재 브랜치 시작 표시: `<<<<<<< HEAD`
- 두 변경 내용의 구분 표시: `=======`
- 병합 대상 브랜치 종료 표시: `>>>>>>> feature/브랜치명`

충돌이 발생한 부분을 확인한 뒤 다음 중 적절한 방법을 선택합니다.

1. 현재 `main` 브랜치의 내용을 유지합니다.
2. 기능 브랜치의 내용을 유지합니다.
3. 두 브랜치의 변경 내용을 직접 합쳐 필요한 코드로 수정합니다.

유지할 코드를 결정한 뒤 충돌 시작 표시, 구분 표시, 충돌 종료 표시를 모두 삭제하고 파일을 저장합니다.

충돌을 해결한 다음 프로그램을 다시 실행하여 기존 기능과 병합한 기능이 정상적으로 작동하는지 확인합니다.

```bash
python prompt_manager.py
```

정상 동작을 확인하면 충돌을 해결한 파일을 스테이징하고 커밋합니다.

```bash
git add 충돌을_해결한_파일명
git commit -m "fix: resolve merge conflict"
```

마지막으로 상태와 병합 기록을 확인합니다.

```bash
git status
git log --oneline --graph --decorate --all
```

이 절차를 통해 브랜치 병합 중 충돌이 발생하더라도 충돌 위치를 확인하고, 필요한 코드를 선택하거나 합친 뒤 정상 동작을 다시 검증할 수 있습니다.

<details>
<summary>Git pull 및 최종 상태 확인 화면 보기</summary>

<br>

원격 저장소의 최신 내용을 가져온 뒤 로컬 `main` 브랜치가 원격 저장소와 동일하고 작업 트리가 깨끗한 상태임을 확인한 화면입니다.

![Git pull 확인](docs/screenshots/10_git_pull_확인.png)

</details>

---

## Git 사용 기록

프로젝트 개발 과정에서 다음 Git 명령을 사용했습니다.

```text
git init
git add
git commit
git push
git pull
git checkout
git clone
git merge
git status
git log
```

기능 단위로 커밋하여 변경 내용을 구분했으며, 별도의 기능 브랜치에서 프롬프트 목록 기능을 개발한 뒤 `main` 브랜치에 병합했습니다.

---

## 구현한 보너스 기능

### 보너스 1: 프롬프트 영속화 및 내보내기

- 프롬프트 데이터를 JSON 파일에 저장
- 프로그램 시작 시 JSON 데이터 불러오기
- 카테고리별 Markdown 파일 내보내기

### 보너스 2: 프롬프트 관리 및 사용 기록

- 프롬프트 수정
- 프롬프트 삭제
- 상세 보기 조회수 기록
- 조회수 기준 Top 프롬프트 목록

상세 보기 기능을 실행할 때마다 해당 프롬프트의 `views` 값이 1씩 증가합니다.

조회수 Top 기능은 조회수가 높은 프롬프트부터 최대 3개까지 정렬하여 보여줍니다.

<details>
<summary>조회수 Top 프롬프트 실행 결과 보기</summary>

<br>

프롬프트 상세 보기 횟수를 기록하고 조회수가 높은 프롬프트를 내림차순으로 정렬한 결과입니다.

![조회수 Top 프롬프트](docs/screenshots/07_보너스_조회수_Top.png)

</details>

---

## 참고 사항

- Python 3.10 이상에서 실행할 수 있습니다.
- 외부 라이브러리 없이 Python 기본 문법과 표준 라이브러리만 사용했습니다.
- 프롬프트 번호는 각 데이터를 구분하는 고유 번호입니다.
- 프로그램 실행 중 변경된 내용은 `prompts.json`에 저장됩니다.
- 조회수는 프롬프트 상세 보기를 실행할 때마다 1회씩 증가합니다.
- 조회수 Top 목록은 조회수가 높은 프롬프트부터 최대 3개까지 보여줍니다.
- 프로그램 기능을 테스트하면 `prompts.json`이나 `exports` 폴더의 파일 내용이 변경될 수 있습니다.

---

## GitHub 저장소 확인

프로젝트 소스 코드, JSON 데이터, Markdown 내보내기 결과, README와 Git 커밋 기록을 GitHub 원격 저장소에서 확인할 수 있습니다.

- 저장소: [bamiro00/python_prompt](https://github.com/bamiro00/python_prompt)

<details>
<summary>GitHub 저장소 화면 보기</summary>

<br>

![GitHub 저장소](docs/screenshots/09_GitHub_저장소.png)

</details>

dd