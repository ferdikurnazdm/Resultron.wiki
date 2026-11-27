# Resultron Wiki

Welcome to the **Resultron** wiki. This wiki uses simple English, so it is easy to read even if you are new to the "Result pattern".

This wiki matches **Resultron 1.7.2** (core) and **Resultron.FluentAssertions 1.0.1**.

## What is Resultron?

Resultron is a small C# library. It helps you handle **success** and **failure** without throwing exceptions all the time.

A method returns a `Result` object. The object tells you two things:

- Did the operation **succeed**?
- If not, **why** did it fail? (the `Error`)

## Why use Resultron?

- **Cleaner code**: fewer `try/catch` blocks.
- **Clear errors**: every error has a `Code` and a `Description`. It can also carry extra `Metadata` and the original `Exception`.
- **Fluent pipelines**: connect steps with `Map`, `Bind`, `Ensure`, `Tap` and `Match`.
- **Async ready**: almost every method has an `...Async` version.
- **Safe optional values**: `Maybe<T>` replaces `null` checks.
- **Small and simple**: easy to learn.
- **Built-in analyzer**: a warning (`RES001`) when you forget to check a `Result`.
- **Test friendly**: an optional FluentAssertions package for readable tests.

## Quick look

```csharp
using Resultron;

string input = "10";

string message =
    Result<int>.Try(() => int.Parse(input))
        .Map(x => x * 2)
        .Match(
            onSuccess: value => $"Result: {value}",
            onFailure: error => $"Error: {error.Description}");

Console.WriteLine(message); // Result: 20
```

You did not write a `try/catch`. Resultron caught the exception for you and gave you a `Result`.

## Wiki map

**Start here**

1. [Installation](Installation) - add Resultron to your project.
2. [Core Concepts](Core-Concepts) - `Result`, `Result<T>` and how they work.
3. [Errors](Errors) - the `Error` type, metadata and exceptions.

**Everyday use**

4. [Handling Exceptions with Try](Handling-Exceptions-With-Try) - turn exceptions into results.
5. [Chaining with Map and Bind](Chaining-With-Map-And-Bind) - build pipelines.
6. [Validation with Ensure and LINQ](Validation-With-Ensure-And-LINQ) - check rules inside a pipeline.
7. [Side Effects: Tap, OnSuccess, OnFailure](Side-Effects-Tap-OnSuccess-OnFailure) - log or notify without changing the result.
8. [Reading Results with Match](Reading-Results-With-Match) - get the final answer.
9. [Async Operations](Async-Operations) - use everything with `async/await`.

**More types**

10. [Maybe](Maybe) - optional values.
11. [Unit and Conversions](Unit-And-Conversions) - results with no value, and converting between result types.

**Packages and tooling**

12. [Packages](Packages) - the two NuGet packages and which one you need.
13. [FluentAssertions Integration](FluentAssertions-Integration) - test Results with `.Should()`.
14. [FluentAssertions API Reference](FluentAssertions-API-Reference) - every assertion.
15. [Analyzers](Analyzers) - the `RES001` warning.

**Reference and help**

16. [API Reference](API-Reference) - every method in one place.
17. [Full Example](Full-Example) - a small user management app.
18. [Upgrading to 1.5](Upgrading-To-1.5) - what changed since 1.4.x, and what came after.
19. [FAQ](FAQ) - common questions.

## Project info

- **Language:** C#
- **Target frameworks:** .NET 8 and .NET 10
- **License:** MIT
- **NuGet packages:**
  - [Resultron](https://www.nuget.org/packages/Resultron) (core, includes the analyzer)
  - [Resultron.FluentAssertions](https://www.nuget.org/packages/Resultron.FluentAssertions) (testing)
- **Repository:** [ferdikurnazdm/Resultron](https://github.com/ferdikurnazdm/Resultron)
- **Changelog:** [CHANGELOG.md](https://github.com/ferdikurnazdm/Resultron/blob/main/CHANGELOG.md)

> **Note:** The NuGet package description mentions "error aggregation" and "paged results". These features are **not** in the library. Since 1.5.1 a result holds a single `Error`.
