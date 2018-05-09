```
Usage: dotnet fixie [options] [-- [custom arguments]...]


    --configuration name
        The configuration under which to build. When this option
        is omitted, the default configuration is `Debug`.

    --no-build
        Skip building the test project prior to running it.

    --framework name
        Only run test assemblies targeting a specific framework.

    --report path
        Write test results to the specified path, using the
        xUnit XML format.

    --
        Signifies the end of built-in arguments and the beginning
        of custom arguments.

    custom arguments
        Arbitrary arguments made available to custom discovery/execution classes.
```