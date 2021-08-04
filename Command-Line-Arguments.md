* [dotnet fixie](#dotnet-fixie)
* [Custom Arguments](#custom-arguments)

# dotnet fixie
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