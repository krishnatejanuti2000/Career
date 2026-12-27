# **Python, OOP and Regex — Coding Questions and Solutions**

## **PART 1 — PYTHON CODING (15 Questions)**

### **Q1. Palindrome Checking**

Write a Python program to check whether a given string is a palindrome.

```python
user_input = input("Enter the input: ")

rev = ""

for i in user_input:
    rev = i + rev

if user_input == rev:
    print(f"{user_input} is Palindrome")
else:
    print(f"{user_input} is not Palindrome")
```

### **Q2. Anagram Checking**

Write a Python program to check whether two strings are anagrams of each other.

```python
str1 = input("Enter first string: ")
str2 = input("Enter second string: ")

elements = list(str2)

if len(str1) != len(str2):
    print("Not Anagrams")
else:
    for i in str1:
        if i in elements:
            elements.remove(i)
        else:
            print("Not Anagrams")
            break
    else:
        print("Anagrams")
```

### **Q3. Character-Frequency Counting**

Write a Python program to count the occurrence of each character in a string.

```python
user_input = input("Enter the string: ")

frequency = {}

for i in user_input:
    if i in frequency:
        frequency[i] += 1
    else:
        frequency[i] = 1

print(frequency)
```

### **Q4. Duplicate Character Removal**

Write a Python program to remove duplicate characters from a string while preserving the original order.

```python
user_input = input("Enter the string: ")

unique = ""

for i in user_input:
    if i not in unique:
        unique += i

print(unique)
```

### **Q5. First Non-Repeating Character**

Write a Python program to find the first non-repeating character in a string.

```python
user_input = input("Enter the string: ")

frequency = {}

for i in user_input:
    if i in frequency:
        frequency[i] += 1
    else:
        frequency[i] = 1

for i in user_input:
    if frequency[i] == 1:
        print("First non-repeating character:", i)
        break
else:
    print("No non-repeating character found")
```

### **Q6. Maximum and Minimum Values**

Write a Python program to find the maximum and minimum values in a list without using built-in `max()` and `min()` functions.

```python
numbers = [10, 25, 5, 40, 15, 2]

largest = None
smallest = None

for i in numbers:
    if largest is None or i > largest:
        largest = i

    if smallest is None or i < smallest:
        smallest = i

print("Maximum:", largest)
print("Minimum:", smallest)
```

### **Q7. Second-Highest Distinct Value**

Write a Python program to find the second-highest distinct number in a list.

```python
numbers = [10, 25, 30, 25, 40, 30, 15]

highest = None
second_highest = None

for i in numbers:
    if highest is None:
        highest = i

    if i > highest:
        second_highest = highest
        highest = i

    elif i < highest:
        if second_highest is None or second_highest < i:
            second_highest = i

if second_highest is not None:
    print(f"Second highest is: {second_highest}")
else:
    print("Second highest does not exist")
```

### **Q8. List Sorting and Merging**

Merge two lists and arrange the resulting elements in ascending order.

```python
list1 = [10, 30, 20, 50]
list2 = [40, 15, 60, 25]

merged_list = list1 + list2

merged_list.sort()

print("Merged and sorted list:", merged_list)
```

### **Q9. Dictionary Frequency Counting**

Write a Python program to count the frequency of elements in a list using a dictionary.

```python
devices = ["NVMe", "SAS", "NVMe", "SATA", "SAS", "NVMe"]

frequency = {}

for i in devices:
    if i in frequency:
        frequency[i] += 1
    else:
        frequency[i] = 1

print(frequency)
```

### **Q10. Nested Dictionary Processing**

Given a nested dictionary, print the rack name, device details and count healthy and failed devices.

```python
devices = {
    "Rack1": {
        "SSD1": {"model": "Samsung PM9A3", "status": "Healthy"},
        "SSD2": {"model": "Samsung PM9A5", "status": "Failed"}
    },
    "Rack2": {
        "SSD3": {"model": "Intel P5520", "status": "Healthy"},
        "SSD4": {"model": "Samsung PM9A3", "status": "Healthy"}
    }
}

healthy_count = 0
failed_count = 0

for key, value in devices.items():
    print(key)

    for sub_key, sub_value in value.items():
        print(f"{sub_key} {sub_value['model']} {sub_value['status']}")

        if sub_value["status"] == "Healthy":
            healthy_count += 1

        elif sub_value["status"] == "Failed":
            failed_count += 1

print(f"Total Healthy Devices: {healthy_count}")
print(f"Total Failed Devices: {failed_count}")
```

### **Q11. Flattening Nested Dictionaries**

