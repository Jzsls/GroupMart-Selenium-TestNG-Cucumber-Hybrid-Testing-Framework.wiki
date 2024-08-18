# GroupMart: Selenium-TestNG-Cucumber-Hybrid-Testing-Framework

## Overview

The **GroupMart: Selenium-TestNG-Cucumber-Hybrid-Testing-Framework** is a comprehensive test automation solution designed for testing web applications. This framework integrates Selenium WebDriver with TestNG and includes Cucumber for behavior-driven development (BDD) test cases, creating a hybrid approach to test automation.

## Features

- **Selenium WebDriver** for rubust browser automation
- **TestNG** for strategic BDD like data-driven testing (DDT) bsed on individual test type .xml profiles supporting parallel execution, flexible configurations, test grouping, and dependencies management for efficient and robust maven test suites
- **Cucumber** for showcasing behavior-driven development (BDD) of test cases
- **Implicit and Explicit wait mechanisms** for automating natural flow of AUT
- **Page-Object-Model (POM) implementation using `Page Factory`** to make tests more readable, reusable, easier to maintain and code redundency safe
- **Excellent HTML Test Reporting** using `Extent Reports` to visualize test results statistics
- **Management of external test and internal app json data** using `Jaskson Databind` 
- **Soft Assertions** usage specially in clean-up process after test execution for seemless program flow
- **Retry Mechanism** using `IAnnotationTransformer` and `IRetryAnalyzer` interfaces to avoid test flakiness
- **Fail Test Screenshot** using `ITestListener` to enhance test reporting
- **Concurrency Problem** resolution for parallel test execution using `ThreadLocal` java class
- **Java Streams** usage for code complexity reduction and test coherance enhancement
- Easy **integration with CI/CD pipelines** using **Jenkins** and **GitHub Webhooks**

## Dependencies

- **Java Development Kit (JDK)** 8 or higher
- **Apache Maven** for dependency management
- **IDE** such as IntelliJ IDEA or Eclipse
- **Web Browser** (e.g., Chrome, Firefox)

## Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Jzsls/GroupMart.git
