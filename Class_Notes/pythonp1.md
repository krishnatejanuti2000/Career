# Python Interview Preparation — Theory Q&A

## PRIORITY 1 — MUST PREPARE FIRST

### Q1. What are the built-in data types in Python?

Python provides several built-in data types, including `int`, `float`, `str`, `bool`, `list`, `tuple`, `set`, `dict` and `NoneType`.

### Q2. What is the difference between a list, tuple, set and dictionary?

- **List:** An ordered and mutable collection that allows duplicate elements and supports indexing.
- **Tuple:** An ordered and immutable collection that allows duplicate elements and supports indexing.
- **Set:** An unordered collection of unique elements. It does not allow duplicates.
- **Dictionary:** A mutable collection that stores elements in key-value pairs. It preserves insertion order in Python 3.7 and later. It does not allow duplicate keys, but duplicate values are allowed.

### Q3. What are dictionaries and their commonly used methods?

A dictionary is a mutable collection that stores data in key-value pairs. It preserves insertion order and does not allow duplicate keys, but duplicate values are allowed.

Common dictionary methods:

- `get()` — Retrieves a value without raising an error if the key is missing.
- `update()` — Adds or updates key-value pairs.
- `pop()` — Removes a specified key and returns its value.
- `keys()` — Returns the dictionary's keys.
- `values()` — Returns the dictionary's values.
- `items()` — Returns key-value pairs.
- `setdefault()` — Returns the existing value or inserts a key with a default value if it is absent.

### Q4. What is the difference between mutable and immutable data types?

**Mutable:** Objects that can be modified after creation without creating a new object. Examples include lists, sets and dictionaries.

**Immutable:** Objects that cannot be modified after creation. Any modification creates a new object. Examples include integers, floats, strings, tuples and booleans.

### Q5. What is the difference between aliasing, shallow copy and deep copy?

- **Aliasing:** Two variables refer to the same object in memory. Modifying the object through one variable is visible through the other.
- **Shallow copy:** Creates a new outer object, but nested objects are shared between the original and copied objects.
- **Deep copy:** Creates a new object and recursively copies nested objects, so modifications to the copied structure generally do not affect the original structure.

### Q6. What is the difference between `==` and `is` in Python?

`==` is an equality operator that checks whether two objects have equal values.

`is` is an identity operator that checks whether two variables refer to the exact same object in memory.

### Q7. How does Python manage memory?

Python manages memory automatically. It allocates memory for objects when they are created and reclaims memory when objects are no longer needed.

Python objects are stored in a private heap managed by Python's memory manager. Python uses reference counting and garbage collection to manage memory.

### Q8. What are reference counting and garbage collection in Python?

**Reference counting** tracks the number of references pointing to an object. When an object's reference count becomes zero, the object can be reclaimed.

**Garbage collection** identifies unreachable reference cycles that reference counting alone cannot reclaim and helps free their memory.

Python uses both mechanisms for efficient memory management.

### Q9. What are functions, arguments and scope in Python?

A function is a reusable block of code designed to perform a specific task. Functions are defined using the `def` keyword.

**Parameters** are variables declared in a function definition, whereas **arguments** are the actual values passed during a function call.

Python supports different types of arguments:

- **Positional arguments:** Values are passed according to the position of the parameters.
- **Keyword arguments:** Values are passed using parameter names.
- **Default arguments:** Parameters are assigned predefined values that are used when an argument is not provided.

**Scope** defines where a variable can be accessed.

- Local variables are defined inside a function.
- Global variables are defined outside functions at the module level.

**Example:**

```python
def validate_device(model, capacity=3840):
    print(model, capacity)


# Positional arguments
validate_device("PM9A3", 3840)

# Keyword arguments
validate_device(model="PM9A3", capacity=3840)

# Default argument
validate_device("PM9A3")
```

### Q10. What are `*args` and `**kwargs` in Python?

`*args` allows a function to accept multiple positional arguments. Python collects them into a tuple.

`**kwargs` allows a function to accept multiple keyword arguments. Python collects them into a dictionary.

**Packing** means collecting multiple arguments into a single variable.

**Unpacking** means expanding a collection and passing its elements as individual arguments.

### Q11. What is the difference between `return`, `print()`, `break`, `continue` and `pass`?

- `return` — Sends a value back from a function and terminates its execution.
- `print()` — Displays information on the screen.
- `break` — Terminates the loop immediately.
- `continue` — Skips the current iteration and moves to the next iteration.
- `pass` — Performs no operation and acts as a placeholder.

### Q12. Explain lambda, map(), filter() and reduce() in Python.

- **lambda:** Creates a small anonymous function containing a single expression.
- **map():** Applies a function to every element in an iterable and returns a map iterator.
- **filter():** Selects elements from an iterable based on a condition and returns a filter iterator.
- **reduce():** Applies a function cumulatively to the elements of an iterable and produces a single result. It is available in the `functools` module.

### Q13. What are iterables, iterators and generators in Python?

**Iterable:** An object that can be traversed using a loop, such as a list, tuple or string.

**Iterator:** An object that produces elements one at a time using `next()`. The `iter()` function creates an iterator from an iterable.

**Generator:** A special type of iterator that produces values one at a time using the `yield` keyword.

Generators produce values lazily, making them useful for processing large datasets efficiently without storing the entire result in memory.

**Difference between `yield` and `return`:**

- `return` terminates a function and sends back a result.
- `yield` produces a value and suspends the function while preserving its execution state.

Every generator is an iterator, but not every iterator is a generator.

### Q14. How do you handle files and exceptions in Python?

**File handling:**

File handling allows us to read data from files and write data into files. Python provides the `open()` function with different modes:

| Mode | Purpose |
|---|---|
| `r` | Read |
| `w` | Write and overwrite existing content |
| `a` | Append content |
| `x` | Create a new file |
| `r+` | Read and write |

Common file operations:

- `read()` — Reads file content.
- `write()` — Writes content into a file.
- `close()` — Closes an open file.

The `with` statement automatically closes the file after processing.

**Example:**

```python
with open("validation.log", "r") as file:
    content = file.read()
    print(content)


with open("result.txt", "w") as file:
    file.write("Validation completed")
```

**Exception handling:**

Exception handling is used to handle runtime errors without abruptly terminating the program.

Python provides five important keywords:

- `try` — Contains code that might raise an exception.
- `except` — Handles the exception.
- `else` — Executes when no exception occurs in the `try` block.
- `finally` — Executes whether an exception occurs or not.
- `raise` — Explicitly raises an exception.

**Example:**

```python
def validate_capacity(capacity):

    if capacity <= 0:
        raise ValueError("Invalid capacity")
```

---

## PRIORITY 2 — IMPORTANT QUESTIONS

### Q15. Explain the less commonly used built-in functions in Python.

- `enumerate()` — Iterates over an iterable and provides both the index and value.
- `zip()` — Combines elements from multiple iterables position-wise and stops at the shortest iterable by default.
- `any()` — Returns `True` if at least one element evaluates to `True`.
- `all()` — Returns `True` if every element evaluates to `True`.
- `sorted()` — Returns a new sorted list without modifying the original iterable.
- `isinstance()` — Checks whether an object belongs to a specified type or class.
- `id()` — Returns an integer representing an object's identity during its lifetime.

### Q16. What are closures and decorators in Python?

**Closure:** A closure is a function that remembers and retains access to variables from its enclosing function's scope, even after the enclosing function has completed execution.

**Decorator:** A decorator is a function that takes another function as an argument, adds additional functionality to it and returns a function without modifying the original function's source code.

The `@decorator_name` syntax is used to apply a decorator to a function.

