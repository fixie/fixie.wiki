* [Azure DevOps](#azure-devops)
* [TeamCity](#teamcity)
* [AppVeyor](#appveyor)
* [XML Reports](#xml-reports)

# Azure DevOps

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

# TeamCity

When `dotnet fixie` runs under TeamCity, results are reported automatically.

# AppVeyor

When `dotnet fixie` runs under AppVeyor, results are reported automatically.

# XML Reports

For other Continuous Integration systems, you can enable XML reporting using the xUnit 2 format as a fallback. Here, we have a convention in which XML reports are generated only when running in a recognized CI system:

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
