* 100% control over test class discovery and execution behavior. A single testing convention class informs your team of how tests run in each project. Your test classes can have as much brevity or ceremony as you like.
* A simpler default for discovery and execution. You can't forget to put a `[Test]` on your test method if there's no `[Test]` attribute to forget.
* Simpler support for `async` setup and teardown.
* The Test Explorer UI remains stable even in the face of unpredictable inputs for parameterized tests. [Contrast with xUnit Theory stability](https://xunit.github.io/faq/theory-data-stability-in-vs.html).
* Other test frameworks' usage of the Microsoft.NET.Test.Sdk NuGet package has several direct and indirect consequences:
  * They take part in Test Explorer's 64- vs 32-bit setting, so you cannot run a mix of both kinds of test projects in Test Explorer at the same time. You could silently miss out on running all your tests.
  * For F# test projects, other frameworks require the manual addition of an *empty* `[<EntryPoint>]` `main` function in order to compile.
  * This NuGet dependency forces other frameworks to continue to deal with AppDomains on .NET Framework test projects. Fixie has instead embraced .NET Standard throughout, in which there is no such thing as AppDomains.
  * This NuGet dependency forces other frameworks to perform more involved assembly loading steps for .NET Core test projects, whereas Fixie test projects naturally load assemblies just as any console application would.