### Q17. What are list, set and dictionary comprehensions in Python?

Comprehensions provide a concise way to create collections from existing iterables.

- **List comprehension:** Creates a new list using an expression and an iterable.
- **Set comprehension:** Creates a new set containing unique elements.
- **Dictionary comprehension:** Creates a new dictionary using key-value expressions.

We can also include conditions in comprehensions to filter elements while creating collections.

### Q18. Explain advanced memory and Python language concepts.

**1. What is GIL in Python?**

GIL stands for Global Interpreter Lock. In traditional GIL-enabled CPython builds, it allows only one thread at a time to execute Python bytecode within a process. Multithreading is useful for I/O-bound operations, while multiprocessing can help with CPU-bound operations.

**2. What is a namespace in Python?**

A namespace is a mapping between names and objects. It helps Python identify and access variables, functions and other objects without naming conflicts.

**3. What is the difference between `del` and garbage collection?**

`del` removes a reference or deletes a variable name. It does not necessarily destroy the object if other references still exist.

Garbage collection identifies and reclaims eligible unreachable objects, including reference cycles.

---

# REGEX INTERVIEW PREPARATION — THEORY Q&A

## PRIORITY 1 — MUST KNOW

### Q1. What is a Regular Expression (Regex)? Why do we use regular expressions in Python? Explain raw strings and regex patterns.

**Answer:**

A Regular Expression (Regex) is a sequence of characters that defines a search pattern. We use regular expressions in Python to search, match, extract, validate and replace patterns in strings.

Python provides the `re` module to work with regular expressions.

**Raw strings:**

A raw string is created using the `r` prefix before a string. It prevents Python from interpreting backslashes as escape sequences, making it easier to write regex patterns.

**Regex pattern:**

A regex pattern is a sequence of characters and special symbols that defines the pattern we want to search or match.

**Example:**

```python
import re

pattern = r"\d{10}"

mobile = "9876543210"

result = re.fullmatch(pattern, mobile)

if result:
    print("Valid mobile number")
else:
    print("Invalid mobile number")
```

Here:
- `r"\d{10}"` is the regex pattern.
- `\d` matches a digit.
- `{10}` specifies exactly ten digits.
- `re.fullmatch()` checks whether the entire string matches the pattern.

**Common uses of Regex:**
- Mobile number validation.
- Email validation.
- MAC address and IPv4 address validation.
- Extracting firmware versions and device information.
- Searching and replacing patterns in log files.

### Q2. What is the difference between `re.match()`, `re.search()` and `re.fullmatch()`?

**Answer:**

Python's `re` module provides three methods to check patterns in strings.

**1. `re.match()`**

`re.match()` checks for a pattern only at the beginning of a string.

**2. `re.search()`**

`re.search()` searches for a pattern anywhere in the string and returns the first match.

**3. `re.fullmatch()`**

`re.fullmatch()` checks whether the entire string matches the given pattern.

**Example:**

```python
import re

text = "NVMe SSD 123"

print(re.match(r"NVMe", text))
print(re.search(r"SSD", text))
print(re.fullmatch(r"NVMe", text))
```

**Output:**
- `re.match()` — Match found.
- `re.search()` — Match found.
- `re.fullmatch()` — No match.

**Key difference:**

| Method | Checks |
|---|---|
| `re.match()` | Beginning of the string |
| `re.search()` | Anywhere in the string |
| `re.fullmatch()` | Entire string |

### Q3. What is the difference between `re.findall()` and `re.finditer()`?

**Answer:**

Python's `re` module provides `findall()` and `finditer()` to find all occurrences of a pattern in a string.

**1. `re.findall()`**

`re.findall()` finds all non-overlapping matches of a pattern and returns them as a list.

**2. `re.finditer()`**

`re.finditer()` finds all non-overlapping matches and returns an iterator containing match objects. We can use these match objects to retrieve the matched value and its position in the string.

**Example:**

```python
import re

text = "NVMe123 SAS456 SATA789"

result1 = re.findall(r"\d+", text)
print(result1)

result2 = re.finditer(r"\d+", text)

for match in result2:
    print(match.group(), match.start(), match.end())
```

**Output:**

```text
['123', '456', '789']
123 4 7
456 11 14
789 19 22
```

**Key difference:**

| Method | Return type | Purpose |
|---|---|---|
| `re.findall()` | List | Returns all matched results |
| `re.finditer()` | Iterator of match objects | Returns matches with access to positions and other match details |

### Q4. Explain regex character classes, quantifiers, groups, anchors and lookaheads with examples.

**Answer:**

These are important components of regular expressions used to define and validate search patterns.

**1. Character classes**

Character classes specify which characters are allowed in a particular position.

| Pattern | Meaning |
|---|---|
| `[A-Z]` | Uppercase letters |
| `[a-z]` | Lowercase letters |
| `[0-9]` | Digits |
| `\d` | Any digit |
| `\w` | Word characters |
| `\s` | Whitespace |
| `[^0-9]` | Any character except digits |

Example:

```python
import re

pattern = r"[A-Z]\d"

print(re.findall(pattern, "A1 B2 c3"))
```

Output:

```text
['A1', 'B2']
```

**2. Quantifiers**

Quantifiers specify how many times a character or pattern can occur.

| Quantifier | Meaning |
|---|---|
| `*` | Zero or more |
| `+` | One or more |
| `?` | Zero or one |
| `{n}` | Exactly n times |
| `{n,}` | At least n times |
| `{n,m}` | Between n and m times |

Example:

```python
pattern = r"\d{10}"
```

This matches exactly ten digits.

**3. Groups**

Groups are created using parentheses `()` to group patterns together, capture matched values or apply quantifiers to a group.

Example:

```python
pattern = r"(NVMe|SAS|SATA)"
```

This matches NVMe, SAS or SATA.

**4. Anchors**

Anchors specify positions in a string.

| Anchor | Meaning |
|---|---|
| `^` | Beginning of the string |
| `$` | End of the string |

Example:

```python
pattern = r"^NVMe$"
```

This matches only the complete string `NVMe`.

**5. Lookaheads**

Lookaheads check whether a particular pattern exists or does not exist ahead, without consuming those characters as part of the match.

Two common types:

- `(?=...)` — Positive lookahead: Checks whether a pattern exists ahead.
- `(?!...)` — Negative lookahead: Checks whether a pattern does not exist ahead.

Example:

```python
pattern = r"^(?=.*[A-Z])(?=.*\d).+$"
```

This checks that a string contains at least one uppercase letter and at least one digit.

**Interview-ready conclusion:**

Character classes define allowed characters, quantifiers specify repetition, groups combine or capture patterns, anchors specify string positions, and lookaheads check conditions without consuming characters in the match.

### Q5. How do you use regular expressions for input validation? Explain the basic principles of mobile-number, email, MAC-address and IPv4-address validation.

**Answer:**

Regular expressions are used to validate input by defining patterns that specify the expected format of the input.

In Python, we use the `re` module and commonly use `re.fullmatch()` to verify whether the entire input matches the required pattern.

**1. Indian Mobile Number Validation**

An Indian mobile number should contain 10 digits and start with a digit from 6 to 9. The following pattern accepts either no country code, an optional `91` prefix or an optional `+91` prefix.

```python
pattern = r"^(91|\+91)?[6-9]\d{9}$"
```

**2. Email Validation**

An email address generally contains a username, an `@` symbol, a domain name and an extension.

The following is a restricted validation pattern that accepts Gmail and Yahoo domains with `.com`, `.in` or `.org` extensions. It is not a general-purpose email validator.

```python
pattern = r"^(?!.*\.\.)(?!.*\+\+)[A-Za-z0-9]([A-Za-z0-9.+_-]*[A-Za-z0-9])?@(gmail|yahoo)\.(com|in|org)$"
```

**3. MAC Address Validation**

A colon-separated MAC address contains six groups of hexadecimal characters, with two characters in each group.

```python
pattern = r"^([A-Fa-f0-9]{2}):([A-Fa-f0-9]{2}):([A-Fa-f0-9]{2}):([A-Fa-f0-9]{2}):([A-Fa-f0-9]{2}):([A-Fa-f0-9]{2})$"
```

**4. IPv4 Address Validation**

An IPv4 address contains four decimal octets separated by dots. Each octet must have a value between 0 and 255.

```python
pattern = r"^(25[0-5]|2[0-4]\d|1\d{2}|[1-9]\d|\d)\.(25[0-5]|2[0-4]\d|1\d{2}|[1-9]\d|\d)\.(25[0-5]|2[0-4]\d|1\d{2}|[1-9]\d|\d)\.(25[0-5]|2[0-4]\d|1\d{2}|[1-9]\d|\d)$"
```

**5. Password Validation**

The password must:

- Contain at least 8 characters.
- Contain at least one uppercase letter.
- Contain at least one lowercase letter.
- Contain at least one digit.
- Contain at least one special character.
- Not contain spaces or other whitespace.

```python
pattern = r"^(?=.*[A-Z])(?=.*[a-z])(?=.*\d)(?=.*[!@#$%^&*()_+=-])(?!.*\s).{8,}$"
```

**Example using `re.fullmatch()`:**

```python
import re

mobile = "9876543210"

pattern = r"^(91|\+91)?[6-9]\d{9}$"

if re.fullmatch(pattern, mobile):
    print("Valid mobile number")
else:
    print("Invalid mobile number")
```

**Interview-ready conclusion:**

We use regular expressions to validate whether input follows a predefined format. We use character classes, quantifiers, groups and anchors to define validation rules. In Python, `re.fullmatch()` is useful when we need to validate the entire input.

Regex validation checks the input format; it does not guarantee that an email or phone number actually exists.

---

## PRIORITY 2 — IMPORTANT QUESTIONS

### Q6. Explain `re.sub()` and `re.split()`. How do you extract and replace patterns in text?

**Answer:**

Python's `re` module provides `re.sub()` and `re.split()` for replacing and splitting strings based on regular expression patterns.

**1. `re.sub()`**

`re.sub()` is used to search for a pattern in a string and replace all matching occurrences with a specified replacement.

**Syntax:**

```python
re.sub(pattern, replacement, string)
```

**Example:**

```python
import re

text = "NVMe123 SAS456 SATA789"

result = re.sub(r"\d+", "", text)

print(result)
```

**Output:**

```text
NVMe SAS SATA
```

Here, `\d+` matches one or more digits, and `re.sub()` replaces them with an empty string.

**2. `re.split()`**

`re.split()` is used to split a string into multiple parts based on a regular expression pattern.

**Syntax:**

```python
re.split(pattern, string)
```

**Example:**

```python
import re

text = "NVMe,SAS;SATA SSD"

result = re.split(r"[,;\s]+", text)

print(result)
```

**Output:**

```text
['NVMe', 'SAS', 'SATA', 'SSD']
```

Here, the string is split wherever a comma, semicolon or whitespace occurs.

**3. Extracting patterns**

We can use `re.findall()` to extract all matching patterns from a string.

```python
import re

text = "Drive1 FW:1.2.3 Drive2 FW:2.3.4"

result = re.findall(r"\d+\.\d+\.\d+", text)

print(result)
```

**Output:**

```text
['1.2.3', '2.3.4']
```

**Key difference:**

| Method | Purpose |
|---|---|
| `re.sub()` | Replaces matching patterns |
| `re.split()` | Splits a string based on a pattern |
| `re.findall()` | Extracts all matching patterns |

### Q7. What is the difference between greedy and non-greedy matching in regular expressions?

**Answer:**

Greedy and non-greedy matching determine how much text a quantifier attempts to match.

**1. Greedy matching**

Greedy matching tries to match as much text as possible while still allowing the overall pattern to match.

By default, quantifiers such as `*`, `+` and `?` are greedy.

**2. Non-greedy matching**

Non-greedy matching tries to match as little text as possible while still allowing the overall pattern to match.

We make a quantifier non-greedy by adding `?` after it, such as `*?`, `+?` or `??`.

**Example:**

```python
import re

text = "<device>NVMe</device><device>SAS</device>"

greedy = re.findall(r"<device>.*</device>", text)
non_greedy = re.findall(r"<device>.*?</device>", text)

print(greedy)
print(non_greedy)
```

**Output:**

```text
['<device>NVMe</device><device>SAS</device>']

['<device>NVMe</device>', '<device>SAS</device>']
```

**Key difference:**

| Greedy | Non-greedy |
|---|---|
| Matches as much as possible | Matches as little as possible |
| Default quantifier behaviour | Uses `?` after the quantifier |
| `.*` | `.*?` |

**Interview-ready conclusion:**

Greedy matching tries to match the maximum possible text, whereas non-greedy matching tries to match the minimum possible text while satisfying the pattern. We use `?` after a quantifier to make it non-greedy.

### Q8. What are the limitations of regex-based validation? How do you choose suitable validation rules for different inputs?

**Answer:**

Regular expressions are useful for validating input formats, but they have certain limitations.

**Limitations of Regex:**

1. Regex can validate the format of an input, but it cannot always verify whether the input actually exists or is valid in the real world.
2. Complex validation rules can make regex patterns difficult to read and maintain.
3. Regex is not suitable for validating every type of structured data, such as deeply nested formats.
4. Some validations require additional checks beyond pattern matching.

**Choosing suitable validation rules:**

We should select validation rules based on the expected input format and requirements.

For example:

- **Mobile number:** Check the country code, starting digits and required length.
- **Email:** Check the username, `@` symbol, domain and extension.
- **MAC address:** Check six groups of two hexadecimal characters.
- **IPv4 address:** Check four octets, with each value between 0 and 255.

We can use `re.fullmatch()` when the entire input must satisfy the specified pattern.

**Interview-ready conclusion:**

Regex-based validation is useful for checking input formats, but it cannot guarantee real-world validity. Complex validation may require additional checks beyond regex. We should choose patterns based on the input requirements and combine regex with Python validation logic whenever necessary.

---

# PYTHON OOP + PYTEST — INTERVIEW QUESTIONS AND ANSWERS

# PRIORITY 1 — MUST KNOW

# PART A — PYTHON OOP

## Q1. What is Object-Oriented Programming? Why do we use OOP in Python test automation and storage validation?

**Answer:**

Object-Oriented Programming (OOP) is a programming paradigm based on classes and objects. It organizes data and the methods that operate on that data into reusable units called objects.

Python supports four main OOP principles: Encapsulation, Inheritance, Polymorphism and Abstraction.

In storage validation and test automation, we use OOP to organize device-related functionality, reuse common code, reduce duplication and make automation frameworks easier to maintain.

For example, we can create separate classes for NVMe, SAS and SATA drives, with common functionality in a parent class and device-specific implementations in child classes.

**Example:**

```python
class StorageDevice:

    def __init__(self, model, capacity):
        self.model = model
        self.capacity = capacity

    def display_info(self):
        print(f"Model: {self.model}")
        print(f"Capacity: {self.capacity} GB")


class NVMeDrive(StorageDevice):

    def check_status(self):
        print("Checking NVMe drive status")


drive = NVMeDrive("Samsung-PM9A3", 3840)

drive.display_info()
drive.check_status()
```

