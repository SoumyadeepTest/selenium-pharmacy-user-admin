# Selenium Pharmacy Automation Project - Interview Guide

## 1. Project in one sentence

This project is a Java and Selenium TestNG automation framework for validating
the user-side mobile-number and OTP login flow of a pharmacy application. It also
provides reusable browser setup, page interactions, Excel data-driven testing,
logging, parallel execution, screenshots, and Allure reporting.

## 2. 30-second interview introduction

> “I developed a Maven-based Selenium automation framework in Java. The framework
> follows a layered design with a Page Object layer, controller/action layer,
> reusable utility layer, and TestNG base setup. It supports Chrome, Firefox, and
> Edge, and uses WebDriverManager for driver setup. The framework currently
> validates the user application's header, login page, mobile-number and OTP
> flow, and successful-login username. I used Apache POI for Excel data-driven
> testing, TestNG for execution and assertions, ThreadLocal for parallel
> WebDriver isolation, Java Util Logging for logs, and Allure for evidence and
> reports.”

## 3. Technology stack

| Technology | Version | How it is used |
|---|---:|---|
| Java | 21 | Main implementation language |
| Selenium WebDriver | 4.35.0 | Browser automation |
| TestNG | 7.11.0 | Test cases, assertions, parameters, data providers |
| Maven | - | Dependency management and build execution |
| Maven Surefire | 3.3.0 | Discovers and runs `*Test.java` classes |
| WebDriverManager | 6.3.2 | Resolves and configures browser drivers |
| Apache POI | 5.4.1 | Reads login data from Excel |
| Allure TestNG | 2.29.1 | Screenshots and failure evidence |
| Java Util Logging | JDK | Console and file logging |
| Lombok | 1.18.48 | Dependency available for boilerplate reduction |
| Rest Assured | 5.4.0 | Dependency available for future API testing |

## 4. Framework structure

```text
src/main/java
├── pages
│   └── LoginPage.java
├── controller
│   └── LoginController.java
└── pageutils
    └── GlobalUtils.java

src/test/java
├── base
│   ├── BaseTest.java
│   ├── BrowserConfig.java
│   ├── DriverFactory.java
│   └── ScreenSize.java
├── listeners
│   └── TestListener.java
├── login
│   ├── LoginTest.java
│   └── ExcelLoginTest.java
└── utils
    └── ExcelUtils.java

src/test/resources
├── logging.properties
└── testdata/LoginTestData.xlsx
```

## 5. Responsibility of each layer

### Test cases

`LoginTest` runs one login scenario with fixed mobile number `9111111111` and
OTP `123456`.

`ExcelLoginTest` is a data-driven test. A TestNG `@DataProvider` reads data from
the `LoginData` worksheet in `LoginTestData.xlsx`, and each valid row becomes a
separate test method invocation.

### Base test layer

`BaseTest` contains lifecycle setup and cleanup:

- Creates a browser before every test method.
- Accepts browser, headless, and screen parameters.
- Stores the WebDriver in `ThreadLocal<WebDriver>`.
- Opens the user or admin application.
- Sets a 10-second implicit wait.
- Captures success, failure, or skipped screenshots.
- Adds screenshots and failed page source to Allure.
- Quits the browser and clears the thread-local driver.

### Browser configuration

`BrowserConfig` is built through a builder and holds:

- Browser name
- Headless mode
- Screen size

`ScreenSize` provides DESKTOP, LAPTOP, TABLET, and MOBILE dimensions.
The default is Chrome, headed mode, and a 1920 x 1080 desktop window.

`DriverFactory` creates Chrome, Firefox, or Edge drivers. It:

- Uses WebDriverManager to set up the driver executable.
- Adds headless and window-size options.
- Disables notifications and browser extensions.
- Throws a clear runtime error for an unsupported browser.

### Page Object Model

`LoginPage` contains the locators for the pharmacy user login journey:

- Header, logo, wishlist, cart, and login button
- Welcome-back page logo and text
- Mobile number field and Send OTP button
- OTP field, Resend OTP button, and Verify & Login button
- Logged-in username

It uses Selenium `@FindBy` annotations and `PageFactory.initElements`.
The test code does not directly manage these locators.

### Controller/action layer

`LoginController` contains business actions and validations:

- Header verification
- Login-page navigation
- Login-page element and text validation
- Mobile-number entry
- OTP-page verification
- OTP entry and login submission
- Successful-login verification

The current success check compares the displayed username with `Test 1`.

### Reusable utility layer

`GlobalUtils` provides common Selenium operations:

- Explicit and implicit visibility checks
- JavaScript scrolling
- Element clickability waits
- Regular and JavaScript click methods
- Safe-click fallback
- Text retrieval
- Document-ready and AJAX page-load waiting
- Window switching

## 6. Test execution flow

