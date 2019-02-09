## 1.Creating Service Test Suite
 - Setup a root folder named suites in example_usage which contains all the .xlsx test suite files (API, UI or a hybrid), including new ones you would write yourself.
 - Create a new .xlsx file in example_usage   
```ExampleFileName: "demo_ui.xlsx"```. <br/>
```ExampleTestSuiteFilePath: project_directory/codeless_skeleton/suites/demo_ui.xlsx```. 

### 1.1 Setting up Service Test config sheet
 - Create a config sheet in the .xlsx file that was created in the step 1. Config sheets **MUST** use the preface **"c-"** . <br/>```Example UI config sheet name : "c-demo"```.

| key |	value |	comments |
| --- | ----- | -------- |
| logging.details.enabled | TRUE |  |
| webdriver.parentTunnel |  |  |
| webdriver.tunnelIdentifier |  |  |


### 1.2 Writing a sample Service Test TestCase:
 - In this sheet, the user can start writing out the test steps desired for this test case, using the Framework Suite Keywords.
 - Create a new sheet in the same suite file that was created in step 1. TestCase sheets **MUST** use the preface **"t-"**
<br/>```Example UI TestCase sheet name : "t-test1"```.
 - Test suites **must** have at least one TestCase sheet, but can have as many as needed.

This sheet defines five common columns that are used by the framework to load it appropriately. 

An example of a TestCase sheet can be found in the **example_usage/suites** directory.

* Step column
  * Required. 
  * Short description of the test step. Can be any text value.
* Action column
  * Required.
  * Codeless [Framework keyword](https://github.com/tmobile/codeless/wiki/Framework-Suite-Keywords). 
  * Defines action the Codeless Framework will take for this test case step.
* Target column
  * Required for click, sendKeys and serviceCall actions.
* Input column
  * Required for config, navigate, sendKeys and serviceCall actions.
  * Variable text field depending on action selected.
* Override column
  * Optional in most cases. Required in some cases with API service calls. (serviceCall action).
  * Variable text field depending on action selected.

```Example UI test sheet name : "t-test1"```.

| Step | Action | Target | Input | Overrides |
| --- | ----- | -------- | --- | ----- |
| config setup | config |  |  |
| POST call to customer api | serviceCall | customer.api.v1.create | POST | body::string::{"name":"etp","salary":"123456789","age":"100"} |
| GET call from customer api | serviceCall | customer.api.v1.employee.{id} | GET | ```path::id::123``` |
