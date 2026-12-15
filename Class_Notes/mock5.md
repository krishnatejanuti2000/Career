# Python OOP + Pytest — Interview Questions and Answers

# PRIORITY 1 — MUST KNOW

# Part A — Python OOP

## Q1. What is Object-Oriented Programming? Why do we use OOP in Python test automation and storage validation?

**Answer:**

Object-Oriented Programming (OOP) is a programming paradigm based on classes and objects. It organizes data and the methods that operate on that data into reusable units called objects.

Python supports four main OOP principles: Encapsulation, Inheritance, Polymorphism and Abstraction.

In storage validation and test automation, we use OOP to organize device-related functionality, reuse common code, reduce duplication and make automation frameworks easier to maintain.

For example, we can create separate classes for NVMe, SAS and SATA drives, with common functionality in a parent class and device-specific implementations in child classes.

**Example:**

```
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

```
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

```
class NVMeDrive:

    def __init__(self, model):
        self.model = model

    def display_model(self):
        print(self.model)


drive1 = NVMeDrive("PM9A3")
drive1.display_model()
```

When we call:

```
drive1.display_model()
```

Python internally treats it as:

```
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

```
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

```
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

```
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

**Practical example:** Use the `NVMeDrive` encapsulation program already prepared and saved.

It demonstrates:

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

```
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

**Example:** Use the inheritance program already prepared and saved, including your five inheritance-type examples.

---

## Q11. What is method overriding? Explain using `StorageDevice`, `NVMeDrive` and `SASDrive`.

**Answer:**

Method overriding occurs when a child class provides its own implementation of a method that is already defined in its parent class, using the same method name.

It allows child classes to provide specialized behaviour while retaining the common structure of the parent class.

**Example:**

```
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

```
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

```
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

```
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

```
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

```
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

```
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

# Part B — Pytest Interview Questions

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

```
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

```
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

```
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

```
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

```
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

```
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

```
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

```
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

```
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

# Part A — Python OOP

## Q1. What is the difference between `__new__()` and `__init__()`?

**Answer:**

`__new__()` and `__init__()` are special methods involved in object creation and initialization.

`__new__()` is responsible for creating and returning a new object. It is a class-level method and receives `cls` as its first parameter.

`__init__()` initializes the object after it has been created. It receives `self` as its first parameter.

When we create an object, Python typically calls `__new__()` first and then `__init__()`.

**Example:**

```
class NVMeDrive:

    def __new__(cls):
        print("Creating object")
        return super().__new__(cls)

    def __init__(self):
        print("Initializing object")


drive = NVMeDrive()
```

**Output:**

```
Creating object
Initializing object
```

---

## Q2. What happens when you modify a class variable through a class name versus through an object?

**Answer:**

When we modify a class variable through the class name, we update the class-level variable itself.

When we assign a value to the same attribute through an object, Python creates or updates an instance variable that shadows the class variable.

**Example:**

```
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

```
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

```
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

```
ClassName.mro()
```

or:

```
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

```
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

```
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

# Part B — Pytest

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

```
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

```
import pytest


@pytest.mark.skip(reason="Feature not available")
def test_firmware_update():
    assert True


@pytest.mark.skipif(
    False,
    reason="Hardware not available"
)
def test_drive_health():
    assert True


@pytest.mark.xfail(reason="Known firmware issue")
def test_known_issue():
    assert False
```

These markers help manage tests that are unavailable, environment-dependent or affected by known defects.

---

## Q4. How can one fixture depend on another fixture?

**Answer:**

A pytest fixture can use another fixture by declaring it as a function parameter.

Pytest automatically resolves the dependency and executes the required fixture before the dependent fixture.

**Example:**

```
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

```
pytest -v
```

Runs tests with verbose output.

```
pytest -s
```

Displays captured output during execution.

```
pytest -k nvme
```

Selects tests whose names or relevant node identifiers match the keyword expression.

```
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

```
def get_drive_status():
    return "Unknown"


def test_drive_status(monkeypatch):

    def mock_status():
        return "Healthy"

    monkeypatch.setattr(
        __name__,
        "get_drive_status",
        mock_status
    )

    assert get_drive_status() == "Healthy"
```

This example demonstrates replacing a function for a test. In a real framework, we would patch the hardware-command wrapper or device interface used by the validation code.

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

```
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

# Part A — Python OOP

## Q1. What is operator overloading? Explain `__add__()` using a storage-capacity example.

**Answer:**

Operator overloading allows us to define or customize the behaviour of built-in operators when they are used with user-defined objects.

In Python, we implement operator overloading using special methods such as `__add__()`, `__sub__()` and `__eq__()`.

For example, we can overload the `+` operator to add the capacities of two storage-device objects.

**Example:**

```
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

```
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

```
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

```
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

```
ClassName.mro()
```

---

# END OF INTERVIEW QUESTION BANK
