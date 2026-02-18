# SkillWallet Automation Testing Suite

This repository contains a robust Playwright-based automated testing suite for the SkillWallet platform. It is engineered to handle dynamic UI elements, conditional enrollment flows, and multi-tab course interactions across three main roles: **Students**, **Operations Associates (OA)**, and **Project Managers**.

## 🛡️ Core Features (Hardening)

The suite has been hardened with advanced Playwright strategies to ensure high reliability:
- **Conditional Enrollment**: Scripts automatically detect if a course is "Access Now" (already owned) or "Add to Cart" (requires purchase/enrollment).
- **Tab & Popup Intelligence**: Automatically identifies if course content opens in a new tab or the same window, with breadcrumb-based recovery logic for SPA navigation.
- **Ambiguity Resolution**: Uses `.first()` and role-based locators to bypass "Strict Mode" violations caused by redundant DOM elements.
- **Configurable Tests**: Key variables (Email, Password, Course Name) are conveniently located at the top of each script.
- **Timeout Resiliency**: Extended timeouts (3-4 mins) for heavy content loading in VIP and Project modules.

## 🧪 Test Suite Breakdown

### 🎓 Student Workflows

#### 1. VIP Comprehensive Check (`tests/student-vip-all-fields.spec.ts`)
Verifies the complete student lifecycle for Virtual Internship Programs.
- **Verification**: Systematically clicks and validates content across 5+ tabs (Learning Journey, Courses, Capstone, Certificate, etc.).
- **Enrollment**: Handles cohort selection and program onboarding.

#### 2. Credit Course Workflow (`tests/Student-credit-course.spec.ts`)
Specifically designed for academic credit-bearing courses.
- **Financial Flow**: Automates "Pay with Credits" or "Pay Now" sequences.
- **Content**: Validates specific segments like **Labs** and **Assessments**.

#### 3. Standard Student Flow (`tests/Student.spec.ts`)
A fast-execution script for verifying login, basic navigation, and course progression.

### 🏗️ Operations & Projects

#### 4. Project Completion Flow (`tests/projects.spec.ts`)
Automates the lifecycle of a Capstone Project.
- **Kanban Automation**: Automatically drags tasks from "To-Do" to "To Be Reviewed".
- **External Links**: Verifies GitHub Repository links and "View Demo" popups.
- **Progress Tracking**: Validates that completion percentages are correctly reflected in the Skill Wallet.

#### 5. OA 20-Step Program Creation (`tests/oa-20-step-workflow.spec.ts`)
An exhaustive script for Program Managers to build entire curriculums.
- **Metadata**: Handles background uploads, learning outcomes, and FAQ units.
- **Approval**: Automates the submission of programs to the approval queue.

## 🚀 Execution Commands

Execute tests in **Single Worker** mode to observe interactions:

| Test Case | Command |
| :--- | :--- |
| **VIP Workflow** | `npx playwright test tests/student-vip-all-fields.spec.ts --project=chromium --headed --workers=1` |
| **Credit Course** | `npx playwright test tests/Student-credit-course.spec.ts --project=chromium --headed --workers=1` |
| **Project/Kanban** | `npx playwright test tests/projects.spec.ts --project=chromium --headed --workers=1` |
| **OA Workflow** | `npx playwright test tests/oa-20-step-workflow.spec.ts --project=chromium --headed --workers=1` |
| **All Tests** | `npx playwright test` |

## 📊 Reporting

View the visual execution summary:
```bash
npx playwright show-report
```
The report includes step-by-step logs, screenshots on failure, and console prints for progression status.
