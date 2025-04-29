
# 🚬 Commit & PR Conventions

> [https://creampuffy.tistory.com/129#1. 커밋 메시지 컨벤션의 필요성-1](https://creampuffy.tistory.com/129#1.%20%EC%BB%A4%EB%B0%8B%20%EB%A9%94%EC%8B%9C%EC%A7%80%20%EC%BB%A8%EB%B2%A4%EC%85%98%EC%9D%98%20%ED%95%84%EC%9A%94%EC%84%B1-1) 우아한테크코스 Commit Log 컨벤션, AngularJS Git Commit Message 컨벤션 참고

## 📢 메시지 포맷
- <type>은 영어로 작성, 그 외 한글 작성 가능
- 일부 예외를 제외하면 대부분 70자 이내로 Subject line을 작성 
- 첫문자를 대문자로 작성하지 않음
- 메시지 끝에 . 을 사용하지 않음
- 영어의 경우, **명령형, 현재 시제로** 작성

### 📌 Commit 메세지 포맷
```py
<type>: <subject> - Subject line
- Message body: 없음
- Message footer: 없음

1. **Subject line**
    1. 변경 사항에 대한 간단한 설명.
    2. 70자를 넘기지 않도록 한다.
2. **Message body**
    1. 수정 이유와 전후 비교 설명.  
    2. 70자를 넘기면 줄바꿈한다.
3. **Message footer**
    1. 주요 변경사항은 푸터에 변화에 대한 상세설명, 정의, 이전 노트와 함께 명시되어야 한다.
    2. 처리 완료된, 즉 close 된 이슈에 대해서는 `Closes #123, #124` 로 표기한다.
    3. 70자를 넘기면 줄바꿈한다.
```

### 📌 PR 메시지 포맷
```py
<type>: <subject> - Subject line

1. **Subject line**
    1. 변경 사항에 대한 간단한 설명.
    2. 70자를 넘기지 않도록 한다.
    3. 명령형 현재 시제로 작성한다.
2. **Message body** (Optional)
    1. 수정 이유와 전후 비교 설명.  
    2. 명령형 현재 시제로 작성한다. (changed X, change O)
    3. 70자를 넘기면 줄바꿈한다.
3. **Message footer** (Optional)
    1. 주요 변경사항은 푸터에 변화에 대한 상세설명, 정의, 이전 노트와 함께 명시되어야 한다.
    2. 전후를 Before : scope: { ~~ } After : scope: { ~~~ } 와 같이 상세하게 명시한다.
    3. 처리 완료된, 즉 close 된 이슈에 대해서는 `Closes #123, #124` 로 표기한다.
    3. 70자를 넘기면 줄바꿈한다.
```


## 📢 Subject line 

### 📌 Subject line 구성 상세
```py
<type>: <subject>  - Subject line
```
![image](https://github.com/user-attachments/assets/2e9e3870-72a6-485a-847d-8e256325acb3)

### Subject line의 <type> 에 올 수 있는 표현들
```py
<type>
feat (feature): 새로운 기능을 추가할 때
fix (bug fix): 버그를 고친 경우
docs (documentation): 문서를 고친 경우
style (formatting, missing semi colons, …): 세미콜론 누락, 코드 수정이 없는 경우
refactor: 리팩토링(기능 변경 없이 코드의 가독성을 위한 변수명 수정 등)
test (when adding missing tests): 테스트 추가, 테스트 리팩토링(프로덕션 코드 변경 X)
chore (maintain): 빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X)
rename: 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
Remove: 파일을 삭제하는 작업만 수행한 경우
lib: 라이브러리 추가 및 업데이트
config: 환경변수, 세팅 등

```
## 📢 예시

### 📌 예시 - 신규 기능 추가
- AngularJs Git Commit Message 문서의 예시에서 커스텀했으며, 주석에 부분별 해석을 작성함.
```py 
feat: onUrlChange event (popstate/hashchange/polling)  # onUrlChange event 기능 추가

Added new event:  # Subject line과 달리 첫 문자가 대문자
- forward popstate event if available  # 추가기능에 대한 상세 내역
- forward hashchange event if popstate not available # 추가기능에 대한 상세 내역
- do polling when neither popstate nor hashchange available # 추가기능에 대한 상세 내역

Breaks onHashChange, which was removed (use onUrlChange instead) # onHashChange 기능 제거(Breaks), onUrlChange로 대체(-- instead) 명시

```

### 📌 예시 - 오류 수정
```
fix: couple of unit tests for IE9  # 익스플로러 9버전에 대한 일부 단위 테스트 수정

Older IEs serialize html uppercased, but IE9 does not...   
Would be better to expect case insensitive, unfortunately jasmine does
not allow to user regexps for throw expectations.  # body에 수정이 필요했던 이유 명시

Closes #392   # footer에서 이 Commit을 통해 종결된 이슈를 Closes #{이슈 넘버}로 명시
Breaks foo.bar api, foo.baz should be used instead  # foo.bar라는 api가 더이상 사용 불가, foo.baz 대체 사용 안내 
```

### 📌 예시 - 단순 수정
```py
style: add couple of missing semi colons  # 포맷팅에 대한 단순 수정-누락된 세미콜론 추가, 불필요할 경우 body, footer 생략됨
```




