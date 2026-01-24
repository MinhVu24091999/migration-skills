---
title: Migrate Protractor E2E Tests to Playwright
impact: HIGH
impactDescription: Complete E2E framework replacement
tags: testing, e2e, protractor, playwright
---

## Migrate Protractor E2E Tests to Playwright

Protractor was Angular's official E2E testing framework (now deprecated). Playwright is the modern standard for E2E testing with better cross-browser support.

**Protractor Test (before):**

```typescript
// e2e/src/app.e2e-spec.ts
import { browser, by, element, ExpectedConditions as EC } from 'protractor';

describe('App', () => {
  beforeEach(async () => {
    await browser.get('/');
  });

  it('should display welcome message', async () => {
    const title = element(by.css('app-root h1'));
    expect(await title.getText()).toEqual('Welcome');
  });

  it('should navigate to users page', async () => {
    await element(by.css('[routerLink="/users"]')).click();
    await browser.wait(EC.urlContains('/users'), 5000);
    expect(await browser.getCurrentUrl()).toContain('/users');
  });

  it('should fill and submit form', async () => {
    await element(by.id('name-input')).sendKeys('John Doe');
    await element(by.id('email-input')).sendKeys('john@example.com');
    await element(by.css('button[type="submit"]')).click();

    await browser.wait(EC.presenceOf(element(by.css('.success-message'))), 5000);
    expect(await element(by.css('.success-message')).getText()).toContain('Success');
  });

  it('should filter list items', async () => {
    await element(by.css('.search-input')).sendKeys('test');
    await browser.wait(EC.stalenessOf(element(by.css('.loading'))), 5000);

    const items = element.all(by.css('.list-item'));
    expect(await items.count()).toBeLessThan(10);
  });

  it('should handle login flow', async () => {
    await element(by.css('[data-test="login-button"]')).click();

    // Wait for modal
    await browser.wait(EC.visibilityOf(element(by.css('.login-modal'))), 5000);

    await element(by.css('#username')).sendKeys('testuser');
    await element(by.css('#password')).sendKeys('password123');
    await element(by.css('.login-modal button[type="submit"]')).click();

    // Wait for redirect
    await browser.wait(EC.urlContains('/dashboard'), 10000);
    expect(await element(by.css('.user-name')).getText()).toContain('testuser');
  });
});

// e2e/protractor.conf.js
exports.config = {
  allScriptsTimeout: 11000,
  specs: ['./src/**/*.e2e-spec.ts'],
  capabilities: { browserName: 'chrome' },
  directConnect: true,
  baseUrl: 'http://localhost:4200/',
  framework: 'jasmine',
};
```

**Playwright Test (after):**

```typescript
// e2e/app.spec.ts
import { test, expect } from '@playwright/test';

test.describe('App', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/');
  });

  test('should display welcome message', async ({ page }) => {
    await expect(page.locator('h1')).toHaveText('Welcome');
  });

  test('should navigate to users page', async ({ page }) => {
    await page.click('a[href="/users"]');
    await expect(page).toHaveURL(/\/users/);
  });

  test('should fill and submit form', async ({ page }) => {
    await page.fill('#name-input', 'John Doe');
    await page.fill('#email-input', 'john@example.com');
    await page.click('button[type="submit"]');

    await expect(page.locator('.success-message')).toBeVisible();
    await expect(page.locator('.success-message')).toContainText('Success');
  });

  test('should filter list items', async ({ page }) => {
    await page.fill('.search-input', 'test');
    await expect(page.locator('.loading')).toBeHidden();

    const items = page.locator('.list-item');
    await expect(items).toHaveCount(await items.count());
    expect(await items.count()).toBeLessThan(10);
  });

  test('should handle login flow', async ({ page }) => {
    await page.click('[data-testid="login-button"]');

    // Wait for modal
    await expect(page.locator('.login-modal')).toBeVisible();

    await page.fill('#username', 'testuser');
    await page.fill('#password', 'password123');
    await page.click('.login-modal button[type="submit"]');

    // Wait for redirect
    await expect(page).toHaveURL(/\/dashboard/);
    await expect(page.locator('.user-name')).toContainText('testuser');
  });
});
```

**Playwright Configuration:**

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] },
    },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

**Locator mapping:**

| Protractor | Playwright |
|-----------|------------|
| `element(by.css('.class'))` | `page.locator('.class')` |
| `element(by.id('id'))` | `page.locator('#id')` |
| `element(by.buttonText('Submit'))` | `page.getByRole('button', { name: 'Submit' })` |
| `element(by.linkText('Click'))` | `page.getByRole('link', { name: 'Click' })` |
| `element.all(by.css('.item'))` | `page.locator('.item')` |
| `element.all().count()` | `locator.count()` |
| `element.getText()` | `locator.textContent()` |
| `element.sendKeys('text')` | `page.fill(selector, 'text')` |
| `element.click()` | `page.click(selector)` or `locator.click()` |
| `browser.get(url)` | `page.goto(url)` |
| `browser.getCurrentUrl()` | `page.url()` |

**Expected conditions mapping:**

| Protractor EC | Playwright |
|--------------|------------|
| `EC.presenceOf(el)` | `expect(locator).toBeAttached()` |
| `EC.visibilityOf(el)` | `expect(locator).toBeVisible()` |
| `EC.invisibilityOf(el)` | `expect(locator).toBeHidden()` |
| `EC.urlContains(str)` | `expect(page).toHaveURL(/str/)` |
| `EC.textToBePresentInElement(el, txt)` | `expect(locator).toContainText(txt)` |
| `browser.wait(EC, timeout)` | Built into expect (auto-waiting) |

**Package.json scripts:**

```json
{
  "scripts": {
    "e2e": "playwright test",
    "e2e:ui": "playwright test --ui",
    "e2e:debug": "playwright test --debug",
    "e2e:codegen": "playwright codegen localhost:3000"
  },
  "devDependencies": {
    "@playwright/test": "^1.40.0"
  }
}
```
