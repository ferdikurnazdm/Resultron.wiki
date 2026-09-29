# Side Effects: Tap, OnSuccess, OnFailure

Sometimes you want to **do something** in the middle of a pipeline, like write a log, and then move on. These methods run your code but **return the same result**. They never change it.

| Method      | Runs your code when...   | Your code receives |
|-------------|--------------------------|--------------------|
| `Tap`       | the result is a success  | the value (`Result<T>`) or nothing (`Result`) |
| `OnSuccess` | the result is a success  | the value (`Result<T>`) or nothing (`Result`) |
| `OnFailure` | the result is a failure  | the `Error`        |

`Tap` and `OnSuccess` do the same job. Pick the name you like more.

## Tap

```csharp
Result<int> result = Result<int>
    .Success(42)
    .Tap(value => Console.WriteLine($"Value: {value}"))
    .Tap(value => Console.WriteLine($"Double: {value * 2}"));

Console.WriteLine(result.Value); // still 42
```

## OnSuccess

```csharp
Result afterChain = Result.Success()
    .OnSuccess(() => Console.WriteLine("Operation completed successfully."));
```

## OnFailure

```csharp
Result<int> result = Result<int>
    .Failure(new Error("value.invalid", "The value is invalid."))
    .OnFailure(error => Console.WriteLine(error.Description));

Console.WriteLine(result.IsFailure); // True
```

On a success, `OnFailure` does nothing. On a failure, `OnSuccess` and `Tap` do nothing.

## Use them in a real pipeline

```csharp
return ValidateName(name)
    .Bind(() => SaveUser(name, email))
    .Tap(user => _logger.LogInformation("Created {Id}", user.Id))
    .OnFailure(error => _logger.LogWarning("Create failed: {Code}", error.Code));
```

## Async versions

Use these when your code must `await`:

```csharp
Result<int> afterTap = await Result<int>
    .Success(42)
    .TapAsync(async value =>
    {
        await Task.Delay(10);
        Console.WriteLine($"Value: {value}");
    });
```

`OnSuccessAsync` and `OnFailureAsync` work the same way. `TapAsync` also works on `Task<Result>` and `Task<Result<T>>`.

> **Note:** These methods do **not** catch exceptions from your code. If your code can throw, wrap it with [`Try`](Handling-Exceptions-With-Try).

Next: [Reading Results with Match](Reading-Results-With-Match).
