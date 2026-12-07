# SUBJECT 1 — TESTING
## Complete Interview Questions and Answers

---

# SECTION 1 — TESTING FUNDAMENTALS

## Q1. What is Software Testing, and why is it important?

**Answer:**

Software testing is the process of verifying and validating whether a software application or product works according to the specified requirements and expected behaviour.

The main objective of testing is to identify defects, verify functionality and ensure that the product meets quality expectations before it is released to customers.

**Why is testing important?**

1. It helps identify defects before product release.
2. It improves product quality and reliability.
3. It reduces the risk of failures in production.
4. It ensures that the product meets customer requirements.
5. It improves customer satisfaction.

**Practical example:**

Suppose a company develops a storage management application that supports RAID creation.

As a tester, I verify whether:

- RAID 0, RAID 1 and RAID 5 configurations can be created successfully.
- Invalid RAID configurations are rejected.
- RAID status is displayed correctly.
- Data remains accessible under supported operating conditions.

This ensures that the product works according to its requirements.

**Likely follow-up: What is the difference between Verification and Validation?**

- Verification checks whether we are building the product correctly according to specifications.
- Validation checks whether we are building the right product that satisfies user requirements.

---

## Q2. How is Software Testing performed? Explain the general testing process.

**Answer:**

Software testing is performed through a systematic process.

The general testing process includes:

1. **Understand Requirements:** Study the customer requirements and understand the expected functionality.
2. **Test Planning:** Decide what needs to be tested, testing scope, resources and schedule.
3. **Test Case Design:** Prepare test scenarios, test cases and test data.
4. **Test Environment Setup:** Prepare the required hardware, software and configurations.
5. **Test Execution:** Execute the test cases and observe the actual behaviour.
6. **Result Comparison:** Compare actual behaviour with expected behaviour.
7. **Defect Reporting:** Investigate failures and raise bugs when product defects are identified.
8. **Retesting and Regression:** Verify defect fixes and check whether existing functionality is affected.
9. **Test Reporting:** Prepare the execution summary and report testing status.

**Example:**

For RAID functionality testing:

- Understand the RAID requirements.
- Prepare RAID creation and failure test cases.
- Configure the test server and RAID controller.
- Create RAID configurations.
- Verify RAID status and data accessibility.
- Report any unexpected behaviour.

---

## Q3. What is Manual Testing? Explain its advantages and disadvantages.

**Answer:**

Manual testing is the process of testing a software application manually without using automation scripts to execute the test cases.

In manual testing, testers understand the requirements, prepare test cases, execute them step by step and compare actual results with expected results.

**Advantages:**

1. No automation scripting is required for execution.
2. Useful for exploratory testing.
3. Helps understand newly developed functionality.
4. Suitable for testing user interactions and visual behaviour.
5. Test cases can be modified easily during execution.

**Disadvantages:**

1. Execution takes more time.
2. Repetitive execution requires more manual effort.
3. Human errors may occur.
4. Not efficient for large regression suites.
5. Repeated execution across multiple configurations can be time-consuming.

**Practical example:**

Suppose a new RAID configuration feature is introduced.

Initially, I manually explore the feature, create different RAID configurations, verify the interface and check error messages.

This helps me understand the feature before deciding which test cases should be automated.

---

## Q4. What is Automation Testing? Explain its advantages and disadvantages.

**Answer:**

Automation testing is the process of executing test cases using automation scripts and tools instead of performing every testing step manually.

We write automation scripts to perform predefined operations, validate actual results against expected results and generate execution reports.

**Advantages:**

1. Reduces repetitive manual effort.
2. Saves execution time.
3. Improves repeatability and consistency.
4. Useful for regression testing.
5. Helps execute a large number of test cases.
6. Test execution can be integrated into CI/CD pipelines.

**Disadvantages:**

1. Initial development cost can be high.
2. Automation scripts require maintenance.
3. Scripts may fail when application functionality or interfaces change.
4. Not every test case can be automated effectively.
5. Human observation and exploratory testing are still necessary.

**Practical example:**

Suppose we have 500 RAID regression test cases.

Instead of manually executing all 500 test cases for every new firmware build, we can develop automation scripts to configure RAID, execute operations, verify results and generate reports.

---

## Q5. What is the difference between Manual Testing and Automation Testing? When do you choose each?

**Answer:**

| Manual Testing | Automation Testing |
|---|---|
| Test cases are executed manually | Test cases are executed using scripts and tools |
| No automation scripting is required for manual execution | Requires automation scripts |
| Suitable for exploratory testing | Suitable for repetitive testing |
| Generally takes more execution time | Generally faster for repeated execution |
| Human effort is required for each execution | Scripts can execute repeatedly |
| Useful for visual and user interaction checks | Useful for regression and repetitive validation |
| Less initial automation setup cost | Requires initial development and setup effort |

**When do we choose Manual Testing?**

- When testing newly introduced functionality.
- When performing exploratory testing.
- When human observation and judgement are necessary.
- When test cases are executed occasionally.
- When functionality is still changing frequently.

**When do we choose Automation Testing?**

- When test cases need repeated execution.
- When regression testing is performed frequently.
- When many test cases must be executed.
- When consistent and repeatable execution is required.
- When the functionality is stable enough for automation.

**Example:**

For a new firmware feature, I initially perform manual testing to understand its behaviour.

After successful validation, I automate stable regression scenarios such as RAID creation, drive detection and basic read/write verification.

---

## Q6. Explain White Box, Black Box and Grey Box Testing.

**Answer:**

These are three testing approaches based on how much knowledge the tester has about the internal implementation of the application.

### 1. White Box Testing

White Box Testing is a testing approach in which the internal source code, logic and implementation are examined.

The tester needs knowledge of the internal code.

It helps identify:

- Logic errors.
- Incorrect conditions.
- Code-level defects.
- Issues in internal program flow.

### 2. Black Box Testing

Black Box Testing is a testing approach in which we verify the functionality of an application without requiring knowledge of its internal source code.

We provide inputs and verify outputs against expected behaviour.

It helps identify:

- Functional defects.
- Incorrect output.
- Invalid input handling issues.
- Missing functionality.

### 3. Grey Box Testing

Grey Box Testing combines the approaches of White Box and Black Box testing.

The tester has partial knowledge of the internal implementation along with knowledge of the external functionality.

It helps validate functionality while considering selected internal system details.

**Practical example using a RAID application:**

| Testing approach | Example |
|---|---|
| White Box | Examining internal RAID configuration code and logic |
| Black Box | Selecting drives and verifying whether RAID creation succeeds |
| Grey Box | Testing RAID creation while using knowledge of controller configuration and internal logs |

**Difference:**

| Factor | White Box | Black Box | Grey Box |
|---|---|---|---|
| Internal code knowledge | Required | Not required | Partial |
| Focus | Internal logic | External functionality | Both |
| Testing approach | Code-oriented | Requirement-oriented | Combination |
| Main objective | Identify code-level defects | Identify functional defects | Identify functional and selected internal issues |

---

