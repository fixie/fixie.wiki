# Project Roadmap

## Branches

The *master* branch represents the stable 1.x development.

The *develop* branch represents 2.x breaking changes, most of which are required or strongly suggested by moving to support testing of .NET Core projects.

## Feature Requests

When considering which Issues, Pull Requests, and feature requests will be *in* or *out*, we'll need to consider the following questions, which align with the project's goals:

* Does the feature encourage end users to use idiomatic C#?
* Is the feature easy to explain?
* Would the most active projects that use Fixie bother to use it?
* Does it push people toward the pit of success, or does it instead lead them into making easy mistakes?
* Can we realistically take on and maintain the new feature **forever and ever**?

## Fixie 2.x's .NET Core Support

Prerelease version 2.0.0-alpha-0004 is ready for early adopters to experiment with.

See https://github.com/fixie/fixie.integration for a working example of a solution which depends on the new tooling.

VS2017 version 15.5.2 and above is officially supported. DotNet SDK 2.1.2 and above is officially supported. Only the modern compact csproj format is supported. End users' test projects must target net471 or higher, netcoreapp2.0 or higher, or a combination of those when multitargeting. Fixie 2.x represents a clean break with older frameworks, due to the dramatic change in the .NET ecosystem. To work with older .NET Framework versions, use Fixie 1.x. To work with older netcoreapp versions, use xUnit.

Known issues:

* TestDriven.NET integration only works for test assemblies targeting the full .NET Framework. .NET Core support depends on TestDriven.NET itself adopting .NET Core.

To install the Fixie library, add the following package to your test assembly:

`dotnet add package Fixie --version 2.0.0-alpha-0004`

To install the `dotnet fixie` command, add the following package to your test assembly:

`dotnet add package Fixie.Console --version 2.0.0-alpha-0004`

From within a test project folder,

`dotnet fixie --configuration $configuration --no-build`