# VWO Application – Test Plan

## Table of Contents
1. Objective
2. Scope
3. Inclusions
4. Exclusions
5. Test Environments
6. Defect Reporting Procedure
7. Test Strategy
8. Test Schedule
9. Test Deliverables
10. Entry and Exit Criteria
11. Test Execution
12. Test Closure
13. Tools
14. Risks and Mitigations
15. Approvals

---

# 1. Objective

This document outlines the **Test Plan for the VWO application**, which allows users to:

- Run **A/B tests**
- Measure experiment impact across multiple metrics
- Track both **leading and lagging indicators**
- Monitor **guardrail metrics** to stop negative experiments early

### Technology Stack

- React 18.2.0
- jQuery 2.1.1
- JavaScript
- Database: PostgreSQL
- Web Server: Apache (suggested)
- Nginx

---

# 2. Scope

The scope of testing includes:

- User Interface of VWO.com
- Login functionality
- Dashboard functionality
- Account creation
- Mobile compatibility
- Search functionality
- Checkout or user workflows

### Types of Testing

- Manual Testing
- Automated Testing
- Performance Testing
- Accessibility Testing

### Testing Environment Coverage

- Different browsers
- Multiple operating systems
- Various device types

### Evaluation Criteria

Testing success will be measured using:

- Number of defects discovered
- Testing completion time
- User satisfaction metrics

### Team Roles

- Test Lead
- QA Testers
- Developers

### Test Planning Elements

- Testing schedule and milestones
- Testing tools
- Documentation templates

---

# 3. Inclusions

This test plan covers the following areas:

## Introduction
Overview of the test plan including its purpose and scope.

## Test Objectives
Testing aims to:

- Identify defects
- Improve user experience
- Ensure application stability and performance

### Functional Areas Covered

- Login
- Dashboard Page
- Create Account

---

# 4. Exclusions

The following features are **out of scope** for testing:

- Support Page
- Support Widget (Zoho Chat)

---

# 5. Test Environments

Testing will be performed across multiple platforms and configurations.

## Environment URLs

| Environment | URL |
|-------------|-----|
| QA | qa.vwo.com |
| Pre Production | preprod.vwo.com |
| UAT | uat.vwo.com |
| Production | app.vwo.com |

## Supported Operating Systems

- Windows 10
- macOS
- Android
- iOS

## Browser Coverage

| OS | Browser |
|----|--------|
| Windows 10 | Chrome, Firefox, Edge |
| macOS | Safari |
| Android | Chrome |
| iPhone | Safari |

## Other Environment Considerations

- Network connectivity (Wi-Fi / Cellular / Wired)
- Hardware requirements (CPU, RAM, Storage)
- Security protocols (tokens, passwords, certificates)
- User roles and access permissions

---

# 6. Defect Reporting Procedure

## Defect Identification

A defect is identified when:

- The system deviates from requirements
- User experience issues occur
- Technical errors are detected

## Defect Reporting Steps

1. Log the defect using a defined template
2. Provide reproduction steps
3. Attach screenshots or logs
4. Assign severity and priority

## Defect Management

- Defects are tracked using **JIRA**
- Bugs are assigned to relevant teams
- Daily defect reports are shared with stakeholders

### Defect Process Contacts

| Area | Owner |
|-----|------|
| Frontend | Devesh |
| Backend | Sonal |
| DevOps | Prajeeth |

---

# 7. Test Strategy

## Step 1: Test Case Design

Test scenarios and test cases will be created using the following techniques:

- Equivalence Partitioning
- Boundary Value Analysis
- Decision Table Testing
- State Transition Testing
- Use Case Testing

Additional testing methods:

- Error Guessing
- Exploratory Testing

Test cases will be **prioritized based on risk and importance**.

---

## Step 2: Build Testing Process

1. Perform **Smoke Testing** to validate basic functionality.
2. If smoke testing fails:
   - Build will be rejected.
   - QA waits for a stable build.
3. If smoke testing passes:
   - Perform detailed functional testing.
4. Execute tests across multiple environments simultaneously.
5. Report bugs in the tracking tool.
6. Share daily defect reports with development management.

---

## Types of Testing Performed

- Smoke Testing
- Sanity Testing
- Regression Testing
- Retesting
- Usability Testing
- Functional Testing
- UI Testing

Testing cycles continue until **acceptable product quality is achieved**.

---

## Step 3: Best Practices

### Context Driven Testing
Testing based on the specific context of the application.

### Shift Left Testing
Testing begins early in the development lifecycle.

### Exploratory Testing
QA engineers explore the system beyond predefined test cases.

### End-to-End Testing
Validate complete user journeys across multiple features.

---

# 8. Test Schedule

The testing schedule will include the following phases:

| Task | Description |
|----|----|
| Test Plan Creation | Preparation of testing strategy |
| Test Case Creation | Designing test scenarios and cases |
| Test Case Execution | Running tests |
| Summary Report Submission | Final reporting |

### Duration

Testing will be conducted over **2 sprints**.

---

# 9. Test Deliverables

The following deliverables will be produced during the testing lifecycle:

- Test Plan
- Test Scenarios
- Test Cases
- Test Execution Reports
- Defect Reports
- Test Summary Report

---

# 10. Entry and Exit Criteria

## Requirement Analysis

### Entry Criteria

- Requirement documents received

### Exit Criteria

- Requirements understood
- Questions clarified with stakeholders

---

# 11. Test Execution

### Entry Criteria

- Test scenarios approved
- Test cases approved
- Application ready for testing

### Exit Criteria

- Test case execution reports generated
- Defect reports documented

---

# 12. Test Closure

### Entry Criteria

- All testing completed
- Test case and defect reports available

### Exit Criteria

- Final test summary report prepared

---

# 13. Tools

The following tools will be used:

- JIRA (Bug Tracking)
- Mind Mapping Tools
- Snipping Tool (Screenshots)
- Microsoft Word
- Microsoft Excel

---

# 14. Risks and Mitigations

| Risk | Mitigation |
|-----|-----------|
| Resource unavailable | Backup resource planning |
| Build URL not working | Work on alternate tasks |
| Limited testing time | Increase testing resources dynamically |

---

# 15. Approvals

The following documents require **client approval**:

- Test Plan
- Test Scenarios
- Test Cases
- Test Reports

Testing will proceed to the next phase **only after approvals are received**.

---