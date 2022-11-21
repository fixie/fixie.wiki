Fixie's reporting infrastructure enables its integrations with Continuous Integration systems and IDEs. In each case, the integrations listen in on pivotal events ("Execution Started", "Test Passed", "Test Failed", "Execution Completed", etc.) and map that event data to each target system. This same reporting mechanism is available to end users for custom reporting.

You can define any number of stateful report classes reacting to these events, and conditionally register them for inclusion during a test assembly's discovery and execution phases.


## Defining a Report

To add a custom report, first define a class which implements `IHandler<TMessage>` for each event message you're interested in:

```cs
using Fixie.Reports;

class MyCustomReport :
    IHandler<TestPassed>,
    IHandler<TestFailed>,
    IHandler<TestSkipped>
{
    public async Task Handle(TestPassed message)
    {
        // Report test success to your custom data sink.
    }

    public async Task Handle(TestFailed message)
    {
        // Report test failure to your custom data sink.
    }

    public async Task Handle(TestSkipped message)
    {
        // Report test omission to your custom data sink.
    }
}
```

| Event Type           | Description                                                           |
| -------------------- | --------------------------------------------------------------------- |
| `TestDiscovered`     | Fired once per discovered test method.                                |
| `ExecutionStarted`   | Fired once at the start of the execution phase for the test assembly. |
| `TestStarted`        | Fired when an individual test has started execution.                  |
| `TestPassed`         | Fired when an individual test has passed.                             |
| `TestFailed`         | Fired when an individual test has failed.                             |
| `TestSkipped`        | Fired when an individual test has been skipped.                       |
| `ExecutionCompleted` | Fired once at the end of the execution phase for the test assembly.   |


## Registering a Report

In order for the report to be used, you must register it in your `ITestProject`:

```cs
class TestProject : ITestProject
{
    public void Configure(TestConfiguration configuration, TestEnvironment environment)
    {
        configuration.Reports.Add<MyCustomReport>();
    }
}
```


## Test Environment Context

Most reports need to work with additional context describing the environment in which tests are running: 

```cs
class MyCustomReport :
    IHandler<TestPassed>,
    IHandler<TestFailed>,
    IHandler<TestSkipped>
{
    readonly TestEnvironment environment;

    public MyCustomReport(TestEnvironment environment)
        => this.environment = environment;

    // ...
}

class TestProject : ITestProject
{
    public void Configure(TestConfiguration configuration, TestEnvironment environment)
    {
        configuration.Reports.Add(new MyCustomReport(environment));
    }
}
```

## Reliable Console Output

**Avoid directly using `System.Console` to access the standard output stream.** Think of `System.Console.Out` as an unstable global variable. Any test, and the system under test itself, may redirect `System.Console` without your awareness. To be absolutely sure that you are writing to the original output stream, access it unambiguously via the `TestEnvironment`:

```cs
environment.Console.WriteLine(message.TestCase);
```

## Stack Trace Summaries

When a test fails by throwing an exception, you likely want to report that exception's stack trace to aid debugging. Naturally, though, the full stack trace includes some "noise" describing the lines of code encountered *in the test runner* leading up to the invocation of the test:

```
   at Example.CalculatorTests.ShouldAdd() in C:\path\to\solution\Example\CalculatorTests.cs:line 56
   at System.RuntimeMethodHandle.InvokeMethod(Object target, Void** arguments, Signature sig, Boolean isConstructor)
   at System.Reflection.MethodInvoker.Invoke(Object obj, IntPtr* args, BindingFlags invokeAttr)
--- End of stack trace from previous location ---
   at Fixie.MethodInfoExtensions.CallResolvedMethod(MethodInfo resolvedMethod, Object instance, Object[] parameters) in /home/runner/work/fixie/fixie/src/Fixie/MethodInfoExtensions.cs:line 38
   at Fixie.Test.RunCore(Object instance, Object[] parameters) in /home/runner/work/fixie/fixie/src/Fixie/Test.cs:line 182
```

The `Exception.StackTraceSummary()` extension method can simplify stack traces for reporting purposes, presenting them as if execution begins at the test method itself:

```
   at Example.CalculatorTests.ShouldAdd() in C:\path\to\solution\Example\CalculatorTests.cs:line 56
```

**Note:** When `Exception.StackTraceSummary()` cannot confidently identify test runner implementation details to omit, it will err on the safe side by returning the full original stack trace. If you encounter a situation where you see the full stack trace, please submit a minimal repro case and target framework version in an issue, so that `Exception.StackTraceSummary()` can be improved.

## Conditional Registration of Reports

Naturally, reports can be conditionally added based on whatever logic is appropriate to you. The most common scenario is to conditionally include reports depending on whether the run is for a local development environment or an automated continuous integration environment. To include different reports based on that environment, inspect `environment.IsDevelopment()` or its opposite `environment.IsContinuousIntegration()`:

```cs
class TestProject : ITestProject
{
    public void Configure(TestConfiguration configuration, TestEnvironment environment)
    {
        if (environment.IsDevelopment())
            configuration.Reports.Add<MyCustomDiffToolReport>();
        else
            configuration.Reports.Add(new MyCustomGitHubReport(environment));
    }
}
```

## XML Reports

You can enable XML reporting using the xUnit 2 format.

> This format is generally ill-advised. The nested tag hierarchy and data redundancy results in a growing memory footprint throughout execution of a test assembly, which scales poorly for large test suites. It is deprecated in Fixie v3 and likely to be removed in Fixie v4, at which point it will appear in documentation as a recipe for implementation in a custom report. Consider it an integration of last resort for limited Continuous Integration systems that fail to provide a better reporting experience.