Convert a nested dictionary into a single-level dictionary using dot-separated keys.

```python
def flatten(data, prefix=""):

    result = {}

    for key, value in data.items():

        if prefix:
            new_key = prefix + "." + key
        else:
            new_key = key

        if isinstance(value, dict):
            nested_result = flatten(value, new_key)
            result.update(nested_result)

        else:
            result[new_key] = value

    return result


device_info = {
    "SSD1": {
        "model": "Samsung PM9A3",
        "specifications": {
            "capacity": 3840,
            "interface": "NVMe"
        }
    },
    "SSD2": {
        "model": "Intel P5520",
        "specifications": {
            "capacity": 1920,
            "interface": "NVMe"
        }
    }
}

res = flatten(device_info)

print(res)
```

### **Q12. Number-Based Logic — Prime Number**

Write a Python program to check whether a given number is prime.

```python
n = int(input("Enter the number: "))

if n <= 1:
    print(f"{n} is not a prime number")

else:
    for i in range(2, int(n**0.5) + 1):

        if n % i == 0:
            print(f"{n} is not a prime number")
            break

    else:
        print(f"{n} is a prime number")
```

### **Q13. Searching and Filtering**

Search for a storage device using its name and print all healthy devices.

```python
devices = [
    {"name": "SSD1", "status": "Healthy", "capacity": 3840},
    {"name": "SSD2", "status": "Failed", "capacity": 1920},
    {"name": "SSD3", "status": "Healthy", "capacity": 7680},
    {"name": "SSD4", "status": "Failed", "capacity": 3840},
    {"name": "SSD5", "status": "Healthy", "capacity": 1920}
]

user_input = input("Enter device name: ")

found = False

for device in devices:
    if device["name"] == user_input:
        print("Device found:")
        print(device)
        found = True
        break

if not found:
    print("Device not found")

print("Healthy Devices:")

for device in devices:
    if device["status"] == "Healthy":
        print(device)
```

### **Q14. Reading Log Files**

Read and print the contents of a log file using proper file handling.

```python
try:
    with open("storage.log", "r") as file:
        data = file.read()
        print(data)

except FileNotFoundError:
    print("Error: storage.log file not found")
```

### **Q15. Finding Errors and Counting Occurrences**

Read a log file, print all lines containing `ERROR` and count their occurrences.

```python
try:
    with open("storage.log", "r") as file:
        data = file.readlines()

        count = 0

        for line in data:
            if "ERROR" in line:
                count += 1
                print(line, end="")

        print(f"\nTotal Errors: {count}")

except FileNotFoundError:
    print("Error: storage.log file not found")
```

## **PART 2 — OOP CODING (9 Questions)**

### **Q1. Create Classes and Objects**

Create an `NVMeDrive` class with model, capacity and interface attributes. Create two objects and display their details.

```python
class NVMeDrive:

    def __init__(self, model, capacity, interface):
        self.model = model
        self.capacity = capacity
        self.interface = interface

    def display_info(self):
        print(f"Model: {self.model}")
        print(f"Capacity: {self.capacity} GB")
        print(f"Interface: {self.interface}")


drive1 = NVMeDrive("Samsung PM9A3", 1024, "PCIe")
drive2 = NVMeDrive("Intel P5520", 2048, "PCIe")

drive1.display_info()
drive2.display_info()
```

### **Q2. Implement Encapsulation**

Create a class with a private capacity attribute. Provide methods to retrieve and update the capacity, with validation.

```python
class StorageDevice:

    def __init__(self, capacity):
        self.capacity = capacity

    @property
    def capacity(self):
        return self.__capacity

    @capacity.setter
    def capacity(self, new_capacity):

        if type(new_capacity) is int and new_capacity > 0:
            self.__capacity = new_capacity

        else:
            raise ValueError("Invalid Capacity")


obj = StorageDevice(1024)

print(obj.capacity)

obj.capacity = 2048
print(obj.capacity)

try:
    obj.capacity = -90

except ValueError as e:
    print(e)
```

### **Q3. Use&#x20;**`@property`**&#x20;and Setters**

Implement a getter and setter using the `@property` decorator to control access to a private attribute.

```python
class StorageDevice:

    def __init__(self, capacity):
        self.capacity = capacity

    @property
    def capacity(self):
        return self.__capacity

    @capacity.setter
    def capacity(self, new_capacity):

        if type(new_capacity) is int and new_capacity > 0:
            self.__capacity = new_capacity

        else:
            raise ValueError("Invalid Capacity")


drive = StorageDevice(1024)

print(drive.capacity)

drive.capacity = 2048

print(drive.capacity)
```

