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

## .NET Core Support

Prerelease version 2.0.0-alpha-0002 is ready for early adopters to experiment with.

See https://github.com/fixie/fixie.integration for a working example of a solution which depends on the new tooling.

VS2017 Update 3 and above are officially supported, and only for the modern compact csproj format.  It would be useful to get information on whether there are issues on VS2015 and the older verbose csproj format in case it's easy to improve that scenario, but we may have to use 2017 as a cutoff for 2.x, since so much of the surrounding ecosystem has changed.

Known issues:

* TestDriven.NET integration only works for test assemblies targeting the full .NET Framework. .NET Core support depends on TestDriven.NET itself adopting .NET Core.
* Test Explorer will have no source code line number information available for projects targeting .NET Core. You will not be able to double-click an item in Test Explorer to navigate to the code for that test, and you will not be able to get right-click context menu items on test methods to run those tests. You'll have to view and run tests only through Test Explorer.

To install the Fixie library, add the following package to your test assembly:

`dotnet add package Fixie --version 2.0.0-alpha-0002`

To install the `dotnet fixie` command, add the following package to your test assembly:

`dotnet add package Fixie.Console --version 2.0.0-alpha-0002`

From within a test project folder,

`dotnet fixie --configuration $configuration --no-build`