# SECTION 2 — SDLC AND STLC

## Q7. What is SDLC? Explain all seven stages of the Software Development Life Cycle.

**Answer:**

SDLC stands for Software Development Life Cycle.

It is the complete process followed by an organization to develop, release and maintain a software product.

According to our class notes, SDLC contains seven stages.

### 1. Idea

Every software product starts with an idea or requirement.

The requirement is identified, analysed and approved.

### 2. Design

After the idea is approved, architects and designers prepare the product architecture and design.

### 3. Coding

Developers implement the design by writing the required code.

### 4. Testing

Testers verify the developed product against requirements and identify defects.

### 5. Release

After the product is sufficiently tested and approved, it is released to customers.

### 6. Support

After release, the support team helps customers resolve product-related issues.

### 7. End of Life (EOL)

After a certain period, the product reaches the end of its life, and further development or support may no longer be provided.

**SDLC flow:**

```text
Idea
  |
Design
  |
Coding
  |
Testing
  |
Release
  |
Support
  |
End of Life
```

**What is the tester's responsibility in SDLC?**

The tester participates mainly in requirement understanding, test planning, test design, test execution, defect reporting, release validation and post-release issue investigation.

Testing should not be considered an activity that starts only after coding. Testers can contribute from the requirement and design stages.

---

## Q8. What is STLC? Explain all six stages and the tester's responsibilities.

**Answer:**

STLC stands for Software Testing Life Cycle.

It is the structured process followed by the testing team to perform software testing.

According to our class notes, STLC contains six stages.

### 1. Requirement Analysis

In this phase, testers analyse customer requirements and understand the expected functionality.

**Tester responsibilities:**

- Understand requirements.
- Review FVD/PVD documents.
- Identify testable requirements.
- Discuss unclear requirements with developers or business teams.
- Identify possible test scenarios.

### 2. Test Planning

In this phase, testers plan the complete testing activities.

We decide:

- What to test.
- What not to test.
- Testing scope and approach.
- Required test environment.
- Required resources.
- Test schedule and estimation.

### 3. Test Design

In this phase, testers prepare test scenarios and test cases.

We prepare:

- Positive test cases.
- Negative test cases.
- Test data.
- Manual test cases.
- Automation test cases, where applicable.

### 4. Test Environment Setup

In this phase, we prepare the test environment or test bed required for executing test cases.

**Tester responsibilities:**

- Configure the required hardware and software.
- Install the required build.
- Verify system readiness.
- Prepare the required configurations.

### 5. Test Execution

In this phase, testers execute the test cases on the test environment.

**Tester responsibilities:**

- Execute test cases.
- Compare actual and expected behaviour.
- Record results.
- Collect evidence and logs.
- Raise defects when product behaviour violates requirements.

### 6. Test Reporting

In this phase, testers prepare test execution reports.

Reports generally contain:

- Total test cases.
- Executed test cases.
- Passed test cases.
- Failed test cases.
- Blocked test cases.
- Defects raised.
- Current testing status.

**STLC flow:**

```text
Requirement Analysis
        |
   Test Planning
        |
    Test Design
        |
Test Environment Setup
        |
  Test Execution
        |
  Test Reporting
```

---

## Q9. What is the difference between SDLC and STLC?

**Answer:**

| SDLC | STLC |
|---|---|
| Software Development Life Cycle | Software Testing Life Cycle |
| Focuses on developing the product | Focuses on testing the product |
| Includes idea, design, coding, testing, release, support and EOL | Includes requirement analysis, planning, design, environment setup, execution and reporting |
| Involves developers, testers, architects and other teams | Primarily focuses on testing team activities |
| Produces a software product | Produces testing results, defect reports and quality evidence |

**Example:**

In SDLC, developers develop a storage management application and release it.

In STLC, testers analyse the requirements, prepare test cases, configure the test environment, execute test cases and report defects.

---

# SECTION 3 — BUILD AND TESTING WORKFLOW

## Q10. What is a Build? What are DUT and SUT?

**Answer:**

### Build

A build is a particular working version of software or firmware created by developers.

Whenever developers implement new functionality, fix defects or modify existing code, they generate a new build and release it to the testing team.

For software, source code is compiled into executable files.

For hardware products, firmware is commonly provided as a binary file.

### DUT — Device Under Test

DUT means Device Under Test.

It is the hardware device on which we perform testing.

Example: An NVMe SSD, RAID controller or storage enclosure.

### SUT — System Under Test

SUT means System Under Test.

It is the complete system or software application that we are testing.

Example: A complete enterprise storage system containing controllers, drives and management software.

---

## Q11. How do developers release a build, and how does a tester receive and install it?

**Answer:**

Developers release builds through different channels depending on the organization's development and release process.

According to our notes, builds can be shared through:

1. JIRA tools.
2. Shared servers.
3. Jenkins.
4. Shared folders.
5. Email.

**Tester workflow:**

1. Receive the build from the development team.
2. Identify the build version and associated changes.
3. Understand whether the build contains new features, defect fixes or existing functionality changes.
4. Identify impacted test cases.
5. Prepare the test environment.
6. Install the build on the DUT/SUT.
7. Verify that the build is installed correctly.
8. Perform basic smoke testing.
9. Continue with the planned test execution if the build is suitable.

**Example:**

Suppose a firmware developer fixes an NVMe drive initialization defect and provides a new firmware build.

As a tester, I install the new firmware on the test drive and execute the relevant test cases to verify whether the issue has been resolved.

---

## Q12. Explain the complete testing workflow from receiving a new build to reporting test results.

**Answer:**

The testing workflow is:

1. **Receive the Build:** Developers release a new software or firmware build.
2. **Understand Changes:** Identify new functionality, defect fixes and modifications.
3. **Impact Analysis:** Identify test cases affected by the changes.
4. **Prepare Test Plan:** Select the required test cases for the release.
5. **Prepare Test Environment:** Configure the required testbed and verify DUT/SUT readiness.
6. **Install the Build:** Install the received build.
7. **Perform Smoke Testing:** Verify basic build stability.
8. **Execute Test Cases:** Run the planned test cases.
9. **Compare Results:** Compare actual behaviour with expected behaviour.
10. **Raise Defects:** Report product defects with reproduction steps and evidence.
11. **Verify Fixes:** Perform retesting and regression testing when a new build is provided.
12. **Prepare Test Report:** Share the execution status and outstanding defects.

**How do you mark a test case PASS or FAIL?**

- PASS: Actual behaviour matches the expected behaviour.
- FAIL: Actual behaviour differs from the expected behaviour.

We should not mark a test case as failed merely because an automation script or test environment has an issue. We must investigate the failure first.

---

## Q13. How do you identify whether a test failure is caused by a Script Issue, Setup Issue or Product Issue?

**Answer:**

Whenever a test case fails, we should not immediately conclude that the product has a defect.

First, we investigate the failure source.

### 1. Script Issue

A script issue occurs when the automation script itself is incorrect.

Examples:

- Incorrect command.
- Wrong input parameters.
- Incorrect validation logic.
- Wrong expected result defined in the script.

