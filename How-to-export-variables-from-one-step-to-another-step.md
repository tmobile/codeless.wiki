This section describe how response object values of a service call can be referenced by service or ui steps. Using 'export' keyword the framework knows that this service step response result should be stored in a global data storage with a key reference. Any step who refers that key can get response object value of the service call response.

If you are not familiar on how to write service step, see How to write a Service Call TestStep. 

 - Once you are done writing the teststep . If you want to refer any value from that particular service call teststep response in another service call teststep.
 - If you want to get a variable from response in first service call test step in other service call test steps.
 
#### Example Usage: 
-  Export id from response body service teststep. <br/>
 ``` Res Body: {"name":"etp","salary":"123456789","age":"100","id":"5817"} ```
- In overrides column you need to write the following . <br/>

| Step| Action | Target| Input |overrides |
| --------- | --------- | --------- | --------- | --------- |
| POST call to customer api | serviceCall | customer.api.v1.create | POST | export::keyname::JSONPATH::id |

- In any service call step depends on where you want to use we need to write as shown below. So at run time it replaces it with dynamic value from the response body of the export service teststep

- Other keywords besides JSONPATH that you can use are HEADER, HEADER_REQUEST,BODYSTRING,JSONPATH_REQUEST, and XMLPATH. The 2 keywords ending on "_REQUEST" exports variables that were used in the request, rather than the response.
#### Example usage for PathParams override of a service step

| Step| Action | Target| Input |overrides |
| --------- | --------- | --------- | --------- | --------- |
| GET call to customer api | serviceCall | customer.api.v1.employee.{id} | GET | path::id::{{keyname}}

#### Example usage for assertion override of ui step

| Step| Action | Target| Input |overrides |
| --------- | --------- | --------- | --------- | --------- |
| uistepName | uiAction | foldername.yamlpagename.webelementname | {{keyname}} | assertEquals::WebDriver::getTitle::{{keyname}} |

For above ui step you are saying I want to use the JSONPATH id extracted from service step should be used as an Input and as an assertion expected value.

If a step requires multiple overrides, you can either write the other overrides in multiple overrides column, or write each override per line in a multi-line cell. (In excel, hit alt+enter to make a new line). 
Example of an multi line override would be:
 `export::accessToken::JSONPATH::id_token (alt+enter) `

 `endpoint::host::{{host-url}} `

in one override cell

#### Example Usage for exporting WebDriver or WebElement value from ui step and use it in another ui step or service step
 - In Overrides column you need to write as `export::variablename::WebDriver/WebElement::corresponding methods`.

| Driver or Element | Method |
| ----------------- | ------ |
| WebDriver | getTitle |
| WebElement | getText |
| WebElement | getTagName |
| WebElement | getCssValue(String propertyName) |
| WebElement | getAttribute(String name) |


| Step| Action | Target| Input |overrides |
| --------- | --------- | --------- | --------- | --------- |
| uistepName | uiAction | | https://www.google.com | export::abc::WebDriver::getTitle |
| uistepName | uiAction | foldername.yamlpagename.webelementname | {{abc}} | export::def::WebElement::getText |
| serviceStepName | serviceAction | customer.api.v1.employee.{id} | GET | path::id::{{def}} |