**Why we use OOP:**
- Code reusability.
- Better code organization.
- Reduced code duplication.
- Easier maintenance.
- Better representation of different storage devices and their behaviours.

---

## Q2. What is a class and what is an object? Explain with an NVMe drive example.

**Answer:**

A class is a blueprint or template used to create objects. It defines the attributes and methods that its objects can have.

An object is an instance of a class. It represents an actual entity and has its own data and access to the class's methods.

For example, `NVMeDrive` can be a class, while individual NVMe drives such as Samsung PM9A3 and Samsung PM9A5 can be objects.

**Example:**

```python
class NVMeDrive:

    def __init__(self, model, capacity):
        self.model = model
        self.capacity = capacity

    def display_info(self):
        print(self.model, self.capacity)


drive1 = NVMeDrive("PM9A3", 3840)
drive2 = NVMeDrive("PM9A5", 1920)

drive1.display_info()
drive2.display_info()
```

**Key difference:** A class defines the structure and behaviour; objects are individual instances created from that class.

---

## Q3. What is `self` in Python?

**Answer:**

`self` is a reference to the current object of a class. It is used inside instance methods to access the instance variables and other instance methods of that object.

Python automatically passes the current object as the first argument when an instance method is called.

`self` is a conventional parameter name, not a Python keyword.

**Example:**

```python
class NVMeDrive:

    def __init__(self, model):
        self.model = model

    def display_model(self):
        print(self.model)


drive1 = NVMeDrive("PM9A3")
drive1.display_model()
```

When we call:

```python
drive1.display_model()
```

Python internally treats it as:

```python
NVMeDrive.display_model(drive1)
```

Here, `self` refers to `drive1`.

---

## Q4. What is the purpose of the `__init__()` method?

**Answer:**

`__init__()` is a special method in Python that initializes an object's attributes when an object is created.

It is automatically called after the object has been created.

We use it to initialize instance variables with the values supplied during object creation.

**Example:**

```python
class NVMeDrive:

    def __init__(self, model, capacity):
        self.model = model
        self.capacity = capacity


drive = NVMeDrive("PM9A3", 3840)

print(drive.model)
print(drive.capacity)
```

Here, `__init__()` initializes the model and capacity of the NVMe drive.

**Important:** `__init__()` is technically an initializer, not the method responsible for creating the object. Object creation is handled by `__new__()`.

---

## Q5. What is the difference between instance variables and class variables?

**Answer:**

Instance variables belong to individual objects. Each object can have its own separate values.

Class variables belong to the class itself and are shared by its instances when accessed without an instance-level override.

**Example:**

```python
class StorageDevice:

    interface = "PCIe"

    def __init__(self, model):
        self.model = model


drive1 = StorageDevice("PM9A3")
drive2 = StorageDevice("PM9A5")

print(drive1.model)
print(drive2.model)

print(StorageDevice.interface)
```

Here:
- `model` is an instance variable because each object has its own model.
- `interface` is a class variable shared through the class.

**Important distinction:** Assigning a new value through an object, such as `drive1.interface = "SATA"`, creates an instance attribute that shadows the class variable. Assigning through `StorageDevice.interface` changes the class variable.

---

## Q6. What is the difference between instance methods, class methods and static methods?

**Answer:**

Python supports three commonly used method types.

**1. Instance method**

An instance method operates on an individual object. It takes `self` as its first parameter and can access instance variables.

**2. Class method**

A class method operates on class-level data. It uses the `@classmethod` decorator and takes `cls` as its first parameter.

**3. Static method**

A static method does not automatically receive `self` or `cls`. It uses the `@staticmethod` decorator and is suitable for utility operations related to the class.

**Example:**

```python
class StorageDevice:

    device_count = 0

    def __init__(self, model):
        self.model = model
        StorageDevice.device_count += 1

    # Instance method
    def display_model(self):
        print(self.model)

    # Class method
    @classmethod
    def get_device_count(cls):
        return cls.device_count

    # Static method
    @staticmethod
    def validate_capacity(capacity):
        return type(capacity) is int and capacity > 0


drive = StorageDevice("PM9A3")

drive.display_model()

print(StorageDevice.get_device_count())
print(StorageDevice.validate_capacity(1024))
```

---

## Q7. What are the four pillars of Object-Oriented Programming? Explain each briefly with examples.

**Answer:**

The four pillars of OOP are Encapsulation, Inheritance, Polymorphism and Abstraction.

**1. Encapsulation**

Encapsulation combines data and the methods that operate on that data into a single unit called a class. It also provides controlled access to internal data.

Example: Validating an NVMe drive's capacity before allowing it to be updated.

**2. Inheritance**

Inheritance allows one class to acquire the attributes and methods of another class. It promotes code reusability.

Example: `NVMeDrive` inheriting common attributes and methods from `StorageDevice`.

**3. Polymorphism**

Polymorphism allows the same method or interface to exhibit different behaviours depending on the object.

Example: NVMe and SAS drives implementing their own `check_status()` methods.

**4. Abstraction**

Abstraction hides implementation details and exposes only the essential functionality to the user.

Example: A storage validation framework calls `initialize()` without needing to know the internal initialization procedure of every drive.

---

## Q8. What is encapsulation? Why is it important in Python?

**Answer:**

Encapsulation is an OOP principle that combines data and the methods that operate on that data into a single unit called a class. It also provides controlled access to internal data through getter and setter methods, allowing validation before modification.

Encapsulation is important because it helps protect internal data from unintended modifications and allows us to apply validation before updating values.

For example, while managing an NVMe drive, we should prevent invalid capacity values from being assigned.

**Practical example:**

```python
class NVMeDrive:

    def __init__(self, model, capacity):
        self.__model = model
        self.capacity = capacity

    @property
    def model(self):
        return self.__model

    @property
    def capacity(self):
        return self.__capacity

    @capacity.setter
    def capacity(self, value):
        if type(value) is int and value > 0:
            self.__capacity = value
        else:
            raise ValueError("Invalid capacity")


drive = NVMeDrive("PM9A3", 512)

print(drive.model)
print(drive.capacity)

drive.capacity = 1024
print(drive.capacity)
```

This demonstrates:
- Private model attribute using `__model`.
- Read-only model property.
- Capacity getter and setter.
- Validation of capacity before modification.
- `ValueError` for invalid capacity.

---

## Q9. How do you implement encapsulation in Python? Explain public, protected and private attributes, getters, setters and the `@property` decorator with a storage-device example.

**Answer:**

In Python, encapsulation can be implemented using attributes, getter and setter methods, and the `@property` decorator.

Python provides three commonly discussed attribute-access conventions:

- **Public:** Accessible from inside and outside the class. Example: `model`.
- **Protected:** A single leading underscore indicates that an attribute is intended for internal or subclass use. Example: `_capacity`.
- **Private:** A double leading underscore triggers name mangling. Example: `__firmware`.

Python does not enforce strict private access in the same way as some other languages.

A getter is used to retrieve an attribute's value, while a setter is used to update it. The `@property` decorator allows us to access getter and setter methods using attribute syntax.

**Example:**

```python
class NVMeDrive:

    def __init__(self, capacity):
        self.capacity = capacity

    @property
    def capacity(self):
        return self.__capacity

    @capacity.setter
    def capacity(self, value):
        if type(value) is int and value > 0:
            self.__capacity = value
        else:
            raise ValueError("Invalid capacity")


drive = NVMeDrive(512)

print(drive.capacity)

drive.capacity = 1024

print(drive.capacity)
```

Here, the setter validates the capacity before updating the internal attribute.

---

## Q10. What is inheritance? Why is it useful in a storage validation framework?

**Answer:**

