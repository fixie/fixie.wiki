Unlike other test frameworks, **do not reference Microsoft.NET.Test.Sdk** for Test Explorer support. Instead, simply reference the Fixie package.

**Until #193 is released, users of Visual Studio 15.8 or higher should go to Tools \ Options \ Test and deselect "For improved performance, only use test adapters in test assembly folder or as specified in runsettings file." Otherwise, Test Explorer will be unable to run .NET Framework tests.**

If Test Explorer appears blank, rebuild your solution or click `Run All` to initiate the discovery phase. If the Visual Studio status bar reports an unexpected error, see the Output pane and select "Tests" from the drop down menu for diagnostic information.

As with any .NET test framework, a long-standing Test Explorer bug allows Test Explorer to stop functioning due to an invalid test runner cache folder maintained by Test Explorer. Before filing a bug report against Fixie, please shut down all instances of Visual Studio, delete the contents of %TEMP%\VisualStudioTestExplorerExtensions, open the solution, rebuild, and try again. If it works at that point, please file a bug with the VSTest team instead.

Test Explorer includes a bitness setting, seen at `Test` \ `Test Settings` \ `Default Processor Architecture`. With MSTest and xUnit, you may have to change this setting in order for 64-bit-only and 32-bit-only test projects to be discovered and executed. **This setting is irrelevant to Fixie test projects, and can be ignored.** Fixie will run any mix of project bitness you happen to have in your solution, regardless of this setting.