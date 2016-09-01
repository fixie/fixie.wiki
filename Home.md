# Project Roadmap

## Branches

For the time being, the *master* branch represents the stable 1.x development, and the *dev* branch represents 2.x breaking changes required or strongly suggested by moving to support testing of .NET Core projects.

The 2.x series may or may not include additional breaking changes to the testing convention API, though the scope of .NET Core support may push that to some future 3.x release.

## Feature Requests

When considering which Issues, Pull Requests, and feature requests will be *in* or *out*, we'll need to consider the following questions, which align with the project's goals:

* Does the feature encourage end users to use idiomatic C#?
* Is the feature easy to explain?
* Would the most active projects that use Fixie bother to use it?
* Does it push people toward the pit of success, or does it instead lead them into making easy mistakes?
* Can we realistically take on and maintain the new feature **forever and ever**?

## .NET Core Progress

Supporting .NET Core requires several breaking changes to Fixie's test runner API, command line arguments, and the like, so 1.x *will never support it*. 2.x represents those breaking changes and is a work in progress. For more detailed progress and discussion on .NET Core, see [Issue #145 - Support .NET Core](https://github.com/fixie/fixie/issues/145).

Feature | 1.x | 2.x* (net452) | 2.x* (xplat)
------- | --- | ------------- | ------------
Console Runner (64 bit) | :white_check_mark: | :white_check_mark: | :x: 
Console Runner (32 bit) | :white_check_mark: | :x: | :x: 
TestDriven.NET | :white_check_mark: | :white_check_mark: | :x: 
Visual Studio Test Explorer (Legacy) | :white_check_mark: | :white_check_mark: | :no_entry_sign: 
AppVeyor | :white_check_mark: | :white_check_mark: | :x: 
TeamCity | :white_check_mark: | :white_check_mark: | :x: 
NUnit XML | :white_check_mark: | :white_check_mark: | :x: 
xUnit XML | :white_check_mark: | :white_check_mark: | :x: 
dotnet test - Console Mode | :no_entry_sign: | :white_check_mark: | :x: 
dotnet test - IDE Mode | :no_entry_sign: | :white_check_mark: | :x: 

\* 2.0.0-alpha-* releases are available for experimentation and feedback, but should not be considered ready for production.

Key:
* :white_check_mark: Supported.
* :x: Not yet supported. Work in progress.
* :no_entry_sign: Will never be supported.
