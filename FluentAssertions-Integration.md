# FluentAssertions Integration

**Resultron.FluentAssertions** is a separate NuGet package for your **test projects**. It lets you write tests like this:

```csharp
result.Should().BeSuccessful();
result.Should().BeFailureWithError(UserErrors.NotFound);
```

Instead of manual checks like `Assert.True(result.IsSuccess)`.

## Install

Add the package to your **test project** (not your application):

```bash
dotnet add package Resultron.FluentAssertions
```

The test project also needs the core `Resultron` package (your app project usually brings it) and `FluentAssertions`. The package is built against **FluentAssertions 7.x** (7.2.2).

## Add the usings

```csharp
using FluentAssertions;
using Resultron;
using Resultron.FluentAssertions;
```

The last line is **important**. It adds the `.Should()` extension for `Result` and `Result<T>`.

## Your first test

```csharp
using FluentAssertions;
using Resultron;
using Resultron.FluentAssertions;
using Xunit;

public class UserServiceTests
{
    [Fact]
    public void GetUser_Should_Succeed_When_UserExists()
    {
        Result<string> result = Result<string>.Success("John");

        result.Should().BeSuccessfulWithValue("John");
    }

    [Fact]
    public void GetUser_Should_Fail_When_UserDoesNotExist()
    {
        Error notFound = new("User.NotFound", "User not found.");
        Result<string> result = Result<string>.Failure(notFound);

        result.Should().BeFailureWithError(notFound);
    }
}
```

`Should()` works on both `Result` and `Result<T>`. The `Result<T>` version has extra methods for the value.

## Check success

```csharp
Result ok = Result.Success();
ok.Should().BeSuccessful();

Result<int> number = Result<int>.Success(42);
number.Should().BeSuccessful();                 // success only
number.Should().BeSuccessfulWithValue();        // success, same as HaveValue()
number.Should().BeSuccessfulWithValue(42);      // success and value is 42
```

## Check the value of a Result&lt;T&gt;

Pass the expected value, or pass an action that runs your own assertions on the value:

```csharp
Result<string> result = Result<string>.Success("Operation completed.");

result.Should().HaveValue("Operation completed.");

result.Should().BeSuccessfulWithValue(value =>
    value.Should().StartWith("Operation"));
```

`BeSuccessfulWithValue(...)` and `HaveValue(...)` do the same work. Use the name you like.

## Check failure

```csharp
Result result = Result.Failure(new Error("Code", "Description"));

result.Should().BeFailure();
result.Should().HaveError();                         // has an error
result.Should().HaveError("Description");            // description matches
result.Should().HaveErrorCode("Code");               // code matches
```

For `Result<T>` you can also check that there is no value:

```csharp
Result<int> failed = Result<int>.Failure(new Error("Code", "Description"));
failed.Should().NotHaveValue();
```

## Check the whole Error

`BeFailureWithError` checks that the result failed **and** that its `Error` is the expected one:

```csharp
Error expected = new("InvalidUserId", "Invalid user ID.");
Result result = Result.Failure(expected);

result.Should().BeFailureWithError(expected);
```

> **Tip:** `Error` is a record. It is compared as a whole, including `Metadata`. Because the metadata dictionary is a reference, two separately created `Error` objects may not be equal. In tests, reuse the **same** `Error` object (for example a static field like `UserErrors.NotFound`). If you only care about one part, use `HaveErrorCode` or `HaveError` instead.

## Check the exception and metadata

If your error carries an exception ([Errors](Errors)), you can check it:

```csharp
Error error = new Error("InvalidOperation", "Invalid operation.")
    .CausedBy(new InvalidOperationException("Invalid operation."))
    .WithMetadata("UserId", 5);

Result result = Result.Failure(error);

result.Should().HaveException<InvalidOperationException>();
result.Should().HaveCausedBy<InvalidOperationException>();   // same check, other name
result.Should().HaveMetadata("UserId", 5);
```

## Check there is no error

```csharp
Result result = Result.Success();
result.Should().NotHaveError();
```

## Chain assertions

Every assertion returns an `AndConstraint`. Use `.And` to keep going:

```csharp
result.Should()
    .BeFailure()
    .And.HaveErrorCode("User.NotFound")
    .And.HaveError("User not found.");
```

## Add a reason with `because`

Every assertion has an overload with `because` and `becauseArgs`. The text appears in the failure message:

```csharp
int userId = -1;

result.Should().BeFailure(
    "user ID {0} should not be accepted",
    userId);

result.Should().BeSuccessfulWithValue(
    expectedValue: 42,
    because: "the answer should be {0}",
    becauseArgs: 42);
```

## Test a whole pipeline

```csharp
[Fact]
public void Pipeline_Should_Return_Doubled_Value()
{
    Result<int> result = Result<int>.Try(() => int.Parse("10"))
        .Map(x => x * 2);

    result.Should().BeSuccessfulWithValue(20);
}

[Fact]
public void Pipeline_Should_Fail_When_Input_Is_Not_A_Number()
{
    Result<int> result = Result<int>.Try(() => int.Parse("abc"))
        .Map(x => x * 2);

    result.Should().BeFailure()
          .And.HaveException<FormatException>();
}
```

## What happens when an assertion fails?

A normal FluentAssertions exception is thrown, so your test framework (xUnit, NUnit, MSTest) marks the test as failed. The message includes the error description when a result failed unexpectedly.

## Examples in the repository

- `src/Snippets/Resultron.FluentAssertions` - a small working example for each assertion.
- `test/Resultron.FluentAssertions.UnitTest` - the package's own tests.

Next: [FluentAssertions API Reference](FluentAssertions-API-Reference).
