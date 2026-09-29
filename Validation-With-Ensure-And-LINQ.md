# Validation with Ensure and LINQ

`Ensure` checks a rule inside a pipeline. If the rule is false, the result becomes a failure with the error you give.

## Ensure

For `Result<T>`, the rule receives the value:

```csharp
Result<int> result = Result<int>
    .Success(42)
    .Ensure(
        value => value > 0,
        new Error("value.invalid", "Value must be greater than zero."));
```

For `Result` (no value), the rule takes no input:

```csharp
Result result = Result.Success()
    .Ensure(
        () => true,
        new Error("validation.failed", "Validation failed."));
```

How it behaves:

- If the result is **already a failure**, the rule is not run. The same failure is returned.
- If the rule returns `true`, the same result is returned.
- If the rule returns `false`, you get `Failure(error)`.

### Several rules in a row

```csharp
Result<int> result = Result<int>
    .Success(42)
    .Ensure(value => value > 0,   new Error("value.negative",  "Value must be positive."))
    .Ensure(value => value < 100, new Error("value.too_large", "Value must be less than 100."));
```

The first rule that fails stops the chain.

### Async rules

Use `EnsureAsync` when the rule must `await` something:

```csharp
Result<int> result = await Result<int>
    .Success(42)
    .EnsureAsync(
        async value =>
        {
            await Task.Delay(10);
            return value > 0;
        },
        new Error("value.invalid", "Value must be greater than zero."));
```

`EnsureAsync` also works on `Task<Result>` and `Task<Result<T>>`, so you can keep chaining without a manual `await`. See [Async Operations](Async-Operations).

## LINQ support

Resultron adds LINQ methods to `Result` and `Result<T>`: `Select`, `SelectMany` and `Where`. This lets you use **query syntax**.

### Select (same as Map)

```csharp
Result<string> result =
    from value in Result<int>.Success(42)
    select $"Value: {value}";
```

### SelectMany (same as Bind)

```csharp
Result<int> first  = Result<int>.Success(10);
Result<int> second = Result<int>.Success(20);

Result<int> sum =
    from a in first
    from b in second
    select a + b;

Console.WriteLine(sum.Value); // 30
```

If `first` or `second` is a failure, `sum` is a failure too.

### Where (same as Ensure)

```csharp
Result<int> result =
    from value in Result<int>.Success(42)
    where value > 0
    select value;
```

`Where` needs an error. In method syntax you can give your own:

```csharp
Result<int> filtered = Result<int>.Success(42).Where(
    value => value > 0,
    new Error("value.invalid", "Value must be greater than zero."));
```

In query syntax (`where ...`) you cannot pass an error, so Resultron uses a default one with the code `result.predicate_failed` and the description "The result did not satisfy the specified condition."

If you want your own error message, use `Ensure` instead.

Next: [Side Effects: Tap, OnSuccess, OnFailure](Side-Effects-Tap-OnSuccess-OnFailure).
