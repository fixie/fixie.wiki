# Project Roadmap

## Branches

For the time being, the *master* branch represents the stable 1.x development, and the *dev* branch represents 2.x breaking changes required or strongly suggested by moving to support testing of .NET Core projects.

## .NET Core Progress

Supporting .NET Core requires several breaking changes to Fixie's test runner API, command line arguments, and the like, so 1.x *will never support it*. 2.x represents those breaking changes and is a work in progress.

Version | Console Runner | Test Driven .NET | VS Test Explorer | AppVeyor | Team City | dotnet test | Cross Platform
------- | -------------- | -------------- | ---------------- | -------- | -------- | ----------- | -------------------
1.x | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | ❌ Never | ❌ Never
2.x (not yet released) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌

