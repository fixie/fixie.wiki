Fixie is a .NET test framework similar to NUnit and xUnit, but with an emphasis on low-ceremony defaults and flexible customizations.

* [Quick Start](#quick-start)
* [Customizing the Test Project Lifecycle](#customizing-the-test-project-lifecycle)
* [Command Line Arguments](#command-line-arguments)
  * [Custom Arguments](#custom-arguments)
* [Test Runner Integrations](#test-runner-integrations)
  * [Visual Studio](#visual-studio)
  * [Azure DevOps](#azure-devops)
  * [TeamCity](#teamcity)
  * [AppVeyor](#appveyor)
  * [XML Reports](#xml-reports)
* [F# Support](#f-support)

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
    <PackageReference Include="Fixie.TestAdapter" Version="3.0.0" />
    <PackageReference Include="Shouldly" Version="3.0.2" />
  </ItemGroup>
</Project>
```

To run tests from the command line with the `dotnet fixie` command, install [Fixie.Console](https://www.nuget.org/packages/Fixie.Console/) as a .NET ["local tool"](https://docs.microsoft.com/en-us/dotnet/core/tools/global-tools#install-a-local-tool) at the root of your solution:

```sh
dotnet new tool-manifest
dotnet tool install Fixie.Console --version 3.0.0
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
$ cd Example.Tests
$ dotnet fixie *.Tests

Running Example.Tests

2 passed, took 0.02 seconds
```

To run your tests from inside Visual Studio, open Test Explorer (`Test` \ `Windows` \ `Test Explorer`). Rebuild your solution and click `Run All` to get started.


# Customizing the Test Project Lifecycle

.NET test frameworks have two phases: *discovery* and *execution*.

In the discovery phase, the framework inspects your test project and finds all the test classes and test methods. For instance, NUnit scans for attributes like `[Test]`, xUnit scans for `[Fact]`, and Fixie scans for the test class naming convention seen above. The discovery phase may happen all on its own, such as when Visual Studio needs to find out the full list of available tests to display within Test Explorer.

In the execution phase, the discovered test methods are invoked, and their results are tallied and reported.

We've already seen Fixie's "Default Convention" in the [Quick Start](#quick-start). If you have different opinions about how your test should be discovered and executed, you can replace the Default Convention with your own. To get started, then, let's first *recreate* the Default Convention explicitly. Taking the project you started in the [Quick Start](#quick-start), add these implementations of `ITestProject`, `IDiscovery`, and `IExecution`:

```cs
class TestProject : ITestProject
{
   public void Configure(TestConfiguration configuration, TestEnvironment environment)
   {
      configuration.Conventions.Add<MyDiscovery, MyExecution>();
   }
}
```

```cs
class MyDiscovery : IDiscovery
{
   public IEnumerable<Type> TestClasses(IEnumerable<Type> concreteClasses)
      => concreteClasses.Where(x => x.Name.EndsWith("Tests"));

   public IEnumerable<MethodInfo> TestMethods(IEnumerable<MethodInfo> publicMethods)
      => publicMethods.Where(x => !x.IsStatic);
}
```

```cs
class MyExecution : IExecution
{
   public async Task Run(TestSuite testSuite)
   {
      foreach (var test in testSuite.Tests)
         await test.Run();
   }
}
```

If you have no `ITestProject`, or if your `ITestProject` adds no conventions, Fixie will assume its Default Convention. The Default Convention works exactly as we've recreated it here with `MyDiscovery` and `MyExecution`.

Your own `IDiscovery` is free to apply different logic to narrow down the set of test project classes and methods to those which should be considered test classes and test methods. You might seek an attribute on the classes instead of this *Tests naming convention, or you may opt into static methods as we see in the [F# modules example](#f-support).

Your own `IExecution` is free to apply different logic before, after, and during each test being run. You're handed a `TestSuite` containing all the discovered test classes and test methods, and are free to perform any logic you want around calls to `test.Run()` and its overloads. Here, we see the Default Convention simply invokes each discovered test once with zero parameters. No test class instance is mentioned here, so like xUnit you will get one instantiation of the test class for each call to `test.Run()`.

If you add multiple conventions, they will run in order. Each `IExecution` runs the tests found by the corresponding `IDiscovery`.


## Example: Attribute-Based Discovery

Let's say you prefer using attributes to identify your tests, as in xUnit and NUnit. Begin by defining your conventional attributes:

```cs
[AttributeUsage(AttributeTargets.Class)]
public class TestClassAttribute : Attribute { }

[AttributeUsage(AttributeTargets.Method)]
public class TestAttribute : Attribute { }
```

Then, your `ITestProject` could register a custom `IDiscovery` in combination with the `DefaultExecution`:

```cs
class TestProject : ITestProject
{
   public void Configure(TestConfiguration configuration, TestEnvironment environment)
   {
      configuration.Conventions.Add<AttributeDiscovery, DefaultExecution>();
   }
}
```

```cs
class AttributeDiscovery : IDiscovery
{
   public IEnumerable<Type> TestClasses(IEnumerable<Type> concreteClasses)
      => concreteClasses.Where(x => x.Has<TestClassAttribute>());

   public IEnumerable<MethodInfo> TestMethods(IEnumerable<MethodInfo> publicMethods)
      => publicMethods.Where(x => x.Has<TestAttribute>());
}
```

Now, you can write test classes which use your new testing convention:

```cs
[TestClass]
public class CalculatorTester
{
   public void NotATest()
   {
      //This is no longer treated as a test, because it lacks the
      //[Test] attribute and is skipped over by your IDiscovery.
   }

   [Test]
   public void ShouldAdd()
   {
      var calculator = new Calculator();
      calculator.Add(2, 3).ShouldBe(5);
   }

   [Test]
   public void ShouldSubtract()
   {
      var calculator = new Calculator();
      calculator.Subtract(5, 3).ShouldBe(2);
   }
}
```

## Example: Attribute-Based Parameterization

The Default Convention has no opinions about where test parameters might come from. In order to work with parameterized tests, you'll need to express your parameterization scheme in the execution phase.

For example, you may wish to place a special attribute on parameterized tests, indicating the values to pass into the test method. Begin by defining that attribute:

```cs
[AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
public class Input : Attribute
{
    public Input(params object[] parameters)
    {
        Parameters = parameters;
    }

    public object[] Parameters { get; }
}
```

Next, customize the execution phase:

```cs
class TestProject : ITestProject
{
   public void Configure(TestConfiguration configuration, TestEnvironment environment)
   {
      configuration.Conventions.Add<DefaultDiscovery, ParameterizedExecution>();
   }
}
```

```cs
class ParameterizedExecution : IExecution
{
   public async Task Run(TestSuite testSuite)
   {
      foreach (var test in testSuite.Tests)
      {
         if (test.HasParameters)
         {
            foreach (var parameters in test.GetAll<InputAttribute>().Select(x => x.Parameters))
               await test.Run(parameters);
         }
         else
         {
            await test.Run(parameters);
         }
      }
   }
}
```

Now, you can write test classes which use your new testing convention:

```cs
public class CalculatorTests
{
    public void ShouldAdd()
    {
        var calculator = new Calculator();
        calculator.Add(2, 3).ShouldBe(5);
    }

    [Input(5, 3, 2)]
    [Input(8, 5, 30)]
    public void ShouldSubtract(int x, int y, int expectedDifference)
    {
        //This Test is invoked twice, once for each [Input(...)],
        //resulting in two test results, the first of which passes and the
        //second of which fails.
        var calculator = new Calculator();
        calculator.Subtract(x, y).ShouldBe(expectedDifference);
    }
}
```

## Example: Skipping Tests

Don't skip tests.

*But I really want to.*

The first rule of Test Club is you do not skip tests.

*Rules! Look, it's a bad idea when other people do it, but I have Reasons! After all, It Depends (TM)!*

Ok, fine. You can skip tests.

*Cool, how?*

Just skip them. Choose not to run them:

```cs
class BugMagnetExecution : IExecution
{
   public async Task Run(TestSuite testSuite)
   {
      foreach (var test in testSuite.Tests)
      {
         if (test.Name.EndsWith("_Skipped"))
            continue;

         await test.Run();
      }
   }
}
```

Fixie detects that some tests in the test suite were never run, and reports these as being skipped.

*Neat, but I'd like the results to include a reason explaining why I skipped them.*

So you have a reason other than "This is a bug and I'd like to hide that as severely as possible?"

*Listen here, you...*

Fine, fine:

```cs
[AttributeUsage(AttributeTargets.Method, Inherited = false, AllowMultiple = false)]
public class SkipAttribute : Attribute
{
   public SkipAttribute(string reason) => Reason = reason;

   public string Reason { get; }
}
```

```cs
class DescriptiveBugMagnetExecution : IExecution
{
   public async Task Run(TestSuite testSuite)
   {
      foreach (var test in testSuite.Tests)
      {
         if (test.Has<SkipAttribute>(out var skip))
         {
            await test.Skip(skip.Reason);
            continue;
         }

         await test.Run();
      }
   }
}

```

## Example: Infrequent Construction

Just like xUnit, `await test.Run()` implicitly constructs one instance of your test class for each test invocation. Contrast this with NUnit,
which constructs a test class once and reuses that instance across all the test methods. You might wish to set up some shared state using
such infrequent construction. Thankfully, you're free to construct the test class yourself, and provide it to `test.Run()`'s overloads.

```cs
class InstancePerClassExecution : IExecution
{
   public async Task Run(TestSuite testSuite)
   {
      // Iterate over the test *classes* explicitly.
      foreach (var testClass in testSuite.TestClasses)
      {
         // Construct a shared instance once per test class.
         var instance = testClass.Construct();

         foreach (var test in testClass.Tests)
         {
            // Provide the shared instance.
            await test.Run(instance);
         }
      }
   }
}
```

```cs
public class CalculatorTests
{
    private readonly Calculator calculator;

    public CalculatorTests()
    {
        calculator = new Calculator();
    }

    public void ShouldAdd()
    {
        calculator.Add(2, 3).ShouldBe(5);
    }

    public void ShouldSubtract()
    {
        calculator.Subtract(5, 3).ShouldBe(2);
    }
}
```

## Example: Async Setup

Imagine you start testing a new system and you occasionally find that the test methods in your test class all share a few setup steps. You might factor that code into the test class constructor, allowing each test method to focus on the individual scenario at hand.

That's great, until you any of your setup steps involve `async` methods. Test methods can be `async`, but C# constructors cannot. It might seem that you're stuck with leaving out the test class constructor, and repeating the `async` setup steps within each test method.

Instead, we can take over both the discovery and execution phases in order to describe a synchronous-or-asynchronous test setup convention:

```cs
class SetupDiscovery : IDiscovery
{
   public IEnumerable<Type> TestClasses(IEnumerable<Type> concreteClasses)
         => concreteClasses
            .Where(x => x.Name.EndsWith("Tests"));

   public IEnumerable<MethodInfo> TestMethods(IEnumerable<MethodInfo> publicMethods)
         => publicMethods
            .Where(x => !x.IsStatic)
            .Where(x => x.Name != "SetUp");
}
```

```cs
class SetupExecution : IExecution
{
   public async Task Run(TestSuite testSuite)
   {
      foreach (var testClass in testSuite.TestClasses)
      {
         foreach (var test in testClass.Tests)
         {
            var instance = testClass.Construct();

            var setUp = testClass.Type.GetMethod("SetUp");
            if (method != null)
               await method.Call(instance);

            await test.Run(instance);
         }
      }
   }
}
```

Here, we customize the discovery phase so that if a method appears in a test class but is named "SetUp", Fixie will not consider it to be a test method and will exclude it from the `TestSuite`.

Next, we customize the execution phase so that *we* will invoke `SetUp()` ourselves, exactly when we want to: right after test class instantiation, right before we run each test. The `MethodInfo.Call(...)` extension method is similar to `MethodInfo.Invoke(...)`, but is capable of calling both synchronous and asynchronous methods.

With this convention, we can write test classes in a few ways:

1. A test class could have no `SetUp()` method and will run just like the Default Convention.
2. A test class could have a synchronous `public void SetUp()`, and it will be invoked right before each test.
3. A test class could have an asynchronous `public async Task SetUp()`, and it will be invoked and awaited right before each test.

# Command Line Arguments

```
Usage: dotnet fixie [project]... [options] [-- [custom arguments]...]

    project
        The name of a test project to run. When this option
        is omitted, the project in the current directory is
        assumed. Specify multiple project names or use * wildcards
        to run multiple test projects.

    -c <configuration>
    --configuration <configuration>
        The configuration under which to build. When this option
        is omitted, the default configuration is `Debug`.

    -n
    --no-build
        Skip building the test project prior to running it.

    -f <framework>
    --framework <framework>
        Only run test assemblies targeting a specific framework.

    -t <pattern>
    --tests <pattern>
        Run only the tests whose full names match the given pattern.

    --
        Signifies the end of built-in arguments and the beginning
        of custom arguments.

    custom arguments
        Arbitrary arguments made available to custom discovery/execution classes.
```

## Custom Arguments

A discovery or execution customization class can access arbitrary command line arguments. Any command line arguments which appear after the special `--` separator argument will be available to you on your `ITestProject`'s `TestEnvrionment`. You're free to inspect the arguments directly, or process them with any command line argument parser just as you would with the `args` parameter of a `Main` method.

```
dotnet fixie --configuration Release -- --anything you --need goes --here
```

```cs
class TestProject : ITestProject
{
   public void Configure(TestConfiguration configuration, TestEnvironment environment)
   {
      var args = environmnet.CustomArguments; // ["--anything", "you", "--need", "goes", "--here"]

      // Parse 'args' as you would any args passed to Main(...).
   }
}
```

# Test Runner Integrations

## Visual Studio

If you have installed the [Fixie.TestAdapter](https://www.nuget.org/packages/Fixie.TestAdapter/) package, tests are discovered and executed in Test Explorer. When a test method has multiple test cases, such as when a custom convention invokes a parameterized test method multiple times with different inputs, each individual pass or failure appears in the detail pane:

![Test Explorer](images/TestExplorer.png)

## Azure DevOps

When `dotnet fixie` runs under Azure DevOps, results are reported to the "Tests" tab:

![Azure DevOps Report](images/AzureDevOps.PNG)

This support requires that you enable access to DevOps' test results API. To enable that access, ensure your Pipeline script includes the `$(System.AccessToken)` variable in environment variable `SYSTEM_ACCESSTOKEN` per the [DevOps predefined variables documentation](https://docs.microsoft.com/en-us/azure/devops/pipelines/build/variables?view=azure-devops&tabs=yaml#systemaccesstoken):

```yaml
pool:
  vmImage: windows-latest

steps:
- script: build
  env:
    SYSTEM_ACCESSTOKEN: $(System.AccessToken)
```

## TeamCity

When `dotnet fixie` runs under TeamCity, results are reported automatically.

## AppVeyor

When `dotnet fixie` runs under AppVeyor, results are reported automatically.

## XML Reports

For other Continuous Integration systems, you can enable XML reporting using the xUnit 2 format as a fallback. Here, we have a convention in which XML reports area generated only when running in a recognized CI system:

```cs
class TestProject : ITestProject
{
   public void Configure(TestConfiguration configuration, TestEnvironment environment)
   {
      if (environment.IsContinuousIntegration())
         configuration.Reports.Add(XmlReport.Create(context, "Report.xml"));
   }
}
```

# F# Support

Installation and usage within an F# test project is essentially the same as for C#, though F#'s inherent brevity for all-static *modules* allows for extra-clean test files. Consider using a convention with a custom `IDiscovery` that recognizes static methods as tests:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net5.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Fixie.TestAdapter" Version="3.0.0" />
    <PackageReference Include="Shouldly" Version="3.0.2" />
  </ItemGroup>

  <ItemGroup>
    <Compile Include="TestModuleDiscovery.fs" />
    <Compile Include="TestProject.fs" />
    <Compile Include="CalculatorTests.fs" />
  </ItemGroup>

</Project>
```

```fs
namespace FSharp.Tests

open System
open System.Collections.Generic
open System.Reflection
open Fixie

type TestModuleDiscovery () =
  interface IDiscovery with
    member this.TestClasses(concreteClasses: IEnumerable<Type>) =
      Seq.filter (fun x -> x.Name.EndsWith("Tests")) concreteClasses;

    member this.TestMethods(publicMethods: IEnumerable<MethodInfo>) =
      Seq.filter (fun x -> x.IsStatic) publicMethods
```

```fs
namespace FSharp.Tests

open Fixie

type TestProject () =
  interface ITestProject with
    member this.Configure(configuration: TestConfiguration, environment: TestEnvironment) =
      configuration.Conventions.Add<TestModuleDiscovery, DefaultExecution>()
```


```fs
module Example.Tests.CalculatorTests

open Shouldly

let ShouldAdd() =
    let calculator = new Calculator()
    calculator.Add(2, 3).ShouldBe(5)

let ShouldSubtract() =
    let calculator = new Calculator()
    calculator.Subtract(5, 3).ShouldBe(2)
```