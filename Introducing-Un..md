# Un Programming Language

A Python-style interpreted language

## Execution Mechanism

Un is executed by reading files with the `.un` extension using a program written in C#.

## Structure

Un supports dynamic typing. Variable declarations follow this format:

```un
name1, name2, ... = value1, value2, ...
```

```un
a = 1
a, b, c = 1, 2, 3
a = (1, 2, 3)
```

## Data Types

### Integer (int)
A 64-bit signed integer.

```un
a = 3048275133
b = 0b11011010
c = 0o1274213
d = 0xff38ab
f = -39493
```

### Floating Point (float)
A 64-bit signed floating-point number.

```un
a = 1937.393
b = float("inf")
c = -2004.22
d = 3.34e2
```

### String (str)
Strings use either `"` or `'`. Interpolated strings use backticks (`` `...` ``).

```un
a = "hello world!"
b = 'my name is "lee"'
c = `{a} {b}`
```

### Boolean (bool)
A boolean data type.

```un
a = true
b = false
```

### Date (date)
Represents date values.

```un
a = date("2024.1.1")
```

### Tuple (tuple)
An immutable collection of various data types.

```un
a = (1, 2, 3)
```

### List (list)
A sequential collection of different data types.

```un
a = [1, 4.3, "3", true, []]
```

#### Methods
- `add(value)`: Add an element to the end.
- `insert(index, value)`: Insert an element at a specific position.
- `extend(iterable)`: Extend the list.
- `remove(value)`: Remove a specific element.
- `pop(index)`: Remove and return an element at an index.
- `sort()`: Sort the list.
- `reverse()`: Reverse the list.

### Dictionary (dict)
A key-value pair data structure.

```un
a = {1: "one", 5: 234, "hello": true}
```

### Set (set)
An unordered collection of unique elements.

```un
a = {1, 2, 5.2, "hogo", ...}
```

### JSON (json)
A JSON-like data type.

```un
a = json('{"name": "usejun", "age": -1, ...}')
```

### Writer (writer)
Writes characters to a stream.

```un
using wt = writer(open("test.txt"))
wt.write(1)
wt.writeln("hello, world")
```

### Reader (reader)
Reads from a stream.

```un
using rd = reader(open("test.txt"))
writeln(rd.read()) # 1
writeln(rd.readln()) # hello, world
```

## Functions
Defined using the `fn` keyword.

```un
fn double(a)
    return 2 * a
    
fn multiple(a, b)
    return a * b
```

## Conditionals
Use `if`, `elif`, and `else` keywords.

```un
n = int(readln())

if n < 10
    ...
elif n < 100
    ...
else
    ...
```

## Loops
### For Loop
Iterates over iterable objects using `in`.

```un
for i in range(1, 100)
    writeln(i)
```

### While Loop
Runs while the condition is `true`.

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

## Classes
Use the `class` keyword to define classes. Use `self` for instance variables and `super` for parent classes.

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

### Overloaded Functions
- `__init__`: Constructor
- `__add__`: Addition
- `__sub__`: Subtraction
- `__mul__`: Multiplication
- `__div__`: Division
- `__eq__`: Equality
- `__len__`: Length support
- `__getitem__`: Indexing support
- `__setitem__`: Modify indexed values

## Lambda Functions
Defines anonymous functions.

```un
f = (i) => i * i
```

## Importing Modules
Import other modules or packages.

```un
import math
import thread as t
```

## File I/O
Read and write files.

```un
file = open("data.txt", "w")
file.write("Hello, Un!")
file.close()
```

## Multithreading
Supports parallel processing using the `thread` module.

```un
import thread

fn task1(i)
    writeln(`{i} : Running in parallel`)

fn task2()
    writeln("Running in parallel")

thread.foreach([1, 2, 3, 4], task1) # Runs on 4 threads
thread.run(10, task2) # Runs on 10 threads
```

## Exception Handling
Handle exceptions using `try`, `catch`, and `fin`.

```un
try
    a = 10 / 0
catch e
    writeln(`Error: {e}`)
fin
    write("fin")
```

## Using Statement
Manages resources automatically.

```un
using file = open(file_name)
```

## Enumerations
Define enums using `enum`.

```un
enum rank
    bronze, silver, gold, diamond
```

## Slicing
Extract a subset of a list.

```un
l = [1, 2, 3, 4, 5]
write(l[0:3]) # [1, 2, 3]
```

## Async Functions
Define asynchronous functions.

```un
async fn api(url)
    return https.get(url)
```

## Await
Waits for an asynchronous function to complete.

```un
data = await api(url)
```

## Delete (del)
Deletes a variable.

```un
a = 123
write(a)

del a

write(a) # error
```

## String Interpolation
Embed variables inside strings.

```un
name = "usejun"
age = 20
s = `I am {name}, my age is {age}`
```

## Type Hints
Supports optional type hints for variables and functions.

```un
a = 1
b: int = 1
c: str = 2
d: my_custom_class = my_custom_class()

fn multiply(a: int, b: int) -> int
    return a * b 
```

