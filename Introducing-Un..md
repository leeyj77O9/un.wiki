# Un 프로그래밍 언어

Python 스타일의 인터프리터 언어

## 동작 방식
Un은 `.un` 확장자를 가진 파일을 C# 기반의 실행기를 통해 해석하여 동작합니다.

---

## 1. 기본 문법
### 변수 선언
Un은 동적 타이핑을 지원하며, 변수는 아래와 같이 선언됩니다.

```un
a = 1
a, b, c = 1, 2, 3
a = (1, 2, 3)
```

---

## 2. 기본 자료형

### **int** (64비트 정수)
```un
a = 3048275133
b = 0b11011010
c = 0o1274213
d = 0xff38ab
f = -39493
```

### **float** (64비트 부동 소수점)
```un
a = 1937.393
b = float("inf")
c = -2004.22
d = 3.34e2
```

### **str** (문자열)
```un
a = "hello world!"
b = 'my name is "lee"'
c = `{a} {b}`  # 보간 문자열
```

### **bool** (논리값)
```un
a = true
b = false
```

### **date** (날짜형)
```un
a = date("2024.1.1")
```

### **tuple** (불변형 배열)
```un
a = (1, 2, 3)
```

### **list** (가변형 배열)
```un
a = [1, 4.3, "3", true, []]
```
#### 주요 메서드
- `add(value)`: 리스트 끝에 요소 추가
- `insert(index, value)`: 특정 위치에 요소 삽입
- `extend(iterable)`: 리스트 확장
- `remove(value)`: 특정 요소 삭제
- `pop(index)`: 특정 위치의 요소 제거 후 반환
- `sort()`: 리스트 정렬
- `reverse()`: 리스트 뒤집기

### **dict** (딕셔너리)
```un
a = {1: "one", 5: 234, "hello": true}
```

### **set** (집합)
```un
a = {1, 2, 5.2, "hogo", ...}
```

### **json** (JSON 데이터)
```un
a = json('{"name": "usejun", "age": -1}')
```

---

## 3. 제어문

### **조건문** (`if`, `elif`, `else`)
```un
n = int(readln())
if n < 10
    ...
elif n < 100
    ...
else
    ...
```

### **반복문**
#### `for`
```un
for i in range(1, 100)
    writeln(i)
```

#### `while`
```un
fib = array(0, 21)
fib[0] = 1
fib[1] = 1
i = 2
while (i < 20)
    fib[i] = fib[i - 1] + fib[i - 2]
    i += 1
writeln(fib)
```

---

## 4. 함수
함수는 `fn` 키워드를 사용하여 선언합니다.
```un
fn double(a)
    return 2 * a

fn multiple(a, b)
    return a * b
```

### **람다 함수**
```un
f = (i) => i * i
```

---

## 5. 객체지향 프로그래밍

### **클래스**
```un
class point
    x = 0
    y = 0

    fn print()
        writeln(`{self.x} : {self.y}`)

p = point()
p.x = 10
p.y = -10
p.print()
```

### **오버로딩 가능 함수**
- `__init__`: 생성자
- `__add__`: 덧셈
- `__sub__`: 뺄셈
- `__mul__`: 곱셈
- `__div__`: 나눗셈
- `__eq__`: 비교 연산
- `__len__`: `len()` 지원
- `__getitem__`: 인덱싱 지원
- `__setitem__`: 인덱스 값 변경 지원

---

## 6. 파일 입출력

### **쓰기**
```un
using wt = writer(open("data.txt"))
wt.write("Hello, Un!")
```

### **읽기**
```un
using rd = reader(open("test.txt"))
writeln(rd.read())  # 전체 읽기
writeln(rd.readln())  # 한 줄 읽기
```

---

## 7. 병렬 처리
Un은 멀티스레딩을 지원합니다.
```un
import thread

fn task1(i)
    writeln(`{i} : Running in parallel`)

fn task2()
    writeln("Running in parallel")

thread.foreach([1, 2, 3, 4], task1)  # 4개의 스레드에서 실행
thread.run(10, task2)  # 10개의 스레드에서 실행
```

---

## 8. 예외 처리
```un
try
    a = 10 / 0
catch e
    writeln(`Error: {e}`)
fin
    write("fin")
```

---

## 9. 고급 기능

### **using (자원 관리)**
```un
using file = open(file_name)
```

### **열거형 (enum)**
```un
enum rank
    bronze, silver, gold, diamond
```

### **슬라이싱 (slice)**
```un
l = [1, 2, 3, 4, 5]
write(l[0:3])  # [1, 2, 3]
```

### **비동기 처리**
```un
async fn api(url)
    return https.get(url)

data = await api(url)
```

### **변수 삭제**
```un
a = 123
write(a)
del a
write(a)  # error
```

### **타입 힌트** (선택적)
```un
b: int = 1
c: str = 2
d: my_custom_class = my_custom_class()

fn multiply(a: int, b: int) -> int
    return a * b
```