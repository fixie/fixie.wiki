Installation and usage within an F# test project is essentially the same as for C#, though F#'s inherent brevity for all-static *modules* allows for extra-clean test files:

```xml
<!-- Example.Tests.fsproj -->
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Fixie" Version="2.0.0-rc-0001" />
    <PackageReference Include="Shouldly" Version="2.8.3" />
    <DotNetCliToolReference Include="Fixie.Console" Version="2.0.0-rc-0001" />
  </ItemGroup>

  <ItemGroup>
    <Compile Include="CalculatorTests.fs" />
  </ItemGroup>

</Project>
```

```fs
module FSharp.Tests.CalculatorTests

open Shouldly

let ShouldAdd() =
    let calculator = new Calculator()
    calculator.Add(2, 3).ShouldBe(5)

let ShouldSubtract() =
    let calculator = new Calculator()
    calculator.Subtract(5, 3).ShouldBe(2)
```