**Investigation:**

- Review the automation script.
- Verify the input parameters.
- Execute the same operation manually where possible.
- Correct the script if the product works correctly.

### 2. Setup Issue

A setup issue occurs when the test environment is not configured correctly.

Examples:

- Incorrect hardware connections.
- Missing device configuration.
- Incorrect testbed settings.
- Required services not running.

**Investigation:**

- Verify the test environment.
- Check hardware connections.
- Verify the configuration.
- Correct the environment and execute the test again.

### 3. Product Issue

A product issue occurs when the product does not behave according to the expected requirements even though the script and setup are correct.

**Investigation:**

- Verify the requirement.
- Reproduce the issue.
- Execute the operation manually if required.
- Collect relevant logs and evidence.
- Raise a defect with complete reproduction steps.

**Summary:**

| Failure Type | Investigation |
|---|---|
| Script Issue | Validate automation code and execution logic |
| Setup Issue | Validate test environment and configuration |
| Product Issue | Validate product functionality against requirements |

---

# SECTION 4 — TEST CASE DESIGN AND DOCUMENTATION

## Q14. What is a Test Scenario and what is a Test Case? Explain the difference.

**Answer:**

### Test Scenario

A Test Scenario is a high-level description of a functionality that needs to be tested.

It defines what functionality we need to verify.

### Test Case

A Test Case is a detailed set of instructions used to verify whether a particular functionality works according to the expected behaviour.

**Example: Google Chrome Refresh Functionality**

Test Scenario:

Verify Google Chrome refresh functionality.

Test Case:

| Field | Details |
|---|---|
| Test Case ID | TC_CHROME_001 |
| Summary | Verify that Chrome refreshes the currently opened webpage |
| Preconditions | Chrome is installed and can be launched. A valid website is accessible, and network connectivity is available. |
| Steps | 1. Open Chrome. 2. Navigate to a valid website. 3. Wait for the webpage to load. 4. Click the Refresh button. |
| Expected Behavior | The currently opened webpage should refresh successfully without browser errors. |
| Actual Result/Behavior | Not executed yet. |
| Status | Not Executed |

**Difference:**

| Test Scenario | Test Case |
|---|---|
| High-level description | Detailed verification procedure |
| Defines what to test | Defines how to test |
| Can contain multiple test cases | Covers a specific test condition |
| Focuses on functionality | Focuses on verification and execution |

---

## Q15. How do you write test cases using an FVD/PVD document?

**Answer:**

A Functional Verification Document (FVD) or Product Verification Document (PVD) contains detailed information about product functionality, requirements and expected behaviour.

As a tester, I refer to these documents to understand the functionality and prepare appropriate test cases.

**Process:**

1. Read and understand the FVD/PVD.
2. Identify all product functionalities.
3. Identify requirements and expected behaviours.
4. Prepare high-level test scenarios.
5. Derive positive and negative test cases.
6. Identify preconditions for each test case.
7. Write detailed execution steps.
8. Define expected behaviour.
9. Assign a unique Test Case ID.
10. Keep actual result and status fields ready for execution.
11. Review test cases for requirement coverage.
12. Map requirements to test cases using RTM.

**Example: RAID 5 Functionality**

Suppose the FVD specifies that RAID 5 supports three or more compatible drives.

Test Scenario:

Verify RAID 5 creation functionality.

Derived Test Cases:

- Verify RAID 5 creation using three compatible drives.
- Verify RAID 5 creation using four compatible drives.
- Verify RAID 5 creation with fewer than three drives.
- Verify RAID 5 creation is rejected when no drives are selected.
- Verify RAID status after successful creation.
- Verify RAID behaviour when one member drive fails.

Each test case should contain all mandatory test-case fields.

---

## Q16. What are the mandatory fields of a Test Case? Explain each field.

**Answer:**

A Test Case is a documented procedure used to verify whether a product functionality works according to expected behaviour.

Our test-case format contains seven mandatory fields.

### 1. Test Case ID

A unique identifier assigned to every test case.

Example: `TC_RAID_001`

### 2. Summary

A brief description of what functionality we are testing.

Example: Verify RAID 5 creation using three compatible drives.

### 3. Preconditions

Conditions that must be satisfied before executing the test case.

Examples:

- Test environment should be ready.
- Required hardware should be available.
- Required firmware should be installed.
- User should have necessary permissions.
- Required configuration should be completed.

### 4. Steps

Step-by-step instructions that the tester follows while executing the test case.

Example:

1. Open RAID management utility.
2. Select three compatible drives.
3. Select RAID 5.
4. Submit the configuration.
5. Verify RAID Group status.

### 5. Expected Behavior

The behaviour that should occur according to product requirements.

Example: RAID 5 should be created successfully and enter the expected healthy state.

### 6. Actual Result/Behavior

The behaviour actually observed when the test case is executed.

For an unexecuted test case, record:

`Not executed yet.`

Never invent an actual result.

### 7. Status

The final execution status based on the comparison between expected and actual behaviour.

| Status | Meaning |
|---|---|
| Not Executed | Test case has not been executed |
| In Progress | Test execution is ongoing |
| PASS | Actual behaviour matches expected behaviour |
| FAIL | Actual behaviour differs from expected behaviour |
| BLOCKED | Test cannot be executed because of an unmet precondition or dependency |
| N/A | Test case is not applicable to the current configuration |

**Complete Test Case Example:**

| Field | Details |
|---|---|
| Test Case ID | TC_RAID_001 |
| Summary | Verify RAID 5 creation |
| Preconditions | Three compatible drives are available. RAID Controller is detected and healthy. Required permissions are available. |
| Steps | 1. Open RAID management utility. 2. Select three available drives. 3. Select RAID 5. 4. Submit configuration. 5. Check RAID Group status. |
| Expected Behavior | RAID 5 should be created successfully and enter the expected healthy state. |
| Actual Result/Behavior | Not executed yet. |
| Status | Not Executed |

**Important interview point:**

Expected behaviour is defined before execution.

Actual behaviour is recorded after execution.

We should never copy the expected result into the actual result without executing the test case.

---

## Q17. What is Positive Testing and Negative Testing? Why do we perform both?

**Answer:**

### Positive Testing

Positive testing is performed by providing valid inputs and verifying whether the product works as expected.

Example:

If a password supports 8 to 15 characters, enter a valid password containing 10 characters.

Expected result: The password should be accepted.

### Negative Testing

Negative testing is performed by providing invalid inputs and verifying whether the product handles them correctly.

Example:

For a password that supports 8 to 15 characters, provide:

- 5 characters.
- 20 characters.
- Empty input.

Expected result: Invalid inputs should be rejected, and the application should remain stable.

We perform both types of testing to verify normal functionality and incorrect input handling.

---

## Q18. What is a Test Plan? What is a Master Test Suite?

**Answer:**

### Test Plan

A Test Plan is a document that describes the testing activities planned for a particular release or testing cycle.

It defines what needs to be tested during that testing cycle.