### **Q4. Implement Inheritance**

Create a parent class `StorageDevice` and a child class `NVMeDrive`.

```python
class StorageDevice:

    def __init__(self, model, capacity):
        self.model = model
        self.capacity = capacity

    def display_info(self):
        print(f"Model: {self.model}")
        print(f"Capacity: {self.capacity}")


class NVMeDrive(StorageDevice):

    def __init__(self, model, capacity, interface):
        super().__init__(model, capacity)
        self.interface = interface

    def display_info(self):
        super().display_info()
        print(f"Interface: {self.interface}")


drive = NVMeDrive("SAMSUNG PM9A3", 1024, "PCIe")

drive.display_info()
```

### **Q5. Demonstrate Method Overriding**

Create a parent class and child classes that provide their own implementations of the same method.

```python
class StorageDevice:

    def check_status(self):
        print("Storage device status is checked")


class NVMeDrive(StorageDevice):

    def check_status(self):
        print("NVMe device status is checked")


class SASDrive(StorageDevice):

    def check_status(self):
        print("SAS device status is checked")


drive1 = NVMeDrive()
drive2 = SASDrive()

drive1.check_status()
drive2.check_status()
```

### **Q6. Use&#x20;**`super()`

Use `super()` to initialize parent-class attributes and reuse parent-class methods.

```python
class StorageDevice:

    def __init__(self, model, capacity):
        self.model = model
        self.capacity = capacity

    def display_info(self):
        print(f"Model: {self.model}")
        print(f"Capacity: {self.capacity}")


class NVMeDrive(StorageDevice):

    def __init__(self, model, capacity, interface):
        super().__init__(model, capacity)
        self.interface = interface

    def display_info(self):
        super().display_info()
        print(f"Interface: {self.interface}")


drive = NVMeDrive("SAMSUNG PM9A3", 1024, "PCIe")

drive.display_info()
```

### **Q7. Implement Class, Instance and Static Methods**

Create a class with a class variable, an instance method, a class method and a static method.

```python
class StorageDevice:

    device_count = 0

    def __init__(self, model):
        self.model = model
        StorageDevice.device_count += 1

    def display_info(self):
        print(f"Model: {self.model}")

    @classmethod
    def get_device_count(cls):
        return cls.device_count

    @staticmethod
    def validate_capacity(new_capacity):

        if new_capacity > 0:
            return True

        return False


drive1 = StorageDevice("SAMSUNG PM9A3")
drive2 = StorageDevice("MICRON PM9A3")

drive1.display_info()

print(StorageDevice.get_device_count())
print(StorageDevice.validate_capacity(1024))

drive2.display_info()

print(StorageDevice.get_device_count())
print(StorageDevice.validate_capacity(-90))
```

### **Q8. Implement Abstract Classes**

Create an abstract parent class with an abstract method and implement it in two child classes.

```python
from abc import ABC, abstractmethod


class StorageDevice(ABC):

    @abstractmethod
    def check_status(self):
        pass


class NVMeDrive(StorageDevice):

    def check_status(self):
        print("NVMe status is checked")


class SASDrive(StorageDevice):

    def check_status(self):
        print("SAS status is checked")


drive1 = NVMeDrive()
drive2 = SASDrive()

drive1.check_status()
drive2.check_status()
```

### **Q9. Demonstrate Polymorphism and Composition**

**Part A — Polymorphism**

```python
class StorageDevice:

    def check_status(self):
        print("Storage device status is checked")


class NVMeDrive(StorageDevice):

    def check_status(self):
        print("NVMe device status is checked")


class SASDrive(StorageDevice):

    def check_status(self):
        print("SAS device status is checked")


drive1 = NVMeDrive()
drive2 = SASDrive()

drive1.check_status()
drive2.check_status()
```

**Part B — Composition**

```python
class RAIDManager:

    def manage_raid(self):
        print("RAID status is checked")


class StorageSystem:

    def __init__(self):
        self.raid_manager = RAIDManager()

    def manage_raid(self):
        self.raid_manager.manage_raid()


obj = StorageSystem()

obj.manage_raid()
```

**Additional Composition Practice — Storage System Diagnostics**

