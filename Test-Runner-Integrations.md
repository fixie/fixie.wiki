1. TeamCity - When `dotnet fixie` runs under TeamCity, results are reported automatically.
2. AppVeyor - When `dotnet fixie` runs under AppVeyor, results are reported automatically.
3. For other Continuous Integration systems, you can enable XML reporting using the xUnit 2 format as a fallback, though you may find the console logging capture sufficient instead.
4. [[Visual Studio Test Explorer|Visual Studio Test Explorer]]
5. TestDriven.NET - The TestDriven.NET plugin itself does not yet support .NET Core runs, and it does not work for test projects that have multiple `<TargetFrameworks>`. Instead, it can only be expected to work if you have a single netXX framework listed in the *singular* `<TargetFramework>` tag.