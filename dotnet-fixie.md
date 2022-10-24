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

To avoid having to type the full namespace or method name, there is an implicit wildcard at the start and end of the pattern. Here we run an entire test class:

    dotnet fixie MyTestProject --tests MyTestClass

There is an implicit lowercase letter wildcard, whenever a capital letter is followed by a non-lowercase character. In other words, you can type "MTC" to match "MyTestClass". Here we run a select few related tests within that class:

    dotnet fixie MyTestProject --tests MTC.ShouldValidateThat

Although unnecessary in most realistic cases, an explicit `*` wildcard will match any sequence of zero or more characters:

    dotnet fixie MyTestProject --tests MTC.*Validate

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