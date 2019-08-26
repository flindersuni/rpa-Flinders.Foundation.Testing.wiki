Replaces the activities path to the newly specified XAML file to execute. 

This is used to work around a known issue that prevents dynamic paths in InvokeWorkflow activities when they are used in Library projects.

## Arguments

| Name | Purpose | Direction | Type | Default Value |
| ---- | ------- | --------- | ---- | ------------- |
|TestRunnerFilePath|The full path to the test TestFramework\TestRunner.xaml file|In|String||
|ExistingTestCaseFilePath|The existing path to the test case specified in the test runner file that needs to be replaced.|In|String||
|NewTestCaseFilePath|The new path to the test case to be specified in the test runner file.|In|String||