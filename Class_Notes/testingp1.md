# SUBJECT — TESTING
# PRIORITY 1 — ESSENTIAL QUESTIONS

---

## Q1. What is Software Testing? Why is it important?

### Definition

Software Testing is the process of verifying and validating whether a software application or product works according to the specified requirements and expected behaviour.

The main objective of testing is to identify defects, verify functionality and ensure that the product meets quality expectations before it is released to customers.

### Why is Software Testing important?

1. **Identifying Defects:** Helps identify defects before the product reaches customers.
2. **Improving Quality:** Improves product quality and reliability.
3. **Preventing Failures:** Reduces the risk of failures in production.
4. **Verifying Requirements:** Ensures that the product meets specified requirements.
5. **Customer Satisfaction:** Helps ensure that the product meets customer expectations.

### Practical Example

Suppose a company develops a Storage Management Application that supports RAID creation.

As a tester, I verify whether:

- RAID 0, RAID 1 and RAID 5 configurations can be created successfully.
- Invalid RAID configurations are rejected.
- RAID status is displayed correctly.
- Data remains accessible under supported operating conditions.

This ensures that the product works according to its requirements.

### Likely Follow-up: What is the difference between Verification and Validation?

- **Verification:** Checks whether we are building the product correctly according to specifications.
- **Validation:** Checks whether we are building the right product that satisfies user requirements.

**Conclusion:**

Software Testing helps identify defects, verify requirements and improve the quality and reliability of a product before release.

---

## Q2. What is the difference between Manual Testing and Automation Testing?

### 1. Manual Testing

Manual Testing is the process of testing a software application manually without using automation scripts to execute the test cases.

In manual testing, testers understand requirements, prepare test cases, execute them step by step and compare actual results with expected results.

### Advantages of Manual Testing

1. No automation scripting is required for execution.
2. Useful for exploratory testing.
3. Helps understand newly developed functionality.
4. Suitable for testing user interactions and visual behaviour.
5. Test cases can be modified easily during execution.

### Disadvantages of Manual Testing

1. Execution takes more time.
2. Repetitive execution requires more manual effort.
3. Human errors may occur.
4. Not efficient for large regression suites.
5. Repeated execution across multiple configurations can be time-consuming.

### Practical Example

Suppose a new RAID configuration feature is introduced.

Initially, I manually explore the feature, create different RAID configurations, verify the interface and check error messages.

This helps me understand the feature before deciding which test cases should be automated.

### 2. Automation Testing

Automation Testing is the process of executing test cases using automation scripts and tools instead of performing every testing step manually.

We write automation scripts to perform predefined operations, validate actual results against expected results and generate execution reports.

### Advantages of Automation Testing

1. Reduces repetitive manual effort.
2. Saves execution time.
3. Improves repeatability and consistency.
4. Useful for regression testing.
5. Helps execute a large number of test cases.
6. Can be integrated into CI/CD pipelines.

### Disadvantages and Risks of Automation Testing

1. Initial development and setup cost can be high.
2. Automation scripts require maintenance.
3. Scripts may fail when application functionality or interfaces change.
4. Not every test case can be automated effectively.
5. Human observation and exploratory testing are still necessary.
6. Automation tools require training and maintenance.

### Practical Example

Suppose we have 500 RAID regression test cases.

Instead of manually executing all 500 test cases for every new firmware build, we can develop automation scripts to:

- Configure RAID.
- Execute storage operations.
- Verify the results.
- Collect logs.
- Generate execution reports.

### 3. Difference between Manual Testing and Automation Testing

**Manual Testing:**

- Test cases are executed manually.
- No automation scripting is required for manual execution.
- Suitable for exploratory testing.
- Generally takes more execution time.
- Human effort is required for each execution.
- Useful for visual and user interaction checks.
- Requires less initial automation setup.

**Automation Testing:**

- Test cases are executed using scripts and tools.
- Requires automation scripts.
- Suitable for repetitive testing.
- Generally faster for repeated execution.
- Scripts can be reused across multiple executions.
- Useful for regression and repetitive validation.
- Requires initial development and maintenance effort.

### When do we choose Manual Testing?

