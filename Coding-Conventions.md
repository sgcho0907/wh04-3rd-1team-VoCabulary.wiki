

# 📃 `PEP 8` 가이드라인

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

```py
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

```py
# Wrong
import pandas, numpy
 
# Correct
import pandas
import numpy

# 이건 가능
from numpy import squre, sign
```

- 라이브러리를 다음과 같이 그룹화한다. 
    - 표준 라이브러리
    - 서드파티 
    - 내 프로젝트
- 라이브러리 기재 순서는 표준 라이브러리 → 서드파티 → 내 프로젝트 순으로 한다.
- 각 그룹 사이에는 빈 줄을 삽입한다.

```py
import os # 표준
import sys # 표준

import numpy as np # 서드파티

from myproject.utils import helper # 내 프로젝트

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

```py
# Wrong
[ 1, 2, lst[ 3 ] ]
 
# Correct
[1, 2, lst[3]]
```

- 쉼표와 그 뒤에 오는 닫는 괄호 사이
```py
# Wrong
t = (1, )
 
# Correct
t = (1,)
```

- 쉼표, 세미콜론, 콜론 바로 앞
```py
# Wrong
if x == 3 :
    return x, y
 
# Correct
if x == 3:
    return x, y
```

- 함수 호출 시 인자 목록을 시작하는 여는 괄호 바로 앞
```py
# Wrong
func (100)
 
# Correct
func(100)
```

- 인덱싱이나 슬라이싱을 시작하는 여는 괄호 바로 앞
```bash
# Wrong
dct ['key'] = 1st [index]
 
# Correct
dct['key'] = 1st[index]
````

- 연산자끼리 정렬하기 위해 여러 개의 공백 사용
```py
# Wrong
x             = 1
y             = 2
long_variable = 3
 
# Correct
x = 1
y = 2
long_variable = 3
```

- 다음 연산자들은 항상 단일 공백으로 둘러싸야 한다.
    - 대입이나 복합대입연산자 (=, +=, -= 등)
    - 비교 연산자 (==, <, <=, >, >=, is, in 등)
    - 논리 연산자 (and, or, not)

- 우선 순위가 다른 연산자들을 사용하는 경우 **우선 순위가 낮은 연산자 주위에 공백을 사용**해야 한다.
- **연산자의 양쪽에 같은 개수의 공백을 사용**해야 한다.
```py
# Wrong
i=i+1
total +=1
x = x * 2 - 1
result = x * x + y * y
c = (a + b) * (a - b)

# Correct
i = i + 1
total += 1
x = x*2 - 1
result = x*x + y*y
c = (a+b) * (a-b)
```

- **키워드 인자** 혹은 **디폴트 파라미터** 값을 나타낼 때는 = 앞뒤로 공백을 사용하지 않아야 한다.
```py
# Wrong
def complex(real, imag = 0.0):
    return magic(r = real, i = imag)


# Correct
def complex(real, imag=0.0):
    return magic(r=real, i=imag)
```

---

## 🚩 When to Use Trailing Commas

### ✔ 후행 쉼표를 사용하는 경우
- 요소가 한 개인 튜플을 만들 때 필수인 경우를 제외하면, 후행 쉼표는 보통 선택사항이다.
- 버전 관리 시스템 등에서 항목들의 목록이 나중에 확장될지도 모를 때를 대비한다.

```py
# Wrong
FILES = ['setup.cfg', 'tox.ini',]
initialize(FILES, error=True,)

# Correct
FILES = [
    'setup.cfg', 
    'tox.ini',
    ]
initialize(FILES, 
           error=True,
           )
```

---

## 🚩 Comments

### ✔ 주석

- 코드와 맞지 않는 주석은 없는 게 낫다. 항상 최신 상태로 유지해야 한다. 
- 인라인 주석은 가능한 사용하지 않는다. 사용한다면 # 과 하나의 공백으로 시작

```py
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

## 🚩 Programming Recommendations

### ✔ 프로그래밍 권장사항
- None과 같은 singletons에 대한 비교는 ==를 사용하지 않고 **is**, **is not**으로 한다.

