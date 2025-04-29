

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

---

## 🚩 Comments

### ✔ 주석

- 코드와 맞지 않는 주석은 없는게 낫다. 항상 최신 상태로 유지해야한다. 인라인 주석은 가능한 사용하지 않는다. 사용한다면 # 과 하나의 공백으로 시작

```bash
# Wrong
x = x + 1   # Increment x
 
# Useful
# 어떤 목적인지에 대한 주석
x = x + 1   # Compensate for border
```

---

## 🚩 Naming Conventions

### ✔ 일반적인 네이밍 스타일
- b (single lowercase letter): 단일 소문자
- B (single uppercase letter): 단일 대문자
- lowercase: 소문자
- **snake_case**: 밑줄을 포함하는 소문자 
    - 모든 단어를 **소문자**로 표기하고, 단어를 **언더바(_) 로 연결**하는 방법
    - 예) 'good_person', 'my_kakao_cake', 'i_am_developer'
- UPPERCASE: 대문자
- **UPPER_CASE_WITH_UNDERSCORES**: 밑줄을 포함하는 대문자
    - 모든 단어를 **대문자**로 표기하고, 단어를 **언더바(_) 로 연결**하는 방법
    - 예) 'FILE_PATH', 'SAVE_PATH', 'API_URL'
- **CapWords**: 각 단어의 첫 글자는 대문자 
    - 각 단어의 첫 글자를 **대문자**로 표기하고, 단어를 **공백 없이 연결**하는 방법

...

- **'l'(소문자 엘), 'O'(대문자 오), 'I'(대문자 아이)는 단일 문자 변수 이름으로 절대 사용 금지**

### ✔ 주 사용 네이밍 스타일
- 클래스
    - **CapWord** 표기법 사용
- 함수, 메소드, 변수
    - **snake_case** 표기법 사용
    - Boolean 타입의 변수: **is 접두사(prefix)**  사용
```python
is_human = True    # 사람인지 아닌지
is_animal = False  # 동물인지 아닌지
is_exist = True    # 존재하는지 안하는지
is_final_data = False  # 마지막 데이터인지 아닌지
...
```
- 상수
    - **밑줄을 포함하는 대문자** 표기법 사용


---
