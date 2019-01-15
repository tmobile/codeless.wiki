See How to write a Service Call TestStep 

 - Once you are done writing the teststep . If you want to refer any value from that particular service call teststep response in another service call teststep.
 - - If you want to get a variable from response in first service call test step in other service call test steps.
 
#### Example Usage: 
-  Export id from response body service teststep. <br/>
 ``` Res Body: {"name":"etp","salary":"123456789","age":"100","id":"5817"} ```
- In overrides column you need to write as . <br/>
 ```export::key::JSONPATH::id ```.

| Target | overrides |
| ------ | --------- |
| customer.api.v1.employee.{id} | path:: id::keyname