### Testing 

### **Q1. What is Software Testing? Why is it important?**

**Answer:**

Software Testing is the process of verifying and validating whether a software application or product works according to its specified requirements and expected behaviour.

The main objective of testing is to identify defects and ensure that the product works correctly before it is released to customers.

**Why is testing important?**

1. It helps identify defects before product release.
2. It improves product quality and reliability.
3. It reduces the risk of failures in production.
4. It ensures that the product meets customer requirements.
5. It improves customer satisfaction.

**Practical Example:**

Suppose a company develops a storage management application that supports RAID configurations.

As a tester, I verify whether RAID configurations are created successfully, invalid configurations are rejected, RAID status is displayed correctly and data remains accessible.

This helps ensure that the product works according to its requirements.

**Verification vs Validation:**

- **Verification:** Checks whether we are building the product correctly according to specifications.
- **Validation:** Checks whether we are building the right product that satisfies user requirements.

---

### **Q2. What is the difference between Manual Testing and Automation Testing?**

**Answer:**

There are two common approaches to software testing: Manual Testing and Automation Testing.

**Manual Testing:**

Manual Testing is the process of executing test cases manually without using automation scripts.

The tester understands the requirements, performs the test steps and compares the actual results with the expected results.

It is useful for exploratory testing, testing new functionality and checking visual behaviour.

However, repeated execution takes more time and requires more manual effort.

**Automation Testing:**

Automation Testing is the process of executing test cases using scripts and tools.

We write automation scripts to perform predefined operations, compare actual results with expected results and generate execution reports.

It is useful for repetitive test cases and regression testing because scripts can be executed multiple times with less manual effort.

However, automation requires initial development effort, and scripts need maintenance when functionality changes.

**Main Difference:**

- Manual Testing is performed by a tester manually.
- Automation Testing is performed using scripts and tools.
- Manual Testing is useful for exploratory testing.
- Automation Testing is useful for repetitive and regression testing.

**Example:**

Suppose a new RAID feature is introduced. Initially, I perform manual testing to understand its functionality and verify its behaviour.

Once the functionality is stable, I can automate repeated test cases such as RAID creation, drive detection and basic read/write verification.

**In simple terms**, Manual Testing is performed by a person, whereas Automation Testing uses scripts and tools to execute test cases. Both approaches are important and are selected based on the testing requirement.

---

### **Q3. Explain the Software Testing Workflow from Requirement Analysis to Test Reporting. Include Test Planning, Test Design, Test Environment, Test Plan, Test Suite and Test Cycle.**

**Answer:**

The Software Testing Workflow is the sequence of activities followed by a testing team to understand requirements, prepare test cases, execute them and report the results.

First, we start with **Requirement Analysis**, where we study the customer or product requirements, understand the expected functionality and identify what needs to be tested.

Next, we move to **Test Planning**. Here, we decide the testing scope, approach, required resources, schedule and test environment. We document these planned activities in a document called the **Test Plan**.

After planning, we move to **Test Design**, where we prepare test scenarios and detailed test cases based on the requirements. These test cases contain the preconditions, steps and expected results.

We organize related test cases into a collection called a **Test Suite**. For example, we can have separate test suites for RAID testing, Drive Detection and Firmware Testing.

Next, we prepare the **Test Environment** with the required hardware and software. In Storage QA, this may include the server, drives, operating system, firmware, drivers and storage configuration.

Once the environment is ready, we select the required test cases from the test suite and create a **Test Cycle** for the particular build or release.

Then we perform **Test Execution** by executing the test cases and comparing the actual results with the expected results. We update their status as PASS, FAIL or BLOCKED and collect the required logs and evidence.

If a test case fails, we investigate whether the issue is caused by the test script, test environment or actual product functionality. If it is a product defect, we report it to the development team. After receiving a fix, we perform retesting and regression testing where required.

Finally, we prepare the **Test Execution Report**, which contains the build and environment details, test execution results, defects raised and overall testing status.