A Test Plan generally includes:

- Testing scope.
- Testing objectives.
- Selected test cases.
- Test environment.
- Resources.
- Test schedule.
- Entry and exit criteria.
- Expected testing deliverables.

### Master Test Suite

A Master Test Suite is the central collection of test cases maintained for a product.

It contains test cases covering different product functionalities.

For example, an enterprise storage product may have test cases for:

- RAID functionality.
- Drive detection.
- Performance testing.
- Firmware testing.
- Compatibility testing.
- Fault recovery.

For a particular release, we select the required test cases from the Master Test Suite and include them in the Test Plan.

---

## Q19. What is the difference between Test Suite, Test Cycle and Release Test Cycle?

**Answer:**

### 1. Test Suite

A Test Suite is a collection of multiple related test cases.

Example: RAID Test Suite containing RAID creation, RAID rebuild and degraded-state test cases.

### 2. Test Cycle

A Test Cycle is a collection of test cases selected for a particular testing execution.

We select the required test cases from the Master Test Suite and execute them during the cycle.

### 3. Release Test Cycle

A Release Test Cycle is the execution of selected test cases for a particular product release.

**Example:**

Suppose we have 100 test cases.

**Release 1:**

- Create Release 1 Test Cycle.
- Execute the selected test cases.
- Record PASS/FAIL results.
- Report defects.

**Release 2:**

- Create a new Release 2 Test Cycle.
- Select the required test cases.
- Execute them again.
- Update execution results.

The purpose is to maintain execution history and track product quality across releases.

---

# SECTION 5 — TEST CASE WRITING TECHNIQUES

## Q20. What is Equivalence Partitioning? Explain with an example.

**Answer:**

Equivalence Partitioning is a test case design technique in which we divide input values into different groups or partitions.

Values in the same partition are expected to behave similarly.

Instead of testing every possible input, we select representative values from each partition.

**Example:**

Suppose a password must contain a minimum of 8 characters and a maximum of 15 characters.

We divide the inputs into three partitions.

| Partition | Input | Expected Result |
|---|---|---|
| Below range | Less than 8 characters | Invalid |
| Valid range | 8–15 characters | Valid |
| Above range | More than 15 characters | Invalid |

We select representative values from each partition and execute test cases.

**Why do we use it?**

It helps reduce the number of test cases while maintaining useful input coverage.

---

## Q21. What is Boundary Value Analysis? Explain with an example.

**Answer:**

Boundary Value Analysis is a test case design technique in which we test values at and around the minimum and maximum supported limits.

Defects commonly occur near boundaries because of incorrect conditions or limit handling.

**Example:**

Suppose the valid password length is 8 to 15 characters.

We test:

| Input Length | Expected Result |
|---|---|
| 7 | Invalid |
| 8 | Valid |
| 9 | Valid |
| 14 | Valid |
| 15 | Valid |
| 16 | Invalid |

This helps identify defects at the minimum and maximum supported limits.

**Difference between Equivalence Partitioning and Boundary Value Analysis:**

- Equivalence Partitioning divides inputs into groups and tests representative values.
- Boundary Value Analysis focuses on values at and around the boundaries of those groups.

---

## Q22. What is Error Guessing?

**Answer:**

Error Guessing is a test case design technique in which testers use their previous experience and knowledge to predict possible failure conditions.

It does not depend on a fixed mathematical technique. The tester uses experience to identify situations where the product may fail.

**Example: RAID functionality**

Suppose I have previous experience testing RAID configurations.

I know that RAID 5 requires a minimum number of compatible drives.

Based on that experience, I can design negative test cases such as:

- Attempt RAID 5 creation with insufficient drives.
- Attempt RAID creation without selecting any drives.
- Attempt to use an unsupported drive configuration.
- Verify RAID behaviour after a member drive failure.

This helps identify issues that may not be covered through normal test case design techniques.

---

## Practical Test Case Exercise — Elevator

**Question: Write five positive and five negative test cases for an elevator.**

**Assumptions:**

- The elevator serves floors 1 to 10.
- The elevator is in normal operating mode.
- Test execution is performed in an approved test environment.
- Safety-related fault tests are performed using approved simulation methods, not by creating unsafe real-world conditions.

### A. Positive Test Cases

#### TC01 — Verify Elevator Moves to a Valid Selected Floor

| Field | Details |
|---|---|
| Test Case ID | ELEVATOR_TC_001 |
| Summary | Verify elevator moves to a valid selected destination floor |
| Preconditions | Elevator is operational and currently at floor 1. |
| Steps | 1. Enter the elevator. 2. Press floor 5. 3. Wait for elevator movement. 4. Observe the destination floor. |
| Expected Behavior | Elevator should move to floor 5 and stop correctly. |
| Actual Result/Behavior | Not executed yet. |
| Status | Not Executed |

#### TC02 — Verify Elevator Responds to an Upward Call Request

| Field | Details |
|---|---|
| Test Case ID | ELEVATOR_TC_002 |
| Summary | Verify elevator responds to an upward floor call |
| Preconditions | Elevator is operational and located below the requested floor. |
| Steps | 1. Stand at a floor below the elevator. 2. Press the Up button. 3. Wait for the elevator. 4. Observe its response. |
| Expected Behavior | Elevator should respond to the upward request and arrive according to the configured dispatch logic. |
| Actual Result/Behavior | Not executed yet. |
| Status | Not Executed |

#### TC03 — Verify Door Open Functionality

| Field | Details |
|---|---|
| Test Case ID | ELEVATOR_TC_003 |
| Summary | Verify elevator doors open when the Open button is pressed |
| Preconditions | Elevator is stationary at a floor with doors closed. |
| Steps | 1. Enter the elevator after it stops. 2. Press the Door Open button. 3. Observe the doors. |
| Expected Behavior | Doors should open successfully while the elevator is stationary at the floor. |
| Actual Result/Behavior | Not executed yet. |
| Status | Not Executed |

#### TC04 — Verify Door Close Functionality

| Field | Details |
|---|---|
| Test Case ID | ELEVATOR_TC_004 |
| Summary | Verify elevator doors close when the Close button is pressed |
| Preconditions | Elevator is stationary at a floor with doors open and no obstruction present. |
| Steps | 1. Press the Door Close button. 2. Observe the doors. 3. Verify the door-closed indicator. |
| Expected Behavior | Doors should close correctly, and the door-closed status should be indicated. |
| Actual Result/Behavior | Not executed yet. |
| Status | Not Executed |

#### TC05 — Verify Multiple Floor Requests

| Field | Details |
|---|---|
| Test Case ID | ELEVATOR_TC_005 |
| Summary | Verify elevator handles multiple valid floor requests |
| Preconditions | Elevator is operational and multiple floor destinations are available. |
| Steps | 1. Enter the elevator. 2. Select multiple valid floors. 3. Observe the elevator movement. 4. Verify each requested floor is served according to the configured control logic. |
| Expected Behavior | Elevator should process all valid floor requests according to its configured dispatch logic. |
| Actual Result/Behavior | Not executed yet. |
| Status | Not Executed |