Here, we have a convention in which XML reports are generated only when running in a recognized Continuous Integration system:

```cs
class TestProject : ITestProject
{
   public void Configure(TestConfiguration configuration, TestEnvironment environment)
   {
      if (environment.IsContinuousIntegration())
         configuration.Reports.Add(new XmlReport(environment, "Report.xml"));
   }
}
```

## Recipe: GitHub Actions

GitHub Actions [Job Summaries](https://github.blog/2022-05-09-supercharging-github-actions-with-job-summaries/) allow your Jobs' Steps to contribute arbitrary markdown content to the overall results page. You write markdown-formatted text to the file found by inspecting the `GITHUB_STEP_SUMMARY` environment variable. GitHub Actions then collects all of these for presentation.

Here, we output a high level summary of test counts:

<details><summary>GitHubReport.cs</summary>

```cs
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;
using Fixie.Reports;
using static System.Environment;

class GitHubReport :
    IHandler<ExecutionStarted>,
    IHandler<ExecutionCompleted>
{
    readonly TestEnvironment environment;

    public GitHubReport(TestEnvironment environment)
        => this.environment = environment;

    public async Task Handle(ExecutionStarted message)
    {
        var assembly = Path.GetFileNameWithoutExtension(environment.Assembly.Location);
        var framework = environment.TargetFramework;

        await AppendToJobSummary($"## {assembly} ({framework}){NewLine}{NewLine}");
    }

    public async Task Handle(ExecutionCompleted message)
    {
        string detail;

        if (message.Total == 0)
        {
            detail = "No tests found.";
        }
        else
        {
            var parts = new List<string>();

            if (message.Passed > 0)
                parts.Add($"{message.Passed} passed");

            if (message.Skipped > 0)
                parts.Add($"{message.Skipped} skipped");

            if (message.Failed > 0)
                parts.Add($"{message.Failed} failed");

            detail = string.Join(", ", parts);
        }

        await AppendToJobSummary($"{detail}{NewLine}{NewLine}");
    }

    static async Task AppendToJobSummary(string summary)
    {
        if (GetEnvironmentVariable("GITHUB_STEP_SUMMARY") is string summaryFile)
            await File.AppendAllTextAsync(summaryFile, summary);
    }
}
```

</details>

<details><summary>TestProject.cs</summary>

```cs
class TestProject : ITestProject
{
   public void Configure(TestConfiguration configuration, TestEnvironment environment)
   {
      if (environment.IsContinuousIntegration())
         configuration.Reports.Add(new GitHubReport(environment));
   }
}
```

</details>


## Recipe: JSON Report

In this custom report, we output all test results to the filesystem in JSON format, and conditionally register the report to run only in Continuous Integration environments.

<details><summary>JsonReport.cs</summary>

```cs
using System;
using System.IO;
using System.Text.Json;
using System.Text.Json.Serialization;
using System.Threading.Tasks;
using Fixie.Reports;
using static System.Text.Json.JsonSerializer;

public class JsonReport :
    IHandler<ExecutionStarted>,
    IHandler<TestSkipped>,
    IHandler<TestPassed>,
    IHandler<TestFailed>,
    IHandler<ExecutionCompleted>
{
    readonly TestEnvironment environment;
    readonly string absoluteOrRelativePath;
    readonly JsonSerializerOptions options;
    
    FileStream? stream;
    StreamWriter? writer;
    bool first;

    public JsonReport(TestEnvironment environment, string absoluteOrRelativePath)
    {
        this.environment = environment;
        this.absoluteOrRelativePath = absoluteOrRelativePath;

        options = new JsonSerializerOptions();
        options.Converters.Add(new ExceptionConverter());
    }

    public async Task Handle(ExecutionStarted message)
    {
        var fullPath = Path.Combine(environment.RootPath, absoluteOrRelativePath);

        var directory = Path.GetDirectoryName(fullPath)!;

        Directory.CreateDirectory(directory);

        stream = new FileStream(fullPath, FileMode.Create);
        writer = new StreamWriter(stream);
        first = true;

        await environment.Console.WriteLineAsync("Saving test results to " + fullPath);

        await writer.WriteLineAsync("[");
    }

    public async Task Handle(TestSkipped message) => await Append(message);

    public async Task Handle(TestPassed message) => await Append(message);

    public async Task Handle(TestFailed message) => await Append(message);

    public Task Handle(ExecutionCompleted message)
    {
        writer?.WriteLine();
        writer?.WriteLine("]");

        writer?.Dispose();
        stream?.Dispose();

        return Task.CompletedTask;
    }

    async Task Append<TMessage>(TMessage message)
    {
        if (writer != null)
        {
            if (first)
                first = false;
            else
                await writer.WriteLineAsync(",");

            await writer.WriteAsync(Serialize(message, options));
        }
    }

    class ExceptionConverter : JsonConverter<Exception>
    {
        public override Exception Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)
            => throw new NotImplementedException();

        public override void Write(Utf8JsonWriter writer, Exception value, JsonSerializerOptions options)
        {
            writer.WriteStartObject();
            writer.WriteString("Message", value.Message);
            writer.WriteString("Type", value.GetType().FullName);
            writer.WriteString("StackTrace", value.StackTraceSummary());
            writer.WriteEndObject();
        }
    }
}
```

</details>

<details><summary>TestProject.cs</summary>

```cs
class TestProject : ITestProject
{
   public void Configure(TestConfiguration configuration, TestEnvironment environment)
   {
      if (environment.IsContinuousIntegration())
         configuration.Reports.Add(new JsonReport(environment, "Report.json"));
   }
}
```

</details>