This is how testing moves from understanding requirements to executing test cases and reporting the final results.

---

### **Q4. What is the difference between a Test Scenario and a Test Case? Explain Test Case Design and its important fields.**

**Answer:**

A Test Scenario is a high-level description of a functionality that needs to be tested. It defines **what to test**.

A Test Case is a detailed set of steps used to verify a particular functionality. It defines **how to test**.

**Example:**

Suppose we are testing RAID 5 functionality.

- **Test Scenario:** Verify RAID 5 creation functionality.
- **Test Case:** Open the RAID management utility, select three compatible drives, choose RAID 5, create the configuration and verify whether the RAID group is created successfully.

**Test Case Design:**

Test Case Design is the process of preparing test cases to verify whether a feature works according to the requirements.

While designing test cases, we consider positive conditions, negative conditions and boundary conditions.

**Important Test Case Fields:**

1. **Test Case ID:** Unique identification number for the test case.
2. **Summary:** Brief description of what we are testing.
3. **Preconditions:** Conditions that must be satisfied before execution.
4. **Steps:** Instructions to be followed during testing.
5. **Expected Result:** The behaviour we expect from the product.
6. **Actual Result:** The behaviour observed after executing the test case.
7. **Status:** Indicates whether the test case passed, failed or is blocked.

**Important:** Expected results are defined before execution, whereas actual results are recorded after executing the test case.

In simple terms, a Test Scenario defines what needs to be tested, and a Test Case explains how to test it step by step.

---

### **Q5. What is the difference between Functional and Non-Functional Testing? Explain important testing levels and types.**

**Answer:**

There are two important categories of software testing: Functional Testing and Non-Functional Testing.

**Functional Testing:**

Functional Testing verifies whether the product performs its functions according to the specified requirements. It focuses on **what the product does**.

For example, in Storage QA, we verify whether RAID creation, drive detection, LUN mapping and read/write operations work correctly.

**Non-Functional Testing:**

Non-Functional Testing verifies how well the product operates under different conditions. It focuses on the product's quality and performance.

Some examples are:

- **Performance Testing:** Measures system performance under a workload.
- **Load Testing:** Checks system behaviour under an expected workload.
- **Stress Testing:** Checks system behaviour beyond expected workload limits.
- **Scalability Testing:** Checks how the system handles increasing workloads.
- **Compatibility Testing:** Checks whether the product works across supported hardware and software configurations.
- **Security Testing:** Checks whether the product is protected against unauthorized access and security weaknesses.

**Important Testing Levels:**

Testing is also performed at different levels depending on what we are verifying.

1. **Unit Testing:** Tests individual software components or functions.
2. **Integration Testing:** Verifies whether different software components work together correctly.
3. **System Testing:** Tests the complete integrated product.
4. **System Integration Testing:** Verifies interaction between the product and external systems.
5. **Acceptance Testing:** Checks whether the product meets customer requirements and is ready for acceptance.

For example, in Storage QA, we can test an individual RAID function at the unit level, verify the complete server and storage configuration at the system level, and verify connectivity with external storage systems during system integration testing.

**Other Important Testing Types:**

- **DVT (Design Verification Testing):** Verifies whether the product meets its design requirements and specifications.
- **FVT (Functional Verification Testing):** Verifies whether the product's functionality works according to the requirements.

**Important Difference:** Testing levels describe what part or scope of the system we are testing, whereas testing types describe what we are trying to verify.

In simple terms, Functional Testing checks what the product does, Non-Functional Testing checks how well it operates, and testing levels define the scope at which testing is performed.

---

### **Q6. What is Smoke Testing? What is Sanity Testing? Explain their differences.**

**Answer:**

Smoke Testing and Sanity Testing are performed to check whether the software build or a particular functionality is working properly before proceeding with further testing.

**Smoke Testing:**

Smoke Testing is a broad but basic test performed on a new build to verify whether its critical functionalities are working.

