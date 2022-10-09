Outside contributions to Fixie's development have been pivotal to its success. They've fixed bugs, fleshed out existing features, and have ensured the solution behaves consistently across cultures. In particular, outside contributions were key to enabling Visual Studio and JetBrains integrations, and without those the project would be close to useless.

However, some kinds of contributions tend to be hard to adopt swiftly, if at all. Before making a nontrivial contribution, be sure to take the following guidance into account.


## New Features

**An unanticipated PR that adds a new feature is very likely to be rejected.**

Fixie's primary design goal is to provide a minimal API with flexible customization hooks *so that adding new features won't even be necessary*. If something feels like a missing feature, there is either a customization hook for that *or the real missing feature is the missing customization hook*.  

Please start by opening an Issue to discuss the use case and the proposed change.


## Breaking Changes

**An unanticipated PR that includes breaking changes is very likely to be rejected.**

To minimize wasted effort and rework, Fixie's major version bumps need to take into account the .NET framework release cycle as detailed below. We need to coordinate and plan ahead for breaking changes that would involve a major version bump.

A breaking change also has a large hidden cost in the QA effort prior to a release: most of Fixie's development effort hides in its IDE integrations, which can only truly be tested by hand in end-to-end sample solutions outside of the Fixie solution itself.

Please start by opening an Issue to discuss the motivation, the proposed change, and the impact to users.


## Code Style Changes

**An unanticipated PR that includes code style changes like whitespace or naming conventions is extremly likely to be rejected.**

These are incredibly disruptive to any other branch in progress, and increases the code review effort when such changes are mixed in with another substantive change.


## Sweeping Changes

**An unanticipated PR that includes sweeping changes to many files across the solution is extremely likely to be rejected.**

An example of such a change would be adopting a new C# feature solution-wide without a motivating use case. These are incredibly disruptive to any other branch in progress. Although we do apply this kind of work from time to time, it is often a carefully scheduled activity early in development of a planned breaking major version bump, and that timing is influenced by Microsoft's own target framework support windows.

Please start by opening an Issue to discuss the motivation, the proposed change, and the risks of adding defects.


## Bug Fixes

Even unanticipated bug fix PRs are very likely to be included, but you can improve the odds by providing as much context and clarity as possible in your PR. The more clear your description of the problem and of your reasoning behind the fix, the easier it is to evaluate the change for inclusion.

Your bug fix is most likely to be adopted swiftly if you include a minimal reproduction case, either in the PR description or ideally within the branch. If you can do so within the branch, reveal the problem with a failing test and then resolve it. If the revelation and resolution are in distinct commits, that makes it easier to truly witness and confirm the problem during code review.


## Target Framework Changes

**Honestly, you probably don't want to do this. *Here be dragons!*** Adding or removing a target framework (eg. `netcoreapp3.1`, `net7.0`) is especially impactful and carries with it several gotchas specific to Fixie's roadmap planning, implementation, and end user environment support goals.

**An unanticipated PR for adding or removing a target framework will be closed.**

An *anticipated* PR for adding or removing a target framework must follow the guidance below *to the letter* to ensure success.

* We commit to the following "support windows" *(last updated 2022-10-09)*:

    | Fixie Version  | Supported Target Frameworks |
    | ------------- | ------------- |
    | `3.x`  | `netcoreapp3.1`, `net6.0`, *net7.0 (planned)* |
    | *4.x (planned)* | `net6.0`, `net7.0`  |

* We can adopt a new target framework the moment it is available, taking care to treat it as a non-breaking change to Fixie. Additionally, we want to add such a framework *before* the next breaking major version bump to Fixie itself, to ensure end users have a frictionless upgrade path as they migrate their own solutions to newer target frameworks.

* We can only remove a target framework in agreement with Fixie's roadmap and promised support window. Otherwise, we break the experience for end users who are still using the older framework. In general, we defer removing a framework until the next planned breaking major version of Fixie, and when we do we take into account Microsoft's own support windows. Although in general we wish to drop target frameworks when the frameworks themselves fall out of Microsoft's support window, it's more important to this project that we avoid breaking end users who aren't able to migrate away from them as aggressively. For example, because every *other* .NET release is a Long Term Support release, we are very likely to retain the intervening non-LTS target frameworks longer than their official sunset date by Microsoft.

* Since removing old frameworks often raises the lowest common C# version available to us, it can be tempting to adopt new language features in the same PR when removing a target framework. Do not mix such changes in with the target framework removal PR. We'd rather adopt such things with care in separate PRs so that the historically-challenging framework changes can be evaluated as easily as possible.

### Adding a Supported Target Framework

- Include the new target framework's *Major.Minor* .NET SDK version number in all GitHub Actions workflows when `actions/setup-dotnet` is invoked. Although the build image likely has the SDKs installed already, resulting in a fast no-op, being explicit here future-proofs our builds in the event GitHub later phases out an SDK from the build image.

### Removing a Supported Target Framework

- Remove the old target framework's *Major.Minor* .NET SDK version number from all GitHub Actions workflows when `actions/setup-dotnet` is invoked, now that it is no longer needed for reliable builds.