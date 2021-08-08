Fixie is a .NET test framework similar to NUnit and xUnit, but with an emphasis on low-ceremony defaults and flexible customizations.

* [Quick Start](#quick-start)
* [[Customizing the Test Project Lifecycle|Customizing-the-Test-Project-Lifecycle]]
* [[Command Line Arguments|Command-Line-Arguments]]
* [[Test Runner Integrations|Test-Runner-Integrations]]
* [[Continuous Integration Tools|Continuous-Integration-Tools]]

# Quick Start

Add a class library project to your solution, targeting `netcoreapp3.1` or higher.

You may reference the [Fixie](https://www.nuget.org/packages/Fixie/) package directly, but you likely want Visual Studio Test Explorer integration, in which case simply reference [Fixie.TestAdapter](https://www.nuget.org/packages/Fixie.TestAdapter/), which in turn installs Fixie for you.

Install a third-party assertion library such as [Shouldly](https://nuget.org/packages/Shouldly/).

Unlike MSTest and xUnit, **do not reference Microsoft.NET.Test.Sdk yourself**.

```xml
<!-- src/Example.Tests/Example.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net5.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Fixie.TestAdapter" Version="3.1.0" />
    <PackageReference Include="Shouldly" Version="3.0.2" />
  </ItemGroup>
</Project>
```

To run tests from the command line with the `dotnet fixie` command, install [Fixie.Console](https://www.nuget.org/packages/Fixie.Console/) as a .NET ["local tool"](https://docs.microsoft.com/en-us/dotnet/core/tools/global-tools#install-a-local-tool) at the root of your repo:

```sh
> dotnet new tool-manifest       # If you have not installed any tools in this repo yet.
> dotnet tool install Fixie.Console --version 3.1.0
```

Add a test class to the project. By default, a test class is any class whose name ends with Tests, and public instance methods in that class will be treated as tests. The test class will be instantiated once per test method. These defaults can be customized, but provide a simple starting point:

```cs
using Shouldly;

public class CalculatorTests
{
    public void ShouldAdd()
    {
        var calculator = new Calculator();
        calculator.Add(2, 3).ShouldBe(5);
    }

    public void ShouldSubtract()
    {
        var calculator = new Calculator();
        calculator.Subtract(5, 3).ShouldBe(2);
    }
}
```

To run your tests from the command line, execute `dotnet fixie` indicating your test project(s):

```
$ dotnet fixie *.Tests

Running Example.Tests

2 passed, took 0.02 seconds
```

To run your tests from inside Visual Studio, open Test Explorer (`Test` \ `Windows` \ `Test Explorer`). Rebuild your solution and click `Run All` to get started.