### B. Negative Test Cases

#### TC06 — Verify Invalid Floor Request Handling

| Field | Details |
|---|---|
| Test Case ID | ELEVATOR_TC_006 |
| Summary | Verify elevator rejects an unavailable floor request |
| Preconditions | Elevator supports floors 1 to 10. An approved test interface is available to submit an out-of-range request. |
| Steps | 1. Submit a request for floor 11 through the approved test interface. 2. Observe the system response. |
| Expected Behavior | The invalid floor request should be rejected and should not cause unexpected elevator movement. |
| Actual Result/Behavior | Not executed yet. |
| Status | Not Executed |

#### TC07 — Verify Overload Protection

| Field | Details |
|---|---|
| Test Case ID | ELEVATOR_TC_007 |
| Summary | Verify elevator handles load above its rated capacity |
| Preconditions | Elevator is operational, and its rated load capacity is known. |
| Steps | 1. Use an approved test load in a controlled environment. 2. Increase the load above the rated capacity. 3. Observe the elevator response. |
| Expected Behavior | Overload detection should activate an appropriate alert, and the elevator should prevent movement according to its safety requirements. |
| Actual Result/Behavior | Not executed yet. |
| Status | Not Executed |

#### TC08 — Verify Door Obstruction Handling

| Field | Details |
|---|---|
| Test Case ID | ELEVATOR_TC_008 |
| Summary | Verify elevator detects an obstruction while closing doors |
| Preconditions | Elevator is stationary at a floor, and the door obstruction detection system is operational. |
| Steps | 1. Initiate door closing. 2. Use an approved test object to simulate obstruction. 3. Observe the door response. |
| Expected Behavior | The obstruction detection mechanism should respond, and the doors should reopen or remain open according to the safety design. |
| Actual Result/Behavior | Not executed yet. |
| Status | Not Executed |

#### TC09 — Verify Elevator Movement Is Prevented When Door Interlock Is Not Satisfied

| Field | Details |
|---|---|
| Test Case ID | ELEVATOR_TC_009 |
| Summary | Verify elevator does not move when the door-closed safety condition is not satisfied |
| Preconditions | Elevator is in an approved safety test environment. Door interlock status can be simulated through the authorized diagnostic interface. |
| Steps | 1. Simulate an unsafe door-interlock condition using the approved method. 2. Submit a floor request. 3. Observe elevator movement and system status. |
| Expected Behavior | Elevator movement should be prevented, and the appropriate fault or safety status should be reported. |
| Actual Result/Behavior | Not executed yet. |
| Status | Not Executed |

#### TC10 — Verify Elevator Handles Power Interruption

| Field | Details |
|---|---|
| Test Case ID | ELEVATOR_TC_010 |
| Summary | Verify elevator responds safely during a power interruption |
| Preconditions | Elevator is in a controlled test environment with an approved power-failure simulation method. |
| Steps | 1. Start the elevator under approved test conditions. 2. Simulate a power interruption using the authorized procedure. 3. Observe the emergency response. 4. Verify recovery behaviour after power restoration. |
| Expected Behavior | Elevator should follow its specified power-failure safety procedure. Emergency functions and recovery should behave according to product requirements. |
| Actual Result/Behavior | Not executed yet. |
| Status | Not Executed |

**Test Case Execution Summary:**

| Metric | Count |
|---|---:|
| Total Test Cases | 10 |
| Positive Test Cases | 5 |
| Negative Test Cases | 5 |
| Executed | 0 |
| Passed | 0 |
| Failed | 0 |
| Not Executed | 10 |

Note: These are designed examples, not executed test results.

---

# SECTION 6 — FUNCTIONAL TESTING

## Q23. What is DVT and FVT? Explain the difference.

**Answer:**

### DVT — Design Verification Testing

DVT stands for Design Verification Testing.

It is performed to verify whether the implemented product or design meets the defined design requirements and specifications.

It helps identify design-related issues.

### FVT — Functional Verification Testing

FVT stands for Functional Verification Testing.

It is performed to verify the product functionality against expected behaviour and functional requirements.

We test the available functionality and verify whether the product works as expected.

**Difference:**

| DVT | FVT |
|---|---|
| Design Verification Testing | Functional Verification Testing |
| Verifies design requirements | Verifies functional requirements |
| Focuses on design correctness | Focuses on product functionality |

---

## Q24. Explain Unit Testing, Integration Testing and System Testing.

**Answer:**

### 1. Unit Testing

Unit testing is also called Code Level Testing.

In unit testing, developers test individual units of source code before integrating them into the complete application.

It helps identify issues at the individual code-unit level.

### 2. Integration Testing

Integration testing is a testing level in which individual modules or components are combined and tested as a group.

It helps identify issues related to communication and interaction between different modules.

Both developers and testers can perform integration testing.

### 3. System Testing

System testing is a testing level in which we test the complete product or system.

We verify end-to-end functionality and customer use cases.

**Example:**

For a storage system, we verify whether controllers, RAID configuration, volumes and host connectivity work together correctly.

**Difference:**

| Unit Testing | Integration Testing | System Testing |
|---|---|---|
| Tests individual code units | Tests combined modules | Tests the complete system |
| Mainly performed by developers | Developers and testers | Testing team |
| Code-level testing | Module interaction testing | Complete system functionality |

---

## Q25. What is Regression Testing? What is Retesting? Explain the difference.

**Answer:**

### Regression Testing

Regression testing is performed to ensure that existing functionalities are not affected by recent code changes or bug fixes.

Whenever developers provide a new build containing changes, testers execute regression test cases to confirm that other functionalities are still working correctly.

### Retesting

Retesting is performed by executing previously failed test cases on a new build to verify whether the reported defects have been fixed.

It is also called defect verification or bug verification.

**Example:**

Suppose we execute 1,000 test cases:

- 700 test cases pass.
- 300 test cases fail.

We raise bugs for the failed test cases.

After developers provide a new build:

- We perform retesting on the failed test cases.
- We perform regression testing to ensure existing functionalities are not affected.

**Difference:**

| Regression Testing | Retesting |
|---|---|
| Checks whether existing functionality is affected by changes | Checks whether previously failed test cases now pass |
| Covers impacted and existing functionality | Covers specific failed test cases |
| Performed after changes or bug fixes | Performed after a defect fix |
| Focuses on unintended side effects | Focuses on defect verification |

---

## Q26. What is Smoke Testing and Sanity Testing? Explain the difference.

**Answer:**

### Smoke Testing

Smoke testing is performed after installing a new software build to verify whether the basic functionalities are working.

It is also called Build Verification Testing.

The purpose is to check whether the build is stable enough for further testing.

**Example:**

After installing a new build:

1. Verify that the application launches.
2. Verify that login works.
3. Verify that basic functionality works.
4. Confirm that the build is suitable for further testing.

### Sanity Testing

Sanity testing is performed to verify specific changes or fixes when there is limited time for testing.

We select important test cases based on changes, fixes and affected functionalities.