- When testing newly introduced functionality.
- When performing exploratory testing.
- When human observation and judgement are necessary.
- When test cases are executed occasionally.
- When functionality is still changing frequently.

### When do we choose Automation Testing?

- When test cases need repeated execution.
- When regression testing is performed frequently.
- When many test cases must be executed.
- When consistent and repeatable execution is required.
- When the functionality is stable enough for automation.

### Important Point

Automation Testing does not completely replace Manual Testing.

Both approaches are important. We select the appropriate method based on the test objective, execution frequency, stability and requirements.

---

## Q3. Explain the Software Testing Workflow from Requirement Analysis to Test Reporting. Include Test Planning, Test Design, Test Environment, Test Plan, Test Suite and Test Cycle.

### Definition

The Software Testing Workflow is a sequence of activities followed by the testing team to understand requirements, plan testing, design test cases, prepare the test environment, execute tests and report the results.

### 1. Requirement Analysis

In this stage, testers study the requirements provided by the customer or development team.

Activities:

- Understand product requirements.
- Identify functional and non-functional requirements.
- Identify testable requirements.
- Review FVD/PVD documents where applicable.
- Clarify unclear requirements.
- Identify possible test conditions and scenarios.

**Example:**

A requirement specifies that a RAID 5 configuration must support a minimum of three compatible drives.

The tester identifies the expected RAID 5 creation behaviour and possible positive and negative test conditions.

### 2. Test Planning

In this stage, the testing team decides how testing will be performed.

Activities:

- Define testing scope and objectives.
- Decide what needs to be tested and what is excluded.
- Select the testing approach.
- Estimate time and resources.
- Identify required hardware, software and tools.
- Identify risks and dependencies.
- Define entry and exit criteria.

### 3. Test Plan

A Test Plan is a document that describes the testing objectives, approach, resources, processes and schedule for a particular testing activity or release.

It generally includes:

- Testing scope and objectives.
- Test strategy and approach.
- Test levels and test types.
- Selected testing activities.
- Resources and responsibilities.
- Test schedule and estimation.
- Test environment and tool requirements.
- Risks and dependencies.
- Entry and exit criteria.
- Testing deliverables.

**Important distinction:**

Test Planning is the activity of deciding how testing will be performed.

The Test Plan is the document that records the planned testing activities.

### 4. Test Design

In this stage, testers prepare test scenarios and detailed test cases based on requirements.

Activities:

- Prepare test scenarios.
- Design test cases.
- Identify preconditions.
- Write execution steps.
- Identify test data.
- Define expected results.
- Cover positive and negative conditions.
- Review test cases for requirement coverage.

**Example:**

For RAID 5 creation:

1. Open the RAID management utility.
2. Select three compatible drives.
3. Select RAID 5.
4. Submit the configuration.
5. Verify RAID group status.

Expected Result: RAID 5 should be created successfully and enter the expected healthy state.

### 5. Test Suite and Test Implementation

A Test Suite is a collection of related test cases or test procedures organized for execution.

A product may have different test suites.

**Example: Enterprise Storage Test Suites**

- RAID Test Suite.
- Drive Detection Test Suite.
- Firmware Test Suite.
- Performance Test Suite.
- Compatibility Test Suite.
- Fault Recovery Test Suite.

A Master Test Suite is the central collection of test cases maintained for the product.

For a particular release, we select the required test cases from the Master Test Suite.

During test implementation:

- Organize test cases into test suites.
- Prepare test procedures.
- Prepare test data.
- Create automation scripts where applicable.
- Arrange test execution order.
- Prepare and verify the test environment.

### 6. Test Environment Setup

In this stage, the required hardware and software environment is prepared before test execution.

Activities:

- Configure the required server or system.
- Prepare the DUT and SUT.
- Install the required operating system.
- Install the required firmware and drivers.
- Configure storage and network connectivity.
- Prepare testing tools.
- Verify the system readiness.

**Example:**

Preparing an enterprise server with a supported RAID controller, compatible drives, the required firmware build, operating system and RAID management utility.

### 7. Test Cycle and Test Execution

A Test Cycle is a collection of selected test cases prepared for a particular testing execution.

In practical test-management workflows, a Release Test Cycle is created for a particular product build or release.

During the test cycle:

