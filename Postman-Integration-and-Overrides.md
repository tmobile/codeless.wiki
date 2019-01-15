This page will give you the understanding and implementation of postman collection.
## Using postman collection for API testing :
* Create an API postman collection in standard format of postman. Recommended is to export the API request format as collection from postman.
* Create a folder with the service name with in the `models` folder and keep the collection inside of the service.
* Create a test suite (.xlsx) with in the `suites` folder and update the test data `t-` tab with the test steps.
* In test steps update the `Action` as `ServiceCall`, `Target` as `servicename.path` from `models`, `Input` as the API calling method `POST or GET or PUT or DELETE or any other`, rest of the fields can be more generic.
* Go to `exmaple_usage/bin` in command prompt and execute as `run.bat <testsuitename.xlsx>`
* Verify the logs and extended report for the test results.