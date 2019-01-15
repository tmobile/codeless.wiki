## Config sheet
Sheet name definition: "c-<example_name>", sheet name should be prefixed with 'c-' to be recognized as a
configuration sheet.
Configuration sheet defines configurations that are need to run code less tests. This sheet defines key value pairs and below are common properties used.

* sauce lab: webdriver.runlocal , setting this value to TRUE runs tests locally but FALSE will point to sauce lab using webdriver.hub configuration provided

* log properties: logging.details.enabled property gives flexablity for user if they want to see request/response logs in extent report

## Test sheet

### Commenting out test steps: 
users can skip a test steps if the step name prefixed with '#' symbol.
example:
```
#step_name
```

