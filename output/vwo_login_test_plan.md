# VWO Login Dashboard – Test Plan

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

This document outlines the **Test Plan for the VWO Login Dashboard** (app.vwo.com), which allows users to securely access the VWO optimization platform. The primary goals are to:

- Ensure a **secure, intuitive, and efficient login experience**.
- Validate core authentication, password management, and session management functionalities.
- Verify user experience (UX) requirements including mobile optimization, responsive layout, and accessibility features.
- Ensure technical performance (load < 2 seconds) and enterprise-grade security compliance (HTTPS, rate limiting).

### Technology Stack

- React 18.2.0
- TypeScript / JavaScript
- Database: PostgreSQL
- Web Server: Apache (suggested) / Nginx
- Cloud & CDN Infrastructure

---

# 2. Scope

The scope of testing includes:

- User Interface of the VWO Login Dashboard
- Core Login functionality (Email/Password)
- Real-time user input validation
- Password management (Forgot Password, strength limits)
- Mobile compatibility and responsive design
- User redirection workflow (successful login, trial signup)

### Types of Testing

- Manual Testing (Exploratory, Usability)
- Automated Testing (Functional, Regression)
- Performance Testing (Load time)
- Accessibility Testing (Screen readers, WCAG 2.1 AA)
- Security Testing (Brute-force protection, Session management)

### Testing Environment Coverage

- Different browsers (Chrome, Firefox, Safari, Edge)
- Multiple operating systems (Windows, macOS, Android, iOS)
- Various device types (Desktop, Tablet, Mobile breakpoints)

### Evaluation Criteria

Testing success will be measured using:

- Login success rate ≥ **95%**
- Zero successful brute-force attacks and zero session vulnerabilities
- Page load time < **2 seconds**
- Number of defects discovered and resolved
- User satisfaction ≥ **90%**

### Team Roles

- Test Lead
- QA Testers (Security, Performance, Automation)
- Developers
- DevOps

### Test Planning Elements

- Testing schedule and milestones mapped to Implementation Phases (Phase 1-3)
- Testing tools (JIRA, Postman, AXE, JMeter)
- Documentation templates

---

# 3. Inclusions

This test plan covers the following areas:

## Introduction
Overview of the test plan including its purpose and scope focused on VWO Login.

## Test Objectives
Testing aims to:

- Identify and fix authentication defects
- Ensure minimum login friction to improve retention
- Support enterprise security requirements
- Ensure seamless onboarding for new users

### Functional Areas Covered

- Login Form (Email, Password, Remember Me)
- User Input Validation (Real-time feedback, strength indicators)
- Password Recovery (Secure token generation)
- Interface Design (Dark/Light mode, Visual feedback)
- Platform Integrations (SSO, Re-direct post-login)

---

# 4. Exclusions

The following features are **out of scope** for testing:

- In-depth Support Page navigation
- Support Widget (Zoho Chat or similar support tooling)
- Core platform features occurring *after* successful authentication (e.g. creating actual A/B tests inside the dashboard)

---

# 5. Test Environments

Testing will be performed across multiple platforms and configurations matching production environments.

## Environment URLs

| Environment | URL |
|-------------|-----|
| QA | qa.vwo.com |
| Pre Production | preprod.vwo.com |
| UAT | uat.vwo.com |
| Production | app.vwo.com |

## Supported Operating Systems

- Windows 10/11
- macOS
- Android
- iOS

## Browser Coverage

| OS | Browser |
|----|--------|
| Windows 10/11 | Chrome, Firefox, Edge |
| macOS | Safari, Chrome |
| Android | Chrome |
| iPhone | Safari |

## Other Environment Considerations

- Network connectivity (Wi-Fi / Cellular / Wired) to validate latency responses
- Hardware requirements (Mobile devices vs Desktop memory footprints)
- Security protocols (Secure Session tokens, HTTPS, encrypted hashes)
- Feature Flags (Enabling/Disabling SSO, Light/Dark Modes)

---

# 6. Defect Reporting Procedure

## Defect Identification

A defect is identified when:

- Authentication workflows fail or bypass security
- The system deviates from PRD requirements (e.g. load time exceeds 2s)
- User experience issues occur (e.g. ARIA labels missing)
- Technical errors are detected (e.g. console errors, 500 API responses)

## Defect Reporting Steps

1. Log the defect using a defined JIRA template
2. Provide reproduction steps, expected behavior, and actual behavior
3. Attach screenshots, screen recordings, console logs, and network tab payloads
4. Assign severity and priority (e.g., Security & Login Blockers = P0)

## Defect Management

- Defects are tracked using **JIRA**
- Bugs are assigned to relevant teams
- Daily defect reports are shared with stakeholders

### Defect Process Contacts

| Area | Owner |
|-----|------|
| Frontend | Devesh (or assigned UI lead) |
| Backend & Security | Sonal |
| DevOps | Prajeeth |

