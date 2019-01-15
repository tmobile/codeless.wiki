# Overview
* [Introduction](https://github.com/tmobile/codeless/wiki#introduction)
* [High-level features](https://github.com/tmobile/codeless/wiki#high-level-features)
* [Setup (readme)](https://github.com/tmobile/codeless/wiki#setup-readme)
* [Project Structure](https://github.com/tmobile/codeless/wiki#project-structure)

# Introduction

T-Mobile's Codeless Project is an open source Test Automation Framework that enables users to define web API and UI tests in a non-programmatic way, while leveraging application models to enable rapid development of maintainable test case automation.

Application and service models are seamlessly combined with keyword driven test definitions, to create suites of tests. Services are modeled using swagger or postman collections. UI applications are modeled using YAML based page objects. Test steps, cases, and suites are defined in excel spreadsheets, referencing model artifacts from the application under test.

# High-level features

- Model-based Testing
- Keyword Driven Test Steps
- Hybrid Test Cases invoking APIs and web based UIs
- Parallel Test Execution
- Dynamic Test Data injection with Runtime Overrides
- Selenium Grid support for remote UI test execution

### Built With
- Java
- Selenium
- REST Assured
- TestNG

# Setup
* How to [execute](https://github.com/tmobile/codeless/blob/master/README.md) sample codeless tests.

# Project Structure
Brief description on the structure of the code: library, skeleton/model, skeleton/tests. no need to dive too deep into how to define these and best practices. we'll create sub-pages for these.

Example usage project can be viewed here (link)

- bin directory contains the framework jar and shell script executors
- models directory contains multiple folders for defining service and ui application models
- suites directory contains the excel workbooks defining test suites

```
/bin
..run.bat
..run.sh
..codeless_test.jar

/models
../customer-service
....swagger.yaml
../order-service
....postman-collection.yaml
../online-store
....login-page.yaml
....cart-page.yaml

/suites
..regression.xlsx
..new-project.xlsx
```
# Contribute
How to change library code and compile

# Sub pages
(need to build instructions/samples for our stories e.g., comment line with '#'   https://rally1.rallydev.com/#/50073723271ud/detail/portfolioitem/feature/258707193376/userstories)
- Variable Definitions
- Models
- [Suites](https://github.com/tmobile/codeless/wiki/How-to-write-UI,-API-and-Hybrid-Test-Suites)
- [UI Test Specifics](https://github.com/tmobile/codeless/wiki/How-to-write-UI-Test-using-codeless)
- API Test Specifics
- Hybrid Test (passing variables between the two)