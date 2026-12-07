
## 🏗️ Framework Architecture

The OrangeHRM E2E Automation Framework follows a **layered architecture using Playwright, TypeScript, and Page Object Model (POM)**. It separates test scenarios, page interactions, test data, authentication, configuration, and reporting to improve maintainability, scalability, and reusability.

### 1. High-Level Architecture

```mermaid
flowchart TB
    A["GitHub Repository"] --> B["GitHub Actions CI/CD"]
    B --> C["Playwright Test Runner"]

    C --> D["Playwright Configuration<br/>playwright.config.ts"]
    D --> E["Authentication Setup<br/>auth.setup.ts"]
    E --> F["Storage State<br/>.auth/admin.json"]

    C --> G["Test Layer<br/>employee-lifecycle.spec.ts"]

    G --> H["Page Object Model"]
    H --> I["LoginPage.ts"]
    H --> J["PimPage.ts"]
    H --> K["LeavePage.ts"]

    G --> L["Test Data Management<br/>utils/testData.ts"]
    G --> M["Test Fixtures<br/>avatar.png"]

    I --> N["OrangeHRM Web Application"]
    J --> N
    K --> N

    G --> O["Assertions & Validations"]
    O --> P["Test Execution Results"]

    P --> Q["Playwright HTML Report"]
    P --> R["Allure Report"]
    P --> S["Screenshots / Videos / Traces"]

    R --> T["GitHub Pages"]
```

### 2. Project Folder Structure

```text
orangehrm-playwright-e2e/
│
├── .github/
│   └── workflows/
│       └── playwright.yml          # CI/CD pipeline
│
├── .auth/
│   └── admin.json                  # Saved authentication state
│
├── fixtures/
│   └── avatar.png                  # Employee profile image
│
├── pages/                          # Page Object Model
│   ├── LoginPage.ts
│   ├── PimPage.ts
│   └── LeavePage.ts
│
├── tests/                          # Test specifications
│   ├── auth.setup.ts               # Authentication setup
│   └── employee-lifecycle.spec.ts  # End-to-end workflow
│
├── utils/
│   └── testData.ts                 # Dynamic test data generation
│
├── playwright.config.ts            # Playwright configuration
├── package.json                    # Dependencies and scripts
├── package-lock.json
├── tsconfig.json                   # TypeScript configuration
│
├── playwright-report/              # HTML execution report
├── allure-results/                 # Allure raw results
├── allure-report/                  # Generated Allure report
│
└── README.md
```

### 3. Architecture Components & Responsibilities

| Component | Responsibility |
|---|---|
| **Test Layer** | Defines business workflows and test scenarios |
| **Page Object Model** | Encapsulates page locators and reusable UI actions |
| **Authentication Setup** | Performs login and generates reusable storage state |
| **Test Data Management** | Generates unique Employee IDs and future weekday leave dates |
| **Fixtures** | Provides reusable test resources such as employee images |
| **Playwright Config** | Manages browsers, projects, timeouts, retries and reporters |
| **GitHub Actions** | Automates test execution through CI/CD |
| **Allure Reporting** | Provides execution insights, severity, features and test steps |
| **Cleanup / Teardown** | Deletes created test employees to prevent orphan test data |

### 4. Test Execution Workflow

```mermaid
flowchart TD
    A["Developer Pushes Code to GitHub"] --> B["GitHub Actions Trigger"]
    B --> C["Install Dependencies"]
    C --> D["Install Playwright Browsers"]
    D --> E["Run Authentication Setup"]
    E --> F["Generate Storage State"]
    F --> G["Execute E2E Test Suite"]

    G --> H["Employee Onboarding"]
    H --> I["Leave Entitlement & Assignment"]
    I --> J["Employee List Search"]
    J --> K["Delete Test Employee"]

    K --> L["Assertions & Validation"]
    L --> M["Generate Test Reports"]

    M --> N["Playwright HTML Report"]
    M --> O["Allure Report"]
    M --> P["Screenshots / Videos / Traces"]

    O --> Q["Deploy Allure Report to GitHub Pages"]
```

### 5. End-to-End Scenario Coverage

| Execution Step | Module | Description |
|---|---|---|
| Step 1 | PIM | Create a dynamic employee and upload profile image |
| Step 2 | Leave | Add leave entitlement and assign leave dates |
| Step 3 | PIM | Search Employee List using the generated Employee ID |
| Step 4 | PIM | Delete the created employee and verify successful cleanup |

### 6. Key Architecture Principles

- **Page Object Model (POM):** Separates UI interactions from test scenarios.
- **Reusability:** Centralizes page actions and test data generation.
- **Authentication Reuse:** Uses Playwright storage state to avoid repeated logins.
- **Cross-Browser Testing:** Supports Chromium, Firefox, and WebKit.
- **Synchronization:** Uses Playwright auto-waiting and web-first assertions instead of hardcoded sleeps.
- **Dynamic Test Data:** Generates unique employee IDs and future leave dates.
- **Test Data Cleanup:** Removes created employees after execution.
- **Failure Debugging:** Captures screenshots, videos, and traces on test failures.
- **CI/CD Integration:** Executes automated tests through GitHub Actions.
- **Reporting:** Generates Playwright HTML and Allure reports, with Allure published through GitHub Pages.

### 7. Technology Stack

| Technology | Purpose |
|---|---|
| Playwright | Browser automation |
| TypeScript | Programming language |
| Node.js | Runtime environment |
| Page Object Model | Automation design pattern |
| GitHub Actions | CI/CD automation |
| Allure | Test reporting |
| GitHub Pages | Live report hosting |
| Chromium | Browser testing |
| Firefox | Cross-browser testing |
| WebKit | Cross-browser testing |

---

**Architecture Summary:** This framework is designed to provide maintainable, reusable, reliable, and scalable end-to-end test automation for enterprise HR workflows. It combines Playwright's browser automation capabilities with TypeScript, structured test design, cross-browser execution, CI/CD integration, and detailed test reporting.
