Like other .NET test frameworks, Fixie implements a .NET "Test Adapter". Any IDE test runner capable of working with these Test Adapters works with Fixie.

First, be sure you have installed the [Fixie.TestAdapter](https://www.nuget.org/packages/Fixie.TestAdapter/) package as suggested in the  [[Quick Start|Home#quick-start]].

When a test method has multiple test cases, such as when a custom convention invokes a parameterized test method multiple times with different inputs, Fixie treats the individual passes and failures as independent *results* of the single *test*. Different test runners are free to display and interact with these in different ways, as seen below. Keep in mind, though, that the dynamic nature of parameterized tests in Fixie means that it doesn't make sense to "run" a single *result* again... instead you run the *test* again.

* [Visual Studio: Test Explorer](#visual-studio-test-explorer)
* [Visual Studio: ReSharper](#visual-studio-resharper)
* [JetBrains Rider](#jetBrains-rider)
* [Other IDEs](#other-ides)

# Visual Studio: Test Explorer

Visual Studio Test Explorer recognizes Test Adapters by default.

When a test method has multiple test cases, each individual pass or failure appears in the detail pane:

![Test Explorer](images/TestExplorer.png)


# Visual Studio: ReSharper

ReSharper does not recognize Test Adapters by default. In addition to installing the Fixie.TestAdapter package, you must also enable Test Adapter support in ReSharper's test settings:

![ReSharper - Enable Test Adapters](images/ReSharperTestSettings.png)

Unlike Visual Studio Test Explorer, when a test method has multiple test cases, each individual pass or failure appears in the tree as child nodes of the test method. The consequence is that it is tempting to select an individual *result* and run *that*, which doesn't really make sense for Fixie's dynamic parameterization. If you try, ReSharper will show the run as inconclusive. Instead, select the test and run *that*:

![ReSharper - Test Runner](images/ReSharperTestRunner.png)


# JetBrains Rider

Rider's setup and usage mirrors that of ReSharper above.

Rider does not recognize Test Adapters by default. In addition to installing the Fixie.TestAdapter package, you must also enable Test Adapter support in Rider's test settings:

![Rider - Enable Test Adapters](images/RiderTestSettings.png)

*Warning:* You may find that enabling this setting does not immediately result in Rider detecting tests. Before submitting an Issue, attempt to disable, save, re-enable, save, and restart Rider in order to truly enable Test Adapter support.

Unlike Visual Studio Test Explorer, when a test method has multiple test cases, each individual pass or failure appears in the tree as child nodes of the test method. The consequence is that it is tempting to select an individual *result* and run *that*, which doesn't really make sense for Fixie's dynamic parameterization. If you try, Rider will show the run as inconclusive. Instead, select the test and run *that*:

![Rider - Test Runner](images/RiderTestRunner.png)


# Other IDEs

Any IDE capable of working with .NET Test Adapters works with Fixie. In addition to the above IDE tools, we've had success with Visual Studio for Mac as well as third-party extensions in Visual Studio Code.