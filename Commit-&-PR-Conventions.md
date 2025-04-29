
# Commit

> https://creampuffy.tistory.com/129#1.%20%EC%BB%A4%EB%B0%8B%20%EB%A9%94%EC%8B%9C%EC%A7%80%20%EC%BB%A8%EB%B2%A4%EC%85%98%EC%9D%98%20%ED%95%84%EC%9A%94%EC%84%B1-1

## Commit 메시지 포맷

```py
<type>: <subject> - Subject line
<BLANK LINE>               - 줄 바꿈으로 구분한다
<body>                     - Message body
<BLANK LINE>               
<footer>                   - Message footer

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

## Commit 메시지 포맷
- <type>은 영어로 작성, 그 외 한글 작성 가능
- 일부 예외를 제외하면 대부분 70자 이내로 Subject line을 작성 
- 첫문자를 대문자로 작성하지 않음
- 커밋 메시지 끝에 . 을 사용하지 않음

### Subject line 구성 상세