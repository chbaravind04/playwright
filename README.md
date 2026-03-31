# Playwright Tests

This project contains end-to-end tests for web applications using Playwright.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Install Playwright browsers:
   ```bash
   npx playwright install
   ```

## Running Tests

- Run all tests:
  ```bash
  npx playwright test
  ```

- Run tests in headed mode:
  ```bash
  npx playwright test --headed
  ```

- Run specific test file:
  ```bash
  npx playwright test e2e/example.spec.js
  ```

## Test Structure

- `e2e/` - End-to-end tests
- `tests/` - Additional test files
- `playwright.config.js` - Playwright configuration

## CI/CD

Tests are configured to run on GitHub Actions via `.github/workflows/playwright.yml`.