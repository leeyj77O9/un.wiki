## 개요

### 소개
이 문서는 사용자가 개발한 인터프리터 언어인 **Un Programming Language**(이하 Un)에 대한 공식 문서입니다. Un은 Python 스타일의 인터프리터 언어로, **동적 타이핑과 간결한 문법**을 제공합니다.

### 설계 목표
본 언어는 다음과 같은 목표를 가지고 설계되었습니다:
- **직관적인 문법**: Python과 유사한 문법을 사용하여 배우기 쉽고 직관적인 코드 작성을 가능하게 함
- **강력한 데이터 타입 지원**: 기본적인 데이터 타입뿐만 아니라 JSON, Tuple, Set, Writer 등 다양한 데이터 타입을 지원
- **C# 기반 실행 환경**: C#으로 작성된 인터프리터를 통해 .un 확장자의 파일을 실행

### 문법 구조
Un은 들여쓰기를 사용하여 코드 블록을 구분하며, 세미콜론(`;`)이 필요 없습니다.

```un
if condition
    writeln("True block")
else
    writeln("False block")
```

### 메모리 관리
Un의 인터프리터는 C#으로 작성되었으며, 메모리 관리는 C#의 가비지 컬렉션(GC)을 그대로 사용합니다. 별도의 수동 메모리 해제 작업 없이 자동으로 메모리가 관리됩니다.

## Un의 내부 구조 및 설계 철학

Un Programming Language는 Python 스타일의 문법과 C# 기반의 인터프리터를 특징으로 하는 동적 타이핑 언어입니다. 여기서는 Un의 내부 구조와 설계 철학에 대해 설명합니다.

### 문법 구조
Un은 들여쓰기를 사용하여 코드 블록을 구분하며, 세미콜론(`;`)이 필요 없습니다. 

```un
if condition
    writeln("True block")
else
    writeln("False block")
```

이러한 문법은 Python과 유사하며, 가독성이 높은 코드 작성을 유도합니다.

### 실행 방식
Un은 `.un` 확장자를 가진 파일을 C# 기반의 인터프리터를 통해 직접 실행하는 방식으로 동작합니다. 별도의 바이트코드 변환 없이 즉시 실행됩니다.

### 표준 라이브러리
Un은 기본적으로 다음과 같은 표준 라이브러리를 제공합니다:
- **std**: 기본적인 유틸리티 함수 제공
- **time**: 날짜 및 시간 조작 기능 지원
- **writer**: 파일 및 스트림 쓰기 기능 제공
- **reader**: 파일 및 스트림 읽기 기능 제공

### 모듈 시스템
Un에서 `import` 문을 사용하여 외부 모듈을 가져올 수 있습니다. `import` 문은 지정된 파일을 한 번 실행한 후, 해당 파일의 내부 클래스와 함수를 가져오는 방식으로 동작합니다.

```un
import mymodule
```

### 메모리 관리
Un의 인터프리터는 C#으로 작성되었으며, 메모리 관리는 C#의 가비지 컬렉션(GC)을 그대로 사용합니다. 별도의 수동 메모리 해제 작업 없이 자동으로 메모리가 관리됩니다.


---

### 주요 특징
Un은 다음과 같은 주요 기능을 갖추고 있습니다:
- **동적 타이핑 지원**: 변수 선언 시 타입 지정 없이 자동으로 타입이 결정됨
- **다양한 데이터 타입**: 정수, 실수, 문자열, 불리언, 날짜, 튜플, 리스트, 딕셔너리, JSON 등
- **객체지향 프로그래밍 지원**: 클래스 및 메서드 정의 가능, 함수 오버로딩 제공
- **파일 입출력 및 스트림 처리 지원**: Writer, Reader 등을 활용한 파일 읽기/쓰기
- **병렬 및 비동기 프로그래밍 지원**: thread 모듈과 async/await 기능 제공
- **예외 처리 및 리소스 자동 관리**: try-catch 및 using 문 지원

### 사용 예시
```un
fn double(a)
    return 2 * a

fn multiple(a, b)
    return a * b

n = int(readln())

if n < 10
    writeln("Small number")
elif n < 100
    writeln("Medium number")
else
    writeln("Large number")
```

위 예제는 기본적인 함수 정의 및 조건문 사용을 보여줍니다.

---

## 실행 방식

Un 언어는 `.un` 확장자를 가진 파일을 C#으로 작성된 인터프리터를 통해 실행합니다. 

### 실행 방법
1. Un 인터프리터 설치 후, 터미널 또는 명령 프롬프트에서 다음 명령을 실행합니다.
   ```sh
   un filename.un
   ```
2. 스크립트 파일 없이 직접 코드를 실행할 수도 있습니다.
   ```sh
   un -i
   ```
   위 명령어를 실행하면 대화형(interactive) 모드로 진입하여 즉시 코드를 실행할 수 있습니다.

### 기본 파일 구조
Un 코드는 `.un` 확장자로 저장되며, 실행을 위해 특정한 진입점이 필요하지 않습니다. 다음은 Un 코드가 포함된 파일의 예시입니다:

```un
# example.un
writeln("Hello, Un!")
```

위 파일을 실행하면 `Hello, Un!`이 출력됩니다.

---

## 문법 및 데이터 타입

### 변수 선언 및 할당
Un은 동적 타이핑을 지원하며, 변수 선언 시 별도의 타입 지정이 필요하지 않습니다. 여러 개의 변수를 한 번에 선언할 수도 있습니다.

