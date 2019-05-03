Unlike other test frameworks, **do not reference Microsoft.NET.Test.Sdk** for Test Explorer support. Instead, simply reference the Fixie package.

If Test Explorer appears blank, rebuild your solution or click `Run All` to initiate the discovery phase. If the Visual Studio status bar reports an unexpected error, see the Output pane and select "Tests" from the drop down menu for diagnostic information.

Test Explorer includes a bitness setting, seen at `Test` \ `Test Settings` \ `Default Processor Architecture`. With MSTest and xUnit, you may have to change this setting in order for 64-bit-only and 32-bit-only test projects to be discovered and executed. **This setting is irrelevant to Fixie test projects, and can be ignored.** Fixie will run any mix of project bitness you happen to have in your solution, regardless of this setting.

When a test method has multiple test cases, such as when a custom convention invokes a parameterized test method multiple times with different inputs, each individual pass or failure appears in the detail pane within Test Explorer:

![Test Explorer](images/TestExplorer.png)