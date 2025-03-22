# Standard Package

1. std

std 패키지는 Un 프로그래밍 언어에서 기본적인 입출력, 수학 연산, 컬렉션 조작 등을 지원하는 표준 라이브러리입니다. 다양한 유틸리티 함수를 제공하여 Un의 핵심 기능을 보강합니다.

1. 입출력 함수

white(value...): 여러 값을 출력하며, 각 값은 공백으로 구분됩니다.

whiteln(value...): 값을 출력한 후 개행 문자를 추가합니다.

clear(): 콘솔 화면을 지웁니다.

readln() -> str: 사용자 입력을 받아 문자열로 반환합니다.

2. 데이터 타입 관련 함수

type(value) -> str: 특정 값의 타입을 반환합니다.

method(value) -> list: 주어진 객체가 가진 메서드 목록을 반환합니다.

prop(value) -> list: 객체의 속성 목록을 반환합니다.

field() -> list: 현재 컨텍스트에서 사용 가능한 필드 목록을 반환합니다.

package() -> list: 현재 로드된 패키지 목록을 반환합니다.

3. 컬렉션 조작 함수

range(start: int, end: int, step: int = 1) -> list: 주어진 범위의 정수 리스트를 생성합니다.

len(value) -> int: 리스트 또는 문자열의 길이를 반환합니다.

sum(value: list) -> obj: 리스트의 모든 요소를 합산하여 반환합니다.

max(value: list) -> obj: 리스트 내 최대값을 반환합니다.

min(value: list) -> obj: 리스트 내 최소값을 반환합니다.

4. 파일 및 네트워크

open(path: str, mode: str = "r") -> stream: 파일을 지정된 모드로 열어 반환합니다.

5. 수학 함수

pow(base: obj, exp: obj) -> obj: 거듭제곱을 계산합니다.

round(value: float, digits: int = 0) -> obj: 특정 자릿수로 반올림합니다.

abs(value: obj) -> obj: 절댓값을 반환합니다.

ceil(value: float) -> obj: 올림 연산을 수행합니다.

floor(value: float) -> obj: 내림 연산을 수행합니다.

sqrt(value: float) -> float: 제곱근을 계산합니다.

sin(value: float) -> float: 사인 값을 반환합니다.

cos(value: float) -> float: 코사인 값을 반환합니다.

tan(value: float) -> float: 탄젠트 값을 반환합니다.

6. 프로그램 종료 및 예외 처리

exit(code: int = 0) -> none: 특정 종료 코드로 프로그램을 종료합니다.

assert(condition: bool, message: str = "Assertion failed") -> none: 조건이 참이 아니면 예외를 발생시킵니다.

breakpoint() -> none: 디버깅을 위한 중단점을 설정합니다.

7. 기타 유틸리티 함수

bin(value: int) -> str: 정수를 2진수 문자열로 변환합니다.

oct(value: int) -> str: 정수를 8진수 문자열로 변환합니다.

hex(value: int) -> str: 정수를 16진수 문자열로 변환합니다.

args() -> list: 프로그램 실행 시 전달된 명령줄 인자를 반환합니다.

eval(code: str) -> obj: 문자열 형태의 Un 코드 실행 결과를 반환합니다.

memo(func) -> obj: 함수의 결과를 캐싱하여 성능을 최적화합니다.

결론

std 패키지는 Un 프로그래밍 언어의 핵심 기능을 보강하는 표준 라이브러리로, 입출력, 컬렉션 조작, 수학 연산, 예외 처리 등 다양한 기능을 포함하고 있습니다. 이를 활용하면 효율적인 Un 프로그램을 작성할 수 있습니다.


2. math

math 패키지는 Un 언어에서 수학 관련 기능을 제공하는 패키지입니다. 기본적인 상수와 함께 최대공약수, 순열, 조합, 계승(팩토리얼) 등의 연산을 지원합니다.

상수

pi: 3.14159265 (원주율)

e: 2.718281828 (자연로그의 밑)

gcd(a: int, b: int) -> int

두 정수 a와 b의 최대공약수를 반환합니다.

permutation(n: int, k: int) -> int

n개의 원소에서 k개를 순서대로 선택하는 순열 값을 반환합니다.

조건: n과 k는 정수여야 하며, n >= k여야 합니다.

combination(n: int, k: int) -> int

n개의 원소에서 k개를 선택하는 조합 값을 반환합니다.

조건: n과 k는 정수여야 하며, n >= k여야 합니다.

factorial(n: int) -> int

정수 n의 계승(팩토리얼) 값을 반환합니다.

조건: n은 20 이하의 정수여야 하며, 그렇지 않으면 오버플로우 예외가 발생합니다.

3. 