- Select the required test cases.
- Install the target build.
- Perform smoke testing.
- Execute the selected test cases.
- Compare actual results with expected results.
- Record execution status.
- Collect logs and evidence.
- Report defects when product defects are identified.

Common execution statuses:

- **Not Executed:** Test case has not been executed.
- **In Progress:** Execution is ongoing.
- **PASS:** Actual behaviour matches expected behaviour.
- **FAIL:** Actual behaviour differs from expected behaviour.
- **BLOCKED:** Test execution cannot proceed due to an unmet precondition or dependency.
- **N/A:** Test case is not applicable to the current configuration.

A Test Cycle may be repeated for a new build or release.

### 8. Defect Reporting, Retesting and Regression

When a test fails:

- Investigate the failure.
- Verify the requirement.
- Check the test script and environment.
- Reproduce the issue.
- Collect logs and supporting evidence.
- Raise a defect if the product behaviour violates requirements.

When the development team provides a corrected build:

- Perform retesting or confirmation testing to verify the defect fix.
- Perform regression testing to check whether existing functionality has been affected.

### 9. Test Reporting

After execution, testers prepare test reports summarizing the testing activities and results.

A test report generally contains:

- Total test cases.
- Executed test cases.
- Passed test cases.
- Failed test cases.
- Blocked test cases.
- Not-executed test cases.
- Defects reported.
- Defects fixed and retested.
- Open critical defects.
- Build and test environment information.
- Logs and evidence.
- Overall testing status.
- Outstanding risks.

The report helps stakeholders evaluate product quality and release readiness.

### Complete Testing Workflow

```text
Requirement Analysis
        |
        v
Test Planning
        |
        v
Test Plan Preparation
        |
        v
Test Design
        |
        v
Test Suite / Test Implementation
        |
        v
Test Environment Setup
        |
        v
Test Cycle Creation
        |
        v
Test Execution
        |
        v
Result Comparison
        |
        v
Defect Reporting
        |
        v
Retesting and Regression
        |
        v
Test Reporting
```

**Important clarification:**

In actual testing processes, these activities can overlap or repeat depending on the development model and project requirements. Test Planning, Test Analysis, Test Design, Test Implementation, Test Execution and Test Completion are the main ISTQB process activity groups.

---

## Q4. What is the difference between a Test Scenario and a Test Case? Explain Test Case Design and its important fields.

### 1. Test Scenario

A Test Scenario is a high-level description of a functionality or situation that needs to be tested.

It identifies what needs to be tested without describing detailed execution steps.

**Example:**

Verify RAID 5 creation functionality.

### 2. Test Case

A Test Case is a detailed set of preconditions, inputs, actions and expected results developed to verify a particular functionality or requirement.

It explains how the functionality will be tested.

**Example:**

For the RAID 5 creation scenario:

1. Open the RAID management utility.
2. Select three compatible drives.
3. Select RAID 5.
4. Submit the configuration.
5. Verify RAID group status.

Expected Result: RAID 5 should be created successfully and enter the expected healthy state.

### 3. Difference between Test Scenario and Test Case

**Test Scenario:**

- High-level description.
- Defines what needs to be tested.
- Focuses on the testing objective.
- Can contain multiple test cases.

**Test Case:**

- Detailed verification procedure.
- Defines how to test.
- Contains preconditions, steps and expected results.
- Covers a particular test condition.

### 4. Test Case Design

Test Case Design is the process of preparing test cases to verify whether a feature behaves as expected.

While designing test cases, the tester should consider:

- Positive test conditions.
- Negative test conditions.
- Boundary conditions.
- Different supported configurations.
- Expected behaviour for each test condition.

### 5. Important Fields in a Test Case

According to our course's test-case format, there are seven mandatory fields.

#### 1. Test Case ID

A unique identifier assigned to every test case.

Example: TC_RAID_001

#### 2. Summary

A brief description of what functionality is being tested.

Example: Verify RAID 5 creation using three compatible drives.

#### 3. Preconditions

Conditions that must be satisfied before executing the test case.

Examples:

- Test environment should be ready.
- Required hardware should be available.
- Required firmware should be installed.
- User should have necessary permissions.
- Required configuration should be completed.

#### 4. Steps

Step-by-step instructions that the tester follows while executing the test case.

Example:

1. Open RAID management utility.
2. Select three compatible drives.
3. Select RAID 5.
4. Submit configuration.
5. Verify RAID group status.

#### 5. Expected Behavior

The behaviour that should occur according to product requirements.

Example: RAID 5 should be created successfully and enter the expected healthy state.

#### 6. Actual Result/Behavior

The behaviour actually observed when the test case is executed.

For an unexecuted test case, record:

Not executed yet.

Never invent an actual result.

#### 7. Status

The final execution status based on comparison between expected and actual behaviour.

| Status | Meaning |
|---|---|
| Not Executed | Test case has not been executed |
| In Progress | Test execution is ongoing |
| PASS | Actual behaviour matches expected behaviour |
| FAIL | Actual behaviour differs from expected behaviour |
| BLOCKED | Test cannot be executed because of an unmet precondition or dependency |
| N/A | Test case is not applicable to the current configuration |

### Additional Field: Test Data

Test Data means the input values or data required for test execution.

Depending on the organization's test-case template, it may be maintained as a separate field or included in the test steps.

It is useful, but it is not one of the seven mandatory fields in our current course template.

### Complete Test Case Example

| Field | Details |
|---|---|
| Test Case ID | TC_RAID_001 |
| Summary | Verify RAID 5 creation |
| Preconditions | Three compatible drives are available. RAID Controller is detected and healthy. Required permissions are available. |
| Steps | 1. Open RAID management utility. 2. Select three available drives. 3. Select RAID 5. 4. Submit configuration. 5. Check RAID group status. |
| Expected Behavior | RAID 5 should be created successfully and enter the expected healthy state. |
| Actual Result/Behavior | Not executed yet. |
| Status | Not Executed |

**Important Interview Point:**

Expected behaviour is defined before execution.

Actual behaviour is recorded after execution.

We should never copy the expected result into the actual result without executing the test case.

---

## Q5. What is the difference between Functional and Non-Functional Testing? Explain important testing levels and types.

### 1. Functional Testing

Functional Testing verifies whether an application or product performs its expected functions according to specified functional requirements.

It focuses on what the product does.

**Storage QA Examples:**

For a storage system, functional testing may include:

- RAID creation.
- RAID configuration validation.
- Drive detection.
- Volume creation.
- LUN mapping.
- Firmware update functionality.
- Read and write operations.

The objective is to verify functional completeness, correctness and expected behaviour.

### 2. Non-Functional Testing

Non-Functional Testing verifies quality attributes of a product and evaluates how well the system operates under different conditions.

It focuses on how the product performs.

**Storage QA Examples:**

- **Performance Testing:** Measure IOPS, throughput and latency.
- **Load Testing:** Verify behaviour under the expected workload.
- **Stress Testing:** Evaluate behaviour beyond expected workload limits.
- **Scalability Testing:** Check how performance changes as workload or resources increase.
- **Compatibility Testing:** Check operation across supported server models, operating systems and configurations.
- **Reliability Testing:** Verify device stability during long-running workloads.
- **Security Testing:** Verify authentication, access control and data protection.

Other non-functional quality characteristics include usability, maintainability, portability and safety.

### 3. Difference between Functional and Non-Functional Testing

**Functional Testing:**

- Verifies what the system does.
- Based on functional requirements.
- Focuses on features and expected behaviour.
- Example: Verify RAID creation and drive detection.

**Non-Functional Testing:**

- Verifies how well the system operates.
- Based on non-functional requirements.
- Focuses on performance and other quality characteristics.
- Example: Measure RAID performance under a specified workload.

### 4. Important Testing Levels

Testing Levels describe the different scopes at which testing is performed.

According to ISTQB, the important testing levels are:

#### 1. Component Testing / Unit Testing

Component Testing, also called Unit Testing, verifies individual software components in isolation.

It is normally performed by developers using unit-testing frameworks or test harnesses.

Example: Testing an individual software function that validates RAID configuration parameters.

#### 2. Component Integration Testing

Component Integration Testing verifies the interfaces and interactions between individual components.

Example: Verifying communication between a RAID management module and the storage controller interface.

#### 3. System Testing

System Testing verifies the complete integrated system against specified requirements.

