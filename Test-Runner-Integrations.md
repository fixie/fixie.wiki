## Visual Studio Test Explorer

When a test method has multiple test cases, such as when a custom convention invokes a parameterized test method multiple times with different inputs, each individual pass or failure appears in the detail pane within Test Explorer:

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

For other Continuous Integration systems, you can enable XML reporting using the xUnit 2 format as a fallback, though you may find the console logging capture sufficient instead.

## Visual Studio Test Explorer

See [[Visual Studio Test Explorer|Visual Studio Test Explorer]].

## TestDriven.NET

The TestDriven.NET plugin itself does not yet support .NET Core runs, and it does not work for test projects that have multiple `<TargetFrameworks>`. Instead, it can only be expected to work if you have a single netXX framework listed in the *singular* `<TargetFramework>` tag.