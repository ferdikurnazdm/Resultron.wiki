# FluentAssertions API Reference

Every assertion of **Resultron.FluentAssertions 1.0.1**. Add these usings:

```csharp
using FluentAssertions;
using Resultron;
using Resultron.FluentAssertions;
```

Each assertion also has an overload with `string because, params object[] becauseArgs`. It is not repeated in the tables. Every assertion returns an `AndConstraint`, so you can chain with `.And`.

## Entry points

| Method | Returns | Description |
|--------|---------|-------------|
| `result.Should()` on `Result` | `ResultAssertions` | Start assertions for a non-generic result |
| `result.Should()` on `Result<T>` | `ResultAssertions<T>` | Start assertions for a generic result |

The static class is `Resultron.FluentAssertions.ResultExtensions`.

## Assertions for `Result` and `Result<T>`

These exist on both `ResultAssertions` and `ResultAssertions<T>`.

| Method | Passes when |
|--------|-------------|
| `BeSuccessful()` | The result is successful |
| `BeFailure()` | The result is a failure |
| `BeFailureWithError(Error expectedError)` | The result failed and its `Error` equals `expectedError` |
| `HaveError()` | The result failed and has an `Error` |
| `HaveError(string expectedErrorMessage)` | As above, and `Error.Description` equals the text |
| `HaveErrorCode(string expectedCode)` | `Error.Code` equals the code |
| `NotHaveError()` | The result has no error (it succeeded) |
| `HaveException<TException>()` | The error has an exception of exactly type `TException` |
| `HaveCausedBy<TException>()` | Same check as `HaveException<TException>()`, with a name that matches `CausedBy` |
| `HaveMetadata(string key, object expectedValue)` | The error metadata has the key with the expected value |

## Extra assertions for `Result<T>`

These exist only on `ResultAssertions<T>`.

| Method | Passes when |
|--------|-------------|
| `HaveValue()` | The result is successful (it has a value) |
| `HaveValue(T expectedValue)` | Successful, and the value equals `expectedValue` |
| `HaveValue(Action<T> valueAssertion)` | Successful, and your action runs on the value without failing |
| `BeSuccessfulWithValue()` | Same as `HaveValue()` |
| `BeSuccessfulWithValue(T expectedValue)` | Same as `HaveValue(T)` |
| `BeSuccessfulWithValue(Action<T> valueAssertion)` | Same as `HaveValue(Action<T>)` |
| `NotHaveValue()` | The result is a failure, so there is no value |

`HaveValue(Action<T>)` and `BeSuccessfulWithValue(Action<T>)` throw `ArgumentNullException` if you pass `null`.

## Overloads at a glance

| Method | Overloads |
|--------|-----------|
| `BeSuccessful`, `BeFailure`, `HaveError()`, `NotHaveError`, `NotHaveValue`, `HaveValue()` | none / `because` |
| `HaveError(string)`, `HaveErrorCode`, `BeFailureWithError`, `HaveValue(T)`, `BeSuccessfulWithValue(T)` | value / value + `because` |
| `HaveValue(Action<T>)`, `BeSuccessfulWithValue(Action<T>)` | action / action + `because` |
| `HaveException<T>`, `HaveCausedBy<T>` | none / `because` |
| `HaveMetadata` | key + value / key + value + `because` |

## Quick examples

```csharp
Result ok = Result.Success();
ok.Should().BeSuccessful().And.NotHaveError();

Result<int> number = Result<int>.Success(42);
number.Should().BeSuccessfulWithValue(42);

Error error = new Error("Code", "Description")
    .CausedBy(new InvalidOperationException())
    .WithMetadata("Key", "Value");

Result.Failure(error).Should()
    .BeFailureWithError(error).And
    .HaveErrorCode("Code").And
    .HaveException<InvalidOperationException>().And
    .HaveMetadata("Key", "Value");
```

See [FluentAssertions Integration](FluentAssertions-Integration) for a step-by-step guide.