Inheritance is an OOP principle that allows one class to acquire the attributes and methods of another class. The class being inherited from is called the parent or base class, while the class that inherits is called the child or derived class.

Inheritance promotes code reusability and reduces duplication.

In a storage validation framework, we can define common functionality in a parent class and reuse it in different device-specific child classes.

For example, an `NVMeDrive` and a `SASDrive` can inherit common attributes such as model and capacity from `StorageDevice`.

**Example:**

```python
class StorageDevice:

    def __init__(self, model, capacity):
        self.model = model
        self.capacity = capacity

    def display_info(self):
        print(self.model, self.capacity)


class NVMeDrive(StorageDevice):

    def check_status(self):
        print("Checking NVMe drive")


class SASDrive(StorageDevice):

    def check_status(self):
        print("Checking SAS drive")


nvme = NVMeDrive("PM9A3", 3840)
sas = SASDrive("SAS-SSD", 1920)

nvme.display_info()
nvme.check_status()

sas.display_info()
sas.check_status()
```

---

## Q11. What is method overriding? Explain using `StorageDevice`, `NVMeDrive` and `SASDrive`.

**Answer:**

Method overriding occurs when a child class provides its own implementation of a method that is already defined in its parent class, using the same method name.

It allows child classes to provide specialized behaviour while retaining the common structure of the parent class.

**Example:**

```python
class StorageDevice:

    def check_status(self):
        print("Checking storage device")


class NVMeDrive(StorageDevice):

    def check_status(self):
        print("Checking NVMe drive")


class SASDrive(StorageDevice):

    def check_status(self):
        print("Checking SAS drive")


nvme = NVMeDrive()
sas = SASDrive()

nvme.check_status()
sas.check_status()
```

**Output:**

```text
Checking NVMe drive
Checking SAS drive
```

Here, both child classes override the parent's `check_status()` method with their own implementations.

---

## Q12. What is `super()` in Python? Why and when do we use it?

**Answer:**

`super()` is a built-in Python function that returns a proxy to access methods from the next class in the Method Resolution Order (MRO).

It is commonly used in inheritance to call a parent-class implementation, initialize parent attributes and reuse existing functionality.

**Example:**

```python
class StorageDevice:

    def __init__(self, model, capacity):
        self.model = model
        self.capacity = capacity


class NVMeDrive(StorageDevice):

    def __init__(self, model, capacity, generation):
        super().__init__(model, capacity)
        self.generation = generation


drive = NVMeDrive("PM9A3", 3840, "Gen4")

print(drive.model)
print(drive.capacity)
print(drive.generation)
```

Here, `super().__init__()` calls the next applicable constructor in the MRO, allowing the child class to reuse the parent's initialization logic.

---

## Q13. What is polymorphism? Explain runtime polymorphism with a practical Python example.

**Answer:**

Polymorphism means many forms. In Python OOP, it allows the same method name or interface to exhibit different behaviours depending on the object that uses it.

Python supports runtime polymorphism through dynamic method dispatch. When a method is called, Python resolves the implementation based on the actual object's type.

**Example:**

```python
class NVMeDrive:

    def check_status(self):
        print("NVMe drive is healthy")


class SASDrive:

    def check_status(self):
        print("SAS drive is healthy")


devices = [NVMeDrive(), SASDrive()]

for device in devices:
    device.check_status()
```

Here, we use the same method call `device.check_status()`, but the executed implementation depends on whether the object is an NVMe drive or a SAS drive.

This is runtime polymorphism.

---

## Q14. What is duck typing? How can it help when validating different storage devices?

**Answer:**

Duck typing is a concept in Python in which an object's suitability is determined by the methods and behaviours it supports rather than its actual class or inheritance hierarchy.

In simple terms, Python focuses on what an object can do rather than which class it belongs to.

For example, if different storage-device classes implement the same `check_status()` method, a common validation function can work with all of them without requiring inheritance.

**Example:**

```python
class NVMeDrive:

    def check_status(self):
        print("NVMe drive is healthy")


class SASDrive:

    def check_status(self):
        print("SAS drive is healthy")


def validate_device(device):
    device.check_status()


validate_device(NVMeDrive())
validate_device(SASDrive())
```

The same function works with both objects because both provide the required method.

This is useful in storage automation when different device types need to follow a common validation workflow.

---

## Q15. What is abstraction? Explain using an enterprise storage-device example.

**Answer:**

Abstraction is an OOP principle that hides implementation details and exposes only the essential features or operations to the user.

It focuses on what an object can do rather than how the operation is internally performed.

For example, an enterprise storage validation framework may call `initialize()` on an NVMe drive. The framework does not need to know every internal initialization step, such as controller setup and queue configuration.

The drive implementation handles those details internally.

Abstraction helps reduce complexity and provides a simple common interface for interacting with different storage devices.

---

## Q16. What is an abstract class and an abstract method in Python? How do `ABC` and `@abstractmethod` help enforce a common interface?

**Answer:**

An abstract class is a class designed to act as a blueprint for other classes. It can define abstract methods that concrete child classes are expected to implement.

In Python, we use the `abc` module to create abstract classes.

- `ABC` is used as a base class for defining an abstract base class.
- `@abstractmethod` marks a method as abstract.

A class that still has unimplemented abstract methods cannot be instantiated.

**Example:**

```python
from abc import ABC, abstractmethod


class StorageDevice(ABC):

    @abstractmethod
    def initialize(self):
        pass


class NVMeDrive(StorageDevice):

    def initialize(self):
        print("Initializing NVMe drive")


drive = NVMeDrive()
drive.initialize()
```

Here, `NVMeDrive` implements the required abstract method, so its object can be created.

If the child class does not implement `initialize()`, attempting to instantiate it raises `TypeError`.

---

## Q17. What is the difference between encapsulation and abstraction?

**Answer:**

Encapsulation and abstraction are both OOP principles, but they serve different purposes.

**Encapsulation** combines data and the methods that operate on that data into a class and provides controlled access to the internal data.

**Abstraction** hides implementation details and exposes only the essential functionality to the user.

For example:

- Encapsulation: Validating an NVMe drive's capacity before allowing it to be modified.
- Abstraction: Providing a common `initialize()` operation without exposing the internal initialization steps.

**In simple terms:**
- Encapsulation focuses on organizing data and controlling access.
- Abstraction focuses on hiding complexity and exposing essential functionality.

---

## Q18. What is composition in Python? Explain using a `StorageSystem` containing a `RAIDManager` or `HealthMonitor`.

**Answer:**

Composition is an OOP concept in which one class contains an object of another class as one of its attributes.

It represents a HAS-A relationship.

For example, a `StorageSystem` can contain a `RAIDManager` object and use it to perform RAID operations.

**Example:**

```python
class RAIDManager:

    def create_raid(self):
        print("Creating RAID configuration")


class StorageSystem:

    def __init__(self):
        self.raid_manager = RAIDManager()

    def configure_storage(self):
        self.raid_manager.create_raid()


system = StorageSystem()
system.configure_storage()
```

Here, `StorageSystem` contains a `RAIDManager` object and uses its functionality.

This allows us to separate responsibilities into independent classes and combine them where needed.

---

## Q19. What is the difference between inheritance and composition? When would you use each in a storage validation framework?

**Answer:**

Inheritance represents an IS-A relationship, where one class inherits attributes and methods from another class.

Composition represents a HAS-A relationship, where one class contains an object of another class and uses its functionality.

**Example of inheritance:**

`NVMeDrive` IS-A `StorageDevice`.

An NVMe drive is a specialized type of storage device, so inheritance is appropriate.

**Example of composition:**

`StorageSystem` HAS-A `RAIDManager`.