It helps us decide whether the build is stable enough for detailed testing. It is also called **Build Verification Testing (BVT)**.

For example, in Storage QA, after installing a new firmware build, I check whether the server boots successfully, storage controllers initialize, drives are detected and basic storage operations work.

**Sanity Testing:**

Sanity Testing is a focused test performed after a specific change or defect fix to verify whether the affected functionality is working correctly.

For example, if a RAID 5 creation issue is fixed, I specifically test RAID 5 creation and its related functionality to verify the fix.

**Difference:**

- **Smoke Testing:** Broad but shallow testing of critical functionalities in a new build.
- **Sanity Testing:** Narrow and focused testing of a specific functionality after a change or fix.

In simple terms, Smoke Testing checks whether the overall build is stable enough for further testing, whereas Sanity Testing checks whether a particular changed functionality is working correctly.

---

### **Q7. What is Regression Testing? What is Retesting? Explain their differences.**

**Answer:**

Regression Testing and Retesting are performed after changes or defect fixes, but their purposes are different.

**Regression Testing:**

Regression Testing is the process of verifying that existing functionality is not affected by recent code changes, defect fixes or new feature additions.

It helps identify whether a new change has introduced any unexpected issues in previously working functionality.

For example, in Storage QA, if a RAID 5 creation issue is fixed, I also verify related functionality such as RAID 0 and RAID 1 creation, drive detection and storage accessibility to ensure that existing features are not affected.

**Retesting:**

Retesting is the process of executing a previously failed test case again after the developer provides a fix.

The main objective is to verify whether the reported defect has been fixed successfully.

For example, if RAID 5 creation was failing earlier, I execute the same failed test case again on the fixed build to confirm that RAID 5 creation now works correctly.

**Difference:**

- **Regression Testing:** Checks whether existing functionality is affected by recent changes.
- **Retesting:** Checks whether a specific reported defect has been fixed.

In simple terms, Retesting verifies the defect fix, whereas Regression Testing verifies that existing functionality continues to work after the changes.

---

### **Q8. Explain the Release Testing Scenario, including Build, DUT, SUT, Test Execution, Pass/Fail results and Defect Reporting.**

**Answer:**

Release Testing is the process of testing a particular software or firmware build to verify whether it works according to the requirements before it is released to customers.

First, the development team provides a new build to the testing team.

A **Build** is a particular version of software or firmware provided for testing. For example, an SSD firmware binary with new features or bug fixes.

Before starting testing, we should understand two important terms.

- **DUT (Device Under Test):** The specific hardware device being tested, such as an NVMe SSD or RAID controller.
- **SUT (System Under Test):** The complete system being tested, such as a server containing the SSD, PCIe connectivity, operating system and NVMe driver.

Once we receive the build, we record its version and understand the changes or bug fixes included in it.

Next, we prepare the test environment by configuring the required server, DUT, operating system, drivers and testing tools.

After preparing the environment, we install the target build and verify that the correct version is installed.

Then we perform **Smoke Testing** to check whether the critical functionalities are working and whether the build is stable enough for further testing.

After that, we execute the planned test cases and compare the actual results with the expected results.

If the actual behaviour matches the expected behaviour, the test case is marked as **PASS**. Otherwise, it is marked as **FAIL**.

When a test case fails, we first investigate whether the issue is caused by the test script, test environment or actual product functionality.

If it is a confirmed product defect, we reproduce the issue, collect the required logs and evidence, and report it to the development team.

The defect report generally contains the build version, test environment, steps to reproduce, expected result, actual result and supporting logs.

After the developer provides a fix, we perform Retesting to verify the fix and Regression Testing to ensure that existing functionality is not affected.

Finally, we prepare the Test Execution Report containing the test results, defects raised and overall testing status.

**In simple terms**, Release Testing starts with receiving a new build, preparing the test environment, installing the build, executing test cases, reporting defects, verifying fixes and preparing the final test report.

---


