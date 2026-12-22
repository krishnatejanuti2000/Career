# TESTING — COMPLETE PREPARATION

---

# PRIORITY 1 — ESSENTIAL

## Q1. What is Software Testing? Why is it important?

Software Testing is the process of verifying and validating whether a software application or product works according to specified requirements and expected behaviour.

The main objective is to identify defects, verify functionality and ensure that the product meets quality expectations before release.

**Why is testing important?**

- Identifies defects before the product reaches customers.
- Improves product quality and reliability.
- Reduces the risk of failures in production.
- Verifies that the product meets specified requirements.
- Helps improve customer satisfaction.

**Example — Storage Management Application:**

As a tester, I verify whether RAID configurations can be created successfully, invalid configurations are rejected, RAID status is displayed correctly and data remains accessible under supported operating conditions.

**Verification vs Validation:**

- **Verification:** Checks whether we are building the product correctly according to specifications.
- **Validation:** Checks whether we are building the right product that satisfies user requirements.

---

## Q2. What is the difference between Manual Testing and Automation Testing?

### Manual Testing

Manual Testing is the process of executing test cases manually without using automation scripts to perform the test steps.

The tester understands the requirements, executes the steps and compares actual behaviour with expected behaviour.

**Advantages:**

- No automation scripting is required for execution.
- Useful for exploratory testing and understanding new functionality.
- Suitable for visual checks and user interactions.
- Test steps can be adjusted easily during exploration.

**Disadvantages:**

- Repeated execution takes more time and manual effort.
- Human errors may occur.
- Not efficient for large, repetitive regression suites.

### Automation Testing

Automation Testing is the process of executing test cases using scripts and tools. The scripts perform predefined operations, validate actual results against expected results and can generate reports.

**Advantages:**

- Reduces repetitive manual effort.
- Saves execution time during repeated runs.
- Improves consistency and repeatability.
- Useful for large regression suites.
- Can be integrated into CI/CD pipelines.

**Disadvantages:**

- Requires initial development and setup effort.
- Scripts need maintenance when the product or interface changes.
- Not every test case is suitable for automation.
- Exploratory testing and human judgement are still required.

### Difference

| Manual Testing | Automation Testing |
|---|---|
| Test cases are executed by a tester | Test cases are executed using scripts and tools |
| Suitable for exploratory and visual testing | Suitable for repetitive and regression testing |
| Requires human effort for every execution | Scripts can be reused across executions |
| Generally slower for repeated large test runs | Generally faster for repeated large test runs |
| Lower initial automation setup effort | Requires initial development and maintenance effort |

**When to choose each:** Use manual testing for new or frequently changing functionality and exploratory checks. Use automation when stable test cases must be repeated consistently, especially during regression testing.

Automation does not completely replace manual testing; both approaches are used according to the test objective.

---

## Q3. Explain the Software Testing Workflow from Requirement Analysis to Test Reporting. Include Test Planning, Test Design, Test Environment, Test Plan, Test Suite and Test Cycle.

The Software Testing Workflow is the sequence of activities followed to understand requirements, plan testing, prepare test cases and the environment, execute tests and report results.

### 1. Requirement Analysis

Testers study customer or product requirements, identify testable functionality, review FVD/PVD documents where applicable and clarify unclear requirements.

### 2. Test Planning

The testing team decides how testing will be performed. This includes defining scope, objectives, approach, resources, schedule, risks, dependencies and entry/exit criteria.

### 3. Test Plan

A Test Plan is the document that records the planned testing activities. It generally includes scope, objectives, approach, resources, responsibilities, schedule, environment, tools, risks and entry/exit criteria.

**Difference:** Test Planning is the activity; the Test Plan is the document produced from that planning.

### 4. Test Design

Testers prepare test scenarios and detailed test cases based on the requirements. They define preconditions, steps, test data and expected results, including positive, negative and boundary conditions.

### 5. Test Suite

A Test Suite is a collection of related test cases organized for execution.

Examples include RAID, Drive Detection, Firmware, Performance and Compatibility Test Suites. A Master Test Suite is the central collection from which relevant cases can be selected for a particular release.

### 6. Test Environment Setup

The required hardware and software testbed is prepared. This may include the server, DUT/SUT, operating system, firmware, drivers, storage and network configuration, and testing tools. The tester verifies that the environment is ready.

### 7. Test Cycle and Test Execution

