# Reading Results with Match

`Match` is the end of a pipeline. You give it **two branches**: one for success and one for failure. Resultron runs the right one.

## Match with actions (no return value)

```csharp
Result<int> result = Result<int>.Success(42);

result.Match(
    onSuccess: value => Console.WriteLine($"Value: {value}"),
    onFailure: error => Console.WriteLine(error.Description));
```

For a plain `Result`, the success branch has no input:

```csharp
Result.Success().Match(
    onSuccess: () => Console.WriteLine("Operation succeeded."),
    onFailure: error => Console.WriteLine(error.Description));
```

## Match with functions (return a value)

Both branches must return the same type:

```csharp
string message = result.Match(
    onSuccess: value => $"Value: {value}",
    onFailure: error => error.Description);
```

This is useful to build an HTTP response, a message, or a view model:

```csharp
return result.Match(
    onSuccess: user => Results.Ok(user),
    onFailure: error => Results.BadRequest(error.Description));
```

## MatchAsync

Use `MatchAsync` when a branch must `await`:

```csharp
string message = await result.MatchAsync(
    onSuccess: async value =>
    {
        await Task.Delay(10);
        return $"Value: {value}";
    },
    onFailure: async error =>
    {
        await Task.Delay(10);
        return error.Description;
    });
```

You can also call `MatchAsync` on a `Task<Result>` or `Task<Result<T>>`. The branches can be normal or async:

```csharp
Task<Result<int>> resultTask = Task.FromResult(Result<int>.Success(42));

string message = await resultTask.MatchAsync(
    onSuccess: value => $"Value: {value}",
    onFailure: error => error.Description);
```

## Match or IsSuccess?

- Use `Match` when you want one place that handles both cases. It is hard to forget the failure case.
- Use `IsSuccess` / `IsFailure` for quick guard checks:

```csharp
if (result.IsFailure)
    return result.Error;
```

> `Match` on `Maybe<T>` is a different method with `some` and `none` branches. See [Maybe](Maybe).

Next: [Async Operations](Async-Operations).
