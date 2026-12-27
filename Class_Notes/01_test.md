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

### Priority 2

## Q1. What is SDLC? Explain its stages.

**Answer:**

SDLC stands for **Software Development Life Cycle**. It is the complete process followed by an organization to develop, release and maintain a software product.

**Stages of SDLC:**

1. **Idea:** Identify and analyse the product requirements or idea.
2. **Design:** Architects and designers prepare the product architecture and design.
3. **Coding:** Developers implement the design by writing code.
4. **Testing:** Testers verify the product against requirements and identify defects.
5. **Release:** The tested and approved product is released to customers.
6. **Support:** The support team helps customers resolve product-related issues after release.
7. **End of Life (EOL):** The product reaches the end of its supported life, and further development or support may stop.

**SDLC Flow:**

Idea → Design → Coding → Testing → Release → Support → End of Life (EOL)

---

## Q2. What is STLC? Explain its stages and difference from SDLC.

**Answer:**

STLC stands for **Software Testing Life Cycle**. It is the structured process followed by the testing team to plan, design, execute and report software testing activities.

**Stages of STLC:**

1. **Requirement Analysis:** Testers study customer requirements, identify testable functionality and clarify doubts.
2. **Test Planning:** Decide the testing scope, approach, resources, schedule and estimation.
3. **Test Design:** Prepare test scenarios, test cases, test data and expected results.
4. **Test Environment Setup:** Prepare the required hardware and software environment for testing.
5. **Test Execution:** Execute test cases, compare actual results with expected results and report defects.
6. **Test Reporting:** Prepare test reports containing execution results, defects raised and overall testing status.

**STLC Flow:**

Requirement Analysis → Test Planning → Test Design → Test Environment Setup → Test Execution → Test Reporting

**Difference between SDLC and STLC:**

| SDLC | STLC |
|---|---|
| Software Development Life Cycle | Software Testing Life Cycle |
| Focuses on developing and maintaining the software product. | Focuses on testing the software product. |
| Includes idea, design, coding, testing, release and support. | Includes requirement analysis, planning, design, environment setup, execution and reporting. |
| Involves developers, testers and other teams. | Primarily describes testing team activities. |
| Produces a software product. | Produces test results, defect reports and quality evidence. |

**Example:** In SDLC, a storage management application is developed and released. In STLC, testers analyse its requirements, prepare test cases, configure the test environment, execute tests and report defects.

---

## Q3. What is the Bug Life Cycle?

**Answer:**

A Bug Life Cycle describes the different stages a defect passes through from the time it is reported until it is resolved and closed.

**Stages of Bug Life Cycle:**

1. **New:** When a tester identifies a defect and reports it, the bug is assigned the New status.
2. **Open:** The defect is reviewed and accepted for investigation.
3. **Assigned:** The defect is assigned to the concerned developer.
4. **In Progress:** The developer starts investigating and fixing the defect.
5. **Fixed:** The developer fixes the defect and provides an updated build.
6. **Tester Verification:** The tester executes the previously failed test case to verify the fix.
7. **Closed:** If the defect is successfully fixed, the tester closes it.
8. **Reopened:** If the defect still exists after the fix, the tester reopens it and assigns it back to the developer.

Other possible bug resolutions include Duplicate, Invalid, Cannot Reproduce, Deferred and Won't Fix.

**Bug Life Cycle Flow:**

New → Open → Assigned → In Progress → Fixed → Tester Verification → Closed

If the defect is not fixed, it moves to Reopened and is assigned back to the developer.

---

## Q4. What is a Bug Report? What is Bug Configuration?

**Answer:**

**Bug Report:**

A Bug Report is a documented description of an identified defect. It provides the information required by the development team to understand, reproduce and investigate the issue.

Important fields in a Bug Report include:

1. **Bug ID:** Unique identification number of the defect.
2. **Summary:** Brief description of the issue.
3. **Description:** Detailed explanation of the defect.
4. **Steps to Reproduce:** Steps required to reproduce the issue.
5. **Environment:** Hardware and software environment in which the issue occurred.
6. **Expected Result:** Behaviour expected from the product.
7. **Actual Result:** Behaviour observed during testing.
8. **Severity and Priority:** Impact of the defect and urgency of fixing it.
9. **Attachments:** Logs, screenshots and other supporting evidence.

**Bug Configuration:**

Bug Configuration means recording the exact hardware and software configuration in which the defect occurred. It helps developers reproduce the issue and identify its root cause.

In Storage QA, bug configuration may include:

- Server model and hardware configuration.
- BIOS, BMC and CPLD versions.
- SSD/HDD model and firmware version.
- RAID controller and firmware version.
- Operating System and Kernel version.
- Driver versions.
- Storage and network configuration.

**Difference:** A Bug Report documents the defect, whereas Bug Configuration records the specific environment and configuration in which the defect was observed.

---

## Q5. What is the Difference Between Severity and Priority?

**Answer:**

**Severity** indicates how seriously a defect affects the functionality or operation of a product. It is mainly based on the technical and functional impact of the defect.

**Priority** indicates how urgently a defect needs to be fixed. It is mainly based on business impact and release requirements.

**Difference between Severity and Priority:**

| Severity | Priority |
|---|---|
| Indicates the impact of the defect. | Indicates the urgency of fixing the defect. |
| Mainly based on technical and functional impact. | Mainly based on business and release requirements. |
| Helps understand how serious a defect is. | Helps decide the order in which defects should be fixed. |

**Examples:**

1. **High Severity – High Priority:** A production storage system loses access to critical data.
2. **Low Severity – Low Priority:** A minor spelling mistake appears on a rarely used screen.
3. **Low Severity – High Priority:** An incorrect company logo appears on the homepage before a major product launch.
4. **High Severity – Low Priority:** A serious failure occurs in a rarely used legacy feature that is scheduled for retirement, so its fix can be deferred.

**Remember:** Severity describes the impact of a defect, whereas Priority describes how urgently it needs to be fixed.

---

## Q6. What is Agile Methodology?

**Answer:**

Agile is an iterative and incremental approach to software development in which the product is developed in small cycles through continuous collaboration between the development team and customers.

In Agile, customer requirements and feedback are considered throughout the development process. Unlike the traditional sequential approach, coding and testing activities happen in parallel, and the product is developed and delivered incrementally.

**Main Characteristics of Agile:**

1. Development happens in small iterations.
2. Continuous collaboration between customers and the development team.
3. Customer feedback is considered throughout development.
4. Coding and testing happen in parallel.
5. Changes in requirements can be handled during development.
6. Working software is delivered incrementally.

Agile helps teams deliver working software continuously and adapt to changing customer requirements.

---

## Q7. What is Scrum? Explain Scrum Terminology and Sprint Planning.

**Answer:**

Scrum is an Agile framework that provides a structured approach for developing and delivering software through fixed-duration iterations called Sprints.

It defines a set of roles, events and work items that help teams plan tasks, collaborate and track development progress.

**Important Scrum Terminology:**

1. **Epic:** A large requirement or functionality that can be divided into multiple User Stories.

2. **Sprint:** A fixed duration of time, usually 2–3 weeks, during which the team works on assigned tasks.

3. **User Story:** A requirement that describes the type of functionality or work to be completed from the user's perspective.

4. **Subtask:** A smaller task created under a User Story to divide the assigned work among team members.

5. **Backlog:** A collection of remaining work items that can be considered for future Sprints.

6. **Story Points:** A relative estimation of the effort and complexity involved in completing a User Story.

7. **Scrum Master:** Facilitates Scrum activities, conducts Scrum meetings and helps the team follow the Scrum process.

**Important Scrum Meetings:**

1. **Sprint Planning:** A meeting conducted before starting a Sprint to discuss and plan the work to be completed.
2. **Daily Scrum (Daily Stand-up):** A short daily meeting where team members discuss work progress and any issues or blockers.
3. **Sprint Review:** A meeting conducted at the end of a Sprint to review the completed work and collect feedback from stakeholders.
4. **Sprint Retrospective:** A meeting conducted after the Sprint to discuss what went well, what went wrong and what improvements are needed for the next Sprint.

**Sprint Planning Process:**

1. Review and select the required User Stories from the Backlog.
2. Create subtasks for the selected User Stories.
3. Start working on the assigned subtasks.
4. Update the subtasks based on work progress.
5. Complete and close the subtasks.
6. Close the User Stories once the required work is completed.

Scrum helps teams organize their work, track progress and deliver software incrementally through continuous collaboration.

---

## Q8. What is Performance Testing? Explain Load Testing, Stress Testing and Scalability Testing.

**Answer:**

Performance Testing is a type of Non-Functional Testing used to evaluate how a system performs under different workloads and operating conditions.

In Storage QA, we commonly measure the following performance metrics:

1. **IOPS:** Number of input/output operations performed per second.
2. **Throughput:** Amount of data transferred per second.
3. **Latency:** Time taken to complete an I/O operation.

**Types of Performance Testing:**

1. **Load Testing:** Checks whether the product can handle the expected workload within its supported operating limits.

