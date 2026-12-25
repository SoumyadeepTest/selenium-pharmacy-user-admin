# Test Automation Framework Overview

This project is a Java-based test automation framework designed for a pharmacy application. It uses **Selenium WebDriver** for browser automation, **TestNG** as the test runner, and **Maven** for dependency and build management.

## Key Technologies & Tools
*   **Language:** Java
*   **Testing Framework:** TestNG
*   **Automation:** Selenium WebDriver
*   **Reporting:** Allure Reports (for rich, visual test results)
*   **WebDriver Management:** WebDriverManager (for automatic driver setup)
*   **Excel Data Management:** Apache POI (for data-driven testing)
*   **Logging:** Log4j 2
*   **Build Tool:** Maven

## Framework Architecture

The framework follows a **Page Object Model (POM)** pattern, which promotes code reusability and maintainability by decoupling test logic from UI element locators.

### Directory Structure
*   `src/main/java/pages`: Contains Page Object classes (e.g., `LoginPage`) defining element locators using Selenium's `@FindBy` annotations.
*   `src/main/java/controller`: Contains Controller classes (e.g., `LoginController`) that handle the business logic and user interactions on pages.
*   `src/main/java/pageutils`: Contains utility classes (e.g., `GlobalUtils`) providing wrappers for Selenium actions like waits, JS-based interactions, and element state checks.
*   `src/test/java/base`: Contains core framework components:
    *   `BaseTest.java`: The foundation for all test classes, managing `WebDriver` lifecycle (setup/teardown), screenshots, and test reporting.
    *   `DriverFactory.java`: A factory class to instantiate `WebDriver` instances for different browsers (Chrome, Firefox, Edge) with custom configurations.
*   `src/test/java/utils`: Contains data-driven utilities like `ExcelUtils` to parse test data from Excel files.
*   `src/test/java/listeners`: Contains `TestListener` to handle TestNG lifecycle events, such as logging test outcomes and writing failures to logs.

## Notable Features
*   **Parallel Execution:** Configured via `maven-surefire-plugin` to run tests in parallel using multiple threads.
*   **Thread-Safe Drivers:** Uses `ThreadLocal<WebDriver>` in `BaseTest` to ensure thread safety during parallel execution.
*   **Data-Driven Testing:** Tests like `ExcelLoginTest` utilize external Excel data files to execute scenarios with multiple input sets.
*   **Enhanced Reporting:** Integrated with Allure to provide detailed reports, including automatic screenshots and page source capture for failed tests.
*   **Robust Interaction:** `GlobalUtils` includes advanced helper methods for element interaction, such as JavaScript-based clicking and invisibility checks, to handle dynamic application states.