```py
class Foo(): 
    def __eq__(self, obj):
        return obj is None

foo = Foo()

print(foo == None) # True
print(foo is None) # False
```

- **not...is 보다 is not 연산자를 사용**해야 한다.

```py
# Wrong
if not foo is None:

# Correct
if foo is not None:
```

- 식별자에 직접 람다 표현을 대입하는 대신 **항상 def 구문을 사용**해야 한다.

```py
# Wrong
f = lambda x: x * 2

# Correct
def f(x):
    return x * 2
```

- 예외처리를 할 때 **가능하다면 특정 예외를 언급**해야 한다.

- try / except 구문의 **try 는 필요한 최소의 코드로 제한**해야 한다.

- 함수 안에서 return 문은 반환할 값이 없는 경우 **명시적으로 return None을 사용**해야 한다.
```py
# Wrong
def foo(x):
    if x >= 0:
        return math.sqrt(x)

def bar(x):
    if x < 0:
        return
    return math.sqrt(x)

# Correct
def foo(x):
    if x >= 0:
        return math.sqrt(x)
    else: 
        return None

def bar(x):
    if x < 0:
        return None
    return math.sqrt(x)
```

- 접두사와 접미사를 확인하기 위해 문자열 슬라이싱보다는 **.startswith() 와 .endswith()를 사용**해야 한다. 직관적이고 에러가 적다.

```py
# Wrong
if foo[:3] == 'abc':

# Correct
if foo.startswith('abc'):
```

- **불리언 값의 비교는 == 연산자를 이용해 True나 False와 비교하지 않아야 한다.**
```py
# No
if greeting == True:

# No
if greeting is True:

# Yes
if greeting:
```

---
---

# 🙌 자체 가이드라인 

> (*PEP 8 가이드 아님)

---

## 🚩 네이밍 스타일 - 함수·메소드, 변수

### ✔ 함수 정의 규칙
- 함수 또는 메소드를 정의하는 경우, 파라미터 타입과 반환값을 명시한다. 
    - ex) def verb_object(param: 타입) -> 반환값 
- 파라미터와 반환값에 대한 정보를 주석문에 명시하며, 구성은 다음과 같다.
    - 첫 줄에는 함수의 기능을 요약하여 설명한다.
    - 다음으로 파라미터 정보를 설명한다.
    - 마지막에 반환값 정보를 설명한다.

```py
# Wrong
def create_producer(server_ip, port):
    return KafkaProducer(
        bootstrap_servers=f"{server_ip}:{port}",
        value_serializer=lambda v: json.dumps(v).encode("utf-8")
    )

# Useful
def create_producer(server_ip: str, port: str) -> KafkaProducer:
    """
    Kafka Producer를 생성한다.
		
    Args:
        server_ip (str): 서버 IP
        port (str): 서버 포트
		
    Returns: 
        (KafkaProducer): 서버 IP·포트에 맞는 KafkaProducer 객체
    """
    return KafkaProducer(
        bootstrap_servers=f"{server_ip}:{port}",
        value_serializer=lambda v: json.dumps(v).encode("utf-8")
    )
```

- optional 파라미터인 경우, 파라미터에 `=None`을 명시한다.
- default 값이 있는 파라미터인 경우, 파라미터에 해당 값을 명시한다.
```py
# Wrong
def process_messages(url, data, port):
    # 코드

# Useful
def process_messages(url: str, data: dict=None, port: int=7777):
    # 코드
```


### ✔ 함수 네이밍 규칙

- 함수명은 '동사_명사'의 형태로 작성한다.
- 동사의 형태는 기본형으로 작성한다.
```py
# Wrong
def button_tapped():
    # 코드

# Useful
def tap_button():
    # 코드
```

### ✔ 변수 네이밍 규칙

- 변수명은 '동사_명사' 또는 '명사_명사'의 형태로 작성한다.
- 동사의 형태는 과거분사(-ed)로 작성한다.
    - Boolean 타입(True, False)의 경우, 동사의 형태는 수동태(-ed)로 작성한다.
```py
# Wrong
texting_data = "abcde"
button_tap = True

# Useful
texted_data = "abcde"
text_data = "abcde"
is_button_tapped = True
```