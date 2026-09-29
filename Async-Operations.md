# Async Operations

Most Resultron methods have an `...Async` version: `MapAsync`, `BindAsync`, `EnsureAsync`, `TapAsync`, `OnSuccessAsync`, `OnFailureAsync`, `MatchAsync`, and `TryAsync`.

## TryAsync

```csharp
Result result = await Result.TryAsync(async () =>
{
    await _repository.SaveAsync(entity);
});
```

```csharp
Result<User> result = await Result<User>.TryAsync(
    () => _repository.GetByIdAsync(id));
```

If the code throws, the exception becomes a failed result. You can also pass an error handler. See [Handling Exceptions with Try](Handling-Exceptions-With-Try).

## Async steps: MapAsync and BindAsync

- `MapAsync`: the step is `async` and returns a plain value.
- `BindAsync`: the step is `async` and returns a `Result` or `Result<T>`.

```csharp
Result<string> text = await Result<int>
    .Success(42)
    .MapAsync(async value =>
    {
        await Task.Delay(10);
        return value.ToString();
    });

Result<string> bound = await Result<int>
    .Success(42)
    .BindAsync(async value =>
    {
        await Task.Delay(10);
        return Result<string>.Success($"Value: {value}");
    });
```

## Chain without awaiting every step

The extension methods also work on `Task<Result>` and `Task<Result<T>>`. This means you can chain many async steps and `await` **once**:

```csharp
public Task<Result<string>> GetUpperNameAsync(Guid id)
{
    return _service.GetByIdAsync(id)                       // Task<Result<User>>
        .EnsureAsync(
            user => user.Name.Length >= 2,
            new Error("User.InvalidName", "Name is too short."))
        .MapAsync(user => user.Name.ToUpper());            // Task<Result<string>>
}
```

Each step returns a `Task`, so the next step can start on it right away. If any step fails, the later steps are skipped.

Sample app example (bind two async steps):

```csharp
var updated = await createdUser.BindAsync(user =>
    service.UpdateNameAsync(user.Id, "New Name"));
```

## Mix sync and async steps

You can use normal and async steps together. The sync step can take a lambda, and the async step can take an `async` lambda:

```csharp
Result<string> result = await Result<int>
    .Success(42)
    .Ensure(value => value > 0, new Error("value.invalid", "Must be positive."))
    .MapAsync(async value =>
    {
        await Task.Delay(10);
        return $"Value: {value}";
    });
```

## Where the async methods exist

| Method           | On `Result` / `Result<T>` | On `Task<Result>` / `Task<Result<T>>` |
|------------------|---------------------------|----------------------------------------|
| `MapAsync`       | Yes (async step)          | Yes (sync or async step)               |
| `BindAsync`      | Yes (async step)          | Yes (sync or async step)               |
| `EnsureAsync`    | Yes (async rule)          | Yes (sync or async rule)               |
| `TapAsync`       | Yes (async action)        | Yes (sync or async action)             |
| `MatchAsync`     | Yes                       | Yes                                    |
| `OnSuccessAsync` | Yes                       | -                                      |
| `OnFailureAsync` | Yes                       | -                                      |

Next: [Maybe](Maybe).
