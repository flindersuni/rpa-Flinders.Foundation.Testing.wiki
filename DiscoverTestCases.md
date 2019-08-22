Dynamically detect and register use cases contained in the directory tree of a UiPath project.

## Arguments

| Name | Purpose | Direction | Type | Default Value |
| ---- | ------- | --------- | ---- | ------------- |
|TestCaseDirectory|The path to the directory that contains test cases.|In|String|System.IO.Directory.GetCurrentDirectory()|
|TestCases|A list of all discovered test cases.|Out|DataTable||
