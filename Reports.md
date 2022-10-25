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

> This format is generally ill-advised. Redundancy in the nested tags and their associated test case counts requires a growing memory requirement throughout execution of a test assembly, which scales poorly for large test suites. It is deprecated in Fixie v3 and likely to be removed in Fixie v4, at which point it will appear in documentation as a recipe for implementation in a custom report. Consider it an integration of last resort for limited Continuous Integration systems that fail to provide a better reporting experience.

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