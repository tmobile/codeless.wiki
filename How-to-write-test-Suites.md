## Config sheet
Sheet name definition: "c-<example_name>", sheet name should be prefixed with 'c-' to be recognized as a
configuration sheet.
Configuration sheet defines configurations that are need to run code less tests. This sheet defines key value pairs and below are common properties used.

* platform-type: This config key gives user flexibility to choose what browser they want to use execute the test.
exampel:
```
chrome, ie or firefox
```

* sauce lab: webdriver.runlocal , setting this value to TRUE runs tests locally but FALSE will point to sauce lab using webdriver.hub configuration provided

* log properties: logging.details.enabled property gives flexablity for user if they want to see request/response logs in extent report

## Test sheet
Sheet name definition: "t-<example_name>", sheet name should be prefixed with 't-' to be recognized as a
test sheet.

This sheet defines five common column that is used by the framework to load it appropriately. 

* Step column
* Action column
* Target column
* Input column
* Override column

### Commenting out test steps: 
users can skip a test steps if the step name prefixed with '#' symbol.
example:
```
#step_name
```

