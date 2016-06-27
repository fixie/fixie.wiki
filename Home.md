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

Version | Console Runner | Test Driven .NET | VS Test Explorer | AppVeyor | Team City | dotnet test
------- | -------------- | -------------- | ---------------- | -------- | -------- | -----------
1.x | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :no_entry_sign:
2.x (not yet released) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌

