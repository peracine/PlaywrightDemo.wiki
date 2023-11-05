# Prerequist
-Node.js (https://nodejs.org)  

# Installation
Playwright package includes the 'expect' librairy (https://playwright.dev/docs/test-assertions).

```console
npm init playwright@latest
```

# Testing
The provided [JavaScript code](https://github.com/peracine/PlaywrightDemo/tree/master/JavaScript) project shows how to write tests with the [Playwright test runner](https://www.npmjs.com/package/@playwright/test).

Run the following command from the 'JavaScript' directory
```console
npx playwright test
```
More information about the different parameters: https://playwright.dev/docs/intro#command-line

Generate the code and saving the session state at the end
```console
npx playwright codegen foo.com --save-storage=auth.json
```

# VS Code
Microsoft provides a [Test Explorer](https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright) extension for VS Code.
