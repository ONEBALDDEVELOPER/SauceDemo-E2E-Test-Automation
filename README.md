# saucedemo-E2E-Test-Automation

![Playwright Tests](https://github.com[your-username]/[repo-name]/actions/workflows/playwright.yml/badge.svg)

A [UI / API / Hybrid] test automation suite built with **Playwright** and **TypeScript** for **[Application Name]** (`[URL]`). This project demonstrates modern QA engineering practices including the Page Object Model (POM), data-driven testing, and automated CI/CD execution.

---

## Tech Stack

* **Framework:** Playwright
* **Language:** TypeScript
* **Design Pattern:** Page Object Model (POM)
* **Test Data:** [Static JSON / @faker-js/faker / API Seeding]
* **CI/CD:** GitHub Actions
* **Reporting:** Playwright HTML Reporter

---

## Test Coverage

The test suite covers the following end-to-end user flows and edge cases:

* **Authentication:** Valid login, invalid credentials, and locked-out user validation.
* **[Core Feature 1 — e.g., Shopping Cart]:** Adding/removing items, verifying cart badge counts, and price sorting.
* **[Core Feature 2 — e.g., Checkout Flow]:** Form field validations, dynamic subtotal/tax calculations, and order confirmation.
* **[Negative / Edge Cases]:** Boundary value checks and error message handling.

*(Optional for Project 5: Manual QA artifacts including the Test Plan, Test Cases, and Bug Reports can be found in the [`/docs`](./docs) folder.)*

---

## Project Structure

```text
├── .github/workflows/    # GitHub Actions CI/CD configuration
├── pages/                # Page Object Model classes (locators & actions)
├── tests/                # Automated test specifications
├── utils/                # Helper functions & test data generators
├── playwright.config.ts  # Playwright configuration (browsers, timeouts, reporters)
└── package.json          # Project dependencies and scripts
```

---

## Getting Started

### Prerequisites

* [Node.js](https://nodejs.org) (v18 or higher)
* npm

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com[your-username]/[repo-name].git
   cd [repo-name]
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Install Playwright browsers:
   ```bash
   npx playwright install
   ```

---

## Running Tests

```bash
# Run all tests in headless mode
npx playwright test

# Run tests in interactive UI mode
npx playwright test --ui

# Run a specific test file
npx playwright test tests/[filename].spec.ts

# View the HTML test report
npx playwright show-report
```

---

## Key Defects / Findings

During exploratory and automated testing, the following issues were identified:

1. **[Bug ID / Short Title]:** [Brief 1-sentence description of the bug and expected vs. actual behavior — great for showing attention to detail!]

---

## Test Execution Report

*(Tip: Take a screenshot of your passing Playwright HTML report, save it in a `docs/` or `assets/` folder, and link it below)*

![Playwright Test Report](./docs/report-screenshot.png)