```python
class DriveMonitor:

    def check_health(self, device_name, status):
        print(f"Checking {device_name} Health")
        print(f"Status: {status}")


class RAIDManager:

    def configure_raid(self, raid_level, no_of_drives):
        print("Configuring RAID")
        print(f"RAID Level: {raid_level}")
        print(f"Number of Drives: {no_of_drives}")
        print("RAID Configuration completed")


class StorageSystem:

    def __init__(self):
        self.drive_monitor = DriveMonitor()
        self.raid_manager = RAIDManager()

    def run_diagnostics(self, device_name, status, raid_level, no_of_drives):

        self.drive_monitor.check_health(device_name, status)

        self.raid_manager.configure_raid(raid_level, no_of_drives)


obj1 = StorageSystem()

obj1.run_diagnostics("SSD1", "Healthy", "RAID 5", 4)
```

## **PART 3 — REGEX CODING (8 Questions)**

### **Q1. Indian Mobile-Number Validation**

Validate an Indian mobile number with an optional `91` or `+91` country code.

```python
import re

user_input = input("Enter mobile number: ")

pattern = r"^(91|\+91)?[6-9]\d{9}$"

result = re.fullmatch(pattern, user_input)

if result:
    print("Valid")
else:
    print("Invalid")
```

### **Q2. Email Validation**

Validate an email address according to the specified restricted rules.

Requirements include Gmail and Yahoo domains, selected extensions, permitted special characters and rejection of consecutive dots and plus signs.

```python
import re

user_input = input("Enter email: ")

pattern = r"^(?!.*\.\.)(?!.*\+\+)[A-Za-z0-9]([A-Za-z0-9.+_-]*[A-Za-z0-9])?@(gmail|yahoo)\.(com|in|org)$"

result = re.fullmatch(pattern, user_input)

if result:
    print("Valid")
else:
    print("Invalid")
```

### **Q3. MAC-Address Validation**

Validate a colon-separated MAC address containing six groups of two hexadecimal characters.

```python
import re

user_input = input("Enter MAC address: ")

pattern = r"^([A-Fa-f0-9]{2}:){5}[A-Fa-f0-9]{2}$"

result = re.fullmatch(pattern, user_input)

if result:
    print("Valid")
else:
    print("Invalid")
```

### **Q4. IPv4-Address Validation**

Validate an IPv4 address containing four octets, each between 0 and 255, without leading zeros in multi-digit octets.

```python
import re

user_input = input("Enter IP: ")

group = r"(25[0-5]|2[0-4]\d|1\d{2}|[1-9]\d|\d)"

pattern = rf"^{group}\.{group}\.{group}\.{group}$"

result = re.fullmatch(pattern, user_input)

if result:
    print("Valid")
else:
    print("Invalid")
```

### **Q5. URL Validation**

Validate URLs starting with HTTP or HTTPS, with optional `www` and optional paths.

```python
import re

user_input = input("Enter URL: ")

pattern = r"^(http|https)://(www\.)?[A-Za-z0-9-]+\.[A-Za-z]{2,}(/[\w./-]*)?$"

result = re.fullmatch(pattern, user_input)

if result:
    print("Valid")
else:
    print("Invalid")
```

### **Q6. Password-Strength Validation**

Validate a password based on uppercase letters, lowercase letters, digits, special characters and minimum length.

```python
import re

user_input = input("Enter the password: ")

pattern = r"^(?=.*[A-Z])(?=.*[a-z])(?=.*\d)(?=.*[!@#$%^&*()_+=-])(?!.*\s).{8,}$"

result = re.fullmatch(pattern, user_input)

if result:
    print("Valid")
else:
    print("Invalid")
```

### **Q7. Extract Numbers and Dates from Strings**

Extract numbers separately from dates in `YYYY-MM-DD` format.

```python
import re

text = "NVMe drive completed 120 tests on 2026-12-24 and took 45 seconds."

number_pattern = r"(?<![-\d])\d+(?![-\d])"

date_pattern = r"\b\d{4}-\d{2}-\d{2}\b"

numbers = re.findall(number_pattern, text)

dates = re.findall(date_pattern, text)

print("Numbers:", numbers)
print("Dates:", dates)
```

### **Q8. Extract Device Names and Firmware Versions**

Extract NVMe device names and firmware versions from a string.

```python
import re

text = """
Device: /dev/nvme0n1, Model: Samsung PM9A3, Firmware: 1.2.3
Device: /dev/nvme1n1, Model: Intel P5520, Firmware: 2.4.0
Device: /dev/nvme2n1, Model: Samsung PM9A5, Firmware: 3.1.5
"""

devices = r"/dev/nvme\d+n\d+"

versions = r"\b\d+(?:\.\d+)+\b"

result1 = re.findall(devices, text)

result2 = re.findall(versions, text)

print("Device Names:", result1)

print("Firmware Versions:", result2)
```

**DOCUMENT COMPLETE — 32 QUESTIONS**

