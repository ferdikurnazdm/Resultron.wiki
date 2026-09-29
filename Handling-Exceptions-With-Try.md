# Handling Exceptions with Try

Sometimes you must call code that can throw: parsing text, reading a file, calling a library. `Try` and `TryAsync` catch the exception and give you a `Result`.

## Why not write try/catch yourself?

You can:

```csharp
Result<int> result;
try
{
    result = Result<int>.Success(int.Parse(input));
}
catch (Exception ex)
{
    result = Result<int>.Failure(new Error(ex.GetType().Name, ex.Message, ex));
}
```

`Try` does the same in one line:

```csharp
Result<int> result = Result<int>.Try(() => int.Parse(input));
```

## The four `Try` methods

| Method                                         | Use it when                          |
|------------------------------------------------|--------------------------------------|
| `Result.Try(Action)`                           | The code returns nothing             |
| `Result<T>.Try(Func<T>)`                       | The code returns a value             |
| `Result.TryAsync(Func<Task>)`                  | Async code, returns nothing          |
| `Result<T>.TryAsync(Func<Task<T>>)`            | Async code, returns a value          |

### No return value

```csharp
Result result = Result.Try(() => File.Delete("temp.txt"));

result.Match(
    onSuccess: () => Console.WriteLine("File deleted."),
    onFailure: error => Console.WriteLine($"Could not delete file: {error.Description}"));
```

### With a return value

```csharp
Result<int> result = Result<int>.Try(() => int.Parse("abc"));

result.Match(
    onSuccess: value => Console.WriteLine($"Parsed: {value}"),
    onFailure: error => Console.WriteLine($"Could not parse: {error.Description}"));
```

> **Tip:** If you want to use `Map` or `Bind` after `Try`, use `Result<T>.Try`, for example `Result<int>.Try(...)`. `Result.Try` returns a plain `Result` with no value.

## What is inside the Error?

If you do not give an error handler, Resultron builds the error like this:

```csharp
new Error(
    Code: ex.GetType().Name,     // for example "FormatException"
    Description: ex.Message,
    Exception: ex);
```

So even unexpected exceptions become structured errors, and the original exception is kept in `error.Exception`.

## Your own error handler

Every `Try` and `TryAsync` method has a second version that takes an **error handler**. Use it to turn an exception into your own `Error`:

```csharp
Result<int> result = Result<int>.Try(
    () => int.Parse(input),
    ex => new Error("Parse.Failed", "The input is not a valid number."));
```

Resultron adds the caught exception to your error for you (it calls `CausedBy(ex)`). You do not need to do it.

Async example:

```csharp
Result<User> result = await Result<User>.TryAsync(
    () => _repository.GetByIdAsync(id),
    ex => new Error("User.LoadFailed", "Could not load the user."));
```

## Null checks

`Try` throws an `ArgumentNullException` right away if you pass `null` instead of a function (or a null error handler). This is a bug in your code, so it fails loudly. It is not turned into a failed `Result`.

## When to still use try/catch

`Try` is great for **expected, recoverable** problems, like bad input. For problems your program cannot recover from (out of memory, broken startup), a normal `try/catch`, or letting the app crash, can be the right choice.

Next: [Chaining with Map and Bind](Chaining-With-Map-And-Bind).
