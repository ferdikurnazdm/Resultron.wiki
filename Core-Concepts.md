# Core Concepts

This page explains the main building blocks of Resultron.

## 1. The problem

Normally, C# code throws an exception when something fails:

```csharp
public User GetUser(Guid id)
{
    var user = _repository.Find(id);
    if (user is null)
        throw new Exception("User not found");
    return user;
}
```

Exceptions are good for **unexpected** problems. But "user not found" is a normal business case. Exceptions for normal cases can be slow, and the caller can forget to catch them.

Resultron returns a **Result object** for expected failures.

## 2. `Result` and `Result<T>`

### `Result`

Use it when an operation returns **no value**. Example: delete a file, send an email.

```csharp
Result ok = Result.Success();
Result failed = Result.Failure(new Error("Save.Failed", "Could not save the file."));
```

### `Result<T>`

Use it when an operation **returns a value** on success.

```csharp
Result<int> ok = Result<int>.Success(42);
Result<int> failed = Result<int>.Failure(new Error("Parse.Failed", "Not a number."));
```

### Shared properties

Both types have these properties:

| Property    | Type    | Meaning                                              |
|-------------|---------|------------------------------------------------------|
| `IsSuccess` | `bool`  | `true` if the operation succeeded                    |
| `IsFailure` | `bool`  | The opposite of `IsSuccess`                          |
| `Error`     | `Error` | Details about the failure. `Error.None` on success.  |

`Result<T>` also has:

| Property | Type | Meaning                                                    |
|----------|------|------------------------------------------------------------|
| `Value`  | `T`  | The result value. Only meaningful when `IsSuccess` is true |

> **Careful:** On a failed `Result<T>`, `Value` is the default value (for example `null` or `0`). It does **not** throw. Always check `IsSuccess` or use [`Match`](Reading-Results-With-Match).

### Common interface

Both types come from `BaseResult`, which implements `IBaseResult`. If you write code that must accept any result, use `IBaseResult`:

```csharp
void Print(IBaseResult result)
{
    if (result.IsSuccess)
        Console.WriteLine("Operation succeeded.");
    else
        Console.WriteLine($"Operation failed: {result.Error.Description}");
}
```

## 3. The safety check

A result can never be in a broken state. Resultron checks this when the result is created:

- A **successful** result must **not** have an error.
- A **failed** result **must** have an error.

If you break this rule, Resultron throws an `ArgumentException`. The constructors are private, so you normally use `Success` and `Failure`, and this cannot happen by accident.

## 4. Implicit conversions

You can return an `Error` or a value directly. The compiler converts it for you:

```csharp
Result result = someError;        // same as Result.Failure(someError)
Result<int> result2 = 42;         // same as Result<int>.Success(42)
Result<int> result3 = someError;  // same as Result<int>.Failure(someError)
```

This makes methods short:

```csharp
public Result<int> Divide(int a, int b)
{
    if (b == 0)
        return new Error("Math.DivideByZero", "You cannot divide by zero.");

    return a / b;
}
```

## 5. Where the methods live

`Result` and `Result<T>` only hold the state (success/failure, value, error) and the creation methods (`Success`, `Failure`, `Try`, `TryAsync`).

All the pipeline methods (`Map`, `Bind`, `Match`, `Ensure`, `Tap`, `OnSuccess`, `OnFailure`, and more) are **extension methods**. You get them with `using Resultron;`. You call them the normal way:

```csharp
var name = result.Map(user => user.Name);
```

Next: [Errors](Errors).
