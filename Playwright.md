![playwright-logo](https://user-images.githubusercontent.com/27011431/168478153-d0534455-fb6b-4edb-9e15-fcb687bfad9f.png)  
# Presentation
**Playwright** (https://playwright.dev) is a browser automation framework.  
This Microsoft project started in 2019 by the former Chrome dev tool and Puppeteer engineers ([Andrey Lushnikov](https://github.com/aslushnikov), [Pavel Feldman](https://github.com/pavelfeldman)...).  
This library was first released in 2020.

* Cross-browser engines: Chromium (Chrome, MS Edge, Opera...), Gecko (Firefox), WebKit (Safari)  
* Cross-platform: Linux, Mac, Windows  
* Cross-language: JavaScript, TypeScript, Python, Java, .Net  
* Free and open source mostly written in TypeScript (https://github.com/microsoft/playwright)  
* Implements all basic features (headless, emulating, tracing, codegen, video, screenshot, parallelism, runner...)  
* Can be integrated with different testing frameworks (Jest, NUnit, PyTest...) _[show cases...](https://playwright.dev/docs/showcase#examples)_

# Playwright stack
![playwright-stack](https://user-images.githubusercontent.com/27011431/168480621-6df0275f-10a4-4022-ba77-fed1d43ed04a.png)  

# Multi language
**JavaScript**
```JavaScript
import {chromium} from 'playwright';

const browser = await chromium.launch();
const page = await browser.newPage();
await page.goto('http://foo.com');
await browser.close();
```
**C#**
```C#
using Microsoft.Playwright;	

using var playwright = await Playwright.CreateAsync();
await using var browser = await playwright.Chromium.LaunchAsync();
var page = await browser.NewPageAsync();
await page.GotoAsync("http://foo.com");
```

**Java**
```Java
import com.microsoft.playwright.*;

try (Playwright playwright = Playwright.create()){
	try (Browser browser = playwright.chromium()){
		Page page = browser.newPage();
		page.navigate("http://foo.com");
	}
}
```

**Python**
```Python
from playwright.sync_api import sync_playwright

with sync_playwright as p:
	browser = p.chromium.launch()
	page = browser.new_page()
	page.goto("http://foo.com")
	browser.close()
```

# Web-First Assertions
Playwright Test uses [expect](https://jestjs.io/docs/expect) library for test assertions.
```JavaScript
await expect(page.locator('.status')).toHaveText('Submitted');
```
* expect(locator).toBeChecked([options])
* expect(locator).toHaveAttribute(name, value[, options])
* expect(page).toHaveTitle(titleOrRegExp[, options])
* expect(page).toHaveURL(urlOrRegExp[, options])
* expect(apiResponse).toBeOK()
* [all assertions...](https://playwright.dev/docs/test-assertions)

A new 'universal' assertion [pool](https://playwright.dev/docs/test-assertions#polling) has been introduced in the 1.21 version and can be used for other things.
```JavaScript
await expect.poll(async () => {
  const response = await page.request.get('http://api.foo.com');
  return response.status();
}).toBe(200);
```

# Other testing frameworks
-Selenium (https://selenium.dev)  
-Cypress (https://cypress.io)  
-Puppeteer (https://pptr.dev)  
-WebdriverIO (https://webdriver.io)  
-TestCafé (https://testcafe.io)  
...

Comparisons with other frameworks:  
https://wonderproxy.com/blog/playwright-vs-puppeteer  
https://medium.com/sparebank1-digital/playwright-vs-cypress-1e127d9157bd  
https://www.encora.com/insights/selenium-vs.-playwright-is-the-king-in-trouble

# Conclusion
* Easy syntax
* Developer friendly (multi language, Docker, test runners, test fixture, CLI...)
* Integrated with different test frameworks (Jest, NUnit...)
* Integrated with different MV frameworks (React, Vue)
* VS Code extensions

# References
* [playwright.dev](https://playwright.dev)
* [Playwright's YouTube channel](https://www.youtube.com/c/Playwrightdev)
* [Playwright: A New Test Automation Framework for the Modern Web [Webinar]](https://www.youtube.com/watch?v=_Jla6DyuEu4)  