Example: Testing a complete server with a storage controller and drives, verifying RAID creation, storage accessibility and read/write operations.

#### 4. System Integration Testing

System Integration Testing verifies the interfaces and interactions between the system under test and other external systems or services.

Example: Verifying communication between an enterprise storage system and connected host servers.

#### 5. Acceptance Testing

Acceptance Testing verifies whether the product meets customer or end-user requirements and is ready for acceptance or deployment.

Example: A customer verifies whether an enterprise storage system satisfies the agreed functional and operational requirements.

Important acceptance testing forms include:

- User Acceptance Testing (UAT).
- Operational Acceptance Testing.
- Contractual Acceptance Testing.
- Regulatory Acceptance Testing.
- Alpha Testing.
- Beta Testing.

**Common classroom grouping:**

The five levels can be simplified into:

1. Unit Testing.
2. Integration Testing.
3. System Testing.
4. Acceptance Testing.

Integration Testing can include both Component Integration Testing and System Integration Testing.

### 5. Other Important Testing Types and Approaches

#### A. DVT — Design Verification Testing

DVT stands for Design Verification Testing.

It verifies whether the implemented product or design meets the defined design requirements and specifications.

It helps identify design-related issues.

#### B. FVT — Functional Verification Testing

FVT stands for Functional Verification Testing.

It verifies product functionality against expected behaviour and functional requirements.

**Difference:**

- DVT focuses on design correctness.
- FVT focuses on product functionality.

These terms are commonly used in particular hardware and product-verification workflows; their exact scope can vary between organizations.

#### C. Compatibility Testing

Compatibility Testing verifies whether a product works correctly across different hardware configurations, operating systems, software versions and environments.

Example: Testing a storage application across different supported server models and operating systems.

#### D. Adhoc Testing

Adhoc Testing is an unplanned testing approach performed without formal test planning or detailed test documentation.

Testers use their experience and knowledge to identify additional defects.

#### E. Monkey Testing

Monkey Testing uses random inputs or actions to identify unexpected application behaviour.

The tester does not necessarily follow predefined test cases.

#### F. Smoke Testing

A broad but shallow check of critical functionality in a new build.

#### G. Sanity Testing

A focused check of selected functionality after a limited change or fix.

#### H. Regression Testing

Verifies that existing functionality has not been negatively affected by recent changes.

#### I. Retesting / Confirmation Testing

Verifies whether a specific previously reported defect has been fixed.

**Important Distinction:**

- Testing Levels describe where or at what scope testing is performed.
- Testing Types describe the quality characteristic or objective being evaluated.
- Testing Approaches describe how testing is performed.

For example:

- System Testing is a testing level.
- Performance Testing is a testing type.
- Black Box Testing is a testing approach.

Functional and Non-Functional Testing can be performed at different testing levels.

---

## Q6. What is Smoke Testing? What is Sanity Testing? Explain their differences.

### 1. Smoke Testing

Smoke Testing is a broad but shallow test performed on a new build to verify whether its critical functionalities are working and whether the build is stable enough for further testing.

It is also commonly called Build Verification Testing (BVT).

The main purpose is to determine whether the build is suitable for detailed testing.

**Storage QA Example:**

After installing a new firmware build, I perform smoke testing to verify:

1. Server boots successfully.
2. Storage controller initializes.
3. Drives are detected.
4. RAID status is displayed correctly.
5. Basic storage operations work.

If smoke testing fails, detailed testing may be blocked until the build becomes stable.

### 2. Sanity Testing

Sanity Testing is a focused test performed after a limited change or defect fix to verify whether the affected functionality is working correctly.

It concentrates on selected important test cases related to the modified functionality.

**Storage QA Example:**

Suppose a developer fixes a RAID 5 creation issue.

I perform sanity testing around:

- RAID 5 creation.
- RAID status.
- Related drive configuration.
- Relevant storage operations.

The objective is to check whether the affected functionality works after the fix.

### 3. Difference between Smoke Testing and Sanity Testing

**Smoke Testing:**

- Broad and shallow testing.
- Checks critical functionality of a new build.
- Usually performed when a new build is received.
- Determines whether the build is stable enough for further testing.

**Sanity Testing:**

