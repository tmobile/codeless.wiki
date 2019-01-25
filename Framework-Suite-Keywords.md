| keyword | Columns | Description |
| ------- | ------ | --------- |
| config | Action | Framework knows this is configuration step and loads your configuration sheet |
| serviceCall | Action | Framework will recognize this as a service step of your test case |
| goto | Action | Navigate to a page specified in input column |
| sendKeys | Action | defines send a text value action on a ui element |
| click | Action | defines a click operation on a page element for ui step |
|  |  |  |
| POST | Input | defines post service call operation |
| GET | Input | defines get service call operation |
|  |  |  |
| {{<key>}} | Target, Input, Overrides | A dynamic value declaration that refers data from test data source or fulfilled at run time |
| :: | Overrides | Used for keywords separation |
| export::empId::JSONPATH::id | Overrides | Indicates variable reference between two different steps. The export keyword says I want to export a value of "id" object from step execution of this service call response JSONPATH and then assign it to a variable called "empId" |
| body | Overrides | ... |
| body::string | Overrides | ... |
| path | Overrides | Reference query path of a service call|
| bodytemplate | Overrides | defines request body key value pair for a service step |
| JSONPATH | Overrides | Reference JSONPATH of a service call response |
| endpoint | Overrides | keyword that let's you define host, path of a service call |
| endpoint::host | Overrides | defines host value of a service call endpoint |
| protocol | Overrides | defines protocol value of a service call endpoint |
