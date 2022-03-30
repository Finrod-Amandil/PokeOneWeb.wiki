# Overview
The sole purpose of the backend testing is to unit test all classes which contain business logic.

## Naming Convention
For each project, there is a separate test project. The reason for this is to strictly isolate all projects from each other. Within each test project, the structure of the folders and classes are the same as the projects that are tested. The rest of the naming conventions are leaned on the official [Microsoft](https://docs.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices#naming-your-tests) conventions.

## Methodology
The methodology we use is `Arrange Act Assert`. This is also a [Microsoft](https://docs.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices#arranging-your-tests) standard to write unit tests. This enables us that every single unit test is set up with the same structure. Which greatly benefits the maintainability of the tests.

## Frameworks
We use the frameworks that are listed afterward to perform unit tests the best way possible. Some of them are also used to improve the convenience while writing the tests.

### XUnit
This is one of the standard frameworks to implement unit tests with C#.
### Moq
To mock certain classes in unit tests we use this framework, which is a standard in the C# environment.
### AutoFixture
The purpose of this framework is solely convenience. It enables us to auto-generate classes and the data that is stored within. This is mostly used for model classes that store information.
### FluentAssertion
This framework is to improve the assertion in the test cases. It enables us to write more understandable asserts which will benefit us in the maintainability of our tests.

## Automation
The backend unit tests are automated in the build pipeline and will be executed as a quality assurance for the PRs and also when a build with a deployment step is started.