---

# 7. Test Strategy

## Step 1: Test Case Design

Test scenarios and test cases will be created using the following techniques:

- Equivalence Partitioning & Boundary Value Analysis (e.g., password lengths, valid/invalid domains)
- State Transition Testing (e.g., account lockouts after failed attempts, session timeouts)
- Use Case Testing (e.g., New User Flow vs Returning User Flow)

Additional testing methods:

- Error Guessing (e.g., SQL injection strings in email field)
- Exploratory Testing (e.g., interrupting network while logging in)

Test cases will be **prioritized based on risk and importance** (Security and Core Functional flows first).

---

## Step 2: Build Testing Process

1. Perform **Smoke Testing** to validate the login button, default form, and backend alive status.
2. If smoke testing fails:
   - Build will be rejected.
   - QA waits for a stable build.
3. If smoke testing passes:
   - Perform detailed functional, security, and UI testing.
4. Execute tests across multiple environments simultaneously.
5. Report bugs in the tracking tool (JIRA).
6. Share daily defect reports with development management.

---

## Types of Testing Performed

- Smoke Testing
- Regression Testing
- Usability & Accessibility Testing (ARIA, WCAG 2.1 AA)
- Functional Testing (Forms, Validation)
- UI Testing (Light/Dark mode, Responsive styling)
- Security & Limit Testing (Rate Limiting, End-to-End Encryption)
- Performance Testing (Load time < 2s)

Testing cycles continue until **acceptable product quality is achieved** across all implementation phases.

---

## Step 3: Best Practices

### Context Driven Testing
Focus heavily on security metrics and high-priority business metrics (Login success rate >= 95%).

### Shift Left Testing
Testing authentication logic and API endpoints early in the development lifecycle before UI integration.

### Exploratory Testing
QA engineers explore the mobile keyboard behaviors, tablet rotation styling, and input limits beyond predefined cases.

### End-to-End Testing
Validate complete user journeys: New User Signups, Returning Users, Password Resets.

---

# 8. Test Schedule

The testing schedule aligns with the PRD Implementation Roadmap phases:

| Task | Target Phase | Description |
|----|----|----|
| Test Plan Creation | Phase 0 | Preparation of testing strategy |
| Phase 1 Test Execution | Core Authentication | Secure login form, basic validation, password reset |
| Phase 2 Test Execution | Enhanced UX | Mobile optimization, accessibility, validation feedback |
| Phase 3 Test Execution | Enterprise Features | SSO integration, login analytics, advanced monitoring |
| Summary Report Submission | End of Cycles | Final phase reporting |

### Duration

Testing will be conducted over **target sprint cycles matching release phases**.

---

# 9. Test Deliverables

The following deliverables will be produced during the testing lifecycle:

- Test Plan (This document)
- Test Scenarios Mapping
- Test Cases (Functional, Security, UX)
- Test Execution Reports
- Defect Reports
- Accessibility & Performance Output Logs
- Test Summary Report

---

# 10. Entry and Exit Criteria

## Requirement Analysis

### Entry Criteria

- VWO Login PRD received and approved

### Exit Criteria

- Requirements understood (Security standards, accessibility limits cleared)
- Questions clarified with stakeholders

---

# 11. Test Execution

### Entry Criteria

- Test scenarios approved
- Test cases approved
- Target environment (QA/UAT) ready for testing and accessible

### Exit Criteria

- Test case execution reports generated
- Severe security/functional defects (P0/P1) documented and resolved

---

# 12. Test Closure

### Entry Criteria

- All planned testing completed across target environments
- 100% test case execution rate logged
- Zero unresolved critical security vulnerabilities

### Exit Criteria

- Final test summary report prepared and reviewed

---

# 13. Tools

The following tools will be used:

- **JIRA** (Bug Tracking & Test Management)
- **Postman / cURL** (API interaction testing)
- **Lighthouse / WebPageTest / JMeter** (Performance monitoring)
- **AXE / NVDA / VoiceOver** (Accessibility standards checking)
- Mind Mapping Tools
- Snipping Tool (Screenshots)
- Microsoft Word / Excel

---

# 14. Risks and Mitigations

| Risk | Mitigation |
|-----|-----------|
| Resource unavailable | Backup resource planning |
| Target API / Environment down | Shift to alternative workflows or test offline unit capabilities where possible |
| Security vulnerabilities caught late | Shift-left testing via parallel API reviews; early SecOps collaboration |
| Performance target (<2s) missed | Use CDN caching and compress assets as detailed in the PRD; isolate metrics |

---

# 15. Approvals

The following documents require **client/stakeholder approval**:

- Test Plan
- Test Scenarios
- Test Cases
- Test Reports

Testing will proceed to the next phase **only after approvals are received**.

---
