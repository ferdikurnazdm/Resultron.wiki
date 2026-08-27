# Async Operations

Modern C# code often uses `async`/`await`, for example when calling a database or a web API. Resultron supports this with `TryAsync`.

## `Result.TryAsync` (no return value)

Use this for an asynchronous action that does not return a value, like saving something:

```csharp
var result = await Result.TryAsync(async () =>
{
    await _repository.SaveAsync(entity);
});

result.Match(
    onSuccess: () => Console.WriteLine("Saved."),
    onFailure: error => Console.WriteLine($"Error: {error.Description}")
);
```

If `SaveAsync` throws an exception, it is automatically caught and converted into a failed `Result`, exactly like the synchronous `Try`.

## `Result<T>.TryAsync` (with a return value)

Use this when the asynchronous action returns a value:

```csharp
Result<User> result = await Result<User>.TryAsync(async () =>
{
    return await _repository.GetByIdAsync(id);
});

result.Match(
    onSuccess: user => Console.WriteLine($"Found: {user.Name}"),
    onFailure: error => Console.WriteLine($"Error: {error.Description}")
);
```

## Chaining async and sync steps together

You can still use `Bind` and `Map` after an `await`, because once the `await` finishes, you have a normal (synchronous) `Result` or `Result<T>` object to work with:

```csharp
public async Task<Result<Order>> PlaceOrderAsync(Guid userId, Guid productId)
{
    var userResult = await Result<User>.TryAsync(() => _users.GetByIdAsync(userId));

    return userResult
        .Bind(user => ValidateUserCanOrder(user))
        .Bind(user => CreateOrder(user, productId));
}
```

> Resultron does not currently provide special "async chaining" methods like `MapAsync` or `BindAsync`. If you need to `await` something in the middle of a chain, `await` it first, get back a regular `Result`/`Result<T>`, and then continue chaining with the normal (synchronous) `Map`/`Bind` methods, as shown above.

## Summary

| Method                                | Use case                                             |
|-----------------------------------------|-------------------------------------------------------|
| `Result.TryAsync(Func<Task>)`            | Async action, no return value (e.g. save, delete)     |
| `Result<T>.TryAsync(Func<Task<T>>)`      | Async action that returns a value (e.g. fetch)        |

Next: see a full, realistic example in [Full Example](Full-Example).
