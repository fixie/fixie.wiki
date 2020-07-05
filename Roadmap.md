## Fixie v1: MVP
The v1 release of the Fixie test framework was a "Minimum Viable Product": a simple .NET test framework comparable to NUnit and xUnit, with a few novel features around the test class lifecycle. This was before .NET Core existed, so the .NET ecosystem we were aiming for was pretty simple: the .NET Framework, Visual Studio 2015, and basic support for the popular Continuous Integration systems of the day.

## Fixie v2: Reach

Then .NET Core arrived. Fixie v2 was all about getting the system to function and survive in the new world while remaining compatible with the tried and true .NET Framework. Even "minor" releases of Visual Studio involved major surprises for building and test-running for both Framework and Core consumers. For a long time, it wasn't clear whether Framework and Core would both continue into the future, or whether one would win out. A strict abandonment of the Framework for Core would have been extremely risky. 

Once the dust settled, and it became more and more clear that .NET Core was here to stay, the rest of the v2 line of development became one of stability and *reach*: support of the existing design for *everyone* across .NET Framework versions, .NET Core versions, and Visual Studio versions, despite the daunting matrix of challenges introduced by those 3 dimensions.

### Challenges

Maintaining this reach has been a challenge. Fixie v2 has a number of `#if` directives, `Condition` attributes in its *.csproj* files, a manual *.nuspec* with special packaging logic for each target framework, and additional conditional logic applied by *.props* and *.targets* files in the NuGet package.

It's not sufficient to run Fixie's build and see that all of its self-tests pass. You really have to exercise the whole end user experience:

* Consuming the NuGet packages for real, in representative consumer Solutions, in Visual Studio 2017 and 2019
* Running tests at the command line, in Test Explorer, and in TestDriven.NET
* Inspecting real builds in AppVeyor, Team City, and Azure DevOps
* For projects targeting net452 and up, netcoreapp2.*x*, and netcoreapp3.1.

The vast majority of the maintenance effort from 2018 to early 2020 has been keeping up with the high rate of change along these dimensions.

Additionally, in the .NET Core 3 time frame, there are new pressures which make it difficult to realistically support .NET Core 3 at the same time as anything that came before it. For instance, there is [a sharp divide in support for custom `dotnet` tools](https://github.com/dotnet/announcements/issues/107) pre- and post- .NET Core 3. Additionally, C# 8 features are only officially supported for .NET Core 3 and beyond.

### Reach as a Migration Tool

To be clear, that stability effort has been important and well worth it. Since .NET Core has been developed in the open, we've needed to deal with its natural course-corrections, but this also means that we never had to face a one-time all-or-nothing migration barrier. 

It's important to note, though, we didn't pursue *reach* just out of some lofty ideal of working everywhere. Once it became clear that .NET Core was here to stay, and that the .NET Framework was being actively left behind by Microsoft, Fixie's *reach* goal continued only in service of a specific purpose: **to enable end users to successfully migrate away from the .NET Framework**.

A team actively working on a .NET Framework application, eventually seeing the writing on the wall, has to start thinking about migration to .NET Core and ultimately to .NET 5. The last thing that team wants to do is introduce risk in all of their tests by porting to some other test framework in the middle of all their other migration work. Since Fixie v2 provides reach, that team can revise their app first while leaving their tests alone. Then they can pivot all their code to build for .NET Core, again leaving their tests alone. Then when they are 100% .NET Core, they can take a deep breath before diving into all the new things that .NET 5 and C# 8 development enables.

Fixie v2's *reach* enables teams to migrate to the .NET 5 world with as little pain as possible. It's a rope bridge across a mile wide chasm. Once you're on the other side, you can set that rope bridge on fire, because it has served it's purpose.

## Fixie v3: Modern Testing for .NET 5

And so, as we begin development of Fixie v3, step one is to [remove all support for deprecated frameworks](https://github.com/fixie/fixie/pull/212), exclusively targeting netcoreapp3.1. As soon as practical, it will begin to cross target with .NET 5. Depending on the pace of development, it may only target .NET 5 once it leaves beta.

Early goals for v3 development, subject to change:

* Compile with Nullable Reference Types enabled, with zero warnings. In addition to improving Fixie's own design, this provides the compiler with additional nullability hints for consumers using Fixie's types and methods.
* Embrace async including modern types like IAsyncEnumerable and ValueTask
* Revise `dotnet fixie` from the deprecated `DotNetCliToolReference` style of tool to the modern "Local Tool" alternative.
* Modern packaging: `dontet pack` from *.csproj* rather than manual *.nuspec*, SourceLink, deterministic builds.
* Official cross-platform support for Windows, macOS, and Linux developers.
* JetBrains IDE support for R# / Rider with a `dotnet test` bridge.
* VS Code support, at least in the form of custom task guidance and problem matching.

