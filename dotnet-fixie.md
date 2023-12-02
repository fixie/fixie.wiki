Similar to `dotnet test`, `dotnet fixie` offers significantly better performance, simpler output, and control over Fixie-specific features.

# Command Line Arguments

```
Usage: dotnet fixie [project]... [options] [-- [custom arguments]...]

    project
        The name of a test project to run. When this option
        is omitted, the project in the current directory is
        assumed. Specify multiple project names or use * wildcards
        to run multiple test projects.

    -c <configuration>
    --configuration <configuration>
        The configuration under which to build. When this option
        is omitted, the default configuration is `Debug`.

    -n
    --no-build
        Skip building the test project prior to running it.

    -f <framework>
    --framework <framework>
        Only run test assemblies targeting a specific framework.

    -t <pattern>
    --tests <pattern>
        Run only the tests whose full names match the given pattern.

    --
        Signifies the end of built-in arguments and the beginning
        of custom arguments.

    custom arguments
        Arbitrary arguments made available to custom discovery/execution classes.
```

# Filtering with --tests

The optional argument `--tests` (abbreviated `-t`) lets you specify which tests to run.

A full test name match will run that single test:

    dotnet fixie MyTestProject --tests Full.Namespace.MyTestClass.MyTestMethod

To avoid having to type the full name, since most test name prefixes are similar, there is an implicit wildcard at the start of the pattern:

    dotnet fixie MyTestProject --tests MyTestClass.MyTestMethod

An explicit `*` wildcard will match any sequence of zero or more characters:

    dotnet fixie MyTestProject --tests MyTest*.*estMetho*

Here we run an entire test class:

    dotnet fixie MyTestProject --tests MyTestClass.*

Leveraging the *PascalCase* naming convention of .NET namespaces, classes, and methods, there is an implicit lowercase letters wildcard whenever a capital letter is not followed by a lowercase letter. In other words, you can type "MTC" to match "MyTestClass". Here we run a select few related tests within that class:

    dotnet fixie MyTestProject --tests MTC.ShouldValidateThat*

Or even more succinctly:

    dotnet fixie MyTestProject --tests MTC.SVT*

Here we run a single test, where the method name alone was unique in the assembly:

    dotnet fixie MyTestProject --tests ShouldValidatePhoneNumber

Or even more succinctly:

    dotnet fixie MyTestProject --tests SVPN

When a pattern matches zero tests, the run fails with a nonzero exit code:

    dotnet fixie MyTestProject --tests NonMatchingPattern

    No tests match the specified pattern: NonMatchingPattern

When all tests are run by omitting the `--tests` argument, passing tests are omitted for brevity. However, because a `--tests` pattern may in fact be more inclusive than the developer intended, the console output will include *passing* test names in addition to other test results as feedback whenever this argument is used.


# Custom Arguments

A discovery or execution customization class can access arbitrary command line arguments. Any command line arguments which appear after the special `--` separator argument will be available to you on your `ITestProject`'s `TestEnvrionment`. You're free to inspect the arguments directly, or process them with any command line argument parser just as you would with the `args` parameter of a `Main` method.

```
dotnet fixie --configuration Release -- --anything you --need goes --here
```

```cs
class TestProject : ITestProject
{
   public void Configure(TestConfiguration configuration, TestEnvironment environment)
   {
      var args = environment.CustomArguments; // ["--anything", "you", "--need", "goes", "--here"]

      // Parse 'args' as you would any args passed to Main(...).
   }
}
```

# `dotnet watch`

`dotnet fixie` pairs naturally with [`dotnet watch`](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-watch). By initiating a watch, you can automatically rebuild and run tests in response to file saves in your IDE.

```sh
dotnet watch --project path/to/Your.Tests/ fixie *.Tests
```

Let's break down this command to understand it in parts:

`dotnet watch` will initiate a long running watch of your code, and will invoke the command of our choosing each time it detects file changes.

`--project path/to/Your.Tests/` is an argument to `dotnet watch`, indicating which project to watch by specifying the path to that project's folder. Rather than just watching the files in that folder, this will watch for any file changes that msbuild considers a dependency. If Your.Tests references your application, for instance, changes to your application code will be detected. **By choosing a test `--project` that depends on the largest surface area of your code, you can have `dotnet watch` react to changes saved throughout your solution.**

`fixie` is the `dotnet ...` command that `watch` will invoke for us each time it detects changes.

`*.Tests` is an argument to the implied `dotnet fixie`, in this case a project wildcard so that *all* test projects will be run.

By selecting an inclusive `--project` and by invoking `fixie` with an inclusive project wildcard, any code changes in the solution trigger a new build and a new test run, across all test projects, across all `TargetFrameworks` specified in those test projects.