- Narrow and focused testing.
- Checks selected functionality after a limited change or fix.
- Usually performed after a focused change or defect fix.
- Determines whether the modified functionality behaves correctly.

**Conclusion:**

Smoke Testing checks basic build stability, whereas Sanity Testing checks the correctness of a specific changed area.

**Important Note:**

Organizations may use these terms somewhat differently. Therefore, it is better to explain the testing objective and scope clearly rather than relying only on terminology.

---

## Q7. What is Regression Testing? What is Retesting? Explain their differences.

### 1. Regression Testing

Regression Testing is performed to verify that existing functionality has not been negatively affected by recent code changes, defect fixes or feature additions.

The objective is to identify unintended side effects introduced by changes.

Whenever developers provide a new build containing modifications, testers select and execute relevant existing test cases based on impact analysis and risk.

**Storage QA Example:**

Suppose a developer modifies RAID 5 creation functionality.

After verifying the changed functionality, I execute relevant existing test cases to verify that other previously working operations are not affected.

For example:

- RAID 0 creation.
- RAID 1 creation.
- RAID status reporting.
- Drive detection.
- Storage accessibility.

This helps identify unexpected side effects of the changes.

### 2. Retesting / Confirmation Testing

Retesting verifies whether a specific previously reported defect has been fixed.

The tester executes the previously failed test case again after receiving the corrected build.

In formal ISTQB terminology, this activity is called Confirmation Testing.

**Storage QA Example:**

Suppose RAID 5 creation failed because the controller displayed an incorrect RAID configuration status.

The developer fixes the issue and provides a new build.

I execute the same previously failed test case again to verify whether the RAID configuration status is now displayed correctly.

This confirms whether the original defect has been fixed.

### 3. Difference between Regression Testing and Retesting

**Regression Testing:**

- Checks for unintended side effects of recent changes.
- Covers existing functionality that could be affected by the changes.
- Test cases are selected based on impact and risk.
- Helps identify newly introduced defects.

**Retesting / Confirmation Testing:**

- Verifies a specific defect fix.
- Re-executes previously failed test cases.
- Focuses on the corrected functionality.
- Confirms whether the original defect has been fixed.

### Example

Suppose a tester reports an NVMe drive detection defect.

After the developer provides a corrected firmware build:

1. Retesting verifies whether the NVMe drive detection issue is fixed.
2. Regression Testing checks whether other existing functionality, such as namespace discovery and read/write operations, remains unaffected.

**Conclusion:**

Retesting confirms whether a specific defect has been fixed, whereas Regression Testing checks whether existing functionality has been affected by recent changes.

**Important Point:**

A defect fix does not automatically eliminate the need for regression testing. Both activities may be required before accepting a corrected build.

---

## Q8. Explain the Release Testing Scenario, including Build, DUT, SUT, Test Execution, Pass/Fail results and Defect Reporting.

### 1. What is a Build?

A Build is a particular working version of software or firmware created by developers and provided to the testing team.

Whenever developers introduce new functionality, fix defects or modify existing code, they generate a new build.

For software products, source code is generally compiled into executable files.

For hardware products, firmware is commonly provided as a binary file.

### 2. What is DUT?

DUT stands for Device Under Test.

It is the specific hardware device on which we perform testing.

Examples:

- NVMe SSD.
- RAID Controller.
- Storage Enclosure.

### 3. What is SUT?

SUT stands for System Under Test.

It refers to the complete system or software application being tested.

Example:

An enterprise storage system containing controllers, drives and management software.

### Important Difference

- DUT refers to the specific device being tested.
- SUT refers to the complete system or setup being tested.

For example, an NVMe SSD can be the DUT, while the complete enterprise server containing that SSD, PCIe connectivity, operating system and NVMe driver can form the SUT.

### 4. What is Test Execution?

Test Execution is the process of running prepared test cases against the DUT or SUT and comparing actual results with expected results.

The tester:

- Installs or loads the required build.
- Prepares the testing environment.
- Executes test cases.
- Records actual results.
- Collects logs and evidence.
- Reports failures.

### 5. How do you mark Pass and Fail results?

**PASS:**

The actual result matches the expected result.

Example:

The RAID 5 configuration is created successfully and enters the expected healthy state.

**FAIL:**