**Difference:**

| Smoke Testing | Sanity Testing |
|---|---|
| Performed on a new build | Performed to verify specific changes or fixes |
| Checks basic build stability | Checks selected functionality |
| Broad but shallow testing | Narrow and focused testing |
| Helps decide whether further testing can continue | Helps verify whether the specific change works |

---

## Q27. Explain Compatibility Testing, Adhoc Testing and Monkey Testing.

**Answer:**

### 1. Compatibility Testing

Compatibility testing verifies whether a product works correctly across different hardware configurations, operating systems, software versions and environments.

**Example:**

Testing a storage application on different server models, operating systems and hardware configurations.

### 2. Adhoc Testing

Adhoc testing is an unplanned testing approach performed without formal test planning or detailed test documentation.

Testers use their experience and knowledge to identify additional issues.

**Example:**

After completing assigned test cases, a tester explores different application operations to identify unexpected defects.

### 3. Monkey Testing

Monkey testing is a testing approach in which random inputs or actions are performed to identify unexpected application behaviour.

The tester does not necessarily follow predefined test cases.

**Difference:**

| Adhoc Testing | Monkey Testing |
|---|---|
| Based on tester experience | Based on random inputs or actions |
| Tester decides what to explore | Inputs or actions may be generated randomly |
| Often follows tester judgement | Focuses on unexpected random behaviour |

---

## Q28. What is Acceptance Testing? Explain Alpha Testing and Beta Testing.

**Answer:**

Acceptance Testing is a level of testing performed to verify whether a product meets customer requirements and acceptance criteria and is suitable for acceptance.

It focuses on whether the product satisfies user and business needs.

Two types of acceptance testing are:

### 1. Alpha Testing

Alpha Testing is a type of acceptance testing performed in the developer's testing environment by people outside the development organization.

These may include:

- Potential users.
- Customer representatives.
- Independent testing teams.

The purpose is to identify defects and collect feedback before wider external release.

**Example:**

Suppose our company develops an Enterprise Storage Array.

1. The development team completes product development.
2. The internal QA team completes initial testing.
3. Customer representatives visit the development/testing facility.
4. They execute their test cases on the storage array.
5. They verify the product against their requirements.
6. They report issues and provide feedback.

This is Alpha Testing.

### 2. Beta Testing

Beta Testing is a type of acceptance testing performed at an external environment by potential or existing users/customers or other roles outside the development organization.

The product is provided to selected customers or users so they can evaluate it under their actual operating conditions and provide feedback.

**Example:**

Suppose our company develops an Enterprise Storage Array.

1. Alpha Testing is completed.
2. A beta version is provided to selected customers.
3. Customers install the storage array in their own environment.
4. They connect their servers and configure storage.
5. They execute actual workloads.
6. They monitor performance, reliability and functionality.
7. They report issues and provide feedback.

This is Beta Testing.

**Difference:**

| Feature | Alpha Testing | Beta Testing |
|---|---|---|
| Testing location | Developer's testing environment | External/customer environment |
| Who performs it? | Potential users, customer representatives or independent test teams | Potential or existing users/customers |
| Environment | Controlled developer environment | External operational environment |
| Main purpose | Identify defects and gather early feedback | Validate user needs and real-world behaviour |
| Product stage | Generally before beta testing | Generally after alpha testing and before wider release |

---

# SECTION 7 — NON-FUNCTIONAL TESTING

## Q29. What is Non-Functional Testing? Explain the difference between Functional and Non-Functional Testing.

**Answer:**

Functional testing verifies whether the product works according to the functional requirements.

It checks what the system is supposed to do.

Non-functional testing verifies how the product behaves under different conditions.

It focuses on quality attributes such as performance, security and scalability.

**Examples of Functional Testing:**

- RAID creation.
- Login functionality.
- Volume creation.
- LUN mapping.
- Firmware update functionality.

**Examples of Non-Functional Testing:**

- Performance testing.
- Load testing.
- Stress testing.
- Security testing.
- Scalability testing.

**Difference:**

| Functional Testing | Non-Functional Testing |
|---|---|
| Verifies what the product does | Verifies how the product performs |
| Based on functional requirements | Based on non-functional requirements |
| Checks features and functionality | Checks performance and quality attributes |
| Example: RAID creation | Example: RAID performance under workload |

---

## Q30. What is Performance Testing? Explain Load Testing and Stress Testing.

**Answer:**

Performance testing is a type of non-functional testing in which we verify the performance of a product or system under different workloads.

It helps evaluate how the system behaves under expected and excessive workloads.

### 1. Load Testing

Load testing is performed to verify whether a product can handle workloads within its supported limits.

**Example:**

If an application supports 1,000 concurrent users, we execute a workload with 1,000 users and verify its performance.

### 2. Stress Testing

Stress testing is performed by applying workloads beyond the supported level to check how the product behaves under excessive load.

**Example:**

If an application supports 1,000 concurrent users, we increase the workload to 1,500 users and observe how the system behaves.

**Difference:**

| Load Testing | Stress Testing |
|---|---|
| Workload is within supported limits | Workload is above supported limits |
| Checks normal performance | Checks behaviour under excessive load |
| Verifies supported capacity | Helps identify breaking points and stability issues |

---

## Q31. What is Security Testing and Scalability Testing?

**Answer:**

### Security Testing

Security testing verifies whether a software product or system is protected against security vulnerabilities and unauthorized access.

It helps ensure that data and system functionality are protected.

Examples:

- Verifying user authentication.
- Checking access permissions.
- Testing unauthorized access attempts.
- Verifying that sensitive data is protected.
- Checking session handling.

### Scalability Testing

Scalability testing verifies whether a system can handle an increase in workload, users, data or resources without unacceptable performance degradation.

**Example:**

Suppose a storage system normally handles 100 client workloads.

We gradually increase the workload to 200 and 500 clients and observe how the system handles the additional load.

The objective is to understand whether the system can scale while maintaining acceptable performance.

---

# SECTION 8 — BUG LIFE CYCLE AND DEFECT MANAGEMENT

## Q32. What is a Bug/Defect? Explain the complete Bug Life Cycle.

**Answer:**

A bug is a deviation from the expected behaviour of a software product.

Whenever a test case fails because actual behaviour differs from expected behaviour, we investigate the failure and identify whether it is a product defect.

The Bug Life Cycle describes the different stages through which a defect passes until it is resolved.

### Bug Life Cycle

```text
         Test Case Execution
                 |
              PASS/FAIL
                 |
             Raise Bug
                 |
                NEW
                 |
                OPEN
                 |
              ASSIGNED
                 |
             IN PROGRESS
                 |
               FIXED
                 |
          Tester Verification
                 |
           +-----+-----+
           |           |
        Verified    Not Fixed
           |           |
         CLOSED     REOPENED
                       |
                    Developer
```

### Explanation of Bug States