A Test Cycle is a selected set of test cases prepared for a particular testing run or release. The tester installs the target build, performs initial checks, executes the selected cases, compares actual and expected behaviour, records status and collects logs/evidence.

Common execution statuses:

- **Not Executed:** Test case has not been run.
- **In Progress:** Execution is ongoing.
- **PASS:** Actual behaviour matches expected behaviour.
- **FAIL:** Actual behaviour differs from expected behaviour.
- **BLOCKED:** Execution cannot continue because a required precondition or dependency is not met.
- **N/A:** The test case is not applicable to the current configuration.

### 8. Defect Reporting, Retesting and Regression

Investigate failures and confirm whether they are caused by the script, setup or product. For a confirmed product defect, reproduce it and collect logs and evidence before reporting it. When a fix is provided, retest the failed case and perform regression testing where required.

### 9. Test Reporting

Prepare a report containing the build and environment details, total/executed/passed/failed/blocked/not-executed test cases, defects raised, outstanding risks and overall testing status.

**Workflow:**

```text
Requirement Analysis
        |
        v
Test Planning and Test Plan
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

The activities may overlap or repeat depending on the development model and project.

---

## Q4. What is the difference between a Test Scenario and a Test Case? Explain Test Case Design and its important fields.

### Test Scenario

A Test Scenario is a high-level description of a functionality or situation that needs to be tested. It defines **what** needs to be tested.

**Example:** Verify RAID 5 creation functionality.

### Test Case

A Test Case is a detailed set of preconditions, inputs, actions and expected results used to verify a particular functionality. It defines **how** to test.

**Example:** Open the RAID management utility, select three compatible drives, select RAID 5, submit the configuration and verify the RAID group status.

### Difference

| Test Scenario | Test Case |
|---|---|
| High-level description | Detailed verification procedure |
| Defines what to test | Defines how to test |
| Can contain multiple test cases | Covers a particular test condition |

### Test Case Design

Test Case Design is the process of preparing test cases to verify whether a feature behaves as expected. Consider positive, negative and boundary conditions, supported configurations, preconditions and expected behaviour.

### Important Test Case Fields

| Field | Purpose |
|---|---|
| Test Case ID | Unique identifier, e.g. `TC_RAID_001` |
| Summary | Brief description of the functionality being tested |
| Preconditions | Conditions that must be satisfied before execution |
| Steps | Instructions followed by the tester |
| Expected Behavior | Behaviour required by the specification |
| Actual Result/Behavior | Behaviour observed during execution |
| Status | Result of execution, such as PASS, FAIL, BLOCKED or Not Executed |

**Test Data** may be maintained as an additional field or included in the steps, depending on the organization's template.

**Important:** Expected behaviour is defined before execution. Actual behaviour is recorded after execution; never copy the expected result into the actual result without running the test case.

---

## Q5. What is the difference between Functional and Non-Functional Testing? Explain important testing levels and types.

### Functional Testing

Functional Testing verifies whether the product performs its functions according to the specified functional requirements. It focuses on **what the product does**.

**Storage examples:** RAID creation, drive detection, volume creation, LUN mapping, firmware update functionality and read/write operations.

### Non-Functional Testing

Non-Functional Testing verifies quality attributes and evaluates **how well the product operates** under different conditions.

Examples include:

- **Performance Testing:** Measures performance under a workload.
- **Load Testing:** Checks behaviour under the expected or supported workload.
- **Stress Testing:** Checks behaviour beyond expected workload limits.
- **Scalability Testing:** Checks how the system handles increasing workload or resources.
- **Compatibility Testing:** Checks operation across supported hardware, operating systems and configurations.
- **Security Testing:** Checks protection against unauthorized access and security weaknesses.

### Important Testing Levels

| Testing Level | What it verifies | Example |
|---|---|---|
| Component / Unit Testing | Individual software units in isolation | A function that validates RAID parameters |
| Component Integration Testing | Interfaces between software components | RAID management module communicating with the controller interface |
| System Testing | The complete integrated product | Server, controller and drives working together for RAID and I/O operations |
| System Integration Testing | Interaction between the system and external systems | Storage system communicating with connected host servers |
| Acceptance Testing | Whether the product meets customer or end-user acceptance requirements | Customer verifies the storage system against agreed requirements |

Acceptance testing can include User Acceptance, Operational Acceptance, Contractual Acceptance and Regulatory Acceptance. Alpha and Beta testing are also commonly discussed in the context of acceptance and pre-release evaluation.

### Other Important Testing Types

- **DVT — Design Verification Testing:** Verifies whether the product/design meets defined design requirements and specifications.
- **FVT — Functional Verification Testing:** Verifies product functionality against expected behaviour and functional requirements.
- **Compatibility Testing:** Verifies operation across supported hardware and software environments.

**Remember:** Testing levels describe the scope at which testing is performed. Testing types describe the objective or quality characteristic being checked. Functional and Non-Functional Testing can be performed at different testing levels.

---

## Q6. What is Smoke Testing? What is Sanity Testing? Explain their differences.

### Smoke Testing

Smoke Testing is a broad but shallow check performed on a new build to verify whether its critical functionality works and whether the build is stable enough for detailed testing. It is also commonly called **Build Verification Testing (BVT)**.

**Storage QA example:** After installing a new firmware build, I check whether:

- The server boots successfully.
- The storage controller initializes.
- The drives are detected.
- RAID status is displayed correctly.
- Basic storage operations work.

If critical smoke checks fail, detailed testing may be stopped until the build is investigated.

### Sanity Testing

Sanity Testing is a narrow, focused check performed after a limited change or defect fix to verify that the affected functionality works correctly.

**Storage QA example:** If a developer fixes a RAID 5 creation issue, I focus on RAID 5 creation, its status and directly related drive configuration and storage operations.

### Difference

| Smoke Testing | Sanity Testing |
|---|---|
| Broad but shallow | Narrow and focused |
| Checks critical functionality of a new build | Checks the area affected by a change or fix |
| Determines whether the build is stable enough for further testing | Determines whether the changed functionality works correctly |

Terminology can vary between organizations, so explain the objective and scope of the checks clearly.

---

## Q7. What is Regression Testing? What is Retesting? Explain their differences.

### Regression Testing

Regression Testing verifies that existing functionality has not been negatively affected by recent code changes, defect fixes or feature additions.

Test cases are selected based on change impact and risk.

**Storage QA example:** After a change to RAID 5 creation, I also verify relevant existing functionality such as RAID 0/1 creation, RAID status reporting, drive detection and storage accessibility to check for unintended side effects.

### Retesting / Confirmation Testing

Retesting verifies whether a specific previously reported defect has been fixed. The tester re-executes the previously failed test case on the corrected build. In ISTQB terminology, this is also called **Confirmation Testing**.

**Storage QA example:** If RAID 5 creation previously displayed an incorrect status, I run the same failed test case again after receiving the fix to confirm that the status is now correct.

### Difference

| Regression Testing | Retesting / Confirmation Testing |
|---|---|
| Checks for unintended side effects of changes | Verifies a specific defect fix |
| Covers existing functionality that may be affected | Re-executes the previously failed test case(s) |
| Test selection is based on impact and risk | Test selection is based on the reported defect |
| Looks for newly introduced problems | Confirms whether the original problem is resolved |

**Example:** For an NVMe drive-detection fix, retesting checks whether the drive is now detected; regression testing checks whether related namespace discovery and read/write operations still work.

Both may be required before accepting a corrected build.

---

## Q8. Explain the Release Testing Scenario, including Build, DUT, SUT, Test Execution, Pass/Fail results and Defect Reporting.

### Key Terms

- **Build:** A particular working version of software or firmware created by developers and provided to the testing team. Firmware is commonly delivered as a binary image.
- **DUT — Device Under Test:** The specific hardware device being tested, such as an NVMe SSD or RAID controller.
- **SUT — System Under Test:** The complete system or application being tested. For example, a server containing the SSD, PCIe connectivity, operating system and NVMe driver.

### Release Testing Workflow

1. **Receive the build:** Record the build or firmware version and identify the new features, fixes and changes.
2. **Analyse impact:** Review the changes and identify the relevant test cases.
3. **Prepare the test environment:** Configure the required server, DUT/SUT, operating system, drivers, firmware and tools.
4. **Install the build:** Apply the target software or firmware using the supported procedure and verify the installed version.
5. **Perform smoke testing:** Check critical functionality and confirm that the build is suitable for further testing.
6. **Execute test cases:** Run the planned cases, compare actual behaviour with expected behaviour, and record results. Collect logs and other evidence.
7. **Investigate failures:** Determine whether the failure is caused by a script issue, setup issue or product issue.
8. **Report confirmed defects:** Document the reproducible product issue and submit it to the development team.
9. **Retest and regression test:** After a corrected build is provided, verify the specific fix and check relevant existing functionality.
10. **Prepare the test report:** Summarize execution results and outstanding defects.

### PASS and FAIL

- **PASS:** Actual behaviour matches the expected behaviour.
- **FAIL:** Actual behaviour differs from the expected behaviour.

A failed test execution does not automatically mean that the product is defective. First check the test script and test environment. Raise a product defect only when the product violates the requirement under a valid test setup.

### Defect Reporting

A defect report generally includes:

- Defect ID and summary.
- Build version and test environment.
- Detailed description and steps to reproduce.
- Expected result and actual result.
- Relevant logs, screenshots or other evidence.
- Severity and priority, where required by the team's process.

This gives developers enough information to reproduce, investigate and fix the issue.

---

# PRIORITY 2 — IMPORTANT

## Q1. What is SDLC? Explain its stages.

**SDLC** stands for **Software Development Life Cycle**. It is the complete process followed by an organization to develop, release and maintain a software product.

### Stages of SDLC

1. **Idea:** Identify, analyse and approve the product requirement or idea.
2. **Design:** Architects and designers prepare the product architecture and design.
3. **Coding:** Developers implement the design by writing code.
4. **Testing:** Testers verify the product against requirements and identify defects.
5. **Release:** The tested and approved product is released to customers.
6. **Support:** The support team helps customers resolve product-related issues after release.
7. **End of Life (EOL):** The product reaches the end of its supported life, and further development or support may stop.

```text
Idea → Design → Coding → Testing → Release → Support → EOL
```

**Tester involvement:** Testing is not limited to the stage after coding. Testers can contribute from requirement understanding and design through test planning, execution, defect reporting, release validation and post-release issue investigation.

---

## Q2. What is STLC? Explain its stages and difference from SDLC.

**STLC** stands for **Software Testing Life Cycle**. It is the structured process followed by the testing team to plan, design, execute and report software testing activities.

### Six stages of STLC

1. **Requirement Analysis:** Understand customer requirements, review FVD/PVD documents, identify testable requirements and clarify doubts.
2. **Test Planning:** Decide testing scope, approach, resources, environment, schedule and estimation.
3. **Test Design:** Prepare test scenarios, positive and negative test cases, test data and expected results.
4. **Test Environment Setup:** Configure the required hardware and software, install the build and verify testbed readiness.
5. **Test Execution:** Execute test cases, compare actual and expected behaviour, record results and collect logs/evidence.
6. **Test Reporting:** Summarize total, passed, failed and blocked test cases, defects raised and overall testing status.

```text
Requirement Analysis
        ↓
   Test Planning
        ↓
    Test Design
        ↓