1. Surefire discovers a `*Test.java` class.
2. TestNG calls `BaseTest.setDriver()`.
3. `BrowserConfig` and `DriverFactory` create the configured browser.
4. The test opens `https://clarivanceone.com/`.
5. `LoginController` validates the header and navigates to login.
6. The framework validates login-page elements and text.
7. The mobile number is entered and Send OTP is clicked.
8. The OTP page is validated and the OTP is submitted.
9. The framework waits for page readiness and verifies username `Test 1`.
10. `BaseTest.tearDown()` creates Allure evidence and closes the browser.

The framework also defines an admin application URL:
`https://aparna-three.witkid.in/`. It is not used by the current test cases.

## 7. Parallel execution and thread safety

In `pom.xml`, Surefire is configured as:

```xml
<parallel>methods</parallel>
<threadCount>3</threadCount>
```

TestNG methods may run in three parallel threads. `ThreadLocal<WebDriver>` keeps
one WebDriver per test thread, preventing browser sessions from being shared
between methods. The driver is removed after each method in `tearDown()`.

## 8. Data-driven testing

`ExcelLoginTest`:

1. Uses `@DataProvider(name = "loginData")`.
2. Calls `ExcelUtils.readExcelData(...)`.
3. Reads the `LoginData` sheet from `LoginTestData.xlsx`.
4. Skips null rows and rows with empty mobile-number or OTP values.
5. Uses `DataFormatter` so Excel values are passed to the test as strings.

Example test invocation:

```java
@Test(dataProvider = "loginData")
public void testLogin(String mobileNumber, String otp)
```

## 9. Synchronization strategy

The framework combines:

- A 10-second implicit wait
- Selenium `WebDriverWait`
- Visibility and clickability conditions
- JavaScript checks for element visibility
- Document ready-state and AJAX waiting
- Scroll and click fallback logic

For a stronger implementation, fixed `Thread.sleep()` calls in
`LoginController` could be replaced with explicit conditions for the OTP page,
response, and logged-in state.

## 10. Logging and reporting

### Java Util Logging

`logging.properties` sends `INFO` and higher-level messages to:

- The console
- `out.log`

`TestListener` logs passed, failed, and skipped test names.

When a test fails, `TestListener` appends the timestamp, test class, test name,
and exception stack trace to `error.log`.

### Allure

`BaseTest` attaches:

- A screenshot for passed, failed, or skipped tests
- The failure page source as an HTML attachment

Allure result data is generated in the `allure-results` directory.

## 11. Maven commands

Run the complete suite:

```powershell
mvn clean test
```

Run a specific test class:

```powershell
mvn clean test -Dtest=login.LoginTest
```

Run the Excel data-driven test:

```powershell
mvn clean test -Dtest=login.ExcelLoginTest
```

Generate and serve Allure report:

```powershell
mvn allure:serve
```

## 12. High-confidence interview answers

### Why did you use Page Object Model?

POM keeps locators and page initialization in `LoginPage`, while reusable actions
stay in `LoginController`. It separates test logic from Selenium implementation
and makes locator updates easier.

### Where does WebDriver setup happen?

`BaseTest` creates a `BrowserConfig`, and `DriverFactory` creates Chrome,
Firefox, or Edge. `BaseTest` also owns the browser cleanup.

### How do you support parallel execution?

Surefire runs TestNG methods in parallel with a thread count of three.
`ThreadLocal<WebDriver>` gives each thread an independent browser session.

### How do you handle synchronization?

The framework uses implicit waits, explicit `WebDriverWait` conditions,
visibility checks, JavaScript readiness checks, and click fallback methods.

### How does Excel data-driven testing work?

A TestNG data provider calls `ExcelUtils`, which reads the `LoginData` sheet and
returns a two-dimensional object array containing mobile-number and OTP pairs.

### How do you capture failure evidence?

The test listener logs the failure to `error.log`. `BaseTest` also captures a
failure screenshot and page source and attaches them to Allure.

### What is the coverage currently?

The current suite covers the user application's header, login navigation,
login-page text and elements, mobile-number entry, OTP entry, and username
verification after successful login.

### What improvements would you add next?

- Add environment and credential configuration outside source code.
- Replace fixed sleeps with explicit waits.
- Add negative login and invalid OTP scenarios.
- Add a TestNG suite XML for suites and browser groups.
- Add Allure step annotations and better attachments.
- Add CI/CD execution and report publishing.
- Add retries and more robust stale-element handling.
- Extend coverage to admin modules.
- Replace hard-coded expected username and URLs with configurable test data.

## 13. Concise closing statement

> “The framework uses Maven for build management, Selenium for browser actions,
> TestNG for test organization, POM for maintainability, ThreadLocal for parallel
> isolation, Apache POI for Excel datasets, JUL for logging, and Allure for
> reporting. My interview focus is that it demonstrates a maintainable and
> reusable login automation flow rather than only writing direct Selenium scripts.”
