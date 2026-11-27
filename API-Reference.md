# API Reference

A short list of everything in the core Resultron 1.7.2 package. Testing assertions are on [FluentAssertions API Reference](FluentAssertions-API-Reference). The analyzer is on [Analyzers](Analyzers). Add `using Resultron;` to use it.

Legend: **R** = `Result`, **R&lt;T&gt;** = `Result<T>`, **Task&lt;R&gt;** = `Task<Result>` / `Task<Result<T>>`.

## Types

| Type            | Purpose                                                              |
|-----------------|----------------------------------------------------------------------|
| `IBaseResult`   | Interface with `IsSuccess`, `IsFailure`, `Error`                     |
| `BaseResult`    | Base class of `Result` and `Result<T>`                               |
| `Result`        | Success or failure, no value                                         |
| `Result<T>`     | Success with a value, or failure                                     |
| `Error`         | `Code`, `Description`, optional `Exception`, `Metadata`              |
| `Maybe<T>`      | An optional value                                                    |
| `Unit`          | "No value" type                                                      |
| `ResultExtensions` | All pipeline extension methods                                    |

## Creating results

| Member                               | On     | Description                       |
|--------------------------------------|--------|-----------------------------------|
| `Result.Success()`                   | R      | Successful result                 |
| `Result.Failure(Error)`              | R      | Failed result                     |
| `Result<T>.Success(T)`               | R&lt;T&gt; | Successful result with a value |
| `Result<T>.Failure(Error)`           | R&lt;T&gt; | Failed result                  |
| implicit `Error` to result           | R, R&lt;T&gt; | Same as `Failure`           |
| implicit `T` to `Result<T>`          | R&lt;T&gt; | Same as `Success`              |

## Properties

| Property    | On          | Description                                   |
|-------------|-------------|-----------------------------------------------|
| `IsSuccess` | R, R&lt;T&gt; | `true` on success                           |
| `IsFailure` | R, R&lt;T&gt; | `true` on failure                           |
| `Error`     | R, R&lt;T&gt; | The error. `Error.None` on success          |
| `Value`     | R&lt;T&gt;  | The value. Default value on failure           |

## Exceptions to results

| Method                                                    | Page |
|-----------------------------------------------------------|------|
| `Result.Try(Action)` / `Result.Try(Action, Func<Exception, Error>)`                     | [Try](Handling-Exceptions-With-Try) |
| `Result.TryAsync(Func<Task>)` / with error handler                                      | [Try](Handling-Exceptions-With-Try) |
| `Result<T>.Try(Func<T>)` / `Result<T>.Try(Func<T>, Func<Exception, Error>)`             | [Try](Handling-Exceptions-With-Try) |
| `Result<T>.TryAsync(Func<Task<T>>)` / with error handler                                | [Try](Handling-Exceptions-With-Try) |

## Pipeline extension methods

| Method         | Works on                       | What it does                                              | Page |
|----------------|--------------------------------|-----------------------------------------------------------|------|
| `Map` / `MapAsync`           | R, R&lt;T&gt;, Task&lt;R&gt; | Change the value with a function that cannot fail. Returns `Result<TOut>`. | [Chaining](Chaining-With-Map-And-Bind) |
| `Bind` / `BindAsync`         | R, R&lt;T&gt;, Task&lt;R&gt; | Run a step that returns a `Result` or `Result<T>`.        | [Chaining](Chaining-With-Map-And-Bind) |
| `Ensure` / `EnsureAsync`     | R, R&lt;T&gt;, Task&lt;R&gt; | Check a rule. Fail with your `Error` if false.            | [Validation](Validation-With-Ensure-And-LINQ) |
| `Tap` / `TapAsync`           | R, R&lt;T&gt;, Task&lt;R&gt; | Run code on success. Returns the same result.             | [Side effects](Side-Effects-Tap-OnSuccess-OnFailure) |
| `OnSuccess` / `OnSuccessAsync` | R, R&lt;T&gt;              | Run code on success. Returns the same result.             | [Side effects](Side-Effects-Tap-OnSuccess-OnFailure) |
| `OnFailure` / `OnFailureAsync` | R, R&lt;T&gt;              | Run code on failure. Returns the same result.             | [Side effects](Side-Effects-Tap-OnSuccess-OnFailure) |
| `Match` / `MatchAsync`       | R, R&lt;T&gt;, Task&lt;R&gt; | Run one branch for success, one for failure. Can return a value. | [Match](Reading-Results-With-Match) |
| `Select`, `SelectMany`, `Where` | R, R&lt;T&gt;             | LINQ support (query syntax).                              | [Validation](Validation-With-Ensure-And-LINQ) |
| `ToUnitResult` / `ToUnitResultAsync` | R, R&lt;T&gt;, Task&lt;R&gt; | Convert to `Result<Unit>`.                          | [Unit](Unit-And-Conversions) |
| `ToNonGenericResult` / `ToNonGenericResultAsync` | R&lt;T&gt;, Task&lt;Result&lt;T&gt;&gt; | Convert to `Result`.      | [Unit](Unit-And-Conversions) |

## Error members

| Member                          | Description                                        |
|---------------------------------|----------------------------------------------------|
| `Error(Code, Description, Exception? = null)` | Create an error                      |
| `Error.None`                    | "No error" value                                   |
| `Metadata`                      | Read-only dictionary (keys are not case-sensitive) |
| `WithMetadata(key, value)`      | Returns a new error with that metadata added       |
| `CausedBy(exception)`           | Returns a new error with that exception attached   |

See [Errors](Errors).

## Maybe&lt;T&gt; members

| Member                              | Description                                       |
|-------------------------------------|---------------------------------------------------|
| `Some(value)`, `None()`, `From(value)` | Create a `Maybe`                               |
| `HasValue`, `HasNoValue`            | Check if there is a value                         |
| `Value`                             | The value. Throws if there is none                |
| `GetValueOrDefault()` / `(fallback)` / `GetValueOrElse(factory)` | Get the value safely  |
| `Map`, `Bind`                       | Transform the value                               |
| `Match(some, none)`                 | Return a value for each case                      |
| `IfSome(action)`, `IfNone(action)`  | Run code for one case                             |

See [Maybe](Maybe).

## Unit members

| Member       | Description                          |
|--------------|--------------------------------------|
| `Unit.Value` | The only value of `Unit`             |

See [Unit and Conversions](Unit-And-Conversions).