Test Environment Setup
        ↓
  Test Execution
        ↓
  Test Reporting
```

### Difference between SDLC and STLC

| SDLC | STLC |
|---|---|
| Software Development Life Cycle | Software Testing Life Cycle |
| Focuses on developing, releasing and maintaining the product | Focuses on testing the product |
| Includes idea, design, coding, testing, release, support and EOL | Includes requirement analysis, planning, design, environment setup, execution and reporting |
| Involves developers, testers, architects and other teams | Primarily describes testing-team activities |
| Produces a software product | Produces test results, defect reports and quality evidence |

**Example:** In SDLC, a storage management application is developed and released. In STLC, testers analyse its requirements, prepare test cases, configure the test environment, execute tests and report defects.

---

## Q3. What is the Bug Life Cycle?

A **Bug Life Cycle** describes the stages a defect passes through from the time it is reported until it is resolved and closed.

### Typical Bug Life Cycle

```text
Test Case Execution
        ↓
   Failure Found
        ↓
     New Bug
        ↓
       Open
        ↓
     Assigned
        ↓
   In Progress
        ↓
      Fixed
        ↓
 Tester Verification
     ↙         ↘
 Passed       Failed
   ↓            ↓
 Closed      Reopened
                ↓
          Back to Developer
```

1. **New:** Tester identifies and reports the defect.
2. **Open:** The defect is reviewed and accepted for investigation.
3. **Assigned:** It is assigned to the responsible developer.
4. **In Progress:** The developer investigates and works on the fix.
5. **Fixed:** The developer provides a corrected build or fix.
6. **Tester Verification:** The tester executes the failed test case again.
7. **Closed:** The issue is resolved and the tester closes the defect.
8. **Reopened:** The issue still exists, so it is sent back to the developer.

Other possible resolutions include **Duplicate, Invalid, Cannot Reproduce, Won't Fix** and **Deferred**. Exact states and transitions can vary by organization and defect-tracking tool.

---

## Q4. What is a Bug Report? What is Bug Configuration?

### Bug Report

A **Bug Report** is a documented description of an observed defect. It provides the information needed by the development team to understand, reproduce and investigate the issue.

Important fields include:

- Bug ID and summary/title.
- Detailed description.
- Build or firmware version.
- Test environment and configuration.
- Preconditions and steps to reproduce.
- Expected result and actual result.
- Severity and priority.
- Reproducibility and defect status.
- Assignee.
- Logs, screenshots and other diagnostic evidence.

**Example:**

- **Summary:** NVMe drive is not detected after server reboot.
- **Expected:** The supported NVMe SSD should appear in the device list.
- **Actual:** The SSD is missing after reboot.
- **Evidence:** `nvme list` output and relevant system logs.

### Bug Configuration

**Bug Configuration** means recording the exact environment and hardware/software configuration in which the defect occurred. This helps another engineer reproduce the issue and investigate its cause.

For storage/server testing, it may include:

- Server model, CPU and DIMM configuration.
- BIOS, BMC and CPLD versions.
- SSD/HDD model and drive firmware.
- RAID controller model and firmware.
- Operating-system, kernel and driver versions.
- Storage topology and RAID configuration.
- Network, Fibre Channel or iSCSI configuration, where relevant.
- Test tool and workload parameters.

**Important:** The Bug Report documents the defect; Bug Configuration records the specific setup in which it was observed.

---

## Q5. What is the difference between Severity and Priority?

### Severity

**Severity** indicates how seriously a defect affects product functionality or operation. It is assessed mainly from the technical and functional impact.

### Priority

**Priority** indicates how urgently a defect needs to be fixed. It is influenced by business impact, release needs and urgency.

| Severity | Priority |
|---|---|
| Indicates the impact of the defect | Indicates the urgency of fixing it |
| Mainly based on technical and functional impact | Mainly based on business and release requirements |
| Helps understand how serious the defect is | Helps decide the order in which defects are fixed |

**Priority levels in our notes:** Blocker, Critical, Major, Minor and Trivial.

**Severity scale in our notes:** Severity 1 is the highest and Severity 5 is the lowest. Actual labels and scales can vary between organizations.

### Examples

- **High Severity – High Priority:** A production storage system loses access to critical data.
- **Low Severity – Low Priority:** A minor spelling mistake appears on a rarely used screen.
- **Low Severity – High Priority:** An incorrect company logo appears on the homepage immediately before a major product launch.

**Remember:** Severity describes the impact; Priority describes how urgently the issue should be fixed. They are related, but they are not always the same.

---

## Q6. What is Test Case Execution? Explain Test Execution Reporting.

### Test Case Execution

**Test Case Execution** is the process of running prepared test cases on the DUT or SUT and comparing the actual behaviour with the expected behaviour.

During execution, the tester:

1. Confirms that the required build and test environment are ready.
2. Checks the test case preconditions.
3. Performs the steps in the test case.
4. Records the actual result and collects evidence or logs.
5. Compares the actual result with the expected result.
6. Updates the test case execution status.
7. Investigates failures and reports confirmed product defects.

### Common Test Execution Statuses

| Status | Meaning |
|---|---|
| **PASS** | Actual behaviour matches the expected behaviour. |
| **FAIL** | Actual behaviour differs from the expected behaviour. |
| **BLOCKED** | Execution cannot continue because a required condition or dependency is unavailable. |
| **NOT EXECUTED** | The test case has not yet been run. |
| **IN PROGRESS** | Execution is currently ongoing. |
| **N/A** | The test case does not apply to the current configuration, where this status is supported. |

### Test Execution Reporting

**Test Execution Reporting** is the process of summarizing the test activities and results for a build, test cycle or release.

A test execution report generally contains:

- Build/version and test environment details.
- Total, executed, passed, failed, blocked and not-executed test cases.
- Defects raised and their current status.
- Important logs, evidence and observations.
- Overall testing status and outstanding risks.

**Example — Storage Firmware Release:**

Suppose 100 test cases are selected for a firmware build:

| Result | Count |
|---|---:|
| Passed | 82 |
| Failed | 8 |
| Blocked | 5 |
| Not Executed | 5 |
| **Total** | **100** |

The report records these results along with the build version, server/drive configuration and defects raised for confirmed product failures.

**Important:** A failed automation run is not automatically a product defect. First check whether the cause is a script issue, setup issue or product issue.

---

## Q7. What is Agile Methodology?

**Agile** is an iterative and incremental approach to software development in which work is delivered in small cycles, with regular customer feedback and continuous improvement.

Instead of waiting until the entire product is completed, the team develops, tests and delivers working parts of the product through repeated iterations.

### Main Characteristics

- Frequent delivery of working software.
- Continuous customer collaboration and feedback.
- Close communication between team members.
- Ability to respond to changing requirements.
- Development and testing activities occur throughout the iterations.
- Continuous review and improvement.

**Example — Storage Product:**

A team developing storage management software may work in separate Sprints:

- Sprint 1: Drive discovery functionality.
- Sprint 2: RAID creation and management.
- Sprint 3: Firmware update functionality.

The QA team tests each increment, reports defects and provides feedback during the development process.

**Important:** Agile is an approach, not one specific project framework. Scrum is one framework used to implement Agile principles.

---

## Q8. What is Scrum? Explain Scrum Terminology and Sprint Planning.

### Scrum

**Scrum** is an Agile framework in which a team organizes work into fixed-length iterations called **Sprints** to deliver a usable product increment and obtain feedback.

### Important Scrum Terminology

**1. Product Backlog**

An ordered list of product requirements, features, improvements and defects that may need to be addressed. The Product Owner is responsible for managing and ordering it.

**2. Sprint Backlog**

The selected Product Backlog items for the Sprint, together with the plan for delivering them. Developers manage the work needed to achieve the Sprint Goal.

**3. Sprint**

A fixed-length period during which the Scrum Team works toward a Sprint Goal. Sprints commonly last one to four weeks.

**4. Epic**

A large requirement or functionality that can be divided into multiple related User Stories.

**5. User Story**

A requirement written from the user's perspective. A common format is:

`As a [user], I want [functionality], so that [benefit].`

Example: As a storage administrator, I want to create a RAID 5 group so that I can use the required protected storage capacity.

**6. Subtask**

A smaller work item created under a larger task or User Story.

Example: Prepare RAID test cases, configure the test environment and execute the test cases.

**7. Story Points**

A relative estimate of the effort, complexity and uncertainty involved in completing a User Story. Story points are not a direct measurement of hours.

### Scrum Roles

- **Product Owner:** Manages and orders the Product Backlog and helps maximize product value.
- **Scrum Master:** Facilitates Scrum, supports the team and helps address impediments.
- **Developers:** Plan and perform the work needed to create the Sprint Increment. This group can include developers, testers and other specialists.

### Sprint Planning

Sprint Planning takes place at the beginning of a Sprint. The Scrum Team discusses the work that can be completed and how it will be carried out.

Typical activities:

1. The Product Owner explains and clarifies the highest-priority Product Backlog items.
2. The team discusses the Sprint objective and defines the **Sprint Goal**.
3. Developers select suitable backlog items based on priority, capacity and discussion with the Product Owner.
4. Developers create a plan for completing the selected work.
5. The team confirms a realistic Sprint scope.

### Other Important Scrum Events

- **Daily Scrum:** Developers inspect progress toward the Sprint Goal and adapt their plan.
- **Sprint Review:** The team and stakeholders inspect the Sprint outcome and discuss what to do next.
- **Sprint Retrospective:** The team identifies what went well and what should improve in the next Sprint.

**Example — Storage QA Sprint:**

For a two-week Sprint focused on RAID validation, the team may select User Stories for RAID creation and drive-failure handling. Developers and testers plan the work during Sprint Planning, execute and validate it during the Sprint, demonstrate the outcome during Sprint Review, and discuss process improvements during the Retrospective.

**Important:** The Scrum Master facilitates the process; the Scrum Master does not simply assign every task to team members.

---

## Q9. What is Performance Testing? Explain Load Testing, Stress Testing and Scalability Testing.

### Performance Testing

**Performance Testing** is a type of non-functional testing used to evaluate how a system behaves under different workloads and operating conditions.

For storage products, important performance measurements include:

- **IOPS:** Number of input/output operations completed per second.
- **Throughput:** Amount of data transferred per second.
- **Latency:** Time taken to complete an I/O operation.

### 1. Load Testing

Load Testing verifies whether the product can handle the expected or specified workload within its supported operating limits.

**Example:** Run the specified read/write workload on a storage system and measure IOPS, throughput and latency to confirm that it meets the performance requirements.

### 2. Stress Testing

Stress Testing applies workloads beyond the normal or specified operating level to evaluate system stability, failure behaviour and recovery.

**Example:** Increase the I/O workload beyond the normal target and observe whether the storage system remains stable, reports errors correctly and recovers as expected when the workload is reduced.

### 3. Scalability Testing

Scalability Testing evaluates how effectively a system handles an increase in workload, users, data or resources.

**Example:** Increase the number of host workloads or connected drives in supported configurations and observe how IOPS, throughput and latency change as the system scales.

### Difference

| Load Testing | Stress Testing | Scalability Testing |
|---|---|---|
| Tests expected workload levels | Tests beyond normal or specified workload levels | Tests increasing workload or resources |
| Checks whether requirements are met under expected load | Checks stability, limits and recovery under excessive load | Checks how performance changes as the system grows |
| Example: Run the target I/O workload | Example: Push workload beyond the target | Example: Increase hosts or drives and measure performance |

**Remember:** Load testing checks the expected workload, stress testing explores behaviour under excessive load, and scalability testing checks how the system responds as workload or resources increase.

---

# PRIORITY 3 — SECONDARY

## Q1. What is the difference between White Box, Black Box and Grey Box Testing?

These are testing approaches based on how much knowledge the tester has about the internal implementation of the product.

### 1. White Box Testing

White Box Testing verifies the internal code, logic and program flow. The tester needs knowledge of the source code or internal implementation.

**Example:** Examining the code that validates RAID configuration parameters and checking whether all conditions are handled correctly.

### 2. Black Box Testing

Black Box Testing verifies the external functionality of a product without requiring knowledge of its internal source code. The tester provides inputs and checks whether the actual output matches the expected behaviour.

**Example:** Selecting compatible drives, creating a RAID group and verifying whether the RAID configuration is created correctly.

### 3. Grey Box Testing

Grey Box Testing combines aspects of White Box and Black Box Testing. The tester has partial knowledge of the internal design or architecture and uses it while testing the external functionality.

**Example:** Testing RAID creation through the management interface while also using controller configuration details and internal logs to investigate the result.

### Difference

| Factor | White Box | Black Box | Grey Box |
|---|---|---|---|
| Internal knowledge | Detailed knowledge of code/logic | No internal code knowledge required | Partial knowledge of internal design |
| Focus | Internal logic and code paths | External functionality | External behaviour with selected internal knowledge |
| Example | Inspect RAID validation logic | Verify RAID creation through the interface | Verify RAID creation and inspect controller logs |

---

## Q2. What is Equivalence Partitioning?

Equivalence Partitioning is a test case design technique in which input values are divided into groups or partitions that are expected to behave similarly. Instead of testing every possible value, we select representative values from each partition.

**Example:** Suppose a password must contain between 8 and 15 characters.

| Partition | Input length | Expected result |
|---|---:|---|
| Below valid range | Less than 8 | Invalid |
| Valid range | 8–15 | Valid |
| Above valid range | More than 15 | Invalid |

We can select one representative value from each partition, such as 6, 10 and 17 characters.

**Purpose:** It reduces the number of test cases while providing useful input coverage.

---

## Q3. What is Boundary Value Analysis?

Boundary Value Analysis (BVA) is a test case design technique in which values at and around the minimum and maximum supported limits are tested. Defects can occur when a product handles these limits incorrectly.

**Example:** Suppose a password must contain between 8 and 15 characters.

| Input length | Expected result |
|---:|---|
| 7 | Invalid |
| 8 | Valid |
| 9 | Valid |
| 14 | Valid |
| 15 | Valid |
| 16 | Invalid |

This checks values immediately below, at and immediately above the minimum and maximum boundaries.

**Difference from Equivalence Partitioning:** Equivalence Partitioning tests representative values from input groups; BVA concentrates on values around the group boundaries.

---

## Q4. What is Error Guessing?

Error Guessing is a test case design technique in which testers use their experience, product knowledge and understanding of common failure conditions to predict where defects may occur. It does not follow a fixed mathematical procedure.

**Example: RAID functionality**

Based on experience with RAID configuration, a tester may design negative test cases such as:

- Attempt RAID 5 creation with fewer than the required number of drives.
- Attempt RAID creation without selecting any drives.
- Use an unsupported drive combination.
- Check RAID behaviour after a member drive failure.

It helps identify possible defects that may not be covered by the normal test cases.

---

## Q5. What is RTM? What are Entry Criteria and Exit Criteria?

### 1. RTM — Requirement Traceability Matrix

A Requirement Traceability Matrix (RTM) is a document that maps product requirements to their corresponding test scenarios and test cases. It helps confirm that requirements are covered by testing.

**Why do we use RTM?**

- Verify that all requirements have test coverage.
- Identify requirements with missing test cases.
- Track test execution status against requirements.
- Support impact analysis when requirements change.

**Example:**

| Requirement | Related test cases | Execution status |
|---|---|---|
| RAID creation | TC01, TC02, TC03 | TC01 PASS, TC02 PASS, TC03 FAIL |
| Drive detection | TC04, TC05 | TC04 PASS, TC05 NOT EXECUTED |
| LUN mapping | TC06, TC07 | TC06 PASS, TC07 NOT EXECUTED |

### 2. Entry Criteria

Entry criteria are the conditions that must be satisfied before a testing activity can begin.

Examples:

- Required build is available and installed.
- Test environment and hardware are ready.
- Required test cases and test data are prepared.
- Necessary configurations, permissions and dependencies are available.

### 3. Exit Criteria

Exit criteria are the conditions that must be satisfied before a testing activity or test cycle can be considered complete.

Examples:

- Planned test cases have been executed or their status documented.
- Required regression testing is completed.
- Critical defects are fixed or formally accepted by the responsible stakeholders.
- Test results and outstanding defects are reported.
- Agreed testing objectives are achieved.

**Difference:** Entry criteria determine when testing can start; exit criteria determine when testing can be considered complete. Testing is complete when the agreed exit criteria are met or formally accepted.

---

## Q6. Explain the Waterfall Model and V-Model. What are their differences?

### 1. Waterfall Model

The Waterfall Model is a sequential software development model. Each phase is generally completed before the next phase begins.

Typical stages:

1. Requirements / Idea.
2. Design.
3. Coding / Implementation.
4. Testing.
5. Release / Deployment.
6. Support and Maintenance.

Testing is mainly performed after implementation, although reviews and other quality activities can happen earlier.

### 2. V-Model

The V-Model stands for **Verification and Validation Model**. It connects each development phase with a corresponding testing level. Test planning and design begin alongside the related development activities.

| Development phase | Corresponding testing level |
|---|---|
| Requirements analysis | Acceptance Testing |
| System design | System Testing |
| High-level design | Integration Testing |
| Low-level / module design | Unit Testing |
| Coding | Implementation at the bottom of the V |

### 3. Difference between Waterfall and V-Model

| Waterfall Model | V-Model |
|---|---|
| Sequential development phases | Development phases are mapped to corresponding testing levels |
| Testing is generally performed after implementation | Test planning is started early alongside development |
| Testing is shown as a later phase | Verification and validation activities are planned throughout the lifecycle |
| Suitable when requirements are stable and a simple sequential process is appropriate | Suitable when structured verification, validation and test traceability are important |

**Key point:** Waterfall shows a step-by-step development flow, whereas the V-Model emphasizes the relationship between each development phase and its corresponding testing phase.

---

## Q7. What is Security Testing?

Security Testing is a type of non-functional testing performed to identify security weaknesses and verify that a system protects its data and functionality from unauthorized access or misuse.

Its main objectives are to verify:

- **Authentication:** Only valid users can log in.
- **Authorization / Access Control:** Users can access only the resources and operations permitted to them.
- **Data Protection:** Sensitive data is protected during storage and communication.
- **Input Validation:** Invalid or malicious inputs are handled safely.
- **Session and Audit Handling:** Sessions are managed properly and important security events are recorded.

**Storage QA examples:**

- Verify that an unauthorized host cannot access a protected LUN.
- Verify that users without administrator privileges cannot perform restricted management operations.
- Verify that management interfaces require valid authentication.
- Verify that sensitive management communication uses the required secure connection.

**Key point:** Security Testing checks whether the product and its data remain protected against unauthorized access and security vulnerabilities.

---