The actual result differs from the expected result.

Example:

The RAID 5 configuration fails even though all specified preconditions are satisfied.

A failed test case must be investigated before concluding that there is a product defect.

### 6. How do you investigate a failed test case?

A test failure may be caused by different reasons.

#### A. Script Issue

A script issue occurs when the automation script itself is incorrect.

Examples:

- Incorrect command.
- Wrong input parameters.
- Incorrect validation logic.
- Wrong expected result defined in the script.

Investigation:

- Review the automation script.
- Verify input parameters.
- Execute the operation manually where possible.
- Correct the script if the product works correctly.

#### B. Setup Issue

A setup issue occurs when the testing environment is not configured correctly.

Examples:

- Incorrect hardware connections.
- Missing device configuration.
- Incorrect testbed settings.
- Required services are not running.

Investigation:

- Verify the test environment.
- Check hardware connections.
- Verify the configuration.
- Correct the environment and execute the test again.

#### C. Product Issue

A product issue occurs when the product does not behave according to the expected requirements even though the script and setup are correct.

Investigation:

- Verify the requirement.
- Reproduce the issue.
- Execute the operation manually if required.
- Collect relevant logs and evidence.
- Raise a defect with complete reproduction steps.

**Important:** We should not report every automation failure as a product defect. First identify whether it is a script issue, setup issue or actual product issue.

### 7. What is Defect Reporting?

Defect Reporting is the process of documenting and reporting an identified product defect to the development team.

A defect report generally contains:

1. Project.
2. Defect ID.
3. Defect summary.
4. Detailed description.
5. Build version.
6. Testing environment.
7. Steps to reproduce.
8. Expected result.
9. Actual result.
10. Logs and screenshots.
11. Severity.
12. Priority.
13. Defect status.
14. Reference to the failed test case.

### 8. Practical Release Testing Workflow

As a QA Engineer, I would follow this process when a new build is received.

#### Step 1 — Receive the Build

Developers provide a new software or firmware build through the organization's release process.

I identify:

- Build version.
- New functionality.
- Defect fixes.
- Existing functionality changes.

#### Step 2 — Requirement and Impact Analysis

- Understand the changes.
- Identify affected components.
- Identify related existing test cases.
- Review relevant requirements and acceptance criteria.

#### Step 3 — Prepare the Test Plan and Test Cycle

- Select the required test cases from the Master Test Suite.
- Prepare the release-specific test cycle.
- Identify test dependencies.
- Define the execution scope and priorities.

#### Step 4 — Prepare the Test Environment

- Configure the required hardware and software.
- Prepare the DUT and SUT.
- Install the required operating system and drivers.
- Install the new build.
- Verify that the system is ready for testing.

#### Step 5 — Perform Smoke Testing

- Verify basic functionality.
- Confirm that the application or server starts successfully.
- Verify that storage controllers and drives are detected.
- Check basic storage operations.

If smoke testing fails, investigate the failure before proceeding with detailed testing.

#### Step 6 — Execute Planned Test Cases

- Execute test cases for new functionality.
- Execute relevant existing test cases.
- Compare actual results with expected results.
- Record PASS, FAIL, BLOCKED or NOT EXECUTED.
- Collect logs and evidence.

#### Step 7 — Report Defects

For confirmed product issues:

- Reproduce the issue.
- Collect logs and evidence.
- Record expected and actual behaviour.
- Create a defect report.
- Assign it through the agreed workflow.

#### Step 8 — Retesting and Regression Testing

When developers provide a corrected build:

- Perform retesting to verify whether reported defects have been fixed.
- Perform regression testing to check whether previously working functionality remains unaffected.

#### Step 9 — Prepare the Test Report

Finally, prepare a test execution report containing:

- Total test cases.
- Executed test cases.
- Passed test cases.
- Failed test cases.
- Blocked test cases.
- Not-executed test cases.
- Defects raised.
- Defects fixed and retested.
- Open defects.
- Build version.
- Test environment.
- Logs and evidence.
- Overall testing status.

The report helps the development team and management evaluate product quality and release readiness.

**Conclusion:**

Release Testing ensures that new functionality works correctly, reported defects are verified, existing functionality remains stable and the test results are properly documented before the product is released.