A storage system uses a RAID manager to perform RAID operations, so composition is appropriate.

**When to use them:**

- Use inheritance when there is a genuine IS-A relationship and a child class is a specialized version of its parent.
- Use composition when a class needs to use the functionality of another independent component.

Composition can make a design more flexible because contained components can be replaced without changing the inheritance hierarchy.

---

# PART B — PYTEST INTERVIEW QUESTIONS

## Q1. What is pytest? Why would you use it for storage-device validation?

**Answer:**

Pytest is a Python testing framework used to write, organize and execute automated test cases.

It provides features such as simple assertions, fixtures, parameterization, test discovery and reporting.

In storage validation, we can use pytest to automate test cases related to drive identification, firmware validation, health checks, capacity verification and error handling.

For example, we can write pytest test cases to verify that an NVMe drive reports the expected model and capacity.

---

## Q2. How does pytest identify test files and test functions?

**Answer:**

By default, pytest discovers test files using naming patterns such as:

- `test_*.py`
- `*_test.py`

Inside those files, test functions should start with `test_`.

Test methods inside a test class should also start with `test_`, and the test class name should normally start with `Test`.

**Example:**

```python
# File: test_nvme.py

def test_drive_capacity():
    assert 1024 == 1024


class TestStorageDevice:

    def test_drive_model(self):
        assert "PM9A3" == "PM9A3"
```

Pytest automatically discovers and executes these tests when run from the appropriate project directory.

---

## Q3. What is an assertion in pytest? How do you validate expected and actual results?

**Answer:**

An assertion is used to verify whether an actual result matches the expected condition.

In pytest, we use Python's `assert` statement. If the condition is true, the test passes. If the condition is false, the test fails and pytest reports the failure.

**Example:**

```python
def test_drive_capacity():

    actual_capacity = 3840
    expected_capacity = 3840

    assert actual_capacity == expected_capacity
```

Here, pytest checks whether the actual capacity matches the expected capacity.

Assertions are commonly used to validate device information, firmware versions, health status and other expected results.

---

## Q4. What is a pytest fixture? Why do we use fixtures?

**Answer:**

A pytest fixture is a function used to provide the resources or setup required by test cases.

We use fixtures to initialize test data, create objects, prepare test environments and perform cleanup operations.

Fixtures improve reusability and reduce repeated setup code.

Fixtures are created using the `@pytest.fixture` decorator.

**Example:**

```python
import pytest


@pytest.fixture
def drive():
    return {"model": "PM9A3", "capacity": 3840}


def test_drive_model(drive):
    assert drive["model"] == "PM9A3"


def test_drive_capacity(drive):
    assert drive["capacity"] == 3840
```

Both test functions use the same fixture for their setup data.

---

## Q5. How would you create and use a pytest fixture to initialize an NVMe drive object?

**Answer:**

We can create a fixture using `@pytest.fixture` that initializes an NVMe drive object and returns it to the test functions.

The test functions can then use that object to validate its attributes and methods.

**Example:**

```python
import pytest


class NVMeDrive:

    def __init__(self, model, capacity):
        self.model = model
        self.capacity = capacity


@pytest.fixture
def nvme_drive():
    return NVMeDrive("PM9A3", 3840)


def test_model(nvme_drive):
    assert nvme_drive.model == "PM9A3"


def test_capacity(nvme_drive):
    assert nvme_drive.capacity == 3840
```

Here, the fixture creates and provides the NVMe drive object to both test functions.

---

## Q6. What are the different fixture scopes in pytest?

**Answer:**

Pytest provides five commonly used fixture scopes. They determine how long a fixture instance is reused.

1. **Function:** The fixture is created separately for each test function. This is the default scope.
2. **Class:** The fixture is shared among test methods within the same test class.
3. **Module:** The fixture is shared across tests in the same Python module.
4. **Package:** The fixture is shared within the relevant package scope.
5. **Session:** The fixture is created once for the entire pytest test session.

We specify a fixture scope using the `scope` parameter.

**Example:**

```python
import pytest


@pytest.fixture(scope="module")
def storage_setup():
    print("Preparing storage environment")
    return "Storage ready"


def test_drive_one(storage_setup):
    assert storage_setup == "Storage ready"


def test_drive_two(storage_setup):
    assert storage_setup == "Storage ready"
```

Here, the module-scoped fixture is shared by both test functions in that module.

---

## Q7. How do setup and teardown work in pytest? Explain using `yield` in a fixture.

**Answer:**

Setup is the process of preparing the resources required for a test, while teardown is the process of releasing or cleaning up those resources after the test.

In pytest, we commonly implement setup and teardown using fixtures with `yield`.

The statements before `yield` perform setup. Statements after `yield` perform teardown.

**Example:**

```python
import pytest


@pytest.fixture
def storage_setup():

    print("Setting up storage environment")

    yield

    print("Cleaning up storage environment")


def test_storage():
    print("Running storage validation")
```

The setup executes before the test, and the teardown executes after the test.

This is useful when preparing and cleaning up test resources such as test configurations, temporary files or hardware access sessions.

---

## Q8. What is parameterization in pytest? How would you test NVMe, SAS and SATA devices using `@pytest.mark.parametrize`?

**Answer:**

Parameterization in pytest allows us to execute the same test function with multiple input values.

We use the `@pytest.mark.parametrize` decorator to provide different sets of parameters.

It reduces code duplication and allows us to test multiple device configurations using a common test.

**Example:**

```python
import pytest


@pytest.mark.parametrize(
    "device, expected",
    [
        ("NVMe", "NVMe"),
        ("SAS", "SAS"),
        ("SATA", "SATA")
    ]
)
def test_device_type(device, expected):

    assert device == expected
```

Here, the same test function executes separately for NVMe, SAS and SATA inputs.

---

## Q9. How do you test exceptions in pytest using `pytest.raises()`?

**Answer:**

In pytest, we use `pytest.raises()` to verify whether a particular operation raises the expected exception.

It is useful when validating error handling for invalid inputs or failure conditions.

**Example:**

```python
import pytest


def validate_capacity(capacity):

    if type(capacity) is not int or capacity <= 0:
        raise ValueError("Invalid capacity")


def test_invalid_capacity():

    with pytest.raises(ValueError):
        validate_capacity(-100)
```

Here, the test passes when `validate_capacity(-100)` raises `ValueError`.

If the expected exception is not raised, pytest marks the test as failed.

---

## Q10. How do you integrate Python classes and objects into pytest test automation?

**Answer:**

We can create Python classes to represent storage devices and their operations, then use pytest test functions to validate their behaviour.

Fixtures can create and provide these objects to test functions, while assertions verify the expected results.

This helps separate application or device logic from test logic.

For example, an `NVMeDrive` class can provide methods to identify a drive and check its health, while pytest test functions verify those methods' results.

---

## Q11. How do you ensure test cases execute independently without sharing unwanted object or device state?

**Answer:**

We can use function-scoped fixtures to create fresh test objects for each test function.

This prevents unintended sharing of mutable object state between test cases.

We should also restore modified device configurations, clean up temporary resources and avoid relying on the execution order of tests.

For hardware-dependent tests, we should carefully manage device state so that one test does not leave the device in a condition that affects another test.

A function-scoped fixture is a common way to provide a fresh object to each test.

---

## Q12. How would you capture and validate application or storage-device logs using pytest?

**Answer:**

Pytest provides fixtures such as `caplog` and `capsys` to capture output during test execution.

- `caplog` is used to capture Python logging records.
- `capsys` captures standard output and standard error.

We can use these fixtures to verify whether expected messages or errors were generated during a storage validation test.

**Example using `caplog`:**

