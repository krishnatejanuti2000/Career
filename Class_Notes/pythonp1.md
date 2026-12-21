# Python Interview Preparation — Theory Q&A
## Priority 1 — 14 Questions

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

**Scope** defines where a variable can be accessed.

- Local variables are defined inside a function.
- Global variables are defined outside functions at the module level.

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

### Q14. Explain file handling and exception handling in Python.

**File handling:** File handling allows us to read data from files and write data into files. Python provides the `open()` function with different modes such as `r` (read), `w` (write), `a` (append), `x` (create) and `r+` (read and write). The `with` statement automatically closes the file after processing.

**Exception handling:** Exception handling is used to handle runtime errors without abruptly terminating the program.

Python provides four important keywords:

- `try` — Contains code that might raise an exception.
- `except` — Handles the exception.
- `else` — Executes when no exception occurs in the `try` block.
- `finally` — Executes whether an exception occurs or not.

---

## Priority 2 — 4 Questions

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

## End of Python Theory — 18 Questions
