# Upgrading to 1.5

This page lists what changed in **1.5.1**. It is based on the project [CHANGELOG](https://github.com/ferdikurnazdm/Resultron/blob/main/CHANGELOG.md) and the current source code.

## What is new

- **.NET 8 support.** The library now targets `net8.0` and `net10.0`.
- **`Maybe<T>`** for optional values. See [Maybe](Maybe).
- **`Unit`** for operations with no meaningful value. See [Unit and Conversions](Unit-And-Conversions).
- **`Ensure`**, **`Tap`**, **`OnSuccess`**, **`OnFailure`**. See [Validation](Validation-With-Ensure-And-LINQ) and [Side Effects](Side-Effects-Tap-OnSuccess-OnFailure).
- **LINQ support**: `Select`, `SelectMany`, `Where`.
- **Conversions**: `ToUnitResult`, `ToNonGenericResult` and their async versions.
- **Error details**: an `Error` can carry an `Exception`, and extra `Metadata` through `WithMetadata` and `CausedBy`. See [Errors](Errors).
- **`Try` with an error handler**: build your own `Error` from an exception. See [Handling Exceptions with Try](Handling-Exceptions-With-Try).
- **Async on `Task<Result>`**: you can chain async steps without an `await` after each one. See [Async Operations](Async-Operations).
- **Compile-checked examples**: the `Snippets` project holds usage examples that are built with the library.

## What changed

| Before (1.4.x)                                   | Now (1.5.1)                                                            |
|--------------------------------------------------|------------------------------------------------------------------------|
| `Map`, `Bind`, `Match` and friends were instance methods | They are **extension methods**. Add `using Resultron;`.        |
| Multiple errors and reasons could exist          | A result has a **single `Error`**.                                     |
| Async steps had to be awaited one by one         | Chain them on `Task<Result<T>>` and `await` once.                      |

Most calls look exactly the same in your code. Usually you only need to add `using Resultron;`.

## What was removed

According to the changelog:

- The reason and success collection APIs.
- Multi-error and multi-reason results.
- `IReason` and `Success`-based patterns.
- `Combine` APIs that gathered many errors.

If you used any of these, move to a single `Error` per result. Use `Error.Metadata` when you need extra details.

## A method you may miss

The old wiki described `Result<T>.Map(Action<T>)`, which ran an action and returned a plain `Result`. `Map` now only takes functions that return a value. Use one of these instead:

```csharp
// Run a side effect, keep the same Result<T>
userResult.Tap(user => Console.WriteLine(user.Name));

// Run a side effect, then drop the value
Result plain = userResult
    .Tap(user => Console.WriteLine(user.Name))
    .ToNonGenericResult();
```

## After 1.5.1

These releases came after 1.5.1. They add no breaking changes to the core API.

| Version | What is new |
|---------|-------------|
| **1.6.1** | The `Resultron.Analyzers` project was added and ships inside the `Resultron` package. See [Analyzers](Analyzers). |
| **1.7.1** | Analyzer messages were edited. |
| **1.7.2** | Documentation and package information were updated. |
| **fa-v1.0.0** | First release of `Resultron.FluentAssertions`. See [FluentAssertions Integration](FluentAssertions-Integration). |
| **fa-v1.0.1** | Package README, documentation and metadata improvements for `Resultron.FluentAssertions`. |

## Update your package

```bash
dotnet add package Resultron --version 1.7.2
```

Next: [FAQ](FAQ).
