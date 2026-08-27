# Result&lt;T&gt; API Reference

This page lists every public method on the generic `Result<T>` type (used when an operation returns a value on success, for example `Result<User>` or `Result<int>`).

`Result<T>` has everything that `Result` has, plus a `Value` property and a few extra methods.

## The `Value` property

```csharp
public T Value { get; }
```

Holds the actual result value. It is only meaningful when `IsSuccess` is `true`. On failure, `Value` is the default value for the type (for example `null` for reference types, or `0` for `int`).

> **Tip:** Always check `IsSuccess` (or use `Match`) before reading `Value`, to avoid using a meaningless default value by mistake.

## Creating a Result&lt;T&gt;

### `Result<T>.Success(T value)`

```csharp
Result<int> result = Result<int>.Success(42);
```

### `Result<T>.Failure(Error error)`

```csharp
Result<int> result = Result<int>.Failure(new Error("Parse.Failed", "Not a number."));
```

### Implicit conversions

You can skip the explicit calls above:

```csharp
Result<int> result = 42;                                  // same as Success(42)
Result<int> result2 = new Error("Parse.Failed", "...");   // same as Failure(error)
```

This makes it very easy to return a plain value or a plain error from a method that is declared to return `Result<T>`.

## Turning exceptions into a Result&lt;T&gt;

### `Result<T>.Try(Func<T> func)`

Runs `func`. If it succeeds, wraps the returned value in a successful `Result<T>`. If it throws, the exception becomes the `Error` of a failed `Result<T>`.

```csharp
Result<int> result = Result<int>.Try(() => int.Parse("10"));
```

### `Result<T>.TryAsync(Func<Task<T>> func)`

Same idea, for asynchronous code.

```csharp
Result<User> result = await Result<User>.TryAsync(async () =>
{
    return await _repository.GetByIdAsync(id);
});
```

## Reading the outcome

### `Match(Action<T> onSuccess, Action<Error> onFailure)`

```csharp
result.Match(
    onSuccess: user => Console.WriteLine($"Found: {user.Name}"),
    onFailure: error => Console.WriteLine($"Error: {error.Description}")
);
```

### `Match<TResult>(Func<T, TResult> onSuccess, Func<Error, TResult> onFailure)`

```csharp
string message = result.Match(
    onSuccess: user => $"Found: {user.Name}",
    onFailure: error => $"Error: {error.Description}"
);
```

## Transforming and chaining

### `Map(Action<T> action)`

If successful, runs `action` using the current `Value`, then returns a plain successful `Result` (no value). Useful when you just need a side effect (like logging), and want to "downgrade" a `Result<T>` to a plain `Result`.

```csharp
Result result = userResult.Map(user => Console.WriteLine(user.Name));
```

### `Map<TResult>(Func<T, TResult> func)`

If successful, transforms the current `Value` into a new value of type `TResult`, wrapped in a new `Result<TResult>`. If the original result failed, the failure passes through unchanged.

```csharp
Result<string> nameResult = userResult.Map(user => user.Name);
```

### `Bind(Func<T, Result> func)`

If successful, calls `func` with the current `Value`. `func` returns a plain `Result`. Use this when the next step doesn't need to return a value, like deleting something.

```csharp
Result deleteResult = userResult.Bind(user => _repository.Delete(user.Id));
```

### `Bind<TResult>(Func<T, Result<TResult>> func)`

If successful, calls `func` with the current `Value`. `func` returns another `Result<TResult>`. This lets you chain multiple value-producing steps together.

```csharp
Result<Order> orderResult = userResult.Bind(user => CreateOrderForUser(user));
```

## Map vs. Bind — what's the difference?

This is a common question, so here is a simple rule:

- Use **`Map`** when your next step is a **plain function** that cannot fail and just returns a normal value (or `void`/an action).
- Use **`Bind`** when your next step **already returns a `Result` or `Result<T>`** (it can succeed or fail on its own).

```csharp
// Map: int -> string (a plain transformation)
Result<string> textResult = numberResult.Map(n => n.ToString());

// Bind: string -> Result<User> (a step that can itself fail)
Result<User> userResult = textResult.Bind(text => FindUserByName(text));
```

If you use `Map` where you should use `Bind`, you would end up with something like `Result<Result<User>>` (a "result inside a result"), which is confusing. `Bind` avoids that by "flattening" the chain.

## Summary table

| Method                                        | Purpose                                                   |
|-------------------------------------------------|------------------------------------------------------------|
| `Success(T value)`                              | Create a successful `Result<T>`                            |
| `Failure(Error)`                                | Create a failed `Result<T>`                                |
| `Try(Func<T>)`                                  | Catch exceptions, return `Result<T>`                        |
| `TryAsync(Func<Task<T>>)`                       | Same as `Try`, for async code                               |
| `Match(Action<T>, Action<Error>)`               | React to success/failure, no return value                   |
| `Match<TResult>(Func<T,TResult>, Func<Error,TResult>)` | React to success/failure, return a value              |
| `Map(Action<T>)`                                | Run a side effect, downgrade to plain `Result`               |
| `Map<TResult>(Func<T,TResult>)`                 | Transform the value into a new `Result<TResult>`             |
| `Bind(Func<T, Result>)`                         | Chain to a step that returns a plain `Result`                |
| `Bind<TResult>(Func<T, Result<TResult>>)`       | Chain to a step that returns another `Result<TResult>`       |

Next: see [Chaining with Map and Bind](Chaining-With-Map-And-Bind) for a step-by-step walkthrough.