```python
import logging


def check_drive():
    logging.warning("NVMe drive health warning")


def test_drive_log(caplog):

    caplog.set_level(logging.WARNING)

    check_drive()

    assert "NVMe drive health warning" in caplog.text
```

For logs written to actual files, we can read the log file and verify the expected messages using Python file-handling operations.

---

# PRIORITY 2 — IMPORTANT

# PART A — PYTHON OOP

## Q1. What is the difference between `__new__()` and `__init__()`?

**Answer:**

`__new__()` and `__init__()` are special methods involved in object creation and initialization.

`__new__()` is responsible for creating and returning a new object. It is a class-level method and receives `cls` as its first parameter.

`__init__()` initializes the object after it has been created. It receives `self` as its first parameter.

When we create an object, Python typically calls `__new__()` first and then `__init__()`.

**Example:**

```python
class NVMeDrive:

    def __new__(cls):
        print("Creating object")
        return super().__new__(cls)

    def __init__(self):
        print("Initializing object")


drive = NVMeDrive()
```

**Output:**

```text
Creating object
Initializing object
```

---

## Q2. What happens when you modify a class variable through a class name versus through an object?

**Answer:**

When we modify a class variable through the class name, we update the class-level variable itself.

When we assign a value to the same attribute through an object, Python creates or updates an instance variable that shadows the class variable.

**Example:**

```python
class StorageDevice:

    interface = "PCIe"


drive1 = StorageDevice()

StorageDevice.interface = "SATA"

print(drive1.interface)

drive1.interface = "SAS"

print(drive1.interface)
print(StorageDevice.interface)
```

**Output:**

```text
SATA
SAS
SATA
```

The first assignment modifies the class variable. The second creates an instance attribute for `drive1`, which hides the class variable during attribute lookup through that object.

---

## Q3. What happens when a child class defines its own constructor? How do you initialize parent attributes?

**Answer:**

When a child class defines its own `__init__()` method, Python does not automatically execute the parent class's `__init__()` method.

If we need to initialize the parent attributes, we explicitly call the parent constructor using `super().__init__()`.

**Example:**

```python
class StorageDevice:

    def __init__(self, model):
        self.model = model


class NVMeDrive(StorageDevice):

    def __init__(self, model, capacity):
        super().__init__(model)
        self.capacity = capacity


drive = NVMeDrive("PM9A3", 3840)
```

Here, `super().__init__(model)` initializes the parent attribute, while the child constructor initializes its own capacity attribute.

---

## Q4. What are the different types of inheritance in Python?

**Answer:**

Python supports five commonly discussed types of inheritance.

1. **Single inheritance:** One child class inherits from one parent class.
2. **Multiple inheritance:** One child class inherits from two or more parent classes.
3. **Multilevel inheritance:** A class inherits from another derived class, forming a chain.
4. **Hierarchical inheritance:** Multiple child classes inherit from the same parent class.
5. **Hybrid inheritance:** A combination of two or more inheritance types.

For example, an `NVMeDrive` inheriting from `StorageDevice` demonstrates single inheritance, while a child class inheriting from two parent classes demonstrates multiple inheritance.

Use the five inheritance examples already prepared in your `inheritance.py` program.

---

## Q5. What is Method Resolution Order (MRO)? Why is it important?

**Answer:**

Method Resolution Order (MRO) is the order in which Python searches classes to locate a method or attribute, particularly when inheritance is involved.

It is important in multiple inheritance because a class may inherit from more than one parent, and Python needs a consistent order for resolving methods.

We can inspect the MRO using:

```python
ClassName.mro()
```

or:

```python
ClassName.__mro__
```

Python uses the C3 Linearization algorithm to calculate the MRO.

MRO helps avoid ambiguous method resolution and ensures a consistent inheritance search order.

---

## Q6. How does `super()` work in multiple inheritance? What is cooperative inheritance?

**Answer:**

In multiple inheritance, `super()` does not necessarily call a directly named parent class. It calls the next class in the Method Resolution Order (MRO).

Cooperative inheritance is a design approach in which participating classes use `super()` to pass method calls along the MRO chain.

Each class performs its own work and then calls `super()` so that the next class can execute its implementation.

This is useful when multiple parent classes need to participate in initialization or method execution.

In cooperative constructor chains, classes commonly accept and pass appropriate keyword arguments using `**kwargs` so that each class can consume its own arguments.

---

## Q7. Does Python support traditional method overloading? How can you handle different arguments using default arguments, `*args` and `**kwargs`?

**Answer:**

Python does not support traditional method overloading based on different parameter signatures in the same way that languages with signature-based overloading do.

If we define multiple methods with the same name in a class, the later definition replaces the earlier one.

However, Python provides flexible argument handling using default arguments, `*args` and `**kwargs`.

- Default arguments allow parameters to have predefined values.
- `*args` collects additional positional arguments into a tuple.
- `**kwargs` collects additional keyword arguments into a dictionary.

**Example using `*args`:**

```python
class StorageDevice:

    def display_info(self, *args):
        for value in args:
            print(value)


drive = StorageDevice()

drive.display_info("PM9A3")
drive.display_info("PM9A3", 3840, "PCIe Gen4")
```

This allows one method to handle different numbers of positional arguments.

---

## Q8. Can an abstract class contain normal methods, constructors and multiple abstract methods?

**Answer:**

Yes. An abstract class in Python can contain constructors, instance variables, normal methods and multiple abstract methods.

Normal methods already contain their implementations and can be inherited by child classes.

Abstract methods establish requirements that concrete child classes must implement before their objects can be created.

An abstract class can therefore provide common functionality while enforcing a common interface for its child classes.

---

## Q9. Can an abstract method contain an implementation? How can a child class reuse that implementation using `super()`?

**Answer:**

Yes. An abstract method in Python can contain an implementation, even though it is marked with `@abstractmethod`.

A concrete child class must still override that abstract method before it can be instantiated.

Inside the overridden method, the child can use `super()` to execute the implementation provided by the abstract parent class.

**Example:**

```python
from abc import ABC, abstractmethod


class StorageDevice(ABC):

    @abstractmethod
    def initialize(self):
        print("Performing common initialization checks")


class NVMeDrive(StorageDevice):

    def initialize(self):
        super().initialize()
        print("Initializing NVMe controller")


drive = NVMeDrive()
drive.initialize()
```

The child implementation satisfies the abstract method requirement, and `super().initialize()` reuses the parent's implementation.

---

# PART B — PYTEST

## Q1. What is `conftest.py`? Why is it useful in a larger test automation framework?

**Answer:**

`conftest.py` is a special pytest configuration file used to define fixtures and hooks that can be shared across test modules within its directory hierarchy.

It allows us to centralize reusable test setup and configuration rather than defining the same fixtures in multiple test files.

For example, we can define common storage-environment fixtures in `conftest.py` and use them across multiple test modules without importing them explicitly.

---

## Q2. What is an autouse fixture? When would you use it?

**Answer:**

An autouse fixture is a pytest fixture that executes automatically for tests within its applicable scope without requiring the test function to request it explicitly.

We enable this behaviour using `autouse=True`.

It is useful for common setup or cleanup operations that must apply automatically to a group of tests.

**Example:**

```python
import pytest


@pytest.fixture(autouse=True)
def test_setup():
    print("Preparing test environment")

    yield

    print("Cleaning up test environment")
```

This fixture automatically runs for applicable tests without being passed as an argument.

---

## Q3. What are pytest markers? Explain `skip`, `skipif` and `xfail`.

**Answer:**

Pytest markers are used to associate metadata with test functions or classes and control how tests are selected or reported.

Common built-in markers include:

- `skip`: Completely skips a test.
- `skipif`: Skips a test when a specified condition is true.
- `xfail`: Marks a test as expected to fail.

**Example:**

```python
import os
import pytest


HARDWARE_AVAILABLE = (
    os.getenv("STORAGE_HARDWARE_AVAILABLE") == "1"
)


@pytest.mark.skip(reason="Feature not available")
def test_firmware_update():
    assert True


@pytest.mark.skipif(
    not HARDWARE_AVAILABLE,
    reason="Storage hardware is not available"
)
def test_drive_health():
    assert True


@pytest.mark.xfail(reason="Known firmware issue")
def test_known_issue():
    assert False
```

Here, the hardware-dependent test is skipped when the required environment variable does not indicate that hardware is available.

These markers help manage tests that are unavailable, environment-dependent or affected by known defects.

---

## Q4. How can one fixture depend on another fixture?

**Answer:**

A pytest fixture can use another fixture by declaring it as a function parameter.

Pytest automatically resolves the dependency and executes the required fixture before the dependent fixture.

**Example:**

```python
import pytest


@pytest.fixture
def drive():
    return {"model": "PM9A3"}


@pytest.fixture
def storage_setup(drive):
    return {
        "device": drive,
        "ready": True
    }


def test_storage_setup(storage_setup):
    assert storage_setup["ready"] is True
    assert storage_setup["device"]["model"] == "PM9A3"
```

Here, `storage_setup` depends on `drive`, so pytest provides the drive fixture when executing it.

---

## Q5. What are commonly used pytest command-line options such as `-v`, `-s`, `-k` and `-m`?

**Answer:**

Pytest provides command-line options to control test execution.

- `-v`: Displays verbose test output.
- `-s`: Disables output capturing so that print statements and standard output are displayed.
- `-k`: Selects tests based on a keyword expression.
- `-m`: Selects tests based on markers.

**Examples:**

```bash
pytest -v
```

Runs tests with verbose output.

```bash
pytest -s
```

Displays captured output during execution.

```bash
pytest -k nvme
```

Selects tests whose names or relevant node identifiers match the keyword expression.

```bash
pytest -m smoke
```

Runs tests marked with the `smoke` marker.

---

## Q6. How would you mock or replace hardware-dependent operations when testing storage validation logic without accessing a physical SSD?

**Answer:**

We can use mocking to replace hardware-dependent operations with controlled test implementations.

Python provides the `unittest.mock` module, and pytest provides the `monkeypatch` fixture.

For example, instead of sending an actual command to an NVMe device, we can mock the function that retrieves device information and return predefined test data.

This allows us to test the validation logic without depending on physical hardware.

**Example using `monkeypatch`:**

Assume `storage_utils.py` contains:

```python
def get_drive_status():
    return "Unknown"
```

The test can replace that function as follows:

```python
import storage_utils


def test_drive_status(monkeypatch):

    def mock_status():
        return "Healthy"

    monkeypatch.setattr(
        storage_utils,
        "get_drive_status",
        mock_status
    )

    assert storage_utils.get_drive_status() == "Healthy"
```

Here, `monkeypatch.setattr()` replaces the function in the actual imported module for the test.

In a real framework, we would patch the hardware-command wrapper or device interface used by the validation code.

---

## Q7. How do you debug a failed pytest test and identify its root cause?

**Answer:**

When a pytest test fails, I first examine the failure message and traceback to identify the failing assertion or exception.

Then I compare the expected and actual results and check the test inputs, fixtures, setup and test environment.

For storage validation, I would also inspect relevant system logs, device status, command output and firmware information to identify whether the failure is related to the test logic, platform, device or firmware.

I can use verbose output, print debugging, logging and pytest options such as `--tb=short` or `--pdb` to investigate failures further.

---

## Q8. How do you generate and use pytest reports, such as JUnit XML reports?

**Answer:**

Pytest can generate JUnit XML reports using the `--junitxml` command-line option.

These reports contain structured test execution results, including passed, failed and skipped test cases.

They can be integrated with CI/CD systems and reporting tools to track automation results.

**Command:**

```bash
pytest --junitxml=report.xml
```

This executes the tests and generates a JUnit XML report named `report.xml`.

---

## Q9. How would you organize test files, test classes and reusable fixtures in a larger storage validation automation framework?

**Answer:**

I would organize the automation framework into separate modules based on device functionality and validation responsibility.

For example:

- `devices/`: Classes representing NVMe, SAS and SATA devices.
- `tests/`: Test cases organized by feature.
- `fixtures/`: Reusable environment and device setup logic, often shared through `conftest.py`.
- `utils/`: Common helper functions.
- `logs/`: Test and execution logs.
- `reports/`: Test execution reports.

I would use fixtures for reusable setup, test classes or functions for validation scenarios, and parameterization for testing multiple device configurations.

This structure improves maintainability, readability and reusability.

---

# PRIORITY 3 — ADDITIONAL TECHNICAL KNOWLEDGE

# PART A — PYTHON OOP

## Q1. What is operator overloading? Explain `__add__()` using a storage-capacity example.

**Answer:**

Operator overloading allows us to define or customize the behaviour of built-in operators when they are used with user-defined objects.

In Python, we implement operator overloading using special methods such as `__add__()`, `__sub__()` and `__eq__()`.

For example, we can overload the `+` operator to add the capacities of two storage-device objects.

**Example:**

```python
class StorageCapacity:

    def __init__(self, capacity):
        self.capacity = capacity

    def __add__(self, other):
        return self.capacity + other.capacity


drive1 = StorageCapacity(512)
drive2 = StorageCapacity(1024)

print(drive1 + drive2)
```

**Output:**

```text
1536
```

Here, Python invokes `__add__()` when we use the `+` operator between the two objects.

---

## Q2. What is name mangling in Python? Does it provide true private access?

**Answer:**

Name mangling is a Python mechanism in which an attribute or method name beginning with two leading underscores is automatically modified internally to include the class name.

For example, `__capacity` defined in a class named `NVMeDrive` is internally represented approximately as `_NVMeDrive__capacity`.

It helps avoid accidental name conflicts, especially in inheritance.

However, name mangling does not provide true private access or absolute security because the mangled attribute can still be accessed using its transformed name.

**Example:**

```python
class NVMeDrive:

    def __init__(self):
        self.__capacity = 1024


drive = NVMeDrive()

print(drive._NVMeDrive__capacity)
```

---

## Q3. What is an abstract property? How do you implement it?

**Answer:**

An abstract property is a property declared in an abstract base class that requires concrete child classes to provide their own implementation.

In Python, we use `@property` together with `@abstractmethod`.

**Example:**

```python
from abc import ABC, abstractmethod


class StorageDevice(ABC):

    @property
    @abstractmethod
    def capacity(self):
        pass


class NVMeDrive(StorageDevice):

    def __init__(self, capacity):
        self._capacity = capacity

    @property
    def capacity(self):
        return self._capacity


drive = NVMeDrive(1024)

print(drive.capacity)
```

Here, the child class implements the abstract property, allowing its object to be created.

---

## Q4. What is the diamond problem in multiple inheritance, and how does Python's MRO handle it?

**Answer:**

The diamond problem occurs when a class inherits from two classes that share the same common ancestor, creating a diamond-shaped inheritance structure.

In this situation, the common ancestor may appear through multiple inheritance paths.

Python handles method resolution using the Method Resolution Order (MRO), calculated through the C3 Linearization algorithm.

The MRO establishes a consistent order in which Python searches for methods and attributes, avoiding repeated visits to the same class in the resolution order.

We can inspect the order using:

```python
ClassName.mro()
```

---

# END OF INTERVIEW QUESTION BANK
