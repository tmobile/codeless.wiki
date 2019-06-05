This functionality was implemented to support test case reporting to a TCM such as Rally or qTest.

To enable support of plugins in the codeless framework, you first need a plugin jar (note if you create the plugin jar with dependencies, you can use that for test execution *and* plugins instead of having multiple jars) that contains a plugin manager class, such as this:

public class CodelessPluginManager implements SuiteHook, TestHook, StepHook, ExecutionHook {