2. **Stress Testing:** Checks how the product behaves when the workload exceeds normal or specified operating limits. It helps evaluate system stability and recovery.

3. **Scalability Testing:** Checks how effectively the system handles increasing workloads, users, data or resources.

**Difference:**

| Load Testing | Stress Testing | Scalability Testing |
|---|---|---|
| Tests expected workloads. | Tests beyond normal workload limits. | Tests increasing workloads or resources. |
| Checks whether performance requirements are met. | Checks system stability and recovery under excessive workloads. | Checks how performance changes as the system grows. |

**Remember:** Load Testing checks expected workloads, Stress Testing checks behaviour under excessive workloads, and Scalability Testing checks how the system performs as workloads or resources increase.

---

### Priority 3

## Q1. What is the difference between White Box, Black Box and Grey Box Testing?

**Answer:**

White Box, Black Box and Grey Box Testing are different testing methods used to identify issues or defects in software code and product functionality.

**1. White Box Testing:**

White Box Testing is a method of testing used to find issues or bugs in the software code by examining its internal logic and implementation.

The tester must have knowledge of the developer's code.

**2. Black Box Testing:**

Black Box Testing is a method of testing used to find issues or bugs in software functionality without requiring knowledge of the internal source code.

The tester focuses on the product functionality by providing inputs and verifying the expected outputs.

**3. Grey Box Testing:**

Grey Box Testing is a method of testing used to find issues in both the software code and product functionality.

The tester should have knowledge of both the internal code and product functionality.

**Difference:**

| White Box Testing | Black Box Testing | Grey Box Testing |
|---|---|---|
| Requires knowledge of internal code and logic. | Does not require knowledge of internal source code. | Requires partial knowledge of internal code and design. |
| Focuses on internal code and program flow. | Focuses on external product functionality. | Focuses on both internal implementation and external functionality. |
| Requires programming knowledge. | Mainly requires knowledge of product requirements and functionality. | Requires knowledge of both code and product functionality. |

---

## Q2. What is Equivalence Partitioning?

**Answer:**

Equivalence Partitioning is a test case design technique in which we divide the input values into different groups or partitions that are expected to behave similarly.

Instead of testing every possible input value, we select representative values from each partition and design test cases.

**Example:**

Suppose a password must contain a minimum of 8 characters and a maximum of 15 characters.

We divide the inputs into three partitions:

| Partition | Input Length | Expected Result |
|---|---|---|
| Below Valid Range | Less than 8 characters | Invalid |
| Valid Range | 8–15 characters | Valid |
| Above Valid Range | More than 15 characters | Invalid |

We can select representative values such as 6, 10 and 17 characters from these partitions for testing.

**Purpose:** Equivalence Partitioning reduces the number of test cases while providing effective input coverage.

---

## Q3. What is Boundary Value Analysis?

**Answer:**

Boundary Value Analysis is a test case design technique in which we test the boundary values of supported inputs to identify defects.

**Example:**

Suppose a password must contain a minimum of 8 characters and a maximum of 15 characters.

We test the values around both boundaries:

| Boundary | Test Values | Expected Result |
|---|---|---|
| Minimum (8) | 7, 8, 9 | Invalid, Valid, Valid |
| Maximum (15) | 14, 15, 16 | Valid, Valid, Invalid |

**Purpose:** Boundary Value Analysis helps identify defects that occur at the limits of an input range.

---

## Q4. What is Error Guessing?

**Answer:**

Error Guessing is a test case design technique in which testers use their previous experience and knowledge of the product to guess possible errors and prepare test cases.

**Example:**

Suppose a tester has previously worked on RAID functionality. Based on that experience, the tester can guess possible issues while testing RAID creation, such as creating a RAID group with fewer than the required minimum number of drives.

**Purpose:** Error Guessing helps identify defects based on the tester's experience and knowledge of the product.

---

## Q5. What is RTM? Explain Entry Criteria and Exit Criteria.

**Answer:**

**1. RTM (Requirement Traceability Matrix):**

RTM stands for **Requirement Traceability Matrix**. It is a document that maps requirements to their corresponding test cases and helps track their testing status.

It helps testers identify whether all requirements are covered by test cases and verify that the required functionality has been tested.

**2. Entry Criteria:**

Entry Criteria are the conditions that must be satisfied before starting the testing process.

**Example:** Successful installation of a build in the testing environment is an entry criterion for starting testing.

**3. Exit Criteria:**

Exit Criteria are the conditions that must be satisfied before stopping the testing process.

**Example:** When the product is free of bugs, testing can be stopped. The testing team verifies whether the required exit criteria have been met before completing testing.

---



