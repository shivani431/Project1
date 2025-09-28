# Project1
// file: login-and-screenshot.js
const { chromium } = require('playwright');

(async () => {
  // launch (headless: false to see the browser)
  const browser = await chromium.launch({ headless: true });
  const context = await browser.newContext();    // incognito-like context
  const page = await context.newPage();

  // navigate
  await page.goto('https://example.com/login', { waitUntil: 'networkidle' });

  // fill form (change selectors & creds)
  await page.fill('input[name="username"]', 'myUser');
  await page.fill('input[name="password"]', 'myPassword');

  // click login and wait for navigation or specific element
  await Promise.all([
    page.waitForNavigation({ waitUntil: 'networkidle' }),
    page.click('button[type="submit"]'),
  ]);

  // optionally assert or wait for an element visible after login
  await page.waitForSelector('#dashboard', { timeout: 5000 });

  // take screenshot
  await page.screenshot({ path: 'dashboard.png', fullPage: true });

  await browser.close();
  console.log('Done — screenshot saved as dashboard.png');
})();
