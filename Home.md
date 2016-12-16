# Project Roadmap

## Branches

The *master* branch represents the stable 1.x development.

The *experimental-dotnet-core-preview-tooling* branch represents an attempt to integrate with .NET Core's "preview" tooling. The state of this branch is described in detail below.

The *develop* branch represents 2.x breaking changes, most of which are required or strongly suggested by moving to support testing of .NET Core projects.

## Feature Requests

When considering which Issues, Pull Requests, and feature requests will be *in* or *out*, we'll need to consider the following questions, which align with the project's goals:

* Does the feature encourage end users to use idiomatic C#?
* Is the feature easy to explain?
* Would the most active projects that use Fixie bother to use it?
* Does it push people toward the pit of success, or does it instead lead them into making easy mistakes?
* Can we realistically take on and maintain the new feature **forever and ever**?

## .NET Core Progress

During the summer and fall of 2016, we developed a 2.0.0-alpha-0001 release within an experimental branch with a few goals around .NET Core:

* Support for testing .NET Core "preview" tooling project types (project.json / *.xproj)
* Cross compiling against the regular .NET Framework and the new netstandard.
* Integration with the `dotnet test` command line tooling.

See [the conclusion of issue 145](https://github.com/fixie/fixie/issues/145#issuecomment-243970436) for a description of that alpha release.

For those currently working on project.json / *.xproj projects, that alpha release is worth experimenting with. However, as Microsoft dramatically shifted their .NET Core tooling so that it is built atop MSBuild, they have introduced significant breaking changes while also introducing a new VS2017 prerequisite. These outside forces mean that the experimental .NET Core branch is essentially dead.

Further work on true support for .NET Core is therefore partly on hold until the dust finally settles. The experimental branch includes a lot of valuable changes, though, which will be salvaged for the next 2.x release regardless of when the .NET Core tooling reaches RTM.

Feature | 1.x | 2.0.0-alpha-0001 (net45)
------- | --- | ------------- 
Console Runner (64 bit) | :white_check_mark: | :white_check_mark:
Console Runner (32 bit) | :white_check_mark: | :x: 
TestDriven.NET | :white_check_mark: | :x: | :x: 
VS Test Explorer | :white_check_mark: | :white_check_mark:
AppVeyor | :white_check_mark: | :white_check_mark:
TeamCity | :white_check_mark: | :white_check_mark:
NUnit XML | :white_check_mark: | :white_check_mark:
xUnit XML | :white_check_mark: | :white_check_mark:

Key:
* :white_check_mark: Supported.
* :x: Not yet supported. Work in progress.