1. **New:** Tester identifies and reports the defect.
2. **Open:** Defect is reviewed and accepted for investigation.
3. **Assigned:** Bug is assigned to the responsible developer.
4. **In Progress:** Developer investigates the defect.
5. **Fixed:** Developer implements a fix and provides a new build.
6. **Tester Verification:** Tester executes the failed test case again.
7. **Closed:** If the issue is resolved, tester closes the bug.
8. **Reopened:** If the issue still exists, tester reopens the bug and assigns it back to the developer.

The exact workflow and state names can vary depending on the organization's defect tracking tool.

---

## Q33. What do the bug resolutions Duplicate, Invalid, Won't Fix, Deferred and Cannot Reproduce mean?

**Answer:**

### 1. Duplicate

If the same issue has already been reported by another tester or engineer, the new report can be marked Duplicate.

Example:

Two testers report the same login failure. The second report is linked to the existing defect.

### 2. Invalid

If the reported behaviour does not violate the requirement or is not a valid product defect, it can be marked Invalid.

### 3. Won't Fix

If the development team decides not to fix a reported issue, it can be marked Won't Fix.

This may happen when the issue is accepted, has very low impact or is outside the planned product scope.

### 4. Deferred

If the bug is valid but the team plans to fix it in a future release, it can be marked Deferred for the current release.

### 5. Cannot Reproduce

If the developer cannot reproduce the issue using the provided steps or environment, the defect may be marked Cannot Reproduce.

In this situation, testers should provide additional logs, steps and environment information.

---

## Q34. What are the different fields of a Bug Report? How do you report a defect?

**Answer:**

A Bug Report contains the information required to understand, reproduce and investigate a defect.

Important fields include:

1. **Project:** Project in which the defect is identified.
2. **Issue Type:** Bug.
3. **Summary:** Short description of the issue.
4. **Description:** Detailed explanation of the defect.
5. **Steps to Reproduce:** Step-by-step procedure to reproduce the problem.
6. **Expected Result:** Expected behaviour.
7. **Actual Result:** Actual observed behaviour.
8. **Assignee:** Developer responsible for investigating and fixing the bug.
9. **Environment:** Testbed configuration in which the issue occurred.
10. **Build Version:** Software or firmware build where the defect was observed.
11. **Attachment:** Screenshots, logs and supporting evidence.
12. **Priority:** Urgency with which the issue needs to be fixed.
13. **Severity:** Impact of the defect on product functionality.

**How do you report a defect?**

1. Execute the test case and identify unexpected behaviour.
2. Reproduce the issue.
3. Verify the expected behaviour from the requirements.
4. Collect logs and evidence.
5. Check whether a similar defect already exists.
6. Create a new defect in the tracking tool.
7. Provide clear reproduction steps.
8. Include expected and actual results.
9. Attach supporting evidence.
10. Assign the defect through the agreed workflow.

**Example attachments:**

- Script logs.
- System logs.
- Dump logs.
- Screenshots.
- Diagnostic information.

JIRA is one example of a defect tracking tool.

---

## Q35. What is the difference between Priority and Severity?

**Answer:**

### Priority

Priority indicates how urgently a developer needs to fix a defect.

It is mainly determined based on business importance and the urgency of the issue.

Priority levels mentioned in our notes:

1. Blocker.
2. Critical.
3. Major.
4. Minor.
5. Trivial.

### Severity

Severity indicates how seriously a defect affects product functionality.

According to our notes:

- Severity 1 – Highest.
- Severity 5 – Lowest.

**Difference:**

| Priority | Severity |
|---|---|
| Indicates urgency of fixing the bug | Indicates impact of the bug |
| Usually determined with business and project input | Usually assessed based on technical and functional impact |
| Helps decide fixing order | Helps understand seriousness |
| Blocker, Critical, Major, Minor, Trivial | Severity 1 to 5 in the notes |

**Examples of different combinations:**

**1. High Priority – High Severity**

A production payment system is unable to process transactions.

It has a major business and functional impact and requires immediate fixing.

**2. Low Priority – Low Severity**

A minor spelling mistake appears on a rarely used screen.

It has minimal impact and can be fixed later.

**3. High Priority – Low Severity**

An incorrect company logo is displayed on the main homepage immediately before an important product launch.

The technical impact is small, but the business urgency is high.

**4. Low Priority – High Severity**

A rarely used, isolated feature has a serious crash defect, but the feature is scheduled for retirement and the business has formally accepted the risk.

**Important:** Priority and severity are assessed based on actual business context and product impact. They are not always directly proportional.

---

# SECTION 9 — REQUIREMENT TRACEABILITY MATRIX (RTM)

## Q36. What is a Requirement Traceability Matrix? Why do we use it?

**Answer:**

A Traceability Matrix is also called a Requirement Traceability Matrix (RTM).

It is a document that maps requirements to their corresponding test scenarios and test cases.

We use it to:

1. Verify whether all requirements are covered.
2. Identify missing test cases.
3. Track test execution status.
4. Identify which functionality is affected by a failure.
5. Ensure requirement coverage.
6. Support impact analysis when requirements change.

**Example:**

| Requirement | Test Cases | Execution Status |
|---|---|---|
| RAID creation | TC01, TC02, TC03 | TC01 PASS, TC02 PASS, TC03 FAIL |
| Drive detection | TC04, TC05 | TC04 PASS, TC05 PASS |
| LUN mapping | TC06, TC07 | TC06 FAIL, TC07 Not Executed |

Using the RTM, we can identify which requirements have passed, failed or remain unexecuted.

**How is RTM useful during requirement changes?**

Suppose a new requirement is introduced for RAID rebuild behaviour.

Using the RTM, we can identify the related test cases and add or update them to ensure the new requirement is covered.

---

# SECTION 10 — ENTRY AND EXIT CRITERIA

## Q37. What are Entry Criteria and Exit Criteria?

**Answer:**

### Entry Criteria

Entry criteria are the conditions that must be satisfied before starting a testing activity.

Examples:

- Build should be successfully installed.
- Test environment should be ready.
- Required hardware and software configurations should be available.
- Required test cases should be prepared.
- Test data should be available.
- Required resources and permissions should be available.

### Exit Criteria

Exit criteria are the conditions that must be satisfied before completing a testing activity or release test cycle.

Examples:

- Planned test cases should be executed.
- Execution results should be documented.
- Critical defects should be resolved or formally accepted.
- Required regression testing should be completed.
- Testing reports should be prepared.
- Testing objectives should be achieved.

**Example:**

Suppose a release contains 1,000 planned test cases.

Before starting testing, we verify the build, test environment and test cases.

Before completing testing, we review executed test cases, failed cases, outstanding defects and the agreed release criteria.

Testing should be considered complete only when the defined exit criteria are satisfied or formally accepted by the responsible stakeholders.

---

# SECTION 11 — SOFTWARE DEVELOPMENT MODELS

## Q38. Explain Waterfall Model, V-Model and Agile Model. What are their differences?

**Answer:**

### 1. Waterfall Model

Waterfall is a sequential software development model.

We complete one phase before moving to the next phase.

The stages are:

1. Idea.
2. Design.
3. Coding.
4. Testing.
5. Release.
6. Support.
7. End of Life.

Testing generally happens after the development phase is completed.

### 2. V-Model

V-Model stands for Verification and Validation Model.

It is a development model in which each development phase has a corresponding testing phase.

The left side focuses on verification and development activities.

The right side focuses on corresponding testing and validation activities.

Typical relationships include:

| Development Phase | Corresponding Testing Phase |
|---|---|
| Requirements analysis | Acceptance Testing |
| System design | System Testing |
| High-level design | Integration Testing |
| Low-level/module design | Unit Testing |
| Coding | Implementation point at the bottom of the V |

The purpose is to plan testing activities early during development.

### 3. Agile Model

Agile is an iterative and incremental development approach.

Development and testing activities happen in smaller cycles called iterations or sprints.

Requirements can evolve through collaboration and feedback.

**Difference:**

| Waterfall | V-Model | Agile |
|---|---|---|
| Sequential development | Verification and validation model | Iterative and incremental development |
| Testing generally follows development | Testing is planned alongside development phases | Testing happens continuously during iterations |
| Changes can be costly after a phase is completed | Testing is associated with each development phase | Changes can be incorporated through feedback |
| Suitable for stable requirements | Suitable when structured verification and validation are needed | Suitable for evolving requirements |

---

# SECTION 12 — AGILE AND SCRUM

## Q39. What is Agile? What is Scrum? Explain the responsibilities of a Scrum Master.

**Answer:**

### Agile

Agile is an iterative and incremental software development approach.

It focuses on:

1. Customer collaboration.
2. Continuous communication.
3. Iterative development.
4. Frequent delivery of working software.
5. Continuous feedback.
6. Continuous improvement.

Development and testing activities happen in parallel during iterations.

### Scrum

Scrum is a framework used to implement Agile principles.

It helps teams organize development and testing activities into smaller iterations called Sprints.

### Scrum Master

A Scrum Master is responsible for helping the team understand and follow Scrum practices effectively.

Responsibilities include:

1. Facilitating Scrum events.
2. Helping the team identify and resolve blockers.
3. Encouraging communication and collaboration.
4. Supporting sprint planning.
5. Helping maintain transparency in sprint progress.
6. Coaching the team on Scrum practices.
7. Supporting continuous improvement.

**Important clarification:**

The Product Owner is responsible for managing and ordering the Product Backlog.

Developers are responsible for planning and executing the work in the Sprint Backlog.

The Scrum Master facilitates the Scrum process; the role is not simply to assign every task to team members.

---

## Q40. What are Sprint, Epic, User Story, Subtask and Story Points?

**Answer:**

### 1. Sprint

A Sprint is a fixed period during which the Scrum team works to achieve a defined objective.

In many teams, Sprints last between one and four weeks.

### 2. Epic

An Epic is a large requirement or functionality that can be divided into multiple related User Stories.

### 3. User Story

A User Story describes a requirement from the perspective of a user.

A common format is:

As a [user], I want [functionality], so that [benefit].

**Example:**

As a tester, I want to verify RAID creation functionality so that I can confirm whether the storage system creates RAID groups correctly.

### 4. Subtask

A Subtask is a smaller work item created under a larger User Story.

Example:

User Story: Verify RAID functionality.

Subtasks:

- Prepare RAID test cases.
- Configure the test environment.
- Execute RAID test cases.
- Prepare the test report.

### 5. Story Points

Story Points are used to estimate the relative effort, complexity and uncertainty involved in completing a User Story.

Example:

| User Story | Story Points |
|---|---:|
| Verify basic functionality | 2 |
| Execute regression testing | 5 |
| Perform complex performance testing | 8 |

Higher story points generally indicate greater relative complexity or effort.

Story points are not a direct measurement of working hours or business priority.

---

## Q41. What are Product Backlog and Sprint Backlog? Explain the important Scrum meetings.

**Answer:**

### 1. Product Backlog

A Product Backlog is an ordered list of product requirements, features, improvements and defects that need to be addressed.

The Product Owner is responsible for managing and ordering the Product Backlog.

### 2. Sprint Backlog

A Sprint Backlog contains the selected Product Backlog items, the plan for delivering them and the work required to achieve the Sprint Goal.

The Developers manage the work required to achieve the Sprint Goal.

### Important Scrum Meetings/Events

**1. Sprint Planning**

Sprint Planning happens at the beginning of a Sprint.

During this event:

- The Product Owner explains the important requirements.
- The Scrum Team discusses the Sprint Goal.
- Product Backlog items are selected.
- Developers plan the required work.

**2. Daily Scrum / Stand-up**

This is a short daily event for Developers to inspect progress towards the Sprint Goal and adapt their plan.

Team members commonly discuss:

- What they completed.
- What they plan to do next.
- Any blockers or issues.

**3. Sprint Review**

Sprint Review happens at the end of a Sprint.

The team reviews the completed work with stakeholders and discusses what should happen next.

**4. Sprint Retrospective**

The Retrospective happens after the Sprint Review and before the next Sprint Planning.

The team discusses:

- What went well.
- What did not go well.
- What problems occurred.
- What improvements are required.

**Example:**

Suppose we complete a two-week Sprint for RAID functionality validation.

During Sprint Review, the team demonstrates the completed RAID validation work.

During the Retrospective, the team discusses test execution delays, environment problems and possible improvements for the next Sprint.

---

# FINAL TESTING INTERVIEW REVISION

## Important Differences to Remember

| Topic | Key Difference |
|---|---|
| Manual vs Automation | Human execution vs script-based execution |
| White Box vs Black Box | Internal code knowledge vs external functionality |
| SDLC vs STLC | Product development lifecycle vs testing lifecycle |
| Test Scenario vs Test Case | What to test vs how to test |
| Equivalence Partitioning vs BVA | Representative input groups vs boundary values |
| Functional vs Non-Functional | What the product does vs how it behaves |
| Regression vs Retesting | Existing functionality after changes vs verification of a defect fix |
| Smoke vs Sanity | Basic build stability vs focused change verification |
| Alpha vs Beta | Developer's environment vs external/customer environment |
| Priority vs Severity | Urgency of fixing vs impact of defect |
| Waterfall vs V-Model vs Agile | Sequential vs verification/validation mapping vs iterative approach |
| Product Backlog vs Sprint Backlog | Overall product work vs work selected and planned for a Sprint |

## Most Important Practical Interview Scenarios

1. A new build is provided. Explain your complete testing workflow.
2. A test case fails. How do you determine whether it is a script, setup or product issue?
3. A developer says the reported issue is invalid. How do you handle it?
4. A developer provides a fixed build. What testing do you perform?
5. How do you prepare test cases from an FVD/PVD?
6. How do you ensure every requirement has corresponding test cases?
7. How do you report a defect with sufficient evidence?
8. How do you decide whether a defect is high priority or high severity?
9. How do you decide which test cases should be automated?
10. Write positive and negative test cases for a practical product such as an elevator or RAID system.

---

# END OF TESTING PREPARATION DOCUMENT
