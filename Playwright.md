# Playwright Automation Testing Documentation

## Prepared By

Abhishek Pradhan

## Purpose

This document provides a complete guide to installing, configuring, and using Playwright for web automation testing. It is intended for QA Engineers, Software Testers, and Automation Engineers who want to perform efficient end-to-end testing of web applications.

---

# 1. Introduction to Playwright

Playwright is an open-source automation framework developed by Microsoft. It enables reliable end-to-end testing for modern web applications across multiple browsers.

### Key Features

* Cross-browser testing (Chromium, Firefox, WebKit)
* Fast execution
* Auto-wait mechanism
* Parallel test execution
* Built-in reporting
* Screenshot and video capture
* API testing support
* Mobile device emulation

### Supported Languages

* JavaScript
* TypeScript
* Python
* Java
* C#

---

# 2. Prerequisites

Before installing Playwright, ensure the following software is installed:

### Node.js

Download and install Node.js from the official website.

Verify installation:

```bash
node -v
npm -v
```

Example Output:

```bash
v22.0.0
10.5.0
```

---

# 3. Installing Playwright

## Step 1: Create a Project Folder

```bash
mkdir PlaywrightProject
cd PlaywrightProject
```

## Step 2: Initialize Node Project

```bash
npm init -y
```

This creates a package.json file.

## Step 3: Install Playwright

```bash
npm init playwright@latest
```

The installation wizard will ask:

* TypeScript or JavaScript
* Test folder location
* GitHub Actions setup
* Browser installation

Choose options according to project requirements.

---

# 4. Verify Installation

Run:

```bash
npx playwright test
```

If installation is successful, Playwright will execute sample tests.

---

# 5. Project Structure

A standard Playwright project structure:

```text
PlaywrightProject
│
├── tests
│   ├── login.spec.js
│   ├── register.spec.js
│
├── pages
│   ├── LoginPage.js
│   ├── RegisterPage.js
│
├── utils
│   ├── testData.json
│
├── screenshots
│
├── playwright-report
│
├── playwright.config.js
│
└── package.json
```

---

# 6. Writing First Test

Example:

```javascript
import { test, expect } from '@playwright/test';

test('Homepage Title Test', async ({ page }) => {
  await page.goto('https://example.com');

  await expect(page).toHaveTitle(/Example/);
});
```

---

# 7. Understanding Locators

Playwright provides multiple locator strategies.

### By ID

```javascript
page.locator('#Email')
```

### By CSS

```javascript
page.locator('.login-button')
```

### By Text

```javascript
page.getByText('Login')
```

### By Role

```javascript
page.getByRole('button', { name: 'Login' })
```

Recommended:

```javascript
page.getByRole()
```

because it is more stable and readable.

---

# 8. Assertions

Assertions verify expected behavior.

Example:

```javascript
await expect(page).toHaveTitle('Home');
```

```javascript
await expect(locator).toBeVisible();
```

```javascript
await expect(locator).toContainText('Success');
```

---

# 9. Screenshots

Capture screenshots during execution.

```javascript
await page.screenshot({
  path: 'screenshots/homepage.png'
});
```

Full page screenshot:

```javascript
await page.screenshot({
  path: 'screenshots/fullpage.png',
  fullPage: true
});
```

---

# 10. Handling Forms

Example Login Test:

```javascript
await page.fill('#Email', 'test@test.com');
await page.fill('#Password', 'Password123');
await page.click('button[type="submit"]');
```

---

# 11. Page Object Model (POM)

POM improves maintainability.

### LoginPage.js

```javascript
export class LoginPage {
  constructor(page) {
    this.page = page;
    this.email = page.locator('#Email');
    this.password = page.locator('#Password');
    this.loginButton = page.locator('input.login-button');
  }

  async login(email, password) {
    await this.email.fill(email);
    await this.password.fill(password);
    await this.loginButton.click();
  }
}
```

---

# 12. Running Tests

Run all tests:

```bash
npx playwright test
```

Run a specific file:

```bash
npx playwright test tests/login.spec.js
```

Headed mode:

```bash
npx playwright test --headed
```

Debug mode:

```bash
npx playwright test --debug
```

---

# 13. Playwright Reports

Generate report:

```bash
npx playwright show-report
```

Report includes:

* Passed tests
* Failed tests
* Screenshots
* Execution time
* Error logs

---

# 14. Trace Viewer

Enable tracing:

```javascript
use: {
  trace: 'on-first-retry'
}
```

View trace:

```bash
npx playwright show-trace trace.zip
```

Benefits:

* Step-by-step execution
* Network requests
* Screenshots
* Console logs

---

# 15. API Testing

Example:

```javascript
import { test, expect } from '@playwright/test';

test('API Test', async ({ request }) => {
  const response = await request.get(
    'https://jsonplaceholder.typicode.com/posts'
  );

  expect(response.ok()).toBeTruthy();
});
```

---

# 16. Best Practices

### Use Stable Locators

Prefer:

```javascript
getByRole()
```

Avoid:

```javascript
nth-child()
```

### Use Page Object Model

* Improves readability
* Reduces duplication

### Avoid Hard Waits

Avoid:

```javascript
waitForTimeout(5000)
```

Use:

```javascript
await expect(locator).toBeVisible();
```

### Store Test Data Separately

Example:

```json
{
  "email": "test@test.com",
  "password": "Password123"
}
```

---

# 17. CI/CD Integration

Playwright can be integrated with:

* GitHub Actions
* Jenkins
* GitLab CI
* Azure DevOps

Benefits:

* Automated execution
* Faster feedback
* Continuous testing

---

# 18. Advantages of Playwright

* Open source
* Fast execution
* Reliable automation
* Cross-browser support
* Easy debugging
* Powerful reporting
* Modern framework

---

# 19. Real Project Usage

During QA Automation training and projects, Playwright can be used for:

* Login testing
* Registration testing
* Checkout testing
* Product search testing
* Add-to-cart testing
* API validation
* Cross-browser testing
* Regression testing

---

# 20. Conclusion

Playwright is one of the most powerful modern automation testing frameworks. It enables QA Engineers to create reliable, scalable, and maintainable automation suites. By using Page Object Model, proper locators, assertions, and reporting features, teams can improve software quality and accelerate testing processes.