```un
name1, name2 = "Alice", "Bob"
a = 1
b, c, d = 2.5, "Hello", true
```

### 데이터 타입
Un에서 지원하는 기본 데이터 타입은 다음과 같습니다:

- **정수 (int)**: 64비트 정수
- **실수 (float)**: 64비트 부동소수점
- **문자열 (str)**: `" "`, `' '` 또는 백틱(`` ` ``)으로 표현
- **불리언 (bool)**: `true`, `false`
- **날짜 (date)**: `date("YYYY.MM.DD")` 형식으로 표현
- **튜플 (tuple)**: 불변(immutable) 자료형
- **리스트 (list)**: 가변(mutable) 자료형
- **딕셔너리 (dict)**: 키-값 쌍을 저장하는 자료형
- **집합 (set)**: 중복을 허용하지 않는 자료형
- **JSON (json)**: JSON 형식 데이터를 저장하는 자료형
- **파일 입출력 (writer, reader)**: 파일 읽기 및 쓰기 지원

### 예제 코드
```un
a = 3048275133
b = 0b11011010
c = 0o1274213
d = 0xff38ab
f = -39493

a = "hello world!"
b = 'my name is "lee"'
c = `{a} {b}`
```

위 예제는 Un의 다양한 데이터 타입을 보여줍니다. 

---

## 제어문

### 조건문
Un에서는 `if`, `elif`, `else` 키워드를 사용하여 조건문을 작성할 수 있습니다.

```un
n = int(readln())

if n < 10
    writeln("Small number")
elif n < 100
    writeln("Medium number")
else
    writeln("Large number")
```

### 반복문
반복문은 `for`과 `while`을 지원합니다.

#### `for` 루프
```un
for i in range(1, 10)
    writeln(i)
```

#### `while` 루프
```un
fib = array(0, 21)
fib[0] = 1
fib[1] = 1
i = 2
while i < 20
    fib[i] = fib[i - 1] + fib[i - 2]
    i += 1
writeln(fib)
```

---

## 함수

### 함수 정의
Un에서 함수는 `fn` 키워드를 사용하여 정의합니다.

```un
fn double(a)
    return 2 * a

fn multiple(a, b)
    return a * b
```

### 람다 함수
람다 함수는 `=>` 연산자를 사용하여 정의할 수 있습니다.

```un
f = (i) => i * i
```

---

## 클래스 및 객체지향 프로그래밍

### 클래스 정의
Un에서는 `class` 키워드를 사용하여 클래스를 정의할 수 있습니다.

```un
class Point
    x = 0
    y = 0

    fn print()
        writeln(`{self.x} : {self.y}`)
```

### 객체 생성 및 사용
```un
p = Point()
p.x = 10
p.y = -10
p.print()
```

### 메서드 오버로딩
Un에서는 특정 연산자를 오버로딩할 수 있습니다.

```un
class Vector
    x = 0
    y = 0

    fn __add__(other)
        return Vector(self.x + other.x, self.y + other.y)
```

### 상속
```un
class Animal
    fn speak()
        writeln("Animal sound")

class Dog : Animal
    fn speak()
        writeln("Bark")

d = Dog()
d.speak()  # 출력: Bark
```

---

## 고급 기능

### 모듈 및 패키지

Un에서는 `import` 키워드를 사용하여 외부 모듈을 가져올 수 있습니다.

```un
import math
import mymodule as m
```

또한, 여러 `.un` 파일을 패키지처럼 사용하려면 폴더 구조를 유지한 상태에서 `import`할 수 있습니다.

```un
import mypackage.mymodule
```

---

### 파일 입출력

파일을 열고 읽거나 쓸 수 있습니다.

```un
file = open("data.txt", "w")
file.write("Hello, Un!")
file.close()
```

리소스를 자동 관리하려면 `using` 문을 사용할 수 있습니다.

```un
using file = open("data.txt", "r")
content = file.read()
writeln(content)
```

---

### 멀티스레딩

Un은 `thread` 모듈을 사용하여 병렬 처리를 지원합니다.

```un
import thread

fn task1(i)
    writeln(`{i} : Running in parallel`)

fn task2()
    writeln("Running in parallel")

thread.foreach([1, 2, 3, 4], task1) # 4개의 스레드에서 실행
thread.run(10, task2) # 10개의 스레드에서 실행
```

---

### 예외 처리

예외를 처리하려면 `try`, `catch`, `fin` 키워드를 사용합니다.

```un
try
    a = 10 / 0
catch e
    writeln(`Error: {e}`)
fin
    writeln("Execution completed")
```

---

### 비동기 프로그래밍

비동기 함수는 `async` 키워드로 정의되며, `await`을 사용하여 실행을 기다릴 수 있습니다.

```un
async fn fetch_data(url)
    return https.get(url)

data = await fetch_data("https://api.example.com/data")
writeln(data)
```

---

### 열거형

Un에서는 `enum`을 사용하여 열거형을 정의할 수 있습니다.

```un
enum Rank
    Bronze, Silver, Gold, Diamond

r = Rank.Gold
```

---

### 슬라이싱

리스트의 일부를 추출할 수 있습니다.

```un
l = [1, 2, 3, 4, 5]
writeln(l[0:3])  # 출력: [1, 2, 3]
```

---

### 타입 힌트

Un은 타입 힌트를 지원하여 보다 명확한 코드 작성을 가능하게 합니다.

```un
a: int = 1
b: str = "Hello"

fn multiply(a: int, b: int) -> int
    return a * b
```

---


