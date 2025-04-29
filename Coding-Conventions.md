

# `PEP 8` 가이드라인

> https://icedhotchoco.tistory.com/entry/PEP-8

---

## 🚩 Code Layout (배치)

### ✔ 들여쓰기 (indent)

- space 방식
- 기본설정: 4 space 

### ✔ 최대 줄 길이

- 모든 줄은 최대 79자로 제한
- docstring(””” “””) 또는 주석은 72자로 제한
- 줄바꿈 시에 연산자는 피연산자의 앞에 작성

```bash
# Wrong
# 연산자와 피연산자가 멀리 떨어져있다
income = (gross_wages +
          taxable_interest +
          (dividends - qualified_dividends) -
          ira_deduction -
          student_loan_interest)
 
# Correct:
# 연산자와 피연산자를 매치시키기 쉽다
income = (gross_wages
          + taxable_interest
          + (dividends - qualified_dividends)
          - ira_deduction
          - student_loan_interest)
```

### ✔ 빈 줄 사용

- 최상위 함수와 클래스 정의는 두 개의 빈 줄로 둘러싼다
- 클래스 내부의 메소드 정의는 하나의 빈 줄로 둘러싼다

### ✔ import

- import 문은 분리된 줄에 있어야 한다

```bash
# Wrong
import pandas, numpy
 
# Correct
import pandas
import numpy

# 이건 가능
from numpy import squre, sign
```

---

## 🚩 String Quotes

### ✔ 문자열 따옴표

- `‘`로 둘러싼 문자열과 `“`로 둘러싼 문자열은 동일하다
→ `“` 문자열로 통일한다

---

## 🚩 표현식과 명령문에서의 공백

### ✔ 공백 추가를 피해야 하는 상황
- (), {}, [] 바로 안쪽

```bash
# Wrong
[ 1, 2, lst[ 3 ] ]
 
# Correct
[1, 2, lst[3]]
```

### ✔ 이름 규칙(Naming Rules) - 변수, 함수, 클래스, 메소드 등

- snake_case (스네이크 케이스)
    - 모든 단어를 소문자로 표기하고, 단어를 언더바(_) 로 연결하는 방법
    - 예) 'good_person', 'my_kakao_cake', 'i_am_developer'


- Boolean 타입의 변수 작명규칙
    - is 라는 접두사(prefix)  사용

```python
is_human = True    # 사람인지 아닌지
is_animal = False  # 동물인지 아닌지
is_exist = True    # 존재하는지 안하는지
is_final_data = False  # 마지막 데이터인지 아닌지
...
```

---
