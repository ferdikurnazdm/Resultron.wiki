# Unit and Conversions

## Unit

`Unit` is a type that means "no meaningful value". It has only one possible value, `Unit.Value`.

Why do you need it? Sometimes a generic type asks for a value, but your operation has nothing to return. Then you use `Result<Unit>`.

```csharp
Unit unit = Unit.Value;
Console.WriteLine(unit);  // ()

Result<Unit> result = Result<Unit>.Success(Unit.Value);
```

All `Unit` values are equal:

```csharp
Console.WriteLine(Unit.Value == Unit.Value); // True
```

A common use is a `Match` that must return something in both branches:

```csharp
Unit unit = result.Match(
    onSuccess: value => { Console.WriteLine(value); return Unit.Value; },
    onFailure: error => { Console.WriteLine(error.Description); return Unit.Value; });
```

(For simple cases, the `Match` version with actions is shorter. See [Reading Results with Match](Reading-Results-With-Match).)

## Conversions between result types

| Method                  | From              | To                | Use it to...                               |
|-------------------------|-------------------|-------------------|--------------------------------------------|
| `ToUnitResult()`        | `Result`          | `Result<Unit>`    | fit a no-value result into a generic one   |
| `ToUnitResult()`        | `Result<T>`       | `Result<Unit>`    | throw away the value but keep the state    |
| `ToNonGenericResult()`  | `Result<T>`       | `Result`          | throw away the value and the type          |

In all cases, a **failure keeps its error**. Only the success value is dropped.

```csharp
Result<int> source = Result<int>.Success(42);

Result<Unit> withUnit = source.ToUnitResult();
Result plain = source.ToNonGenericResult();
```

### Async versions

Use them on a `Task` so you can keep chaining:

```csharp
Result<Unit> a = await Task.FromResult(Result.Success()).ToUnitResultAsync();
Result plain = await Task.FromResult(Result<int>.Success(42)).ToNonGenericResultAsync();
```

`ToUnitResultAsync` works on `Task<Result>` and `Task<Result<T>>`. `ToNonGenericResultAsync` works on `Task<Result<T>>`.

### Example: return only success or failure

```csharp
public Result Delete(Guid id) =>
    _repository.GetById(id)
        .Bind(user => _repository.Delete(user.Id));

public Result DeleteAndForget(Guid id) =>
    _repository.GetById(id)
        .ToNonGenericResult();   // "did it work?" is all the caller needs
```

Next: [API Reference](API-Reference).
